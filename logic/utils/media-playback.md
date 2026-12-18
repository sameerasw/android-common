# Media Playback Extraction Pattern

A system for listening to system-wide media playback, extracting metadata/artwork, and performing deep interactions (such as "Liking" tracks) across different media players (Spotify, YouTube Music, etc.).

## 1. Accessing Media Sessions

Media sessions are accessed through `NotificationListener` (a `NotificationListenerService`) and `MediaSessionManager`:

- **Notification-driven updates**: When a media notification is posted, `NotificationListener.handleMediaUpdate` extracts `Notification.EXTRA_MEDIA_SESSION` (`getParcelable(..., MediaSession.Token::class.java)` on API 33+) to construct a `MediaController(context, token)`.
- **Active session queries**: `MediaSessionSource` and `MusicSessionUtil` query `MediaSessionManager.getActiveSessions(ComponentName(context, NotificationListener::class.java))` and register `OnActiveSessionsChangedListener` for reactive updates.

```kotlin
val manager = context.getSystemService(Context.MEDIA_SESSION_SERVICE) as? MediaSessionManager
val component = ComponentName(context, NotificationListener::class.java)
val sessions = manager?.getActiveSessions(component)
```

## 2. Metadata & Artwork Extraction

### Basic Info
Retrieve song titles, artists, and playback status directly from `MediaController`:

```kotlin
val metadata = controller.metadata
val title = metadata?.getString(MediaMetadata.METADATA_KEY_TITLE) ?: ""
val artist = metadata?.getString(MediaMetadata.METADATA_KEY_ARTIST) ?: ""
val isPlaying = controller.playbackState?.state == PlaybackState.STATE_PLAYING
```

### Album Art Caching
Extracting high-resolution Bitmaps across IPC is expensive, so `NotificationListener` and `MediaSessionSource.artwork` cache extracted artwork:

1. **Extract**: Read `METADATA_KEY_ALBUM_ART`, falling back to `METADATA_KEY_ART` (and `METADATA_KEY_DISPLAY_ICON` in `NotificationListener`).
2. **Hash**: Compute a track key with `abs("${title}_$artist".hashCode().toLong())`.
3. **Cache**: Keep the latest Bitmap in memory (`NotificationListener.getCachedBitmap(hash)` / `getLatestArtBitmap()`) and persist `art_$artHash.png` and `temp_album_art.png` in `cacheDir` (plus `music_artwork.png` in `filesDir` for the Pixel Searchbar widget).
4. **Cleanup**: Prune older `art_*.png` files in `cacheDir` to maintain a small rolling cache.

## 3. Deep Interaction: The "Like" Heuristics

Different media apps expose "Like" state and actions differently. `NotificationListener` and `MediaSessionSource` combine multiple layers of detection:

### Icon-State Check (`hasFilledLikeIcon`)
Some apps keep a single action label and only swap the icon resource. `MediaSessionSource.hasFilledLikeIcon` inspects the app's drawable resource entry name for custom like actions and treats `"filled"` (without `"unfilled"`) as already liked.

### Layer 1: Native Rating API
Checks `METADATA_KEY_USER_RATING` when `rating.isRated` is true:
```kotlin
val rating = metadata?.getRating(MediaMetadata.METADATA_KEY_USER_RATING)
val isLiked = rating != null && rating.isRated && (
    rating.hasHeart() ||
        rating.isThumbUp ||
        (rating.ratingStyle in listOf(Rating.RATING_3_STARS, Rating.RATING_4_STARS, Rating.RATING_5_STARS) && rating.starRating > 0) ||
        (rating.ratingStyle == Rating.RATING_PERCENTAGE && rating.percentRating >= 50)
)
```

### Layer 2: Custom Playback Actions
`MediaSessionSource.isLikeAction` scans `playbackState.customActions` for keywords (`"like"`, `"heart"`, `"favorite"`, `"love"`, `"thumbsup"`, `"add to collection"`, `"save to"`, etc.) while excluding `"dislike"`/`"thumbsdown"` and `"playlist"`/`"queue"`. Already-liked state is detected via `LIKED_WORDS` (`"unlike"`, `"unheart"`, `"unfavorite"`, `"undo like"`, `"remove like"`, `"remove from"`).

### Layer 3: Notification Action Fallback
If no matching `CustomAction` is found, `NotificationListener` scans `sbn.notification.actions` for titles matching `"Like"`, `"Heart"`, `"Favorite"`, `"Love"`, `"ThumbsUp"`, `"Add to"`, or `"Save"` and invokes `action.actionIntent.send()`.

## 4. Triggering Actions

Once the "Like" action is identified:
- **Primary**: `activeSession.transportControls.sendCustomAction(action, action.extras)`
- **Fallback**: `action.actionIntent.send()` via the active notification's `PendingIntent`.

## 5. Implementation Tips
- **Android Auto Protection**: Always check `AppUtil.isAndroidAutoRunning(context)` before showing media-related overlays (such as Ambient Glance) to avoid distracting the driver.
- **Music Session Filtering**: `MusicSessionUtil.playingMusicSession(context, excluded)` filters for `PlaybackState.STATE_PLAYING` sessions that support `ACTION_SKIP_TO_NEXT` or `ACTION_SKIP_TO_PREVIOUS` and are not in `excluded`.
- **Bypass Interactive Check**: Features like Ambient Glance extract media metadata even when the screen is off and the device is non-interactive.

# Live Update Notifications

A pattern for real-time, high-priority ongoing notifications using Android 16 (SDK 36 / `Build.VERSION_CODES.BAKLAVA`) features such as `Notification.ProgressStyle`, promoted ongoing status (`setRequestPromotedOngoing`), and status bar chips (`setShortCriticalText`).

## 1. Core Concept

Live Update notifications represent active, time-sensitive background states (e.g., Flashlight brightness, Location tracking ETA, Caffeinate timer, media/battery/calendar status). On Android 16+, promoted ongoing notifications appear in a prioritized slot in the notification shade and can display a compact chip in the status bar.

## 2. Android 16+ APIs (SDK 36 / `BAKLAVA`)

### Promoted Ongoing & Critical Text
`LiveUpdatesNotifier` builds a standard `Notification.Builder` with `Notification.CATEGORY_STATUS`, `Notification.VISIBILITY_SECRET`, `setOngoing(true)`, `setOnlyAlertOnce(true)`, and `setLocalOnly(true)`:

```kotlin
@RequiresApi(Build.VERSION_CODES.BAKLAVA)
private fun build(context: Context, update: LiveUpdate): Notification {
    val builder = Notification.Builder(context, CHANNEL_ID)
        .setSmallIcon(smallIcon)
        .setContentTitle(update.title)
        .setOngoing(true)
        .setOnlyAlertOnce(true)
        .setShowWhen(false)
        .setLocalOnly(true)
        .setCategory(Notification.CATEGORY_STATUS)
        .setVisibility(Notification.VISIBILITY_SECRET)
        .setRequestPromotedOngoing(true)
        .setContentIntent(update.contentIntent ?: defaultIntent(context))

    update.chipText?.let(::chipSafe)?.let { builder.setShortCriticalText(it) }
    // ...
    return builder.build()
}
```

- **Permission & capability check**: `LiveUpdatesNotifier.canPost(context)` verifies `POST_NOTIFICATIONS`, `manager.areNotificationsEnabled()`, and `manager.canPostPromotedNotifications()`. Users can be directed to `Settings.ACTION_APP_NOTIFICATION_PROMOTION_SETTINGS`.
- **Chip length**: Keep status bar chip text short (`LiveUpdatesNotifier.MAX_CHIP_CHARS = 8`; longer text is truncated by the system).

### `Notification.ProgressStyle`
Used for progress-based live updates (e.g., distance, battery, or flashlight intensity):

```kotlin
update.progress?.let { progress ->
    val max = progress.max.coerceAtLeast(1)
    val segment = Notification.ProgressStyle.Segment(max).apply {
        progress.color?.let { setColor(it) }
    }
    builder.setStyle(
        Notification.ProgressStyle()
            .setStyledByProgress(true)
            .setProgressSegments(listOf(segment))
            .setProgressIndeterminate(progress.indeterminate)
            .setProgress(progress.value.coerceIn(0, max)),
    )
}
```

## 3. Centralized Engine (`LiveUpdatesEngine`)

`LiveUpdatesEngine` coordinates multiple `LiveUpdateSource` plugins and posts a single prioritized `LiveUpdate`:

- **Lifecycle**: `attach(service: Context)` and `detach()` manage preference listeners, screen/keyguard broadcast receivers (`ACTION_SCREEN_OFF`, `ACTION_SCREEN_ON`, `ACTION_USER_PRESENT`), and active sources.
- **Throttling**: Enforces `MIN_POST_GAP_MS = 750L` between notification posts to avoid system rate-limiting.
- **Marquee**: Uses `ChipMarquee` when chip text exceeds the compact chip width.
- **Actions**: `LiveUpdatesActionReceiver` routes notification action buttons back to `LiveUpdatesEngine.onAction(sourceId, action)`.

## 4. Reflection & `Bundle` Fallback for Legacy Services

Standalone services (such as `FlashlightHandler`, `LocationReachedService`, and `CaffeinateWakeLockService`) that also support older Android versions use reflection plus `Bundle` extras (`"android.requestPromotedOngoing"` and `"android.shortCriticalText"`) on `Notification.Builder` or `NotificationCompat.Builder`, gating `Notification.ProgressStyle` behind `Build.VERSION.SDK_INT >= 36`:

```kotlin
try {
    builder.javaClass
        .getMethod("setRequestPromotedOngoing", Boolean::class.javaPrimitiveType)
        .invoke(builder, true)
    builder.javaClass
        .getMethod("setShortCriticalText", CharSequence::class.java)
        .invoke(builder, criticalText)
} catch (_: Throwable) {
}

val extras = Bundle().apply {
    putBoolean("android.requestPromotedOngoing", true)
    putString("android.shortCriticalText", criticalText)
}
builder.addExtras(extras)
```

## 5. Implementation Tips
- **Minimize Alerts**: Always use `setOnlyAlertOnce(true)` and an `IMPORTANCE_LOW` channel so progress updates never vibrate or play sounds.
- **Throttle Updates**: Batch or debounce rapid state changes (e.g., `750L` ms minimum gap) to prevent dropped updates.
- **Hardware / Sensor Loops**: Use coroutine loops for periodic updates (e.g., location tracking) and system callbacks for hardware state (e.g., `CameraManager.TorchCallback` in [Flashlight & Brightness](../utils/flashlight.md)).

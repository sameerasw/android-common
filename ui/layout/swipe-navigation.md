# Swipe Navigation Pattern

A high-level navigation strategy using `HorizontalPager` to allow users to switch between main app sections with fluid, natural gestures.

<img width="500" height="1111" alt="screen-20260507-162702-1778151413090" src="https://github.com/user-attachments/assets/75706079-c064-43ab-b2d4-940397a31f21" />

## 1. Implementation (`HorizontalPager`)

The core of swipe navigation is the `HorizontalPager` from the Foundation library. It manages the page state and handles the touch gestures.

```kotlin
val pagerState = rememberPagerState(
    initialPage = initialPage,
    pageCount = { tabs.size }
)

HorizontalPager(
    state = pagerState,
    modifier = Modifier.fillMaxSize()
) { page ->
    when (page) {
        0 -> ConnectScreen()
        1 -> RemoteScreen()
        // ...
    }
}
```

## 2. Pager-Toolbar Synchronization

To keep the UI in sync, the `pagerState.currentPage` is used to drive the active state of the [Floating Toolbar](../components/toolbar/floating-toolbar.md).

### Bidirectional Sync
- **Swipe -> Toolbar**: The toolbar observes `pagerState.currentPage` to highlight the correct tab.
- **Click -> Pager**: Tapping a toolbar icon calls `pagerState.animateScrollToPage(index)`.

```kotlin
// Syncing Haptics on Page Change
LaunchedEffect(pagerState.currentPage) {
    snapshotFlow { pagerState.currentPage }.collect { _ ->
        HapticUtil.performLightTick(haptics)
    }
}
```

## 3. Swipe-Aware Effects

In the `airsync-android` project, we utilize several visual effects to make the swipe feel "integrated":

### Progressive Blur
As the user swipes, the top and bottom of the screen can have a [Progressive Blur](progressive-blur.md) that stays fixed while the content moves underneath.

```kotlin
HorizontalPager(
    modifier = Modifier
        .fillMaxSize()
        .progressiveBlur(direction = BlurDirection.TOP)
        .progressiveBlur(direction = BlurDirection.BOTTOM),
    state = pagerState
)
```

### Scroll-Aware Component Visibility
If a screen has its own internal scroll state, we can hide the FAB or other UI elements when scrolling down, but ensure they are visible when switching pages.

## 4. Initial Tab Logic
Using `LaunchedEffect` and `withTimeoutOrNull`, the app can decide which tab to show first based on connection state or specific launch intents (Shortcuts).

```kotlin
val targetPage = when (uiState.defaultTab) {
    "remote" -> 1
    "clipboard" -> 2
    else -> 0
}
pagerState.scrollToPage(targetPage)
```

## 5. Implementation Tips
- **Haptic Feedback**: Always add a light tick (`HapticUtil.performLightTick`) when the `currentPage` changes to give tactile confirmation of the swipe.
- **Preloading**: `HorizontalPager` preloads adjacent pages by default; ensure your screens are lightweight or use `LaunchedEffect` for heavy data loading.
- **Edge-to-Edge**: Ensure the pager fills the entire screen and uses `windowInsetsPadding` only where necessary to maintain a seamless swipe experience.

## 6. Essentials Reference

Essentials combines two navigation layers:

- **Tabs (this pattern)**: `MainActivity` hosts the home tabs (`DIYTabs.toolbarTabs(...)`) in a `HorizontalPager`, with `userScrollEnabled = isSwipeTabsEnabled && !isSearchActive && isAtHome` and `Modifier.scrollMotionBlur(pagerState, enabled = isMotionBlurEnabled)`. The tab set is user configurable, so when it changes the pager restores the previously shown tab by identity (`requestScrollToPage`) rather than index.
- **Distant tab jumps**: `jumpToTab` animates normally for adjacent tabs (`animateScrollToPage`). For jumps of more than one page it snaps (`scrollToPage`) and plays a spring-based `tabSwitchProgress` transition with a direction, avoiding a long scroll through intermediate pages.
- **Haptics & predictive back**: When `isSwipeTabsEnabled` is true, `HapticUtil.performHeavyHaptic` fires on `currentPage` change and `HapticUtil.performSliderHaptic` fires across 10 offset buckets while swiping. A `PredictiveBackHandler` (`isAtHome && pagerState.currentPage != initialPage`) jumps back to `initialPage`.
- **Default tab**: `initialPage` is the index of the user's `defaultTab`, falling back to 0.
- **Detail screens**: pushed onto a Navigation 3 back stack, not the pager. See [Navigation](navigation.md).
- **Page content padding**: each page receives `top = status bar`, `bottom = 150.dp` (toolbar reserve), `start/end = 16.dp`.

# Pull Title Header (`PullTitleHeader`)

An overscroll-expandable screen header that interpolates variable font axes, scale, caption opacity, and optional expanded content as the user pulls down at the top of a scrollable list.

## 1. State & Nested Scroll (`PullTitleHeaderState`)

Create the state with `rememberPullTitleHeaderState` and attach its `nestedScrollConnection` to the scrollable container (`LazyColumn`, `Column` with `verticalScroll`, etc.):

```kotlin
val headerState = rememberPullTitleHeaderState(
    minHeight = 140.dp,
    maxHeight = 320.dp,
)

LazyColumn(
    modifier = Modifier
        .fillMaxSize()
        .nestedScroll(headerState.nestedScrollConnection),
) {
    item {
        PullTitleHeader(
            title = stringResource(R.string.app_name),
            caption = appVersion,
            state = headerState,
            tab = DIYTabs.ESSENTIALS,
        )
    }
    // List items...
}
```

### Scroll Mechanics
- **`onPreScroll`**: when scrolling up (`delta < 0`) while `height > minHeight`, the header consumes the scroll first to collapse back toward `minHeight`.
- **`onPostScroll`**: when pulling down (`delta > 0`, `NestedScrollSource.UserInput`) after the list reaches the top, the header consumes the remaining overscroll to expand up to `maxHeight`.
- **Haptic peak**: triggers `HapticUtil.performLightHaptic(view)` once when `height` reaches `maxHeight`.
- **`fraction`**: normalized `0f..1f` progress between `minHeight` and `maxHeight`.

## 2. Visual Behavior (`PullTitleHeader`)

- **Variable Font**: animates `R.font.google_sans_flex` with `FontVariation.width(100f + fraction * 25f)`, `FontVariation.weight(500 + (fraction * 200).toInt())`, and `ROND = 100f`.
- **Title Scale & Marquee**: scales `displaySmall` font size by `1f + fraction * 0.25f` and applies `Modifier.appMarquee()`.
- **Caption**: fades in via `graphicsLayer { alpha = fraction }`.
- **Expandable & Expanded Slots**:
  - `expandableContent`: optional `BoxScope` slot above the title that grows with `Modifier.weight(1f)`.
  - `expandedContent`: optional slot below the caption revealed with `AnimatedVisibility(visible = fraction >= 0.98f)`.
- **Deep-Link Copy**: when `tab != null`, wraps the header in `CopyLinkHost(modifier.linkTarget(DeepLinkTarget.Tab(tab)))` so long-pressing copies the tab's deep link.
- **Background Pairing**: tabs like `SetupFeatures` pair `PullTitleHeader` inside a `Box` with `HeaderClockShape(progress = headerState.fraction)`.

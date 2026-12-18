# Highlight, Link Key & What's New Modifiers

Modifiers that mark a composable as a deep-linkable setting, pulse it when navigated to, and flag it as new.

Sources: `ui/modifiers/HighlightModifier.kt`, `WhatsNewModifier.kt`, `LinkKeyModifier.kt`, `ui/components/modifiers/ShimmerModifier.kt`

## `Modifier.highlight`

```kotlin
val LocalHighlightSetting: ProvidableCompositionLocal<String?>

fun Modifier.highlight(key: String, current: String?, color: Color = Unspecified, shape: Shape = RectangleShape): Modifier
fun Modifier.highlight(key: String, color: Color = Unspecified, shape: Shape = RectangleShape): Modifier   // reads LocalHighlightSetting
fun Modifier.highlight(enabled: Boolean, color: Color = Unspecified, shape: Shape = RectangleShape): Modifier
```

- The keyed overloads also apply `linkKey(key)` and `whatsNewSetting(key)`, so one call makes a row deep-linkable, highlightable and "new"-aware.
- When active: after 300 ms it scrolls the item into view (centered in ~60% of the window height) and pulses an outline of `primaryContainer` (or `color`) three times.
- Provide `LocalHighlightSetting` at screen level with the key to highlight.

```kotlin
IconToggleItem(
    title = stringResource(R.string.title_haptics),
    modifier = Modifier.highlight(key = "haptics", shape = RoundedCornerShape(24.dp)),
    ...
)
```

## `Modifier.linkKey` / `linkTarget`

```kotlin
fun Modifier.linkKey(key: String, featureId: String? = null): Modifier
fun Modifier.linkTarget(target: DeepLinkTarget): Modifier
@Composable fun rememberCopyLinkAction(modifier: Modifier): (() -> Unit)?
@Composable fun CopyLinkMenuItem(onClick: () -> Unit)
```

Tags a composable with a deep-link key so list items can offer *Copy link* in their long-press menu (`rememberCopyLinkAction` returns `null` when untagged). See [Copy link](../menus/copy-link.md).

## What's New

```kotlin
val LocalWhatsNewScope: ProvidableCompositionLocal<String?>

fun Modifier.whatsNewGlow(active: Boolean): Modifier
fun Modifier.whatsNewSetting(key: String, featureId: String? = null): Modifier
fun Modifier.whatsNewFeature(featureId: String): Modifier
```

- `whatsNewSetting` / `whatsNewFeature` query `WhatsNewState` and apply `whatsNewGlow` only when the setting or feature is new.
- `whatsNewGlow` draws an animated accent edge glow in `primary`; animation is skipped in power-save mode.
- `featureId` defaults to `LocalWhatsNewScope`.
- Companion UI: `WhatsNewToggleItem`, `WhatsNewCustomContent` (`ui/components/`); `FeatureCard(whatsNewId = ...)` applies the feature glow.

## `Modifier.shimmer()`

Loading placeholder shimmer (`components/modifiers/ShimmerModifier.kt`).

## Other modifiers

`progressiveBlur`, `liquidRipple` ([layout docs](../../layout/progressive-blur.md)), `AppMarquee`, `ConsumeHorizontalScrollModifier`, `ScrollMotionBlurModifier`.

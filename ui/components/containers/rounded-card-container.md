# Rounded Card Container

Groups related list items into one rounded section. Foundation for every settings and feature group.

Source: `ui/core/containers/RoundedCardContainer.kt`

## Signature

```kotlin
@Composable
fun RoundedCardContainer(
    modifier: Modifier = Modifier,
    spacing: Dp = 2.dp,
    cornerRadius: Dp = 24.dp,
    containerColor: Color = Color.Transparent,
    content: @Composable ColumnScope.() -> Unit,
)
```

## Behaviour

- Clips children to `cornerRadius` and lays them out in a `Column` with `Arrangement.spacedBy(spacing)`.
- `containerColor` defaults to `Transparent`: the items inside provide their own `surfaceBright` background, and the 2.dp gaps show the screen background.
- **One UI design** (`LocalUiDesign == UiDesign.ONE_UI`) with `spacing <= 2.dp`: the container itself is drawn with `surfaceBright` (unless a color is passed) and a 1.dp inset divider is drawn between visible children instead of gaps. Larger spacing keeps the standard layout.
- Zero-height children are skipped when placing dividers.

## Related containers

- `RoundedCardLazyContainer` (`core/containers/`): specialized `LazyColumn` wrapper for `ResolvedAppInfo` link-action lists (`AppPickerItem` + `scrollMotionBlur`).
- [`FilledSidesCarousel`](filled-sides-carousel.md) (`core/containers/`): full-width paged carousel with swipe haptics.
- [`CategoryExpandableSection`](category-expandable-section.md) (`ui/components/`): expandable section header + `RoundedCardContainer` body.

## Usage

```kotlin
RoundedCardContainer {
    IconToggleItem(...)
    IconToggleItem(...)
    FeatureCard(...)
}
```

Label above a container:

```kotlin
Text(
    text = stringResource(R.string.title_app_settings),
    style = MaterialTheme.typography.titleMedium,
    modifier = Modifier.padding(start = 16.dp, top = 16.dp, bottom = 8.dp),
)
RoundedCardContainer { /* items */ }
```

See [List Items](../cards/list-items.md).

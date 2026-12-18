# Filled Sides Carousel

Full-width paged carousel with rounded filled pages and swipe haptics.

Source: `ui/core/containers/FilledSidesCarousel.kt`

## Signature

```kotlin
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun FilledSidesCarousel(
    state: CarouselState,
    modifier: Modifier = Modifier,
    content: @Composable BoxScope.(index: Int) -> Unit,
)
```

## Behaviour

- Wraps `HorizontalMultiBrowseCarousel` with `preferredItemWidth = screenWidth`, `itemSpacing = 4.dp`, and `contentPadding = PaddingValues(horizontal = 18.dp)`.
- Each page renders inside a `Box` clipped to `MaterialTheme.shapes.extraLarge` with `surfaceContainerHigh` background.
- Tracks horizontal user scroll via `NestedScrollConnection` and triggers `HapticUtil.performSliderHaptic(view)` every `40f` px of accumulated drag.

## Usage

```kotlin
val carouselState = rememberCarouselState { pages.size }

FilledSidesCarousel(state = carouselState) { index ->
    PageContent(pages[index])
}
```

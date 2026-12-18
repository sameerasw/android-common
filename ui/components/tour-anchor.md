# Tour Anchor

Wraps a composable so it can be a step of the in-app guided tour; shows a persistent tooltip while that step is active.

Source: `ui/components/TourAnchor.kt`, steps in `ui/state/AppTour.kt`

```kotlin
@Composable
fun TourAnchor(
    vararg steps: Pair<TourStep, Boolean>,
    modifier: Modifier = Modifier,
    content: @Composable () -> Unit,
)

enum class TourStep { TOOLBAR, FEATURE_ITEM, SEARCH_FAB, BUG_REPORT_FAB, HELP_FAB, DESIGN_SWITCH }
```

- Each pair is `(step, eligible)`; the anchor registers with `AppTour.attach(step)` only while `eligible` is true and detaches on dispose.
- When `AppTour.current` matches an eligible step, a persistent tooltip with the step's `textRes` is shown.
- One anchor can serve several steps (e.g. a toolbar icon used by more than one step).
- `ToolbarItem.tourSteps` on the [floating toolbar](toolbar/floating-toolbar.md) wires steps to tabs.

```kotlin
TourAnchor(TourStep.SEARCH_FAB to showSearch) {
    FloatingActionButton(onClick = onSearch) { ... }
}
```

# Guided Tour & Anchors (`TourAnchor`)

A sequential, anchor-driven tooltip tour that highlights key UI controls after onboarding completes.

## 1. Tour State (`AppTour.kt`)

`TourStep` defines the ordered steps of the tour:

```kotlin
enum class TourStep(@StringRes val textRes: Int) {
    TOOLBAR(R.string.tour_toolbar),
    FEATURE_ITEM(R.string.tour_feature_item),
    SEARCH_FAB(R.string.tour_search_fab),
    BUG_REPORT_FAB(R.string.tour_bug_report_fab),
    HELP_FAB(R.string.tour_help_fab),
    DESIGN_SWITCH(R.string.tour_design_switch),
}
```

`AppTour` manages eligibility and persistence:
- **`init(repository)`**: loads previously seen step names from `SettingsRepository.KEY_TOUR_SEEN_STEPS`.
- **`enabled` & `homeTab`**: updated in `MainActivity` via `SideEffect`:
  `AppTour.enabled = isOnboardingCompleted && !isWhatsNewVisible && !isSearchActive`
- **`current`**: `derivedStateOf` returning the first `TourStep` in enum order that is not in `seen` and has at least one active attached anchor (`anchors[step] > 0`), or `null` when `!enabled`.
- **`attach(step)` / `detach(step)`**: reference-counted registration so conditional anchors (e.g., inside tabs or detail screens) only activate when composed and eligible.
- **`markSeen(step)` / `reset()`**: persists seen steps to `SettingsRepository`. `SettingsActivity` exposes a reset button that calls `AppTour.reset()`.

## 2. Anchor Composable (`TourAnchor.kt`)

Wrap any target composable in `TourAnchor`, passing one or more `TourStep to eligible` pairs:

```kotlin
TourAnchor(
    TourStep.SEARCH_FAB to (!isDetail && currentTab == DIYTabs.ESSENTIALS),
    TourStep.BUG_REPORT_FAB to (!isDetail && currentTab == DIYTabs.SETTINGS),
    TourStep.HELP_FAB to (isDetail && detailSpec?.fabIconRes == null),
) {
    FloatingActionButton(onClick = { /* ... */ }) { /* ... */ }
}
```

### Behavior & Styling
- **Show delay**: waits `700 ms` after becoming `AppTour.current` before calling `tooltipState.show()`, avoiding jarring pops during screen transitions.
- **Persistent RichTooltip**: uses `rememberTooltipState(isPersistent = true)` with `enableUserInput = false` so only tapping the tooltip or dismissing triggers `AppTour.markSeen(active)` and `HapticUtil.performUIHaptic(view)`.
- **Visuals**: styled with `MaterialTheme.colorScheme.primary` container, `RoundedCornerShape(16.dp)`, a custom `RoundedCaretShape`, and a `20.dp` `dropShadow` glow (`alpha = 0.55f`).
- **Positioning**: `rememberTourPositionProvider()` pads the popup by `24.dp` (`TourGlowPadding`) so the glow is not clipped while keeping M3's caret aligned to the anchor center, flipping below the anchor if there is not enough space above.
- **Toolbar integration**: `ToolbarItem.tourSteps` on the [floating toolbar](../components/toolbar/floating-toolbar.md) wires steps to tabs.

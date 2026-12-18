# Floating Bottom Toolbar

Bottom `HorizontalFloatingToolbar` that works as a tab bar (swipe-synced) or as a contextual bar with title, back and actions.

Source: `ui/components/EssentialsFloatingToolbar.kt` (icon animations in `AnimatedToolbarIcon.kt`)

## Model

```kotlin
data class ToolbarItem(
    val iconRes: Int,
    val labelRes: Int,
    val onClick: () -> Unit,
    val badge: (@Composable () -> Unit)? = null,
    val iconScale: Float = 1f,
    val effect: ToolbarIconEffect = ToolbarIconEffect.POP,
    val onIconPlaced: ((Rect) -> Unit)? = null,
    val iconAlpha: (() -> Float)? = null,
    val iconSlot: (() -> Float)? = null,
    val tourSteps: List<Pair<TourStep, Boolean>> = emptyList(),
)

enum class ToolbarIconEffect { POP, LOGO, REVEAL, SHAKE, FILL, SHINE, SPIN }
```

`tourSteps` attaches [Tour Anchors](../tour-anchor.md) to the item.

## Signature

```kotlin
@Composable
fun EssentialsFloatingToolbar(
    modifier: Modifier = Modifier,
    // Tabbed mode
    items: List<ToolbarItem> = emptyList(),
    selectedIndex: Int = -1,
    itemSlots: Int = items.size,
    // Standard mode
    title: String? = null,
    isBeta: Boolean = false,
    onBackClick: (() -> Unit)? = null,
    onHelpClick: (() -> Unit)? = null,
    onCopyLink: (() -> Unit)? = null,
    // FAB / action
    fabAction: (() -> Unit)? = null,
    fabIconRes: Int? = null,
    fabContentDescription: String? = null,
    floatingActionButton: (@Composable () -> Unit)? = null,
    scrollBehavior: FloatingToolbarScrollBehavior? = null,
    expanded: Boolean = true,
    backCollapsed: Boolean = false,
    availableWidth: Dp? = null,
    onLongClick: (() -> Unit)? = null,
    showLabels: Boolean = false,
    isCustomizing: Boolean? = null,
)
```

## Behaviour

- **Tabbed mode**: `items` + `selectedIndex`; a pill animates between items. `itemSlots` reserves width for the full slot count (items that animate in or out). `showLabels` shows the selected item's label.
- **Standard mode**: `title` with optional beta label, back button, help action and copy-link action.
- `backCollapsed` collapses the back button.
- `fabAction` + `fabIconRes` renders a default FAB; `floatingActionButton` replaces it with a custom slot.
- **Hold to customize**: with `onLongClick`, holding the selected item (350 ms start, 650 ms arm) morphs it into an edit icon with a tick-ramp haptic and then calls `onLongClick`. `isCustomizing` (non-null) keeps the hold state until it returns to `false`.
- `scrollBehavior` / `expanded` control hide-on-scroll.
- Icons use `AnimatedToolbarIcon` with the selected `effect`; haptics are built in.

## Examples

### Swipe-synced tabs

```kotlin
EssentialsFloatingToolbar(
    items = tabs.mapIndexed { index, tab ->
        ToolbarItem(
            iconRes = tab.iconRes,
            labelRes = tab.labelRes,
            onClick = { scope.launch { pagerState.animateScrollToPage(index) } },
        )
    },
    selectedIndex = pagerState.currentPage,
)
```

### Contextual title

```kotlin
EssentialsFloatingToolbar(
    title = stringResource(R.string.title_feature),
    onBackClick = { navController.popBackStack() },
    onHelpClick = { showHelp = true },
)
```

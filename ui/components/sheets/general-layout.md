# Bottom Sheet Design System

All modal sheets use `EssentialsBottomSheet`, a wrapper around Material 3 `ModalBottomSheet` that adds the top fade/progressive blur under the drag handle, insets and IME handling.

Source: `ui/core/sheets/EssentialsBottomSheet.kt`

## Signature

```kotlin
@Composable
fun EssentialsBottomSheet(
    onDismissRequest: () -> Unit,
    modifier: Modifier = Modifier,
    sheetState: SheetState = rememberModalBottomSheetState(skipPartiallyExpanded = true),
    containerColor: Color = MaterialTheme.colorScheme.surfaceContainerHigh,
    scrimColor: Color = BottomSheetDefaults.ScrimColor,
    dragHandle: @Composable (() -> Unit)? = { BottomSheetDefaults.DragHandle() },
    edgeToEdge: Boolean = false,
    scrollState: ScrollState? = null,
    insetContent: Boolean = true,
    maxContentHeight: Dp = Dp.Unspecified,
    content: @Composable ColumnScope.() -> Unit,
)

object EssentialsBottomSheetDefaults {
    val TopInset: Dp = 48.dp
    @Composable fun contentPadding(start: Dp = 0.dp, end: Dp = 0.dp, top: Dp = 0.dp, bottom: Dp = 0.dp): PaddingValues
}
```

## Behaviour

- The drag handle is overlaid; with `insetContent = true` content starts below it (`TopInset`) and, unless `edgeToEdge`, a navigation-bar spacer is added at the bottom.
- `scrollState` makes the content column vertically scrollable; use `maxContentHeight` to cap the height.
- Content fades/blurs under the drag handle. The sheet is already status-bar and IME padded.
- When content is a lazy list, set `insetContent = false` and use `EssentialsBottomSheetDefaults.contentPadding(...)` as the list's `contentPadding`.

## Template

```kotlin
EssentialsBottomSheet(onDismissRequest = onDismiss, scrollState = rememberScrollState()) {
    Column(
        modifier = Modifier.fillMaxWidth().padding(horizontal = 16.dp),
        verticalArrangement = Arrangement.spacedBy(16.dp),
    ) {
        Text(
            text = stringResource(R.string.title_sheet),
            style = MaterialTheme.typography.headlineSmall,
            fontWeight = FontWeight.Bold,
        )
        RoundedCardContainer {
            // items
        }
    }
}
```

## Guidelines

- Container: `surfaceContainerHigh` (default) or `surfaceContainer`.
- Horizontal padding 16.dp; do not add extra bottom padding for the navigation bar, the sheet handles it.
- Group controls in a [`RoundedCardContainer`](../containers/rounded-card-container.md); items inside use `surfaceBright` against the sheet background.
- Multiple actions: `FlowRow` with `Arrangement.Center` and 8.dp spacing.
- Haptics on every button and significant action (`HapticUtil`).
- Use `rememberSaveable` for user input inside the sheet.

# Multi Segmented Picker

Multi-select counterpart of [`SegmentedPicker`](picker.md): each segment toggles independently.

Source: `ui/core/pickers/MultiSegmentedPicker.kt`

## Signature

```kotlin
@Composable
fun <T> MultiSegmentedPicker(
    items: List<T>,
    selectedItems: Set<T>,
    onItemsSelected: (Set<T>) -> Unit,
    labelProvider: (T) -> String,
    modifier: Modifier = Modifier,
    shape: Shape = RoundedCornerShape(24.dp),
    allowEmpty: Boolean = true,
    title: Any? = null,
    description: Any? = null,
)
```

## Behaviour

- Tapping a segment adds or removes it and reports the full new `Set<T>`.
- `allowEmpty = false` prevents deselecting the last selected item.
- `title` / `description` feed the long-press translation / copy-link menu, as in `SegmentedPicker`.
- Haptics: `performUIHaptic` on toggle, `performHeavyHaptic` on long-press.

## Example

```kotlin
MultiSegmentedPicker(
    items = DayOfWeek.entries,
    selectedItems = days,
    onItemsSelected = { viewModel.setDays(it) },
    labelProvider = { it.shortName },
    allowEmpty = false,
)
```

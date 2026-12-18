# Segmented Picker

Connected button group for choosing between a small set of options (haptic type, language mode, theme style).

Source: `ui/core/pickers/SegmentedPicker.kt`

## Signature

```kotlin
@Composable
fun <T> SegmentedPicker(
    items: List<T>,
    selectedItem: T,
    onItemSelected: (T) -> Unit,
    labelProvider: (T) -> String,
    iconProvider: (@Composable (T) -> Unit)? = null,
    textStyleProvider: ((T) -> TextStyle)? = null,
    modifier: Modifier = Modifier,
    cornerShape: CornerSize = MaterialTheme.shapes.extraSmall.bottomEnd,
    containerColor: Color = MaterialTheme.colorScheme.surfaceBright,
    contentPadding: PaddingValues = PaddingValues(10.dp),
    title: Any? = null,
    description: Any? = null,
)
```

- Generic over any `T` (enums, strings, data classes).
- `title` / `description` (string resource id or `String`) are used for the long-press menu: translation entries when [translation mode](../menus/translations.md) is on, and [copy link](../menus/copy-link.md) when the modifier carries a link key.

## Layout

Segments are `ToggleButton`s in a `Row` with `ButtonGroupDefaults.ConnectedSpaceBetween`, on a `containerColor` surface:

```kotlin
shapes = when (index) {
    0 -> ButtonGroupDefaults.connectedLeadingButtonShapes()
    items.lastIndex -> ButtonGroupDefaults.connectedTrailingButtonShapes()
    else -> ButtonGroupDefaults.connectedMiddleButtonShapes()
}
```

## Haptics

Selection triggers `HapticUtil.performUIHaptic(view)`; the long-press menu uses `HapticUtil.performHeavyHaptic(view)`.

## Related

- [`MultiSegmentedPicker`](multi-segmented-picker.md): multi-select variant.
- `ConfigPickerItem` (`core/cards/`): list item that shows the current value and reveals the picker, see below.

### `ConfigPickerItem`

```kotlin
@Composable
fun ConfigPickerItem(
    title: String,
    selectedValue: String,
    modifier: Modifier = Modifier,
    description: String? = null,
    iconRes: Int? = null,
    isEnabled: Boolean = true,
    onDisabledClick: (() -> Unit)? = null,
    options: List<Any> = emptyList(),
    infoText: String? = null,
    content: @Composable ColumnScope.() -> Unit,
)
```

A card row with title, description and the current `selectedValue`; `content` holds the picker. `options` are used for translation menu entries. Long-press shows copy link / translation entries; `onDisabledClick` fires when `isEnabled = false`.

## Other pickers in `core/pickers/`

Feature-specific wrappers built on these primitives: `HapticFeedbackPicker`, `LanguagePicker`, `NetworkTypePicker`, `ScreenOffMethodPicker`, `PrivilegedModePicker`, `RestoreModePicker`, `CrashReportingPicker`, `AlbumArtModePicker`. Visual pickers: `ColorSwatchPicker`, `AppColorPicker`, `AppIconPicker`, `IconGridPicker`.

## Example

```kotlin
SegmentedPicker(
    items = HapticFeedbackType.entries,
    selectedItem = selected,
    onItemSelected = { viewModel.setHaptic(it) },
    labelProvider = { stringResource(it.labelRes) },
)
```

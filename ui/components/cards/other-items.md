# Other Card Items & Controls

Smaller reusable rows used inside [`RoundedCardContainer`](../containers/rounded-card-container.md). Sources in `ui/core/cards/` and `ui/core/controls/`.

## `CheckboxListItem`

```kotlin
CheckboxListItem(title: String, checked: Boolean, onCheckedChange: (Boolean) -> Unit,
                 index: Int, count: Int, modifier: Modifier = Modifier, enabled: Boolean = true)
```

`index`/`count` drive the segmented shape of the row.

## `SelectionCardItem`

```kotlin
SelectionCardItem(title: String, onClick: () -> Unit, modifier: Modifier = Modifier,
                  description: String? = null, iconRes: Int? = null)
```

Plain clickable row for navigation or opening a sheet.

## `FeatureToggleRow`

```kotlin
FeatureToggleRow(title: String, iconRes: Int, isChecked: Boolean, onCheckedChange: (Boolean) -> Unit,
                 switchValue: Boolean, onSwitchChange: (Boolean) -> Unit, modifier: Modifier = Modifier)
```

Row combining a selectable state with a trailing switch.

## `Switch`

`com.sameerasw.essentials.ui.core.controls.Switch` wraps Material 3 `Switch` with the same parameters (`checked`, `onCheckedChange`, `modifier`, `thumbContent`, `enabled`, `colors`, `interactionSource`). Under the One UI design (`LocalUiDesign`) it renders a One UI style switch. Always use this instead of `androidx.compose.material3.Switch`.

## Also available

- [`ConfigPickerItem`](../pickers/picker.md#configpickeritem): settings row displaying the current value and opening a `SegmentedDropdownMenu` picker.
- `AppToggleItem` (per-app toggle row), `FeatureDropdownRow`, `PermissionCard`, `BatteryInfoCard`, `TrackedRepoCard`, `FeatureTagIcon`.

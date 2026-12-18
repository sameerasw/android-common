# Config Slider Item

Settings row with a title, optional icon/description, a value label and a slider with +/- stepping. Tapping the value opens an inline numeric entry.

Source: `ui/components/sliders/ConfigSliderItem.kt`

## Signature

```kotlin
@Composable
fun ConfigSliderItem(
    title: String,
    value: Float,
    onValueChange: (Float) -> Unit,
    modifier: Modifier = Modifier,
    valueRange: ClosedFloatingPointRange<Float> = 0f..1f,
    steps: Int = 0,
    increment: Float = 0.1f,
    valueFormatter: (Float) -> String = { "%.0f".format(it) },
    onValueChangeFinished: (() -> Unit)? = null,
    enabled: Boolean = true,
    iconRes: Int = 0,
    description: String? = null,
    icon: Int? = null,          // alias of iconRes
    subtitle: String? = null,   // alias of description
    showValue: Boolean = true,
    allowDecimals: Boolean = increment < 1f,
    trailingContent: (@Composable () -> Unit)? = null,
)
```

## Notes

- `increment` drives the +/- buttons; `steps` sets discrete slider stops.
- `allowDecimals` controls the numeric keyboard of the manual entry field.
- Haptics are built in (`performVirtualKeyHaptic` on step/entry); do not add more.
- Place it inside a [`RoundedCardContainer`](../containers/rounded-card-container.md).

## Example

```kotlin
ConfigSliderItem(
    title = stringResource(R.string.label_roundness),
    value = roundness.toFloat(),
    onValueChange = { viewModel.setRoundness(it.toInt()) },
    valueRange = 0f..100f,
    increment = 5f,
    iconRes = R.drawable.rounded_rounded_corner_24,
)
```

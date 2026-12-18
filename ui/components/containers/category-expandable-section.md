# Category Expandable Section

Expandable section header with an optional leading icon, item count badge, rotating chevron, and a [`RoundedCardContainer`](rounded-card-container.md) body.

Source: `ui/components/CategoryExpandableSection.kt`

## Signature

```kotlin
@Composable
fun CategoryExpandableSection(
    title: String,
    itemCount: Int,
    isExpanded: Boolean,
    onToggleExpand: () -> Unit,
    modifier: Modifier = Modifier,
    iconRes: Int? = null,
    subtitle: String? = null,
    content: @Composable ColumnScope.() -> Unit,
)
```

## Behaviour

- Tapping the header triggers `HapticUtil.performUIHaptic(view)` and invokes `onToggleExpand()`.
- Rotates the trailing chevron 180° (`animateFloatAsState`) and expands/collapses the `RoundedCardContainer` body with `AnimatedVisibility`.
- Texts use `TranslatableText` for in-app translation support.

## Usage

```kotlin
CategoryExpandableSection(
    title = stringResource(R.string.category_apps),
    itemCount = apps.size,
    isExpanded = expanded,
    onToggleExpand = { expanded = !expanded },
    iconRes = R.drawable.rounded_apps_24,
) {
    apps.forEach { app -> /* items */ }
}
```

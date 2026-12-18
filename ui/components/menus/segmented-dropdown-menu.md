# Segmented Dropdown Menu

Material dropdown whose items render as segmented rounded cards. Used for long-press menus (pin, help, copy link, translation) and overflow menus.

Source: `ui/components/menus/SegmentedMenu.kt`

## Signatures

```kotlin
@Composable
fun SegmentedDropdownMenu(
    expanded: Boolean,
    onDismissRequest: () -> Unit,
    modifier: Modifier = Modifier,
    offset: DpOffset = DpOffset(0.dp, 0.dp),
    containerColor: Color = Color.Transparent,
    content: @Composable ColumnScope.() -> Unit,
)

@Composable
fun SegmentedDropdownMenuItem(
    text: @Composable () -> Unit,
    onClick: () -> Unit,
    modifier: Modifier = Modifier,
    leadingIcon: @Composable (() -> Unit)? = null,
    trailingIcon: @Composable (() -> Unit)? = null,
    enabled: Boolean = true,
    itemContainerColor: Color = MaterialTheme.colorScheme.surfaceContainerHigh,
    colors: MenuItemColors = /* onSurface based */,
)

val LocalDropdownMenuDismiss: ProvidableCompositionLocal<(() -> Unit)?>
```

## Behaviour

- The popup is a transparent `DropdownMenu` (no elevation) containing a `RoundedCardContainer(cornerRadius = 16.dp, spacing = 2.dp)`, so each item is its own card.
- `LocalDropdownMenuDismiss` exposes the dismiss callback to nested menu content (e.g. shared items like copy link / translation entries).

## Example

```kotlin
SegmentedDropdownMenu(expanded = showMenu, onDismissRequest = { showMenu = false }) {
    SegmentedDropdownMenuItem(
        text = { Text(stringResource(R.string.action_help)) },
        leadingIcon = { Icon(painterResource(R.drawable.rounded_help_24), null) },
        onClick = { showMenu = false; onHelpClick() },
    )
}
```

Related: [Copy link](copy-link.md), [Translations](translations.md). `AppSortChip` (`components/menus/`) is a ready-made sort chip using this menu.

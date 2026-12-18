# Stacked Action Card

Prominent card with an icon, title, description and a full-width action button underneath. Used for prompts such as enabling a feature or granting access.

Source: `ui/components/StackedActionCard.kt`

```kotlin
@Composable
fun StackedActionCard(
    iconRes: Int,
    title: String,
    description: String,
    actionLabel: String,
    onAction: () -> Unit,
    modifier: Modifier = Modifier,
    actionIconRes: Int? = null,
    isPrimaryAction: Boolean = true,
)
```

- `isPrimaryAction = true` uses `primary`/`onPrimary`; otherwise `secondaryContainer`/`onSecondaryContainer`.
- Button uses `MaterialTheme.shapes.extraLarge`; `HapticUtil.performUIHaptic` fires on click.
- Texts are rendered with `TranslatableText`, so they support translation mode.

```kotlin
StackedActionCard(
    iconRes = R.drawable.rounded_notifications_24,
    title = stringResource(R.string.title_notifications),
    description = stringResource(R.string.desc_notifications),
    actionLabel = stringResource(R.string.action_grant),
    onAction = { viewModel.requestAccess() },
)
```

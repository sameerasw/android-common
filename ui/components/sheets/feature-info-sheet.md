# Feature Info Bottom Sheet

Source: `ui/core/sheets/FeatureHelpBottomSheet.kt` — `FeatureHelpBottomSheet(onDismissRequest, feature: Feature, viewModel: MainViewModel)`. Features can supply custom help via `FeatureCustomHelp`; the sheet also offers bug report and reset entry points and flags unsupported devices.

A contextual bottom sheet used to explain specific features, their purpose, and their required permissions.

<img width="836" height="824" alt="CleanShot-scrcpy-Sameera Pixel 7-20260507-4  14 47@2x" src="https://github.com/user-attachments/assets/e6d6dd4c-5cd1-4602-a86b-c4efdb372ec3" />


## 1. Adaptive Header

The header reuses the **Pastel Icon** pattern from the [Feature Card](../cards/list-items.md) to maintain visual continuity.

```kotlin
Row(
    modifier = Modifier.padding(start = 8.dp),
    verticalAlignment = Alignment.CenterVertically,
    horizontalArrangement = Arrangement.spacedBy(8.dp)
) {
    Box(
        modifier = Modifier
            .size(40.dp)
            .background(
                color = ColorUtil.iconContainerColor(featureTitle),
                shape = CircleShape
            ),
        contentAlignment = Alignment.Center
    ) {
        Icon(
            painter = painterResource(feature.iconRes),
            tint = ColorUtil.iconTintColor(featureTitle)
        )
    }

    Text(text = featureTitle, style = MaterialTheme.typography.titleMedium)
}
```

## 2. Permission Badges

If a feature requires permissions, we display them as `AssistChip` items in a `LazyRow` at the bottom of the sheet. This gives the user a quick overview of requirements without cluttering the description.

```kotlin
if (feature.permissionKeys.isNotEmpty()) {
    LazyRow(
        horizontalArrangement = Arrangement.spacedBy(8.dp)
    ) {
        items(permissions) { permission ->
            AssistChip(
                onClick = { /* Explain permission */ },
                label = { Text(permission.title) },
                leadingIcon = { Icon(painterResource(permission.iconRes), ...) },
                colors = AssistChipDefaults.assistChipColors(
                    containerColor = MaterialTheme.colorScheme.surfaceContainerHigh
                )
            )
        }
    }
}
```

## 3. Usage

This sheet is typically triggered from a "What is this?" or "Help" menu item on a [Feature Card](../cards/list-items.md).

```kotlin
onHelpClick = {
    selectedFeature = feature
    showHelpSheet = true
}
```

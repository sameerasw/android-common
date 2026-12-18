# List Item Variants

A collection of standardized list items designed to be used inside the [Rounded Card Container](../containers/rounded-card-container.md). These components handle haptic feedback, adaptive layouts, and consistent Material 3 styling.

## 1. Icon Toggle Item (`IconToggleItem`)

The workhorse for settings screens. It supports a leading icon, title, optional description, and a trailing switch.

<img width="610" height="256" alt="CleanShot-scrcpy-Sameera Pixel 7-20260507-4  16 44@2x" src="https://github.com/user-attachments/assets/890b6dae-1239-4401-9e1b-91c012573146" />

### Key Features
- **Toggle Mode**: Show/Hide the trailing switch with `showToggle`.
- **Haptic Feedback**: Integrated `HapticUtil.performVirtualKeyHaptic` on interaction.
- **Disabled State**: Supports `onDisabledClick` to explain why a feature is unavailable (e.g., missing root/permissions).
- **Secondary & Inline Actions**: Supports `onClick`, `onSettingsClick` (with `settingsIconRes`), `trailingContent`, `infoText` / `onInfoClick` / `infoWarning`, `dragHandle`, `leadingIcon`, and `LocalIconToggleStatus`.
- **Long-press Menu**: Shows [Copy link](../menus/copy-link.md) for rows tagged with `Modifier.highlight(key, ...)` / `linkKey`, plus translation entries when [translation mode](../menus/translations.md) is on.

### Usage
```kotlin
IconToggleItem(
    iconRes = R.drawable.ic_vibrate,
    title = "Haptic Feedback",
    description = "Feel the clicks",
    isChecked = isEnabled,
    onCheckedChange = { viewModel.setHaptics(it) }
)
```

## 2. Feature Card (`FeatureCard`)

A more prominent variant often used for main feature toggles. It features **Colorful Pastel Icons** and a more complex menu system.

<img width="608" height="438" alt="CleanShot-scrcpy-Sameera Pixel 7-20260507-4  17 14@2x" src="https://github.com/user-attachments/assets/ee577a0b-e11b-4ff6-ad22-a4933a89303f" />

### Key Features
- **Icon Styling**: Automatically generates a soft container color (`ColorUtil.iconContainerColor(title)`) and vibrant icon tint (`ColorUtil.iconTintColor(title)`) based on `colorKey ?: title`, or renders a One UI squircle app icon (`oneUiAppIcon`).
- **Contextual Menu**: Long-press triggers a `SegmentedDropdownMenu` for actions like "Pin", "Help", `additionalMenuItems`, `CopyLinkMenuItem`, and translation entries.
- **Dynamic Blur**: When the long-press menu is open, other cards in the list can blur/fade for focus (via `LocalMenuStateManager`).
- **Badges & Status**: Built-in `isBeta`, `isUnsupported`, `isLegacy`, `hasBadge`, `isSelected`, and `whatsNewId` (`whatsNewFeature`) support.

### Implementation: Icon Container
The color logic ensures icons feel unique and consistent without manual color assignment.

```kotlin
// Inside FeatureCard's leadingContent
Box(
    modifier = Modifier
        .size(40.dp)
        .background(
            color = ColorUtil.iconContainerColor(colorKey ?: title),
            shape = CircleShape
        ),
    contentAlignment = Alignment.Center
) {
    Icon(
        painter = painterResource(id = iconRes),
        tint = ColorUtil.iconTintColor(colorKey ?: title)
    )
}
```

## 3. List Expand Toggle Button (`ListExpandToggleButton`)

A left-aligned, card-styled toggle button used to expand or collapse long lists (such as app drain lists or history items).

### Key Features
- **Card-Matched Styling**: Uses `surfaceBright` container color and `Shapes.extraSmall` corner shape matching surrounding card containers.
- **Rotating Chevron**: Features a leading `rounded_keyboard_arrow_down_24` icon that smoothly rotates 180 degrees using `animateFloatAsState`.
- **Haptic Integration**: Automatically executes `HapticUtil.performVirtualKeyHaptic` on click.

### Usage
```kotlin
ListExpandToggleButton(
    isExpanded = showAllApps,
    onToggle = { showAllApps = !showAllApps },
    expandedText = "Show only top apps",
    collapsedText = "Show all"
)
```

## 4. Implementation Logic

### Color Utility
Used to generate consistent colors from any string or ID.

```kotlin
object ColorUtil {
    private val pastelColors = listOf(...) // Soft colors

    fun getPastelColorFor(key: Any): Color {
        val index = abs(key.hashCode()) % pastelColors.size
        return pastelColors[index]
    }

    fun getVibrantColorFor(key: Any): Color {
        val baseColor = getPastelColorFor(key)
        // Adjust saturation/value for the icon...
        return vibrantColor
    }
}
```

## 4. Design Guidelines

- **Grouping**: Always wrap list items in a `RoundedCardContainer`.
- **Haptics**: Always call `HapticUtil` in the `onClick` or `onCheckedChange` callbacks.
- **Interactions**:
    - Use `IconToggleItem` for simple boolean settings.
    - Use `FeatureCard` for high-level features that have sub-settings or documentation.
    - If a feature requires root or a specific permission, use the `enabled = false` and `onDisabledClick` pattern to show a guidance sheet.

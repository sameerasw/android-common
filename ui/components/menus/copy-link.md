# Copy Link (Deep Links)

Every linkable setting, card, picker and feature can offer a **Copy link** action in its long-press menu. The copied URL opens the app straight to that screen and highlights the setting.

## 1. Link Format

Links are web URLs so they work in browsers and messengers, and are also handled as `essentials://open/...`.

| Target | URL |
| --- | --- |
| Feature | `https://sameerasw.com/essentials/open/<feature-slug>` |
| Setting inside a feature | `.../open/<feature-slug>/<settingKey>` |
| Tab | `.../open/tab/<tab-slug>` |
| App settings | `.../open/settings[/<key>]` |
| Mode | `.../open/modes/<id \| new>` |
| Automation | `.../open/automations/<id>` or `.../automations/new/<type>` |
| Shared config | `.../open/config/<configId>` |

Constants live in `DeepLinks` (`SCHEME`, `HOST`, `WEB_HOST`, `WEB_PATH_PREFIX`, `*_SEGMENT`).

### Targets
`DeepLinkTarget` is a sealed interface: `Feature(featureId, settingKey)`, `Tab`, `Settings`, `Mode`, `Automation`, `Config`.

- `DeepLinks.build(...)` → URL string.
- `DeepLinks.parse(uri)` / `parseSegments(segments)` → `DeepLinkTarget?`.
- `slug(featureId)` normalizes ids (lowercase, non-alphanumerics → `-`). Collisions go in `slugOverrides`.
- Renamed features keep working through `legacySlugs` (old slug → current feature id).
- Segments are percent-encoded per UTF-8 byte.

## 2. Tagging Rows

Use `Modifier.linkKey` from `LinkKeyModifier.kt`:

```kotlin
Modifier.linkKey(key = "haptic_strength", featureId = null)
```

`featureId` defaults to `LocalWhatsNewScope.current`, which each linkable screen provides. `Modifier.highlight(key, ...)` already calls `linkKey(key)` and `whatsNewSetting(key)`, so rows that use the standard highlight are linkable automatically:

```kotlin
IconToggleItem(
    modifier = Modifier.highlight(key = "haptic_strength", shape = ...),
    ...
)
```

For rows that don't map to a feature setting (tabs, modes, automations, configs) use `Modifier.linkTarget(DeepLinkTarget...)`, which takes precedence over `linkKey`.

## 3. Resolving the Action

```kotlin
val copyLinkAction: (() -> Unit)? = rememberCopyLinkAction(modifier)
```

It folds over the modifier chain and returns `null` when the row isn't tagged, so the menu entry only appears where a link exists. Copying goes through `Destinations.copyLink(context, featureId, key)` or `Destinations.copyLink(context, target)`, which writes the URL to the clipboard (`essentials_link`). A toast is shown only below Android 13, which has its own clipboard confirmation.

## 4. UI Entry Points

- **`CopyLinkMenuItem(onClick)`**: a `SegmentedDropdownMenuItem` with `rounded_link_24` and `R.string.action_copy_link`. Drop it in any existing long-press menu (`IconToggleItem`, `ConfigPickerItem`, `FeatureCard`, `BatteryInfoCard`).
- **`CopyLinkHost(modifier) { content }`**: wraps components with no menu of their own (`PermissionCard`, `SegmentedPicker`, `AppColorPicker`). It watches the gesture on the `Initial` pass, so a long press opens the menu without swallowing taps; haptics use `performVirtualKeyHaptic`.

Components that already show a menu combine entries: translation items first (when translation mode is on), then Copy link.

```kotlin
SegmentedDropdownMenu(expanded = showMenu, onDismissRequest = { showMenu = false }) {
    if (isTranslationModeActive) TranslationMenuItems(...)
    if (copyLinkAction != null) {
        CopyLinkMenuItem {
            showMenu = false
            copyLinkAction()
        }
    }
}
```

## 5. Checklist for New Settings
1. Give the row a stable key and apply `Modifier.highlight(key, ...)` (or `linkKey`).
2. Make sure the screen provides `LocalWhatsNewScope` / `LocalHighlightSetting`.
3. For a new feature, check its slug doesn't collide; add a `slugOverrides` entry if it does.
4. For custom containers, wrap in `CopyLinkHost` rather than writing your own gesture handling.

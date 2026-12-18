# Feature Registry

`FeatureRegistry.ALL_FEATURES` (`domain/registry/`) is the single source for features shown on the main screen, in search and in help sheets.

## 1. `Feature`

Each entry is an object extending the abstract `Feature` (`domain/model/Feature.kt`):

| Field | Purpose |
| --- | --- |
| `id` | Stable key, also used by deep links, search and reset prefixes |
| `title`, `description`, `category`, `iconRes` | String and drawable resources |
| `permissionKeys` | Required `AppPermission` keys |
| `searchableSettings` | `SearchSetting` rows indexed by search |
| `showToggle`, `hasMoreSettings` | Card behaviour |
| `isBeta`, `isLegacy` | Badges and visibility filters |
| `parentFeatureId` | Nests the feature under a group |
| `isVisibleInMain`, `searchTargetFeatureId` | Visibility and search redirect |
| `aboutDescription`, `howToUse`, `animationRes`, `contributors` | Help sheet content |

Abstract members: `isEnabled(viewModel)` and `onToggle(viewModel, context, enabled)`. Optional: `isToggleEnabled`, `isDeviceSupported`, `onClick`. Features in the protection category require authentication (`requiresAuth`).

## 2. Filtering

```kotlin
FeatureRegistry.getFilteredFeatures(context, includeUnsupported, includeLegacy)
```

A feature is visible when it is device-supported (or unsupported features are enabled), not legacy (or legacy is enabled) and its parent chain is visible. `getUnsupportedFeatures(context)` lists the hidden-by-support ones.

## 3. Sibling Registries

- `SearchRegistry`: see [Deep Search](../search/deep-search.md).
- `AppSettingsRegistry`: keys and metadata for rows in the app's own Settings tab (search, highlighting, links).
- `QSTileRegistry`: see [Quick Settings Tiles](../services/qs-tiles.md).
- `PermissionRegistry`: see [Permission Registry](../../permissions/permission-registry.md).
- `FeatureResetRegistry`: see [Settings Repository & Migrations](settings-repository.md).
- `TabHelpFeatures`, `WhatsNewRegistry`: help content per tab and release notes.

## 4. Deep Links

`DeepLinks` builds and parses shareable links for features, tabs, settings, modes, automations and shared configs, using the feature id slug and an optional setting key as the highlight target. The `essentials://open/...` scheme and the web form share the same segments. Link generation and the UI are covered in [Copy Link (Deep Links)](../../ui/components/menus/copy-link.md).

## 5. Adding a Feature

1. Add the `Feature` entry with a unique `id`.
2. Add strings (no duplicates) and a drawable icon.
3. Register permissions and, if applicable, a QS tile.
4. Add `searchableSettings` for nested options.
5. Persist settings via [`SettingsRepository`](settings-repository.md).

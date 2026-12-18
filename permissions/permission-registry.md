# Permission Registry & Handling

Every permission a feature needs is modelled once, mapped to the features that depend on it, and rendered by shared UI (cards and a bottom sheet). Adding a feature that needs a permission means touching each layer below.

## 1. Layers

| Layer | Location | Role |
|---|---|---|
| `AppPermission` | `domain/model/AppPermission.kt` | Enum with `key`, `titleRes`, `iconRes`, optional `aliases` (e.g. `DRAW_OVERLAYS` aliases `DRAW_OVER_OTHER_APPS`). |
| `PermissionRegistry` | `domain/registry/PermissionRegistry.kt` | Maps a permission key to the feature title string resources that depend on it. |
| `PermissionUtils` | `utils/PermissionUtils.kt` | Stateless checks (`canDrawOverlays`, `canWriteSecureSettings`, ...) and settings-screen openers. |
| `PermissionViewModel` / `MainViewModel` | `viewmodels/` | Observable `mutableStateOf` flags, refreshed via `refreshPermissions(context)` (call on resume). |
| `PermissionUIHelper` | `utils/ui/PermissionUIHelper.kt` | Builds a `PermissionItem` for each `AppPermission` (labels, actions, granted state). |
| `PermissionCard` / `PermissionsBottomSheet` | `ui/core/cards/`, `ui/core/sheets/` | Shared presentation. |
| `PermissionGrantUtil` | `utils/PermissionGrantUtil.kt` | One-shot "grant all" through Shizuku/Root shell. |

## 2. Registering a Dependency

Registration happens in `initPermissionRegistry()`, called once from `MainActivity.onCreate`. Duplicate feature entries are ignored.

```kotlin
PermissionRegistry.register("ACCESSIBILITY", R.string.feat_app_lock_title)
PermissionRegistry.register(AppPermission.SHIZUKU, R.string.feat_freeze_title)

PermissionRegistry.getFeatures(AppPermission.ACCESSIBILITY) // List<Int> of title resources
```

A feature that can be satisfied by several backends (e.g. Shizuku, Root or Accessibility) registers under each key; the sheet then lists it under every applicable permission.

## 3. Adding a New Permission

1. Add an `AppPermission` entry (key, title string, `rounded_*` drawable).
2. Add the check (and opener) to `PermissionUtils`, plus a state flag refreshed in `refreshPermissions`.
3. Add a `when` branch in `PermissionUIHelper.getPermissionItem` returning a `PermissionItem`.
4. Register dependent features in `PermissionRegistry`.
5. Add strings (title, description, action labels) to `strings.xml` without duplicates.
6. Declare the manifest permission or service and, if grantable via shell, include it in `PermissionGrantUtil`.

## 4. `PermissionItem` & `PermissionsBottomSheet`

`PermissionItem` is the display model. Titles, descriptions and labels accept `Int` (string resource) or `String`.

```kotlin
data class PermissionItem(
    val iconRes: Int, val title: Any, val description: Any,
    val dependentFeatures: List<Any> = emptyList(),
    val actionLabel: Any? = null, val action: (() -> Unit)? = null,
    val secondaryActionLabel: Any? = null, val secondaryAction: (() -> Unit)? = null,
    val isGranted: Boolean = false,
    val shizukuActionLabel: Any? = null, val shizukuActionEnabled: Boolean = false,
    val shizukuAction: (() -> Unit)? = null,
    val instructions: Any? = null,
)
```

`PermissionsBottomSheet(onDismissRequest, featureTitle, permissions, onHelpClick)` lists one `PermissionCard` per item inside a `RoundedCardContainer`. Open it from a disabled feature using the `enabled = false` + `onDisabledClick` pattern rather than hiding the control.

```kotlin
val items = PermissionUIHelper.getPermissionItems(feature, context, viewModel)
if (showSheet) PermissionsBottomSheet(
    onDismissRequest = { showSheet = false },
    featureTitle = R.string.feat_app_lock_title,
    permissions = items,
)
```

## 5. `PermissionCard`

Shows icon, title, the dependent feature chips (resolved from the registry) and the primary action. Optional extras:

- **Secondary action** for alternatives (e.g. open app settings).
- **Shizuku action** for one-tap grant when Shizuku is available (see [Shizuku](shizuku.md)); disabled via `shizukuActionEnabled` otherwise.
- **Instructions** text for ADB-only permissions (e.g. copying the `adb shell pm grant` command for `WRITE_SECURE_SETTINGS`).
- Granted state is shown with a green tint and the action label switches to a "granted/enabled" label.

All actions must call `HapticUtil`.

## 6. Permission Search

`PermissionsSearchResultCard` (`ui/features/permissions/`) and `PermissionUIHelper.searchPermissions` / `getAllPermissionItems` expose permissions in the global [deep search](../logic/search/deep-search.md).

## 7. Special Cases

- **Runtime permissions**: use `PermissionUtils.requestPermissionsSafely`, then refresh state.
- **Special access** (overlay, write settings, usage stats, notification policy, bubbles, all-files): open the dedicated settings page through the `open*Settings` helpers.
- **Restricted settings / sensitive notifications** (Android 15+): `PermissionGrantUtil.hasSensitiveNotifications` / `grantSensitiveNotifications`.
- **OEM-specific**: Xiaomi background popup uses `canStartFromBackgroundOnXiaomi` / `openXiaomiPermissionEditor`.
- **Grant all**: `PermissionGrantUtil.grantAll` batches `pm grant`, `appops set`, notification listener / DND allow, battery whitelist and accessibility enablement into a single shell invocation.

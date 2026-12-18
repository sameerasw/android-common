# App Picker & Selection Pattern

A performant implementation for listing, filtering, sorting, and selecting installed applications (both user and system apps) in Compose bottom sheets.

## 1. Data Models

UI representation (`NotificationApp`) and serializable persistence (`AppSelection`):

```kotlin
@Immutable
data class NotificationApp(
    val packageName: String,
    val appName: String,
    val isEnabled: Boolean,
    val icon: ImageBitmap,
    val isSystemApp: Boolean,
    val lastUpdated: Long,
)

@Keep
data class AppSelection(
    @SerializedName("packageName") val packageName: String,
    @SerializedName("isEnabled") val isEnabled: Boolean,
)
```

## 2. The App Utility (`AppUtil`)

`AppUtil` wraps `PackageManager` queries and caches scaled icons and brand colors:

- **Icon Caching & Scaling**: Scales app icons to `ICON_SIZE = 64` px and caches both `Bitmap` (`iconCache`) and `ImageBitmap` (`imageBitmapCache`) in `ConcurrentHashMap`s via `getLowQualityImageBitmap(context, packageName)`.
- **System App Detection**: Checks `(flags and ApplicationInfo.FLAG_SYSTEM) != 0 && (flags and ApplicationInfo.FLAG_UPDATED_SYSTEM_APP) == 0` (and provides `hasSystemFlag(context, packageName)` for strict `FLAG_SYSTEM` checks).
- **Merge Logic**: `mergeWithSavedApps(installedApps, savedSelections, defaultEnabled = false)` merges live installed apps with saved `AppSelection` states.
- **Targeted Lookup**: `getAppsByPackageNames(context, packageNames)` loads only specific packages when full enumeration is unnecessary.
- **Brand Color Extraction**: `getAppBrandColor(context, packageName, callback)` uses the `Palette` API and caches results in `colorCache`.

```kotlin
suspend fun getInstalledApps(
    context: Context,
    includeSelf: Boolean = false,
): List<NotificationApp> = withContext(Dispatchers.IO) {
    val pm = context.packageManager
    pm.getInstalledApplications(0)
        .filter { includeSelf || !it.packageName.contains("essentials") }
        .mapNotNull { appInfo ->
            // ...
            NotificationApp(
                packageName = appInfo.packageName,
                appName = pm.getApplicationLabel(appInfo).toString(),
                isEnabled = false,
                icon = getLowQualityImageBitmap(context, appInfo.packageName),
                isSystemApp = isSystemApp,
                lastUpdated = System.currentTimeMillis(),
            )
        }
        .sortedBy { it.appName.lowercase() }
}
```

## 3. UI Variants (`AppSelectionSheets.kt`)

### Multi-Selection Sheet (`AppSelectionSheet`)
```kotlin
@Composable
fun AppSelectionSheet(
    onDismissRequest: () -> Unit,
    onLoadApps: suspend (Context) -> List<AppSelection>,
    onSaveApps: suspend (Context, List<AppSelection>) -> Unit,
    onAppToggle: ((Context, String, Boolean) -> Unit)? = null,
    title: String = stringResource(R.string.action_select_apps),
    excludePackages: List<String> = emptyList(),
    includeSelf: Boolean = false,
    context: Context = LocalContext.current,
    headerContent: (@Composable () -> Unit)? = null,
    restrictSystemApps: Boolean = false,
    showInvertSelection: Boolean = true,
    hideSystemAppsByDefault: Boolean = false,
)
```
**Features:**
- Real-time search filtering by `appName`.
- System apps visibility toggle (`hideSystemAppsByDefault`) and optional `restrictSystemApps` guard.
- Invert selection toggle (`showInvertSelection`).
- Sorting via `AppSortChip` and `rememberAppComparator` (persisted in `SettingsRepository.KEY_APP_PICKER_SORT`).

### Single Selection Sheet (`SingleAppSelectionSheet`)
```kotlin
@Composable
fun SingleAppSelectionSheet(
    onDismissRequest: () -> Unit,
    onAppSelected: (NotificationApp) -> Unit,
    includeSelf: Boolean = false,
    context: Context = LocalContext.current,
    includeSystemApps: Boolean = true,
)
```
Used when a single app needs to be chosen (e.g., launching an app or adding a tracked app), with search and `AppSortChip` sorting.

## 4. Performance & UI Tips

- **IO Offloading**: Load installed apps and saved selections inside `LaunchedEffect(Unit)` on `Dispatchers.IO`, showing a `LoadingIndicator` while `isLoadingApps` / `isLoading` is true.
- **Lazy List Keys**: Use `key = { _, app -> app.packageName }` in `LazyColumn` `itemsIndexed` for stable animations and minimal recomposition.
- **Sheet Sizing & Haptics**: Both sheets use `EssentialsBottomSheet` with `rememberModalBottomSheetState(skipPartiallyExpanded = true)` and trigger `HapticUtil` feedback on toggles and actions.

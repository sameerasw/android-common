# Quick Settings Tiles Pattern

A standardized framework for implementing custom Quick Settings (QS) tiles with built-in haptic feedback, permission handling, and root/shell fallback.

## 1. The Base Interface (`BaseTileService`)

All QS tiles in the application inherit from `BaseTileService`, which abstracts away the complexity of tile lifecycle, IPC caching, and secure settings management.

### Key Features
- **Immediate Feedback**: Triggers haptics via `HapticUtil` (unless `clickHaptic` is false) and shows a "Working..." state immediately on click.
- **Permission Guard**: Checks `hasFeaturePermission()` and marks the tile unavailable if required permissions (like `WRITE_SECURE_SETTINGS`) are missing.
- **Settings Fallback**: Provides protected methods (e.g. `getSecureInt`, `putSecureInt`) to read/write `Secure` and `Global` settings with a per-listening-session cache and a fallback to **Shell/Root** commands on `SecurityException`.
- **Background Scopes**: Integrated `CoroutineScope` for offloading work from the UI thread.

### Abstract Methods
Every tile must implement:
- `onTileClick()`: Logic performed when the tile is tapped (runs off the main thread inside `serviceScope`).
- `getTileLabel()`: Primary text.
- `getTileSubtitle()`: Secondary text (e.g. "On", "Off").
- `getTileState()`: `Tile.STATE_ACTIVE` or `Tile.STATE_INACTIVE`.
- `hasFeaturePermission()`: Whether the required permission/privilege is available.

### Optional Overrides
- `isDeviceSupported()`: Defaults to `true`. Unsupported tiles are shown unavailable unless the "unsupported features" setting is enabled.
- `isSensitiveTile`: When `true` and the secure-sensitive-tiles setting is on, a locked device prompts unlock (`unlockAndRun`) before running.
- `clickHaptic`: Set `false` for tiles that provide their own haptics.
- `getTileIcon()`: Dynamic icon override.

### Tile State Handling
`updateTile()` forces `STATE_UNAVAILABLE` (with subtitle "disabled on this device", "permission missing" or "working") when the device is unsupported, a permission is missing or a click is processing. `onTileAdded`/`onStartListening`/`onTileRemoved` persist `<class name>_is_added` in `essentials_prefs`, which the in-app tile list uses to show added tiles. `openTilesSettings()` opens the in-app "Quick settings tiles" screen.

## 2. Core Implementation Logic

```kotlin
abstract class BaseTileService : TileService() {
    override fun onClick() {
        if (!isDeviceSupported() && !areUnsupportedFeaturesEnabled()) return
        if (clickHaptic) HapticUtil.performHapticForService(this)
        if (!hasFeaturePermission() || isProcessing) return

        // sensitive tiles: unlockAndRun { executeTileClick() } when locked

        isProcessing = true
        updateTile()
        serviceScope.launch {
            try { onTileClick() } finally {
                withContext(Dispatchers.Main) {
                    isProcessing = false
                    updateTile()
                }
            }
        }
    }
}
```

### Settings Fallback Example
This pattern ensures tiles work even on devices where the standard API is restricted.

```kotlin
protected fun putSecureInt(key: String, value: Int) {
    try {
        Settings.Secure.putInt(contentResolver, key, value)
    } catch (e: SecurityException) {
        // Fallback to Shell if the app doesn't have WRITE_SECURE_SETTINGS
        ShellUtils.runCommand(this, "settings put secure $key $value")
    }
}
```

## 3. Concrete Example: Mono Audio

```kotlin
class MonoAudioTileService : BaseTileService() {
    override fun getTileLabel() = "Mono Audio"
    override fun getTileSubtitle() = if (isEnabled()) "On" else "Off"
    
    override fun getTileState() = if (isEnabled()) Tile.STATE_ACTIVE else Tile.STATE_INACTIVE

    override fun onTileClick() {
        val newState = if (isEnabled()) 0 else 1
        putSecureInt("master_mono", newState)
    }

    override fun hasFeaturePermission() = PermissionUtils.canWriteSecureSettings(this) || ShellUtils.isAvailable(this)
}
```

## 4. Manifest Configuration

Each tile service must be declared in the `AndroidManifest.xml` with the appropriate permission and intent-filter.

```xml
<service
    android:name=".services.tiles.MonoAudioTileService"
    android:icon="@drawable/ic_mono"
    android:label="Mono Audio"
    android:permission="android.permission.BIND_QUICK_SETTINGS_TILE">
    <intent-filter>
        <action android:name="android.service.quicksettings.action.QS_TILE" />
    </intent-filter>
</service>
```

## 5. Tile Registry & UI Integration

Every tile is also described in `QSTileRegistry.getAllTiles(context, isUseUsageStats)`, which drives the in-app "Quick settings tiles" screen so users can discover and add tiles. Tile services live in `services/tiles/`.

```kotlin
data class QSTileInfo(
    @StringRes val titleRes: Int,
    @DrawableRes val iconRes: Int,
    val serviceClass: Class<*>,
    val permissionKeys: List<String> = emptyList(),
    @StringRes val aboutDescription: Int? = null,
    @StringRes val categoryRes: Int,
    val isSupported: (Context) -> Boolean = { true },
)
```

- `permissionKeys` are `AppPermission` keys (see [Permission Registry](../../permissions/permission-registry.md)). Some tiles choose them at runtime (Root, then `WRITE_SECURE_SETTINGS`, then Shizuku).
- `isSupported` hides tiles on unsupported devices unless the user enables unsupported features.
- `QSTileRegistry.searchTiles(...)` filters by title, category and description.

Add a registry entry for every new tile service.

# Backup & Restore Pattern

A robust system for exporting and importing the entire application state by serializing multiple `SharedPreferences` files into a single, type-safe JSON container.

## 1. Multi-File Export Strategy

Instead of backing up a single preference file, `SettingsRepository` aggregates a fixed whitelist (`CONFIG_PREF_FILES`: `essentials_prefs`, `caffeinate_prefs`, `link_prefs`, `diy_automations_prefs`, `live_wallpaper_prefs` and the modes prefs) into one JSON structure via `getAllConfigsAsJsonString()` / `exportConfigs(OutputStream)`. Files not in the whitelist are ignored on import. Supported value types: `Boolean`, `Int`, `Long`, `Float`, `String`, `StringSet`.

### JSON Wrapper Format
Each entry in the JSON includes the data type to ensure that when the data is restored, it is written back using the correct `putInt`, `putBoolean`, etc., methods.

```json
{
  "essentials_prefs": {
    "haptic_feedback_enabled": {
      "type": "Boolean",
      "value": true
    },
    "flashlight_intensity": {
      "type": "Int",
      "value": 5
    }
  }
}
```

## 2. Data Sanitization

To keep backups clean and stable, transient or volatile data is filtered out during the export process.

### Filtered Data Types
- **Secrets**: GitHub access/workflow tokens, Shizuku auth token, external control token, Unsplash key and legacy weather API keys. Never exported and never imported.
- **Discovered Channels**: System-provided notification channel IDs (e.g. snooze and maps discovered channels).
- **Device States**: Volatile state such as `mac_battery_*`, `airsync_mac_connected`, `battery_history_points` and Shut-Up original settings.

## 3. Type-Safe Restore Logic

When importing the JSON, the app must handle JSON's default behavior of parsing numbers as `Double`.

### Casting Strategy
The restore logic identifies the "type" field and performs the necessary conversion before writing to disk:

```kotlin
when (itemType) {
    "Int" -> putInt(key, (itemValue as Double).toInt())
    "Long" -> putLong(key, (itemValue as Double).toLong())
    "Float" -> putFloat(key, (itemValue as Double).toFloat())
    "StringSet" -> putStringSet(key, (itemValue as List<String>).toSet())
}
```

### Preference Reset & Preserved Keys
`importConfigs(inputStream, keepPrefs)` clears each file first unless `keepPrefs` is true (merge mode), so no "ghost" settings leak into the restored state. Secrets and volatile device-state keys listed above are read before the clear and written back afterwards, so a restore never logs the user out or loses local state. Values of unknown type are skipped, and each key is written inside its own `try` so one bad entry does not abort the import.

## 4. Internal Data Migrations

If a feature's data structure has changed between app versions (e.g., moving from individual keys to a combined JSON list), repositories migrate during initialization. See [Settings Repository & Migrations](settings-repository.md) for the guarded one-shot pattern used by `SettingsRepository`.

```kotlin
private fun migrateIfNeeded() {
    if (prefs.contains("legacy_lat") && !prefs.contains("new_json_format")) {
        val legacyData = extractLegacyData()
        val converted = convertToNewFormat(legacyData)
        saveInNewFormat(converted)
        clearLegacyKeys()
    }
}
```

## 5. Implementation Tips

- **Auto Backup**: `AutoBackupManager` (modes `never`, `updating`, `daily`, `weekly`) calls `exportConfigs` into a user-selected SAF folder (or Downloads/`essentials-backups`) as `essentials-config-<timestamp>.json`. Periodic modes run through WorkManager; `updating` runs before an app update via `backupBeforeUpdate()`.
- **IO Streams**: Always use `OutputStream` and `InputStream` (e.g., via `ActivityForResult` with `CREATE_DOCUMENT`) to let the user choose the backup location (local storage, cloud, etc.).
- **GSON Configuration**: Use a consistent `Gson` instance with `@Keep` annotations on domain models to prevent ProGuard/R8 from breaking JSON serialization.
- **Immediate Sync**: After a restore, call `syncSystemSettingsWithSaved()` to immediately apply system-level changes (like animation scales or font weights) without requiring an app restart.

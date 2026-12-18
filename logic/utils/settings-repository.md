# Settings Repository & Migrations

`SettingsRepository` (`data/repository/`) is the single access point for persistent app settings, backed by `SharedPreferences`. The app has no relational database; persistence and migrations are preference-based.

## 1. Structure

- Main file `essentials_prefs` (`PREFS_NAME`); extra files such as `live_wallpaper_prefs` have lazy accessors and listener helpers.
- Keys are `const val KEY_*` in the companion object, with typed getters/setters per feature (`isXEnabled()`, `setX(...)`) built on `getBoolean`/`putBoolean`/`getString`/`putString`.
- Complex values (lists, models) are stored as JSON strings via a shared `Gson`.
- Change listeners: `registerOnSharedPreferenceChangeListener` / `unregisterOnSharedPreferenceChangeListener` let ViewModels and services react to changes.
- Other repositories (modes, wallpapers, location, widget stacks) own their own prefs or storage and follow the same pattern.

## 2. Migrations

Migrations run once per process from `init`, guarded by an atomic flag, and must be idempotent:

```kotlin
init {
    if (migrationsDone.compareAndSet(false, true)) {
        migrateUsageAccessKey()
        migrateRemapStringToAction()
        migratePixelSearchbarType()
    }
}
```

Patterns used:
- **Rename**: copy the old key into the new one if the new one is absent, then `remove(old)`.
- **Format change**: convert legacy values (e.g. plain strings to JSON actions), skipping values already converted, then set a `*_MIGRATION_DONE` / `*_MIGRATED_V1` flag.
- **One-time reset**: set a `*_RESET_V1` flag after resetting a value.
- **Cleanup**: remove legacy keys by name or prefix.

## 3. Checklist for a New Persistent Property

1. Add the `KEY_*` constant and typed accessors in `SettingsRepository`.
2. Expose it through the ViewModel state and a change listener where services need it.
3. Add a migration if it replaces or reshapes an existing key.
4. Add its prefix to `FeatureResetRegistry` if the feature offers a "reset" action.
5. Decide whether it is a secret or volatile state and, if so, exclude it from export/import.
6. Confirm the owning prefs file is in `CONFIG_PREF_FILES`; otherwise it is not backed up. See [Backup & Restore](backup-restore.md).

## 4. Per-Feature Reset

`FeatureResetRegistry.prefixesFor(featureId)` maps a feature id to its key prefixes (e.g. `"Island"` to `island_`). `resetKeysWithPrefixes(prefixes)` removes matching keys while protecting tokens and discovered-channel state. The feature help sheet uses it for a reset-to-defaults action.

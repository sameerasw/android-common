# Developer Mode Logic

A hidden diagnostic and power-user mode that reveals advanced toggles, permission utilities, and internal state resets in Settings.

## 1. Activation Pattern

Developer Mode is toggled via a **long-press** on the developer's avatar in `AboutSection` inside `SettingsActivity`.

### Flow
1. User long-presses the avatar in `AboutSection`.
2. `SettingsActivity` toggles `!isDeveloperModeEnabled` via `viewModel.setDeveloperModeEnabled(newState, context)`.
3. A `Toast` confirms whether Developer Options were enabled or disabled.

## 2. State Management

The state is persisted in `SettingsRepository` under `SettingsRepository.KEY_DEVELOPER_MODE_ENABLED` (`"developer_mode_enabled"`):

```kotlin
class MainViewModel : ViewModel() {
    val isDeveloperModeEnabled = mutableStateOf(false)

    fun setDeveloperModeEnabled(enabled: Boolean, context: Context) {
        isDeveloperModeEnabled.value = enabled
        settingsRepository.putBoolean(SettingsRepository.KEY_DEVELOPER_MODE_ENABLED, enabled)
    }
}
```

## 3. Developer Options Section

When `isDeveloperModeEnabled` is `true`, `SettingsActivity` renders the Developer Options section inside a `RoundedCardContainer`:

- **Auto Backup / What's New / Force Mobile Layout**: `AutoBackupSetting()`, `WhatsNewToggleItem()`, and `ForceMobileLayoutToggleItem()`.
- **Grant All Permissions**: Runs `PermissionGrantUtil.grantAll(context)` on `Dispatchers.IO` (via Root or Shizuku).
- **Onboarding Reset**: Calls `viewModel.resetOnboarding(context)`.
- **Update Note Reset**: Calls `viewModel.resetUpdateNote(context)`.
- **Clear Search History**: Calls `viewModel.clearRecentSearches()`.
- **Reset Tour**: Calls `AppTour.reset()`.
- **Simulated Crash**: Throws a `RuntimeException` to test crash reporting.

## 4. UI Conditional Rendering

```kotlin
if (isDeveloperModeEnabled) {
    TranslatableText(
        stringResId = R.string.label_developer_options,
        style = MaterialTheme.typography.titleMedium,
        // ...
    )
    RoundedCardContainer {
        AutoBackupSetting()
        WhatsNewToggleItem()
        ForceMobileLayoutToggleItem()
        // Action buttons (Grant All Permissions, Reset Onboarding, Reset Update Note, etc.)
    }
}
```

## 5. Implementation Notes
- Trigger `HapticUtil.performVirtualKeyHaptic(view)` on every Developer Options button press.
- Keep destructive or diagnostic actions clearly styled (e.g., `errorContainer` / `error` button colors for resets and clears).

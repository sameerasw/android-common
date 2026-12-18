# What's New System (`WhatsNewState` & `WhatsNewRegistry`)

A release-scoped indicator and highlight system that marks new features and settings for 24 hours after an app update, paired with an expandable release-notes flow in `WelcomeScreen`.

## 1. Time-Limited State (`WhatsNewState.kt`)

`WhatsNewState` is initialized in `EssentialsApp.onCreate`:

- **Auto-arm on update**: compares `SettingsRepository.KEY_WHATS_NEW_DEFAULTED_RELEASE` against `"${WhatsNewRegistry.currentRelease}#${BuildConfig.VERSION_CODE}"`. When it differs, it sets `KEY_SHOW_WHATS_NEW_UNTIL` to `now + 24 hours` (`DURATION_MS`).
- **Reactive observation**: listens to `SharedPreferences` changes on `KEY_SHOW_WHATS_NEW_UNTIL` and exposes `WhatsNewState.enabled` (`until > System.currentTimeMillis()`).
- **Manual toggle**: `WhatsNewToggleItem` (`WhatsNewToggleItem.kt`) lets users enable or disable the 24-hour indicators at any time via `WhatsNewState.setEnabled(context, enabled)`.

## 2. Release Registry (`WhatsNewRegistry.kt`)

`WhatsNewRegistry` maps release versions (`BuildConfig.VERSION_NAME.substringBefore('-')`) to `WhatsNewItem(featureId, settingKey)`:

- **`newSettings`**: `Set<Pair<String, String>>` of `(featureId, settingKey)` pairs in `currentItems`.
- **`newFeatures`**: walks each item's `featureId` up `Feature.parentFeatureId` and `pseudoParents` (`Settings` → `tab:SETTINGS`, `Modes` → `tab:MODES`, `DIY` → `tab:DIY`, `"LiveWallpaper"` → `"Daily Wallpaper"`), so parent feature cards and toolbar tab badges automatically light up.

## 3. Edge Glow Modifiers (`WhatsNewModifier.kt`)

- **`Modifier.whatsNewFeature(featureId)`**: applies `whatsNewGlow` when `WhatsNewState.isNewFeature(featureId)` is true.
- **`Modifier.whatsNewSetting(key, featureId = null)`**: resolves `featureId ?: LocalWhatsNewScope.current` and applies `whatsNewGlow` when `WhatsNewState.isNewSetting(...)` is true.
- **`Modifier.whatsNewGlow(active)`**: draws a primary-colored left-edge gradient plus a periodic (`4200 ms`) horizontal light sweep using `CompositingStrategy.Offscreen` and `BlendMode.SrcAtop`, staggered vertically by `positionInRoot().y / 2400f`. The animation is skipped when `DeviceUtils.isPowerSaveMode(context)` is true.

## 4. What's New Onboarding Flow (`WhatsNewCustomContent.kt`)

When `MainActivity` launches `WelcomeScreen(isWhatsNewFlow = true)` after an update (see [Welcome & Onboarding](welcome.md)):

- The `WHATS_NEW` step renders `WhatsNewToggleItem` and `WhatsNewCustomContent`.
- `WhatsNewCustomContent` displays collapsible `WhatsNewSectionCard`s (`RoundedCornerShape(32.dp)`, `animateContentSize()`, rotating chevron with `HapticUtil.performUIHaptic`) for release highlights and previous update cards.

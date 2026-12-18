# Haptic Feedback Utility

A centralized haptic feedback system supporting app-wide modes (`DISABLED`, `ENABLED`, `STRONGER`), Compose `HapticFeedback` gating, view-based UI haptics, and context/vibrator-based service haptics.

## 1. Core Logic

### `HapticFeedbackType` & `AppHapticMode`

```kotlin
enum class HapticFeedbackType {
    NONE,
    SUBTLE,
    DOUBLE,
    CLICK,
    TICK,
}

enum class AppHapticMode { DISABLED, ENABLED, STRONGER }
```

### `HapticUtil` Object
`HapticUtil` is the main entry point for UI and custom haptics. It tracks `hapticMode` and `isAppHapticsEnabled`, supports Compose `HapticFeedback` gating via `gate(context, delegate)`, and boosts primitive strengths when `AppHapticMode.STRONGER` is active.

```kotlin
object HapticUtil {
    val hapticMode = mutableStateOf(AppHapticMode.ENABLED)
    val isAppHapticsEnabled = mutableStateOf(true)

    fun performUIHaptic(view: View) {
        if (!isAppHapticsEnabled.value) return
        if (playStronger(view, 0.5f)) return
        view.performHapticFeedback(HapticFeedbackConstants.KEYBOARD_TAP)
    }

    fun performLightHaptic(view: View) {
        if (!isAppHapticsEnabled.value) return
        if (playStronger(view, 0.3f)) return
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.UPSIDE_DOWN_CAKE) {
            view.performHapticFeedback(HapticFeedbackConstants.SEGMENT_TICK)
        } else {
            view.performHapticFeedback(HapticFeedbackConstants.CLOCK_TICK)
        }
    }

    fun performMicroHaptic(view: View) {
        performCustomHaptic(view, 0.05f)
    }

    fun performMediumHaptic(view: View) { /* CONTEXT_CLICK / 0.6f */ }
    fun performHeavyHaptic(view: View) { /* VIRTUAL_KEY / 0.85f */ }
    fun performSliderHaptic(view: View) { /* SEGMENT_FREQUENT_TICK (API 34+) or CLOCK_TICK / 0.25f */ }
    fun performVirtualKeyHaptic(view: View) { /* VIRTUAL_KEY / 0.85f */ }
    fun performConfirmHaptic(view: View) { /* CONFIRM (API 30+) or CONTEXT_CLICK / 0.7f */ }
    fun performRejectHaptic(view: View) { /* REJECT (API 30+) or KEYBOARD_TAP / 0.85f */ }
    fun performGestureThresholdHaptic(view: View) { /* GESTURE_THRESHOLD_ACTIVATE (API 34+) / 0.6f */ }
}
```

### `performCustomHaptic`
Available as both `performCustomHaptic(context: Context, strength: Float)` and `performCustomHaptic(view: View, strength: Float)`:
- **API 30+ (`R`)**: Selects `PRIMITIVE_LOW_TICK` (`< 0.35f`), `PRIMITIVE_TICK` (`< 0.75f`), or `PRIMITIVE_CLICK`, applies `boost(strength)` and `composeBoosted(vibrator)`, and vibrates with touch attributes.
- **API 29 (`Q`)**: Falls back to `EFFECT_HEAVY_CLICK` (in `STRONGER` mode), `EFFECT_TICK`, or `EFFECT_CLICK`.
- **API 26+ (`O`)**: Falls back to `VibrationEffect.createOneShot(12, amplitude)`.

## 2. Background Service Haptics

For non-UI contexts (Accessibility Services, QS Tiles, receivers), use `HapticUtil.performHapticForService(context, type = HapticFeedbackType.SUBTLE)`, which obtains the `Vibrator` (via `VibratorManager` on API 31+) and delegates to `performHapticFeedback(vibrator, feedbackType)` in `HapticFeedbackUtils.kt`:

```kotlin
@RequiresPermission(Manifest.permission.VIBRATE)
fun performHapticFeedback(
    vibrator: Vibrator,
    feedbackType: HapticFeedbackType,
) {
    if (!HapticUtil.isAppHapticsEnabled.value) return
    if (!vibrator.hasVibrator()) return

    when (feedbackType) {
        HapticFeedbackType.NONE -> Unit
        HapticFeedbackType.SUBTLE -> { /* PRIMITIVE_LOW_TICK -> EFFECT_TICK -> oneShot(10, 80) */ }
        HapticFeedbackType.TICK -> { /* PRIMITIVE_TICK -> EFFECT_TICK -> oneShot(12, 160) */ }
        HapticFeedbackType.CLICK -> { /* PRIMITIVE_CLICK -> EFFECT_CLICK -> oneShot(20, 220) */ }
        HapticFeedbackType.DOUBLE -> { /* 2x PRIMITIVE_CLICK -> EFFECT_DOUBLE_CLICK -> waveform */ }
    }
}
```

Vibrations use `VibrationAttributes.USAGE_TOUCH` on API 33+ and `AudioAttributes.USAGE_ASSISTANCE_SONIFICATION` on older versions.

## 3. Common UI Usage

- **Standard buttons / cards**: `HapticUtil.performUIHaptic(view)` or `HapticUtil.performVirtualKeyHaptic(view)`.
- **Sliders**: `HapticUtil.performSliderHaptic(view)` or `HapticUtil.performMicroHaptic(view)` when discrete values change.
- **Confirm / Reject / Heavy actions**: `performConfirmHaptic(view)`, `performRejectHaptic(view)`, or `performHeavyHaptic(view)`.

## 4. Settings Integration

`HapticUtil.initialize(context)` should be called on app startup to load and apply the persisted `AppHapticMode` from `"essentials_prefs"`:

```kotlin
fun loadHapticMode(context: Context): AppHapticMode {
    val prefs = context.getSharedPreferences("essentials_prefs", Context.MODE_PRIVATE)
    val stored = prefs.getString("app_haptics_mode", null)
    if (stored != null) return runCatching { AppHapticMode.valueOf(stored) }.getOrDefault(AppHapticMode.ENABLED)
    return if (prefs.getBoolean("app_haptics_enabled", true)) AppHapticMode.ENABLED else AppHapticMode.DISABLED
}

fun saveHapticMode(context: Context, mode: AppHapticMode) {
    val prefs = context.getSharedPreferences("essentials_prefs", Context.MODE_PRIVATE)
    prefs.edit().putString("app_haptics_mode", mode.name).apply()
    applyMode(mode)
}
```

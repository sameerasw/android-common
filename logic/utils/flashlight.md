# Flashlight & Brightness Control Pattern

A flashlight management system supporting Android 13+ (SDK 33) granular torch strength, smooth coroutine-based fading, global external-toggle syncing, proximity protection, and Live Update notifications.

## 1. Hardware Abstraction (`FlashlightUtil`)

`FlashlightUtil` wraps `CameraManager` torch APIs with safe `CameraAccessException` (`CAMERA_IN_USE`) handling and MediaTek/pre-SDK 33 fallbacks.

### Key Hardware APIs
- `getCameraId(context)`: Finds and caches the rear camera with `FLASH_INFO_AVAILABLE` (falling back to any camera with flash). `warmUp(context)` pre-caches camera ID and max level on `Dispatchers.IO`.
- `getMaxLevel(context, cameraId)` / `isIntensitySupported(context, cameraId)`: Reads `CameraCharacteristics.FLASH_INFO_STRENGTH_MAXIMUM_LEVEL` (returns `1` below SDK 33).
- `getDefaultLevel(context, cameraId)`: Reads `CameraCharacteristics.FLASH_INFO_STRENGTH_DEFAULT_LEVEL`.
- `getCurrentLevel(context, cameraId)`: Calls `cameraManager.getTorchStrengthLevel(cameraId)`.
- `turnOnTorchWithStrengthLevel(cameraId, level)` / `setTorchMode(cameraId, enabled)`.

### Smooth Fading Algorithm
`fadeFlashlight` steps between `fromLevel` and `toLevel` (`0` = off) on `Dispatchers.Default`, falling back to `safeSetTorchMode` on `< TIRAMISU` or MediaTek devices:

```kotlin
suspend fun fadeFlashlight(
    context: Context,
    cameraId: String,
    fromLevel: Int,
    toLevel: Int,
    durationMs: Long = 250L,
    steps: Int = 10,
): Boolean
```

A convenience overload `fadeFlashlight(context, cameraId, targetOn, maxLevel, durationMs = 400L, steps = 20)` fades between `0` and `maxLevel` (or `getCurrentLevel` and `0`).

## 2. Business Logic (`FlashlightHandler`)

`FlashlightHandler(service: AccessibilityService, scope: CoroutineScope)` manages torch state inside the accessibility service:

- **Global Syncing (`torchCallback`)**: Monitors `CameraManager.TorchCallback.onTorchModeChanged` (ignoring auxiliary camera IDs). When `flashlight_global_enabled` is `true` and the torch is turned on externally (`!isInternalToggle`), it fades from level `1` to `flashlight_last_intensity` (`250L` ms, `8` steps) and posts the control notification.
- **Stepped Intensity (`adjustFlashlightIntensity(increase: Boolean)`)**: Steps by `maxOf(1, maxLevel / 5)`, fades over `150L` ms / `5` steps, saves `flashlight_last_intensity` when global mode is enabled, and triggers `HapticFeedbackType.DOUBLE` at min/max limits or `HapticFeedbackType.SUBTLE` between steps.
- **Toggle (`toggleFlashlight(overrideIntensity: Int? = null)`)**: Toggles the torch with optional fade (`flashlight_fade_enabled`) and custom intensity.
- **Flashlight Pulse (`pulseFlashlightForNotificationWithCheck(ignoreChecks: Boolean = false)`)**: Respects `flashlight_pulse_enabled`, `flashlight_pulse_disable_on_dnd`, bedtime mode, and `flashlight_pulse_facedown_only` (via `getProximityStatus(service)`). Fades up (`600L` ms, `60` steps) to `flashlight_pulse_max_intensity * maxLevel`, holds `800L` ms, and fades down (`600L` ms, `60` steps).

## 3. Live Control Notifications

When active, `FlashlightHandler` posts a notification on channel `"flashlight_live_update"` (`NOTIFICATION_ID_FLASHLIGHT = 1010`) using the **[Live Update Notification](../services/live-updates.md)** pattern:

- **Visual Progress**: Uses `Notification.ProgressStyle` on `Build.VERSION.SDK_INT >= 36` with a yellow `Segment(maxLevel)` and `setProgress(intensity)`.
- **Status Chip & Promotion**: Sets `setRequestPromotedOngoing(true)` and `setShortCriticalText("$percentage%")` via reflection plus `Bundle` extras (`"android.requestPromotedOngoing"`, `"android.shortCriticalText"`), falling back to `NotificationCompat.Builder` if needed.
- **Quick Actions**: `-`, `Off`, and `+` actions routed through `FlashlightActionReceiver`.

# WearOS Custom Time View Pattern

Enhancing the Wear OS Material `TimeText` via `EssentialsTimeText` to display real-time phone or watch status (Phone Battery, Device Name, Watch Battery, Date) without cluttering scrolled content.

## 1. `EssentialsTimeText` Composable

`EssentialsTimeText` wraps `androidx.wear.compose.material.TimeText` and supports two display modes via `showWatchBattery`:

```kotlin
@Composable
fun EssentialsTimeText(
    modifier: Modifier = Modifier,
    scrollState: ScalingLazyListState? = null,
    showWatchBattery: Boolean = false,
    showTime: Boolean = true,
    showDate: Boolean = false,
)
```

- **Phone status mode (`showWatchBattery = false`, default)**:
  - **Start**: `phone_device_name` + `R.drawable.rounded_mobile_24` icon + separator.
  - **Center**: System time.
  - **End**: Separator + adaptive phone battery icon + `phone_battery_level%`.
- **Watch battery mode (`showWatchBattery = true`)**:
  - **Start**: Watch battery icon + percentage (observed via `Intent.ACTION_BATTERY_CHANGED`).
  - **Center**: System time (or empty `TimeSource` when `showTime = false`).
  - **End**: Formatted date (`"EEE, MMM d"`) when `showDate = true`.

## 2. Scroll-Aware Visibility

In phone status mode, details are shown only when the list is at the top so the header stays uncluttered while scrolling:

```kotlin
val showDetails by remember(scrollState) {
    derivedStateOf {
        scrollState == null || (scrollState.centerItemIndex == 0 && scrollState.centerItemScrollOffset <= 100)
    }
}
```

When `!showDetails` or both `deviceName` is blank and `phoneBatteryLevel == -1`, `EssentialsTimeText` falls back to plain `TimeText(modifier = modifier)`.

## 3. Data Synchronization

In phone status mode, `EssentialsTimeText` observes `SharedPreferences("schedule_prefs", Context.MODE_PRIVATE)` updated by the [WearOS Communication Bridge](../logic/utils/wearos.md):

```kotlin
DisposableEffect(Unit) {
    val listener = SharedPreferences.OnSharedPreferenceChangeListener { p, key ->
        when (key) {
            "phone_battery_level" -> phoneBatteryLevel = p.getInt(key, -1)
            "phone_is_charging" -> isPhoneCharging = p.getBoolean(key, false)
            "phone_device_name" -> deviceName = p.getString(key, "")
        }
    }
    prefs.registerOnSharedPreferenceChangeListener(listener)
    onDispose { prefs.unregisterOnSharedPreferenceChangeListener(listener) }
}
```

## 4. Linear and Curved Slots

Both linear and curved slots are populated so content renders properly on square and circular screens. Default separators on `TimeText` are cleared (`textLinearSeparator = {}`, `textCurvedSeparator = {}`) and `TimeTextDefaults.TextSeparator` / `TimeTextDefaults.CurvedTextSeparator` are placed inside the start and end slots only when those slots are visible.

## 5. Implementation Tips
- **Theme Accent**: Accent color is resolved via `ThemeUtil.getThemeColor(context)` and `ThemeUtil.getLightAccentColor(it)` (falling back to `Color(0xFFB39DDB)`).
- **Adaptive Battery Icons**: Switches between `rounded_battery_android_frame_bolt_24` (charging) and level-based icons (`full` >= 75, `5` >= 50, `2` > 20, `alert` otherwise).

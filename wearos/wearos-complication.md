# WearOS Complications Pattern

Implementation of modular data providers in `essentials-wear` that can be placed directly on watch faces.

## 1. Service Setup (`SuspendingComplicationDataSourceService`)

Complication providers extend `SuspendingComplicationDataSourceService` to read synced phone state from `SharedPreferences("schedule_prefs", Context.MODE_PRIVATE)` and local watch state (such as `BatteryManager.BATTERY_PROPERTY_CAPACITY`).

```kotlin
class BatteryComplicationService : SuspendingComplicationDataSourceService() {
    override fun getPreviewData(type: ComplicationType): ComplicationData? {
        return createComplicationData(80, 70, type)
    }

    override suspend fun onComplicationRequest(request: ComplicationRequest): ComplicationData {
        val prefs = getSharedPreferences("schedule_prefs", Context.MODE_PRIVATE)
        val phoneBattery = prefs.getInt("phone_battery_level", -1)

        val batteryManager = getSystemService(Context.BATTERY_SERVICE) as BatteryManager
        val watchBattery = batteryManager.getIntProperty(BatteryManager.BATTERY_PROPERTY_CAPACITY)

        return createComplicationData(watchBattery, phoneBattery, request.complicationType)
    }
}
```

## 2. Dynamic Icon Generation (`Canvas`)

`BatteryComplicationService.drawDualBatteryIcon` renders a `128x128` `ARGB_8888` `Bitmap` on a `Canvas` to display both Watch and Phone battery levels in a single `MonochromaticImage`:

- **Outer Ring**: Watch battery level (`drawArc` from `-90f` with `watchLevel * 3.6f`).
- **Inner Ring**: Phone battery level (`drawArc` with increased padding).
- **Color & Alpha**: Drawn in `Color.WHITE` (alpha `40` for the track, `255` for active progress) so watch faces can tint the `MonochromaticImage`.

```kotlin
val bitmap = Bitmap.createBitmap(128, 128, Bitmap.Config.ARGB_8888)
val canvas = Canvas(bitmap)
// Draw outer arc (Watch) and inner arc (Phone)...
val icon = Icon.createWithBitmap(bitmap)
val monochromaticImage = MonochromaticImage.Builder(icon).build()
```

## 3. Supported Complication Types

Complication services handle multiple `ComplicationType` variants for broad watch face compatibility:
- **`SHORT_TEXT`**: `ShortTextComplicationData` (standard text/title/icon slot).
- **`RANGED_VALUE`**: `RangedValueComplicationData` (`0f..100f` progress indicator).
- **`GOAL_PROGRESS`**: `GoalProgressComplicationData` (supported in `PhoneBatteryComplicationService`).
- **`SMALL_IMAGE`**: `SmallImageComplicationData` (`SmallImageType.ICON`).
- **`MONOCHROMATIC_IMAGE`**: `MonochromaticImageComplicationData` (icon-only slots).

## 4. Interaction (`TapAction`)

Each complication attaches a `PendingIntent` deep-linking into `MainActivity`:

```kotlin
private fun getTapAction(): PendingIntent {
    val intent = Intent(this, MainActivity::class.java).apply {
        putExtra(MainActivity.EXTRA_NAVIGATE_TO, MainActivity.NAV_YOUR_ANDROID)
        flags = Intent.FLAG_ACTIVITY_NEW_TASK or Intent.FLAG_ACTIVITY_CLEAR_TASK
    }
    return PendingIntent.getActivity(
        this,
        2,
        intent,
        PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE,
    )
}
```

## 5. Implementation Tips
- **Preview Data**: Override `getPreviewData(type)` to provide representative values in the watch face picker.
- **Unique Request Codes**: Assign a distinct `requestCode` per complication service when creating `PendingIntent.getActivity(...)` so tap actions do not collide.
- **Monochromatic Requirement**: Keep custom `MonochromaticImage` bitmaps pure white with alpha so watch face theming tints them cleanly.

## See Also
- **[WearOS Communication Logic](../logic/utils/wearos.md)**: Details on how data is synced from the phone to `schedule_prefs`.

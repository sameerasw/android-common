# WearOS Communication Pattern

A two-way communication architecture between the `essentials` phone app and `essentials-wear` watch app using Google Play Services Wearable `DataClient` and `MessageClient`.

## 1. Phone-to-Watch: Data Synchronization (`DataClient`)

`DataClient` is used for persistent state that remains available even if one side is not actively running.

### Syncing Device State (`DeviceInfoSyncManager`)
`DeviceInfoSyncManager` gathers phone state and pushes it to `SYNC_PATH = "/device_info"` via `PutDataMapRequest`:

```kotlin
val putDataMapReq = PutDataMapRequest.create("/device_info")
val dataMap = putDataMapReq.dataMap

dataMap.putInt("battery_level", batteryPct)
dataMap.putBoolean("is_charging", isCharging)
dataMap.putBoolean("flashlight_on", isTorchOn)
dataMap.putInt("flashlight_level", torchLevel)
dataMap.putInt("flashlight_max_level", maxTorchLevel)
dataMap.putBoolean("flashlight_intensity_supported", isIntensitySupported)
dataMap.putInt("ringer_mode", ringerMode)
dataMap.putString("device_name", deviceName)
// Plus AOD, tap-to-wake, controls layout, travel state, and watchface preferences
dataMap.putLong("timestamp", System.currentTimeMillis()) // Ensure DataItem is marked changed

val putDataReq = putDataMapReq.asPutDataRequest().setUrgent()
Wearable.getDataClient(context).putDataItem(putDataReq)
```

On the watch side (`essentials-wear`), `CalendarDataListenerService` (extending `WearableListenerService`) receives `/device_info` `DataEvent`s and persists values into `SharedPreferences("schedule_prefs", Context.MODE_PRIVATE)` (e.g., `phone_battery_level`, `phone_is_charging`, `phone_device_name`).

### Event-Based Triggers
`DeviceInfoSyncManager.init(context)` checks `PlayServices.isAvailable(context)` before syncing and triggers updates on:
- `Intent.ACTION_BATTERY_CHANGED`
- `AudioManager.RINGER_MODE_CHANGED_ACTION`
- `CameraManager.TorchCallback` (`onTorchModeChanged` and `onTorchStrengthLevelChanged`)
- `ContentObserver` on `Settings.Secure` `"doze_always_on"` and `"doze_tap_gesture"`
- `OnSharedPreferenceChangeListener` for watch-synced preferences
- Periodic 5-minute sync runnable

## 2. Watch-to-Phone: Action Triggers (`MessageClient`)

`MessageClient` handles one-off commands from the watch to the phone.

### Handling Messages (`EssentialsWearableListenerService`)
`EssentialsWearableListenerService` extends `WearableListenerService` on the phone to handle incoming paths:

```kotlin
class EssentialsWearableListenerService : WearableListenerService() {
    override fun onMessageReceived(messageEvent: MessageEvent) {
        when (messageEvent.path) {
            "/request_device_info_sync" -> DeviceInfoSyncManager.forceSync(this)
            "/toggle_flashlight" -> {
                val intent = Intent(this, FlashlightActionReceiver::class.java).apply {
                    action = FlashlightActionReceiver.ACTION_TOGGLE
                }
                sendBroadcast(intent)
            }
            "/set_flashlight_intensity" -> {
                val intensity = String(messageEvent.data).toIntOrNull() ?: 1
                // Broadcast FlashlightActionReceiver.ACTION_SET_INTENSITY
            }
            "/toggle_sound_mode" -> SoundModeHandler(this).cycleNextMode()
            "/lock_device" -> DeviceLockUtils.lockDevice(this, method)
        }
    }
}
```

## 3. Best Practices

### Debouncing Sync Updates
`DeviceInfoSyncManager.syncDeviceInfo` debounces updates by `250L` ms via `Handler(Looper.getMainLooper())` so rapid events (such as torch strength changes) do not flood Wearable IPC. `DeviceInfoSyncManager.forceSync(context)` cancels pending callbacks and syncs immediately.

### Handling Urgent Data
Always call `setUrgent()` on `PutDataRequest` for time-sensitive state (battery level, flashlight status, ringer mode) to avoid system power-saving delays.

### Connected Node Discovery
Use `Wearable.getNodeClient(context).connectedNodes` (as in `WatchViewModel` on the phone and `YourAndroidScreen` on the watch) to verify connected nodes and target `MessageClient.sendMessage(node.id, path, data)`.

## 4. Common Path Registry
Consistent paths shared between `essentials` and `essentials-wear`:
- `/device_info`: Persistent state sync (`DataClient`).
- `/request_device_info_sync`: Watch requesting an immediate `forceSync`.
- `/toggle_flashlight`: Toggle phone flashlight.
- `/set_flashlight_intensity`: Set phone flashlight level (UTF-8 int payload).
- `/toggle_sound_mode`: Cycle phone ringer mode.
- `/lock_device`: Remote lock via Accessibility or Device Admin.
- `/toggle_flashlight_pulse`, `/toggle_aod`, `/toggle_tap_to_wake`: Remote system toggles.
- `/watch_status_update`, `/watch_update_state`: Watch status and in-app update state.
- `/dismiss_phone_notification`, `/reply_phone_notification`: Notification actions from watch.

## See Also
- **[Glanceable Tiles](../../wearos/wearos-tile.md)**: Displaying synced data on the watch face.
- **[System Complications](../../wearos/wearos-complication.md)**: Modular data providers for WearOS.
- **[Enhanced Time View](../../wearos/wearos-time.md)**: Adding phone status to the watch clock.

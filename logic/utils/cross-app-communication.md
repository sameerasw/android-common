# Cross-App Communication Pattern

A secure and lightweight architecture for sharing data and triggering actions between two separate applications (`Essentials` and `AirSync`) using a **Signature-Protected Broadcast Bridge**.

## 1. Secure Permission Definition

To ensure only authorized applications signed with the same developer certificate can communicate, define a custom `signature` permission in the receiver app (`Essentials`).

### Manifest Definition (`AndroidManifest.xml`)
```xml
<permission
    android:name="com.sameerasw.permission.ESSENTIALS_AIRSYNC_BRIDGE"
    android:protectionLevel="signature" />
<uses-permission android:name="com.sameerasw.permission.ESSENTIALS_AIRSYNC_BRIDGE" />
```

## 2. Sending Data (`AirSync`)

The sender app uses an **Explicit Broadcast** targeting `com.sameerasw.essentials` and requires the signature permission.

```kotlin
val intent = Intent("com.sameerasw.essentials.action.UPDATE_MAC_BATTERY").apply {
    putExtra("level", batteryLevel)
    putExtra("isCharging", isCharging)
    putExtra("lastUpdated", System.currentTimeMillis())
    putExtra("isConnected", true)
    setPackage("com.sameerasw.essentials")
}
context.sendBroadcast(intent, "com.sameerasw.permission.ESSENTIALS_AIRSYNC_BRIDGE")
```

## 3. Receiving Data (`Essentials`)

`Essentials` registers `AirSyncBridgeReceiver` in its manifest, protected by the same signature permission:

```xml
<receiver
    android:name=".services.receivers.AirSyncBridgeReceiver"
    android:exported="true"
    android:permission="com.sameerasw.permission.ESSENTIALS_AIRSYNC_BRIDGE">
    <intent-filter>
        <action android:name="com.sameerasw.essentials.action.UPDATE_MAC_BATTERY" />
    </intent-filter>
</receiver>
```

## 4. Async Processing in Receivers

`AirSyncBridgeReceiver.onReceive` verifies `SettingsRepository.KEY_AIRSYNC_CONNECTION_ENABLED`, stores the battery values in `SettingsRepository`, and uses `goAsync()` with `CoroutineScope(Dispatchers.IO)` to update `BatteriesWidget` via `GlanceAppWidgetManager`:

```kotlin
val pendingResult = goAsync()
CoroutineScope(Dispatchers.IO).launch {
    try {
        val glanceAppWidgetManager = GlanceAppWidgetManager(context)
        val glanceIds = glanceAppWidgetManager.getGlanceIds(BatteriesWidget::class.java)
        glanceIds.forEach { glanceId ->
            updateAppWidgetState(context, glanceId) { prefs ->
                // Update DataStore widget state...
            }
            BatteriesWidget().update(context, glanceId)
        }
    } finally {
        pendingResult.finish()
    }
}
```

## 5. Bidirectional Requests

When `Essentials` needs an immediate refresh (for example, in `BatteriesWidgetReceiver` during widget updates), it sends an explicit request broadcast to `com.sameerasw.airsync` with the same signature permission:

```kotlin
val requestIntent = Intent("com.sameerasw.airsync.action.REQUEST_MAC_BATTERY").apply {
    setPackage("com.sameerasw.airsync")
}
context.sendBroadcast(
    requestIntent,
    "com.sameerasw.permission.ESSENTIALS_AIRSYNC_BRIDGE",
)
```

## 6. Implementation Tips
- **Package Visibility**: If targeting API 30+, declare `<queries>` in the manifest when querying package installation state.
- **Graceful Failure**: Guard cross-app broadcasts so missing companion apps fail silently.
- **Data Marshalling**: Keep Intent extras simple (primitives and Strings) for fast IPC.

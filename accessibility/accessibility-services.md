# Accessibility Services

## 1. Service Inventory

Each service is declared in the manifest with `BIND_ACCESSIBILITY_SERVICE` and its own XML config in `res/xml/`.

| Service | Config | Purpose |
|---|---|---|
| `ScreenOffAccessibilityService` | `accessibility_service_config.xml` | Main service: screen off, window/app detection, key events, overlays, screenshots. |
| `AccessibilityShortcutService1..3` | `accessibility_shortcut_service_config.xml` | Slots for the system accessibility shortcut, one per bound action. |
| `SplitScreenShortcutService` | `split_screen_shortcut_service_config.xml` | Split-screen gesture shortcut. |

The main config requests only what is needed:

```xml
<accessibility-service
    android:accessibilityEventTypes="typeWindowStateChanged|typeWindowsChanged|typeViewClicked"
    android:accessibilityFlags="flagRequestFilterKeyEvents|flagRetrieveInteractiveWindows|flagReportViewIds"
    android:canRequestFilterKeyEvents="true"
    android:canRetrieveWindowContent="true"
    android:canTakeScreenshot="true"
    android:notificationTimeout="100" />
```

## 2. Enabled-State Checks

Do not rely on the service being alive; read `Settings.Secure.ENABLED_ACCESSIBILITY_SERVICES` through `PermissionUtils`:

- `isAccessibilityServiceEnabled(context)`
- `isAccessibilityShortcutServiceEnabled(context, slot)`
- `isShortcutSlotTakenBySplitScreenGesture(context, slot)`
- `isNotificationLightingAccessibilityServiceEnabled(context)`
- `openAccessibilitySettings(context)`

The result is exposed to UI as state (`isAccessibilityEnabled`) and surfaced through the [permission registry](../permissions/permission-registry.md).

## 3. Do Not Modify the Service per Feature

The main service is shared by many features. Never add feature-specific branches to its core logic. Instead:

- Have features consume events through a small adapter or filter that sits on top of the service.
- Deliver work to the service via explicit `Intent` actions (see [overlays](accessibility-overlays.md)), keeping each handler isolated.
- Register the feature's dependency on `ACCESSIBILITY` in `PermissionRegistry`.

## 4. Auto-Enable via Shell

With Shizuku/Root or `WRITE_SECURE_SETTINGS`, the service can be enabled without the settings UI by appending its component to `enabled_accessibility_services` and setting `accessibility_enabled` to `1` (see `PermissionGrantUtil.grantAll`). Always merge with the existing colon-separated list.

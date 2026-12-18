# Shell Command Execution Pattern

A unified system for executing privileged `adb` and `shell` commands by abstracting away the differences between **Shizuku** (including Porter/Dhizuku modes) and **Root** (Magisk/KernelSU).

## 1. Unified Abstraction (`ShellUtils`)

`ShellUtils` wraps privileged command execution so callers do not need to manage Root vs. Shizuku backends directly. Backend selection is governed by `PrivilegedMode` (`AUTO`, `SHIZUKU`, `DHIZUKU`, `PORTER`, `ROOT`), resolved via `ShellUtils.resolveMode(context)` and `ShellUtils.isRootEnabled(context)`.

```kotlin
object ShellUtils {
    fun runCommand(
        context: Context,
        command: String,
        featureName: String? = null,
        notifyOnError: Boolean = true,
    ) {
        if (Looper.myLooper() == Looper.getMainLooper()) {
            commandExecutor.execute { runCommandBlocking(context, command, featureName, notifyOnError) }
        } else {
            runCommandBlocking(context, command, featureName, notifyOnError)
        }
    }
}
```

When Shizuku is unavailable or lacks permission and `notifyOnError` is `true`, `ShellUtils` posts a cooldown-throttled alert notification (`ALERT_COOLDOWN = 180_000L`) with a "Restart Shizuku" broadcast action (`ShizukuActionReceiver`).

## 2. Common Command Patterns

### System UI Triggers (`cmd statusbar`)
Trigger native system animations or UI actions that are inaccessible to third-party apps:
- **Charging Ripple**: `cmd statusbar charging-ripple`
- **Auth Ripple**: `cmd statusbar auth-ripple custom $x $y` (Requires coordinates)
- **Dismiss Keyboard**: `cmd statusbar dismiss-keyboard`

### Settings Manipulation (`settings put` / `putGlobalSetting`)
Modify system-level toggles marked as `Secure` or `Global`. `ShellUtils.putGlobalSetting(context, key, value)` attempts `Settings.Global.putString` first and falls back to `settings put global $key ${quoteArg(value)}` on `SecurityException`:
- **Airplane Mode**: `settings put global airplane_mode_on 1`
- **Mono Audio**: `settings put system master_mono 1`
- **Window Animation Scale**: `settings put global window_animation_scale 0.5`

### Permission Management (`pm grant`)
Grant sensitive permissions without a PC (also exposed via `ShizukuUtils.grantWriteSecureSettingsPermission()` and `grantBatteryStatsPermission()`):
- `pm grant com.sameerasw.essentials android.permission.WRITE_SECURE_SETTINGS`
- `pm grant com.sameerasw.essentials android.permission.BATTERY_STATS`

### Package Control (`pm disable/enable`)
Enable or disable apps/components (used for features like App Freezer):
- `pm disable-user --user 0 <package_name>`
- `pm enable <package_name>`

## 3. Reading Output (`runCommandWithOutput`)

To retrieve command output (e.g., checking if a service is running), use `ShellUtils.runCommandWithOutput`. It spawns a process via `newProcess`, enforces a 10-second watchdog timeout (`OUTPUT_TIMEOUT_MS`), caps output at 2,000,000 characters (`MAX_OUTPUT_CHARS`), and returns trimmed stdout or `null`.

```kotlin
fun isServiceActive(context: Context, serviceName: String): Boolean {
    val output = ShellUtils.runCommandWithOutput(context, "service check $serviceName")
    return output?.contains("Service $serviceName: found") == true
}
```

## 4. Implementation Tips

- **Background Execution**: `ShellUtils.runCommand` automatically offloads to a single-thread executor when called from the main thread, whereas `runCommandWithOutput` is synchronous and should be called from `Dispatchers.IO` or a background thread.
- **User Preference**: Expose `PrivilegedMode` selection in settings so users can choose Root, Shizuku, or Auto fallback ([Shizuku Integration](../../permissions/shizuku.md)).
- **Escape Arguments**: Use `ShellUtils.quoteArg(value)` when interpolating dynamic strings into shell commands to prevent injection.
- **Process Creation**: For streaming or custom process handling, use `ShellUtils.newProcess(context, command, featureName, notifyOnError)`.

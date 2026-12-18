# In-App Update System

A self-update mechanism supporting a primary JSON feed, GitHub Releases fallback, semantic version comparison, SHA-256 verification metadata, and an in-app download sheet.

## 1. Update Repository (`UpdateRepository`)

`UpdateRepository` handles update checks for both the main app and the companion Wear OS app (`checkForUpdates` and `checkForWearUpdate`).

### Resolution Order
1. **Stable channel (`!isPreReleaseCheckEnabled`)**: Checks `https://sameerasw.com/essentials-update.json` first (via `AutoUpdateManagerHelper` for the app, or the `"wear"` JSON object for Wear OS).
2. **Pre-release / Fallback**: Queries the GitHub Releases API:
   - **Stable**: `https://api.github.com/repos/{owner}/{repo}/releases/latest`
   - **Pre-release**: `https://api.github.com/repos/{owner}/{repo}/releases` (filters out drafts and picks the highest `AppVersion`).
3. **Asset & Metadata Extraction**:
   - Selects `app-release.apk` (or the first `.apk` asset) for `downloadUrl`.
   - Extracts `sha256` from the asset `digest` (`sha256:...`, 64 chars) or website JSON.
   - Compares versions using `AppVersion.isNewer(currentVersion, latestVersion)`.

```kotlin
@Keep
data class UpdateInfo(
    @SerializedName("versionName") val versionName: String,
    @SerializedName("releaseNotes") val releaseNotes: String,
    @SerializedName("downloadUrl") val downloadUrl: String,
    @SerializedName("releaseUrl") val releaseUrl: String = "",
    @SerializedName("isUpdateAvailable") val isUpdateAvailable: Boolean = false,
    @SerializedName("sha256") val sha256: String? = null,
)
```

## 2. Version Comparison (`AppVersion`)

`AppVersion` parses version strings (stripping any leading `v` and splitting pre-release tags after `-`) and implements `Comparable<AppVersion>` so pre-release builds sort below stable releases (e.g., `1.0.0-beta.1` < `1.0.0`):

```kotlin
data class AppVersion(
    val numbers: List<Int>,
    val preRelease: List<String>,
) : Comparable<AppVersion> {
    companion object {
        val alwaysOfferDownload: Boolean
            get() = BuildConfig.DEBUG || parse(BuildConfig.VERSION_NAME).preRelease.isNotEmpty()

        fun parse(value: String): AppVersion {
            val parts = value.trim().removePrefix("v").split("-", limit = 2)
            return AppVersion(
                numbers = parts[0].split(".").map { it.toIntOrNull() ?: 0 },
                preRelease = parts.getOrNull(1)?.split(".").orEmpty(),
            )
        }

        fun isNewer(current: String, latest: String): Boolean = parse(latest) > parse(current)
    }
}
```

## 3. Update Bottom Sheet (`UpdateBottomSheet`)

`UpdateBottomSheet` wraps `EssentialsBottomSheet` to display update status, release notes, and download progress:

```kotlin
@Composable
fun UpdateBottomSheet(
    updateInfo: UpdateInfo?,
    isChecking: Boolean,
    onDismissRequest: () -> Unit,
    footer: (@Composable () -> Unit)? = null,
)
```

### Key Features
- **Remote Markdown Notes**: If `updateInfo.releaseNotes` is an HTTP(S) URL (including GitHub release tag URLs), it fetches the Markdown body asynchronously on `Dispatchers.IO` and renders it with `SimpleMarkdown` inside a `RoundedCardContainer`.
- **Pre-release Warning**: Displays a warning card when `versionName` contains `beta`, `alpha`, `rc`, or `pre`.
- **In-App APK Download**: Uses `ApkDownload.start(context, updateInfo.downloadUrl, ...)` and `ApkDownload.cancel()` with `LinearWavyProgressIndicator`, plus an `OutlinedButton` to open `releaseUrl` on GitHub.

## 4. Background Checks & Debouncing

`MainViewModel.checkForUpdates(context: Context, manual: Boolean = false)` avoids redundant network calls:

- Skips if `isCheckingUpdate.value` is true, or if `!manual` and an update is already known (`isUpdateAvailable.value`).
- For automatic checks (`!manual`), requires `isAutoUpdateEnabled.value` and enforces a 15-minute (`900000` ms) cooldown against `lastUpdateCheckTime` (persisted via `SettingsRepository.KEY_LAST_UPDATE_CHECK_TIME`).
- When an update with a non-empty `downloadUrl` is found and `isUpdateNotificationEnabled.value` is enabled, posts a notification via `UpdateNotificationHelper.showUpdateNotification(...)`.

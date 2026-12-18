# Navigation Architecture (Navigation 3 & Two-Pane)

Essentials uses **Jetpack Navigation 3** (`NavDisplay`) hosted in `MainActivity` for all detail screens, paired with a `HorizontalPager` for top-level home tabs (see [Swipe Navigation](swipe-navigation.md)).

## 1. Routes & Back Stack (`AppRoute.kt`)

All in-app destinations implement the `AppRoute` sealed interface and are managed by `AppNavigationViewModel`:

| Route | Purpose |
| :--- | :--- |
| `AppRoute.Home` | Root `HorizontalPager` of user-configured home tabs. |
| `AppRoute.HomeTab(tab, expandPermissions, highlightSetting)` | Pops back to `Home`, switches to `tab` via `pendingTab` (or pushes `TabPage` if hidden from the toolbar), and optionally expands permissions or highlights a setting. |
| `AppRoute.TabPage(tab)` | Standalone detail page for a `DIYTabs` tab not currently pinned to the toolbar. |
| `AppRoute.FeatureSettings(featureId, highlightSetting)` | Feature configuration screen with optional setting highlight. |
| `AppRoute.PixelSearchbarSettings(highlightSetting)` | Pixel Searchbar settings screen. |
| `AppRoute.Wallpaper(tab, highlightSetting)` | Wallpaper screen (`"daily"`, `"live"`, or `"music"`). |
| `AppRoute.AutomationEditor(automationId, automationType)` | DIY automation editor. |
| `AppRoute.ModeEditor(modeId)` | Mode editor. |

`AppNavigationViewModel` holds:
- `backStack`: `mutableStateListOf<AppRoute>(AppRoute.Home)`.
- `lastNavWasPop`: tracks pop vs push so `UnderlayBlur` and `TwoPaneScene` know whether an entry is being revealed.
- `isTwoPane`: when `true`, `navigate()` trims the stack back to `Home` (or the `parentFeatureId` entry for nested `FeatureSettings`) before pushing, keeping list-detail depth consistent.

## 2. Destination Mapping & Biometric Guard (`Destinations.kt`)

`Destinations` is the single mapping layer between feature IDs, `DeepLinkTarget`s, and `AppRoute`s:

- **`featureRoute(featureId, highlightKey)`**: resolves inline child features (`!hasMoreSettings && parentFeatureId != null`) to their parent route with `highlightKey = featureId`, and maps special IDs (`"Pixel Searchbar"`, `"LiveWallpaper"`, `"Daily Wallpaper"`, `"App updates"`, `AppSettingsRegistry.FEATURE_KEY`) to their dedicated routes.
- **`route(target: DeepLinkTarget)`** & **`linkTarget(route: AppRoute)`**: bidirectional conversion for deep links and copy-link actions.
- **`openFeature(...)`** & **`openDeepLink(...)`**: checks `Feature.requiresAuth` on both the source and resolved destination feature and gates navigation with `BiometricSecurityHelper.runWithAuth(...)` when required.
- **`copyLink(...)`**: builds a link with `DeepLinks.build(...)` and copies it to the clipboard.

## 3. Adaptive Two-Pane Layout (`TwoPaneScene.kt`)

`TwoPaneSceneStrategy` adapts the `NavDisplay` for tablets and foldables:

- **`rememberPaneLayout()`**: returns `null` (single-pane) when `screenWidthDp < 600.dp` or when `ForceMobileLayoutState.enabled && !landscape`. Otherwise, it checks `currentWindowAdaptiveInfoV2().windowPosture.hingeList` for a vertical hinge (respecting `MIN_DETAIL_WIDTH = 280.dp` on each side) or splits 50/50 with `MIN_LIST_WIDTH = 360.dp`.
- **`TwoPaneScene`**: renders `AppRoute.Home` in the left pane (animating width from full width to `layout.leftWidth` when a detail route is present) and `DetailPane` on the right (`layout.rightWidth`), providing `LocalListPaneWidth` and `LocalPaneNavigation`.
- **`DetailPane`**: handles its own `PredictiveBackHandler` with elastic slide, scale, rounded corners, `UnderlayBlur`-style dimming/blur on `parentDetailEntry`, and `BottomBarHost.dismissProgress` updates.

## 4. Bottom Bar Hosting (`BottomBarHost.kt`)

Detail routes register their floating toolbar configuration via `ProvideBottomBar(route, BottomBarSpec(...))`:

- `BottomBarSpec` carries `title`, `isBeta`, `onBack`, optional `fabIconRes` / `fabAction` / `fabContentDescription`, `onHelpClick`, `search` (`BottomBarSearch`), `bottomBlurHeight`, and `hidden`.
- `BottomBarHost.dismissProgress` is driven by `UnderlayBlur` (single-pane) or `DetailPane` (two-pane) so the floating toolbar collapses its back pill smoothly during predictive back gestures.

## Transitions and Predictive Back

`AppNavTransitions` and `UnderlayBlur` coordinate single-pane `NavDisplay` animations:

- **`push()` / `pop()` / `paneFade()`**: `TwoPaneScene` transitions use `paneFade()` (`180 ms` crossfade); single-pane uses horizontal slide + fade/scale (`spring(dampingRatio = 0.9f, stiffness = 500f)`).
- **`predictivePop(swipeEdge)`**: supports both left and right edge swipes (`EDGE_RIGHT` flips direction). Combines `elasticSlide` (with a `BACK_THRESHOLD = 0.05f` boost), `gestureScale`, and `commitFade` (`releaseAware` preserves gesture progress after finger release via `TrackPredictiveBackRelease`).
- **`predictiveBackDecorator()`**: `NavEntryDecorator` that applies vertical elastic pull (`VERTICAL_MAX = 0.08f`) and `UNDERLAY_CORNER` (`32.dp`) clipping during transitions.
- **`UnderlayBlur`**: wraps each `NavEntry` and animates `BlurEffect` (up to `12.dp` on API 31+), `0.25f` black dim scrim on the underlying route, `32.dp` rounded corners on the dismissing route, and `BottomBarHost.dismissProgress`.

## Intent Interception

Detail `Activity` classes (`FeatureSettingsActivity`, `PixelSearchbarSettingsActivity`, `WallpaperActivity`, `SettingsActivity`, `YourAndroidActivity`, `AutomationEditorActivity`, `ModeEditorActivity`) are thin entry points that call `AppRoutes.redirectToMain(this)` so everything runs inside `MainActivity`'s `NavDisplay`:

1. **`MainActivity.startActivity`**: intercepts internal intents targeting those activities via `AppRoutes.fromIntent(intent)` and calls `navViewModel.navigate(route)` directly instead of launching a new activity.
2. **`DeepLinkActivity`** (`Theme.NoDisplay`, `noHistory = true`, `excludeFromRecents = true`): receives `essentials://` and web links, forwards `uri.toString()` as `DeepLinks.EXTRA_URI` to `MainActivity` (`NEW_TASK | CLEAR_TOP | SINGLE_TOP`), and finishes immediately.
3. **`MainActivity.onCreate` / `onNewIntent` / `onResume`**: `queueDeepLink(intent)` parses `DeepLinks.EXTRA_URI` into `pendingDeepLink`; `onResume` drains `pendingDeepLink` via `Destinations.openDeepLink(...)` (or opens `ConfigGalleryLoadSheet` for `DeepLinkTarget.Config`).

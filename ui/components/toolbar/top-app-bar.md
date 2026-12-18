# Reusable Top App Bar

Top app bar used by every screen: large flexible header (or small bar), optional back/search/settings/help/update actions, GitHub profile menu and beta label.

Source: `ui/components/ReusableTopAppBar.kt`

## Signature

```kotlin
@OptIn(ExperimentalMaterial3Api::class, ExperimentalMaterial3ExpressiveApi::class)
@Composable
fun ReusableTopAppBar(
    title: Any,                      // string resource id or String
    hasBack: Boolean = false,
    hasSearch: Boolean = true,
    hasSettings: Boolean = false,
    onBackClick: (() -> Unit)? = null,
    onSearchClick: (() -> Unit)? = null,
    onSettingsClick: (() -> Unit)? = null,
    onUpdateClick: (() -> Unit)? = null,
    onHelpClick: (() -> Unit)? = null,
    onGitHubClick: (() -> Unit)? = null,
    hasUpdateAvailable: Boolean = false,
    hasGitHub: Boolean = false,
    gitHubUser: GitHubUser? = null,
    hasHelp: Boolean = false,
    helpIconRes: Int = R.drawable.rounded_help_24,
    helpContentDescription: Int = R.string.action_help_guide,
    scrollBehavior: TopAppBarScrollBehavior? = null,
    subtitle: Any? = null,           // string resource id or String
    isBeta: Boolean = false,
    backIconRes: Int = R.drawable.rounded_arrow_back_24,
    isSmall: Boolean = false,
    containerColor: Color = MaterialTheme.colorScheme.surfaceContainer,
    onSignOutClick: (() -> Unit)? = null,
    hasHelpBadge: Boolean = false,
    actions: @Composable RowScope.() -> Unit = {},
)
```

## Behaviour

- `isSmall` selects `TopAppBar`; otherwise `LargeFlexibleTopAppBar` collapsing with `scrollBehavior`.
- `title` / `subtitle` accept a string resource id or a `String`; `isBeta` adds a beta label.
- With `gitHubUser`, the avatar opens a `SegmentedDropdownMenu` containing sign-out (`onSignOutClick`); without a user, `hasGitHub` shows a sign-in icon (`onGitHubClick`).
- `hasUpdateAvailable` shows an update action; `hasHelp` shows a help icon (optionally badged with `hasHelpBadge`).
- `actions` appends custom icons.
- All icon buttons use `HapticUtil`.

## Usage

```kotlin
ReusableTopAppBar(
    title = R.string.title_settings,
    hasBack = true,
    onBackClick = { navController.popBackStack() },
    scrollBehavior = scrollBehavior,
)
```

```kotlin
ReusableTopAppBar(
    title = R.string.app_name,
    hasSettings = true,
    onSettingsClick = onOpenSettings,
    hasUpdateAvailable = updateAvailable,
    onUpdateClick = onUpdate,
    gitHubUser = gitHubUser,
    onSignOutClick = onSignOut,
)
```

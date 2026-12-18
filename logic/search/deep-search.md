# Deep Search Pattern

A robust search implementation that indexes the entire application's features and sub-settings, allowing users to find specific options that are nested deep within menus.

## 1. Data Model

`SearchableItem` is a single result: display metadata plus the keys needed to navigate to it.

```kotlin
data class SearchableItem(
    val title: String,
    val description: String,
    val category: String,
    @DrawableRes val icon: Int? = null,
    val featureKey: String,                    // Feature id (or AppSettingsRegistry.FEATURE_KEY)
    val keywords: List<String> = emptyList(),
    val parentFeature: String? = null,
    val targetSettingHighlightKey: String? = null, // Row to scroll to and highlight
    val titleRes: Int? = null,
    val descriptionRes: Int? = null,
    val isBeta: Boolean = false,
    val isLegacy: Boolean = false,
    val isUnsupported: Boolean = false,
)
```

## 2. The Search Registry

Search never crawls the UI. `SearchRegistry` indexes in-memory registries:

1. **Features** from `FeatureRegistry.getFilteredFeatures(context, includeUnsupported, includeLegacy)`. Visibility honours device support, legacy flag and the parent feature chain. The feature itself is indexed, then each `feature.searchableSettings` entry (`SearchSetting` with `title`, `description`, `targetSettingHighlightKey`, optional `category` and `keywordRes` string-array).
2. **App settings** from `AppSettingsRegistry.ALL` (`AppSetting(key, title, iconRes, description?)`), indexed under `featureKey = AppSettingsRegistry.FEATURE_KEY`. Conditional rows (e.g. seasonal effects) are skipped when unavailable.
3. **Dynamic items** such as status bar icons from `StatusBarIconRegistry`, using the icon id as the highlight key.

```kotlin
object SearchRegistry {
    fun search(context: Context, query: String, includeUnsupportedFeatures: Boolean = false, includeLegacyFeatures: Boolean = true): List<SearchableItem> {
        val q = query.trim().lowercase()
        if (q.isEmpty()) return emptyList()
        val allItems = mutableListOf<SearchableItem>()
        // index features + searchableSettings, AppSettingsRegistry.ALL, dynamic registries
        return allItems
            .filter { it.title.lowercase().contains(q) ||
                it.description.lowercase().contains(q) ||
                it.category.lowercase().contains(q) ||
                it.keywords.any { k -> k.lowercase().contains(q) } }
            .sortedByDescending { it.title.lowercase().startsWith(q) }
    }
}
```

A convenience overload without flags reads them from `SettingsRepository` (`isEnableUnsupportedFeatures()`, `isShowLegacyFeatures()`). Unsupported items are included only when the user opts in, and carry `isUnsupported = true` so the UI can badge them.

Quick settings tiles have a separate matcher, `QSTileRegistry.searchTiles(context, query, includeUnsupported, isUseUsageStats)`, matching title, category and description. See [Quick Settings Tiles](../services/qs-tiles.md).

## 3. ViewModel Integration

The ViewModel maintains the search state and triggers the search logic.

```kotlin
class MainViewModel : ViewModel() {
    val searchQuery = mutableStateOf("")
    val searchResults = mutableStateOf<List<SearchableItem>>(emptyList())
    val isSearching = mutableStateOf(false)

    fun onSearchQueryChanged(query: String, context: Context) {
        searchQuery.value = query
        if (query.isBlank()) {
            searchResults.value = emptyList()
            return
        }

        isSearching.value = true
        searchResults.value = SearchRegistry.search(context, query)
        isSearching.value = false
    }
}
```

## 4. UI & Deep Linking

When a search result is clicked, the app navigates to the target feature activity and passes the `highlight_setting` key.

### Navigation Logic
```kotlin
onClick = { result ->
    val intent = Intent(context, FeatureSettingsActivity::class.java).apply {
        putExtra("feature", result.featureKey)
        putExtra("highlight_setting", result.targetSettingHighlightKey)
    }
    context.startActivity(intent)
}
```

### Highlighting in Destination
Inside the destination Activity/Composable:
1.  Read the `highlight_setting` extra.
2.  Find the corresponding list item.
3.  Scroll to it and apply a temporary highlight (e.g., a brief background pulse).

## 5. Benefits

- **Performance**: Instant filtering of hundreds of items since they are already in memory.
- **Discoverability**: Users can find nested settings like "Edge Lighting Colors" directly from the main screen.
- **Keywords**: Supports synonyms (e.g., searching "hide" finds "Status Bar Icon Visibility").

## 6. Related

Shareable links to features and settings use the same keys; see [Copy Link (Deep Links)](../../ui/components/menus/copy-link.md).

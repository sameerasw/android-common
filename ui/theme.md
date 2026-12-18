# Theming & Pitch Black Pattern

A flexible theming system based on **Material 3 Expressive**, supporting Dynamic Color (Monet) and a specialized "Pitch Black" mode for AMOLED displays.

<img width="320" height="209" alt="CleanShot-scrcpy-Sameera Pixel 7-20260507-4  31 04@2x Medium" src="https://github.com/user-attachments/assets/01aca0a5-9190-47e1-a44a-a999b339ad34" />

## 1. Material 3 Dynamic Color & Custom Seed

Source: `ui/theme/Theme.kt`, `ui/theme/AppColorOptions.kt`

`EssentialsTheme` resolves the base `ColorScheme` in the following order:
1. **Custom Seed (`dynamicColor && seed != 0`)**: Uses `com.materialkolor.dynamicColorScheme(seedColor = Color(seed), isDark = darkTheme, style = style)` with a persisted `PaletteStyle`.
2. **System Dynamic Color (`dynamicColor && Build.VERSION.SDK_INT >= Build.VERSION_CODES.S`)**: Uses `dynamicDarkColorScheme(context)` or `dynamicLightColorScheme(context)`.
3. **Static Fallback**: `DarkColorScheme` / `LightColorScheme`.

## 2. UI Design Modes (`EXPRESSIVE` / `ONE_UI`)

Source: `ui/theme/UiDesignState.kt`, `ui/theme/UiDesignColors.kt`

- `UiDesign` supports `AUTO` (resolves to `ONE_UI` on Samsung devices, `EXPRESSIVE` otherwise), `EXPRESSIVE`, and `ONE_UI`, exposed via `LocalUiDesign`.
- In `UiDesign.ONE_UI`, `asMonochromeSurfaces(darkTheme)` converts surface, outline, and on-surface tokens to grayscale luminance while preserving accent/primary colors.
- `UiDesignColors.kt` provides design-aware helpers (`cardListItemColors`, `accentColor`, `toolbarContainerColor`, `toolbarContentColor`, `toolbarSelectedContentColor`, `toolbarPillColor`, `fabContainerColor`, `fabContentColor`).
- `EssentialsTheme` also provides `LocalBlurEnabled` (respecting user preference, problematic-device checks, and power-save mode) and gates `LocalHapticFeedback` via `HapticUtil.gate(...)`.

## 3. Pitch Black (AMOLED) Implementation

When `darkTheme && pitchBlackTheme` is enabled, `asPitchBlack()` overrides core background and low-elevation container tokens to `Color.Black` (`#000000`) while keeping dynamic accent colors intact:

```kotlin
private fun ColorScheme.asPitchBlack(): ColorScheme =
    copy(
        background = Color.Black,
        surface = Color.Black,
        surfaceContainer = Color.Black,
        surfaceContainerLowest = Color.Black,
        surfaceContainerLow = Color.Black,
    )
```

## 4. Custom Typography

Source: `ui/theme/Type.kt`, `ui/theme/SystemFontState.kt`

The app uses **Google Sans Flex** (`GoogleSansFlexRounded` / `GoogleSansFlex`) with variable font axes (`ROND = 100f` and weight-specific `FontVariation.weight(...)` for `Normal`, `Medium`, `SemiBold`, `Bold`). When `SystemFontState.enabled` is true, `EssentialsTheme` falls back to `Typography.withFontFamily(FontFamily.Default)`.

```kotlin
@OptIn(ExperimentalTextApi::class)
val GoogleSansFlexRounded =
    FontFamily(
        Font(
            R.font.google_sans_flex,
            weight = FontWeight.Normal,
            variationSettings =
                FontVariation.Settings(
                    FontVariation.Setting("ROND", 100f),
                    FontVariation.weight(FontWeight.Normal.weight),
                ),
        ),
        // Medium, SemiBold, Bold...
    )
```

## 5. Component Shapes

Source: `ui/theme/Shapes.kt`, `ui/theme/SquircleShape.kt`

```kotlin
val Shapes =
    Shapes(
        small = RoundedCornerShape(12.dp),
        medium = RoundedCornerShape(16.dp),
        large = RoundedCornerShape(20.dp),
    )
```

`SquircleShape(exponent = 4f)` and `OneUiSquircle = SquircleShape(exponent = 3f)` provide superellipse squircle outlines for One UI style icons.

## 6. Implementation Tips

- **Surface Tints**: In Pitch Black mode, ensure that `surfaceTint` is still applied or handled carefully, as Material 3 normally uses elevation-based tinting which can look "gray" on black backgrounds.
- **Contrast Ratios**: When overriding background to black, verify that `onBackground` and `onSurface` colors (usually from the dynamic scheme) still provide sufficient contrast.
- **Status Bar**: Always update the `SystemUiController` (or `WindowInsetsController`) to ensure the status bar icons are visible against the pitch black background.

# In-App Translations

Strings are translated by the community, directly from the UI, and the source of truth stays in Android resources.

## 1. Resource Setup
- Source: `app/src/main/res/values/strings.xml`. Locales: `values-<code>/strings.xml`.
- Crowdin (`crowdin.yml`) syncs `values/strings.xml` ↔ `values-%android_code%/strings.xml`, ignoring `values-v24` and `values-night`.
- No hardcoded UI text, and no duplicate keys. Add the English string only; translations come from contributors.
- Escape `'` and `%`, and keep format specifiers (`%1$s`, `%1$d`) identical to the source.

## 2. Validation Scripts (`scripts/`)
- `validate_strings.py [--fix]`: XML syntax, duplicate keys, unescaped `'` / `%`, format specifier mismatches against the source, invalid escapes, and extra translations (lint `ExtraTranslation`).
- `fix_translations.py`: one-off fixer for known specifier issues.
- `resolve_strings_conflict.py`, `merge_translation_prs.sh`: merge helpers for translation PRs.

## 3. Translation Mode
`TranslationManager` (singleton) holds the state:

| State | Purpose |
| --- | --- |
| `isTranslationModeEnabled` | Enables long-press translating |
| `session` | Pending `TranslationEdit(key, locale, originalValue, newValue)` list |
| `liveOverrides` | Edits applied to the UI immediately for preview |
| `activeTargetKey` / `activeTargetText` | String currently being edited |

`isTranslatableKey` excludes keys such as `app_name`. `resolveKey` maps displayed text back to its resource key (exact, case-insensitive, then format-pattern match).

## 4. Components
- **`TranslatableText(stringResId, formatArgs, ...)`**: drop-in `Text` replacement. In translation mode, long-press shows `TranslationLongPressMenu` (translate in current locale / view all locales) and a focus outline. Outside translation mode it renders a plain `Text`.
- **`TranslatableCardContainer`** and **`TranslationMenuItems`**: add translate entries to card long-press menus, alongside [Copy link](copy-link.md).
- **`TranslationBottomSheet`**: edit a key per locale, with all existing translations from `StringLoader`.
- **`TranslationSessionSheet`**: review pending edits, then submit.
- **`TranslationWarningBottomSheet`**: shown when validation flags a problem.

Use `TranslatableText` instead of `Text(stringResource(...))` for any string that should be community-translatable:

```kotlin
TranslatableText(R.string.action_copy_link)
```

## 5. Validation
`TranslationValidator.validate(sourceText, translatedText)` returns warnings and a `hasCrashRisk` flag. It checks:
- missing placeholders,
- extra positional indices (crash: `MissingFormatArgumentException`),
- non-ASCII characters inside specifiers (e.g. Cyrillic `ф`),
- comma in specifiers (`%1,1f`).

Crash-risk edits require explicit confirmation.

## 6. Submission
The session is serialized with `toJsonPayload()` (`key`, `locale`, `value`, `original`) and posted as a GitHub Discussion comment through `GitHubRepository.addDiscussionComment`, using the user's signed-in GitHub token. Maintainers then fold it into `strings.xml` / Crowdin.

## 7. Notes
- `StringLoader` reads all locale dirs and caches them; call `clearCache()` after changes.
- Language switching for the user is covered in [Language Switching](../../../logic/utils/languages.md).

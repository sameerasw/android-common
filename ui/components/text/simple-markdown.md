# Simple Markdown

Lightweight Compose Markdown renderer for release notes, guides, and descriptions.

Source: `ui/components/text/SimpleMarkdown.kt`

## Signature

```kotlin
@Composable
fun SimpleMarkdown(
    content: String,
    modifier: Modifier = Modifier,
    textAlign: TextAlign = TextAlign.Start,
)
```

## Behaviour

- Parses `content` into blocks (`remember(content)`), supporting headings, paragraphs, lists, code/links, and inline images (with Coil `SubcomposeAsyncImage` and pinch-to-zoom/pan gestures).
- Uses Material 3 typography and color tokens.

## Usage

```kotlin
SimpleMarkdown(
    content = releaseNotes,
    modifier = Modifier.fillMaxWidth(),
)
```

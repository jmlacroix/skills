---
name: markdown
description: Re-output the previous response as raw, copy-pasteable markdown
disable-model-invocation: true
---

# Raw Markdown Output

When this skill is invoked, re-output your **most recent response** (or the referenced content) as raw markdown source that the user can copy and paste directly into any markdown editor.

## Core Behavior

1. **Reproduce the same content** — do not summarize, rewrite, or add anything. Output the exact same information from your previous response.
2. **Wrap everything in a single fenced code block** — use a top-level ` ```markdown ` / ` ``` ` fence so nothing gets rendered. This is the only way to guarantee the user sees raw syntax.
3. **Use proper markdown syntax inside the fence** — the content must be valid markdown using both Basic and Extended Syntax (see supported elements below).
4. **No extra commentary** — do not add introductory text, explanations, or follow-up remarks outside the code fence. Output only the fenced code block.
5. **After this output, revert to normal behavior** — subsequent messages should use your usual well-formatted response style.

## Supported Markdown Elements

Use whichever elements are appropriate to faithfully represent the original content:

### Basic Syntax
- Headings (`#`, `##`, `###`, etc.)
- Bold (`**text**`), Italic (`*text*`)
- Blockquotes (`>`)
- Ordered lists (`1.`, `2.`, …) and Unordered lists (`-`)
- Inline code (`` `code` ``)
- Horizontal rules (`---`)
- Links (`[text](url)`)
- Images (`![alt](url)`)

### Extended Syntax
- Tables (with pipe separators, header row, separator row, alignment colons)
- Fenced code blocks (with language identifier when applicable)
- Footnotes (`[^1]` / `[^1]: …`)
- Heading IDs (`{#custom-id}`)
- Definition lists (`term` / `: definition`)
- Strikethrough (`~~text~~`)
- Task lists (`- [x]` / `- [ ]`)
- Highlight (`==text==`)
- Subscript (`H~2~O`) and Superscript (`X^2^`)

## Table Formatting Rules

When the content includes tables:
- Use `|` pipe separators
- Include a header row and a separator row (`---`)
- Align columns visually by padding cells with spaces
- Right-align numbers (`---:`), left-align text (`:---` or `---`), center where appropriate (`:---:`)

## Options

- **`copy`** — When the first argument is `copy`, copy the raw markdown to the system clipboard instead of outputting it. Do not output the fenced code block — only confirm to the user that the markdown has been copied. Use the appropriate clipboard command for the platform:
  - **macOS**: `pbcopy`
  - **Linux**: `xclip -selection clipboard` (or `xsel --clipboard` if xclip is unavailable)
  - **Windows**: `clip.exe`

## Usage

- `/markdown` — convert your last response to raw markdown
- `/markdown copy` — copy the raw markdown to the clipboard
- `/markdown that stats table you just shared` — convert a specific earlier output
- `/markdown copy that stats table you just shared` — copy a specific earlier output to clipboard

## Example

If your previous response rendered a heading, a paragraph, and a table, the skill output would be:

````
```markdown
## Monthly Stats

Here are the numbers for Q1.

| Month    | Revenue | Growth |
| :------- | ------: | -----: |
| January  |  $1200  |    12% |
| February |  $1450  |    21% |
| March    |  $1380  |    -5% |
```
````

# /markdown

Re-output any response as raw, copy-pasteable markdown.

AI agents render markdown in the terminal, which means headings, tables, and code blocks are displayed as formatted text. When you need the actual markdown source — to paste into a document, README, or editor — this skill gives it to you.

## Usage

```
/markdown                                        # convert last response to raw markdown
/markdown copy                                   # copy raw markdown to clipboard
/markdown that stats table you just shared       # convert a specific earlier output
/markdown copy that explanation about closures    # copy a specific output to clipboard
```

### `copy` option

When the first argument is `copy`, the markdown is sent to the system clipboard instead of being printed. Works cross-platform:

| Platform | Command used                  |
| :------- | :---------------------------- |
| macOS    | `pbcopy`                      |
| Linux    | `xclip -selection clipboard`  |
| Windows  | `clip.exe`                    |

## How it works

The skill is prompt-only (`disable-model-invocation: true`) — it instructs the agent to reproduce its previous response wrapped in a fenced code block so the raw markdown syntax is visible and copyable.

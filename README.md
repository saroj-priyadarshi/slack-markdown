# Slackdown — Markdown to Slack Formatter

A single-file browser app that converts Markdown into Slack-ready `mrkdwn` format. No server, no install, no dependencies — just open `index.html` and go.

**Live app:** https://kar-auto.github.io/slack-markdown/

---

## Usage

### Open locally

```bash
open index.html   # macOS
```

Or drag `index.html` into any browser tab.

### Write or paste Markdown on the left → get Slack mrkdwn on the right

The output updates live as you type.

---

## Input methods

| Method | How |
|---|---|
| **Type** | Write directly in the left panel |
| **Paste** | Click **Paste** or use `Ctrl/Cmd+V` in the textarea |
| **Upload** | Click **Upload** and pick any `.md` or `.txt` file |
| **Drag & drop** | Drag a `.md` or `.txt` file onto the left textarea |

---

## Conversion reference

| Markdown | Slack mrkdwn |
|---|---|
| `**bold**` | `*bold*` |
| `_italic_` or `*italic*` | `_italic_` |
| `~~strikethrough~~` | `~strikethrough~` |
| `[link text](url)` | `<url\|link text>` |
| `` `inline code` `` | `` `inline code` `` |
| ` ```code block``` ` | ` ```code block``` ` |
| `# Heading` | `*Heading*` |
| `- item` or `* item` | `• item` |
| `1. item` | `1. item` |
| `> blockquote` | `> blockquote` |
| `---` | blank line |

---

## Buttons

| Button | Action |
|---|---|
| **Paste** | Paste clipboard content into the input |
| **Upload** | Open file picker (`.md` / `.txt`) |
| **Example** | Load a sample document to see conversions |
| **Clear** | Empty the input |
| **Copy** | Copy the mrkdwn output to clipboard (`Cmd+Enter` / `Ctrl+Enter`) |

---

## Output tabs

- **mrkdwn** — the raw Slack-formatted text, ready to paste into any Slack message box
- **Preview** — a Slack-style rendered preview of how the message will look

---

## Hosting

The app is a single `index.html` file with no external dependencies. It can be hosted anywhere static files are served:

- **GitHub Pages** (this repo) — free, no config needed
- **Netlify / Vercel** — drag-and-drop the file
- **Locally** — just open the file in a browser

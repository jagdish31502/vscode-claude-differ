# vscode-claude-differ

> Inline diff review for Claude Code edits — Accept or Decline changes directly inside your file, just like Cursor.

![VS Code](https://img.shields.io/badge/VS%20Code-^1.80.0-blue?logo=visualstudiocode)
![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue?logo=typescript)
![License](https://img.shields.io/badge/license-MIT-green)

---

## The Problem

When Claude Code edits your files, the changes are applied directly to disk. You can see what Claude *said* it did in the chat — but inside the file itself, you have no idea what exactly got added, deleted, or modified without reading every line manually.

When Claude makes a mistake, finding it is slow and frustrating.

## The Solution

**vscode-claude-differ** watches your workspace and intercepts Claude Code's file edits. The moment Claude writes to a file, the extension highlights exactly what changed — inline, in the same file — and gives you a one-click Accept or Decline.

---

## Features

- 🟢 **Green highlights** for added lines
- 🔴 **Red ghost text** for deleted lines — shown right where they were removed
- ✅ **Accept** — keeps Claude's changes, clears highlights
- ❌ **Decline** — restores your original file instantly
- 📊 **Status bar** — shows count of pending Claude changes
- 👁️ **Split diff view** — optional two-panel view if you want it
- ⚡ **Zero config** — works out of the box with Claude Code

---

## Demo

> _Add a GIF or screenshot here showing inline red/green highlights with Accept/Decline buttons_

---

## Installation

### Option 1 — Install from VSIX (recommended for now)

1. Download `claude-differ-1.1.0.vsix` from the [Releases](../../releases) page
2. Open VS Code
3. Press `Ctrl+Shift+P` → **Extensions: Install from VSIX**
4. Select the downloaded file
5. Reload VS Code when prompted

### Option 2 — Build from source

```bash
git clone https://github.com/YOUR_USERNAME/vscode-claude-differ.git
cd vscode-claude-differ
npm install
npm run compile
npx vsce package --no-dependencies --allow-missing-repository
```

Then install the generated `.vsix` file using Option 1.

---

## How It Works

```
VS Code opens
    ↓
Extension snapshots all open files into memory
    ↓
FileSystemWatcher monitors your entire workspace
    ↓
Claude Code runs in terminal → writes file.ts to disk
    ↓
OS fires onDidChange → extension wakes up
    ↓
Checks: file changed externally (not by user typing)? → Claude edit detected
    ↓
Runs LCS diff algorithm (same as git diff) on old vs new content
    ↓
Opens file in editor
  → Green background on added lines
  → Red ghost text injected where lines were deleted
  → Accept / Decline buttons appear in status bar + editor title bar
    ↓
Accept → file stays as-is, decorations clear, snapshot updates
Decline → original content restored to disk, editor reverts, decorations clear
```

---

## Usage

Once installed, just use Claude Code normally. When Claude edits a file:

1. The file opens automatically with inline highlights
2. Review the red (deleted) and green (added) lines
3. Click **✅ Accept** or **❌ Decline** in the status bar at the bottom

### Commands

Open the Command Palette (`Ctrl+Shift+P`) and search "Claude Differ":

| Command | Description |
|---|---|
| `Claude Differ: Accept Change` | Accept Claude's edit for the current file |
| `Claude Differ: Decline Change` | Decline and restore the original file |
| `Claude Differ: Accept All Changes` | Accept all pending edits across all files |
| `Claude Differ: Decline All Changes` | Decline all pending edits |
| `Claude Differ: Open Split Diff View` | Open traditional two-panel diff for current file |
| `Claude Differ: Show Pending Changes` | List all files with pending Claude edits |

---

## Settings

Search "Claude Differ" in VS Code Settings (`Ctrl+,`):

| Setting | Default | Description |
|---|---|---|
| `claudeDiffer.enabled` | `true` | Enable or disable the extension |
| `claudeDiffer.autoOpenDiff` | `true` | Auto-open file when Claude edits it |
| `claudeDiffer.watchedExtensions` | `.js .ts .py ...` | File types to watch |

---

## CLAUDE.md Tip

Add this to your project's `CLAUDE.md` so Claude knows you're reviewing changes:

```markdown
## Change Policy
I am using the Claude Differ VS Code extension which shows me inline diffs.
- Edit files directly — the extension will intercept and show diffs
- Do not ask for confirmation before editing files
```

---

## Contributing

PRs and issues are welcome. If you hit a bug or want a feature, open an issue and describe your setup (OS, VS Code version, Claude Code version).

---

## License

MIT

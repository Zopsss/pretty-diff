# pretty diff

View a git diff in your browser, laid out like the "Files changed" tab of a GitHub pull request.

It is a single Python file with no dependencies. The page is served from `127.0.0.1` at a private URL,
and nothing leaves your machine.

## Install

```bash
git clone https://github.com/Zopsss/pretty-diff.git
ln -s "$PWD/pretty-diff/pdiff" ~/.local/bin/pdiff
```

You need Python 3, git and a recent browser. Tested on Linux with Python 3.12 and git 2.43.

To have the lines you select highlighted in VS Code, and not just opened at the first one, install the small extension
that comes with the script:

```bash
pdiff --install-vscode
```

VS Code asks for permission the first time. Tick "Do not ask me again for this extension".

## Usage

| Command | Shows |
|---|---|
| `pdiff` | Uncommitted changes (staged, unstaged and untracked) |
| `pdiff main` | What a PR of the current branch into `main` would show |
| `pdiff main --all` | The same plus uncommitted changes: all your work since `main` |
| `pdiff main my-branch` | The same, for another branch |
| `pdiff v1..v2` | Two revisions compared directly, without a merge base |
| `pdiff --staged` | Staged changes only |
| `pdiff -c HEAD~2` | A single commit |
| `pdiff main -- src/` | Any of the above, limited to some paths |

Reload the page to refresh the diff. Press Ctrl+C in the terminal to stop. See `pdiff --help` for all options.

## Features

- Unified and split views, with syntax highlighting and changed words marked
- File tree with a filter (press `t`)
- "Viewed" checkboxes, remembered between runs and reset when the file changes
- Expandable context around each change
- "Open in VS Code" button on each file, which jumps to the first change (needs the `code` command)
- Line selection: click or drag on the line numbers, or shift+click to extend, then right-click to open those
  lines in VS Code. Esc clears the selection.
- "Hide whitespace" option
- Before/after view for images
- Light and dark themes

Layout choices and viewed files are stored in `~/.local/state/pretty-diff/state.json`.

## Limits

- Comparing against a base branch only includes commits, like a real PR. Add `--all` to include uncommitted work.
- It is a viewer: there are no review comments.
- Syntax highlighting is regex-based, so unusual code may be coloured slightly wrong.

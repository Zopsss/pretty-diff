<h1 align="center">Giff</h1>

<p align="center"><b>A git-diff(1) that thinks it's a pull request.</b></p>

<p align="center">
  <a href="#installation">Installation</a> •
  <a href="#usage">Usage</a> •
  <a href="#vs-code">VS Code</a> •
  <a href="#how-it-works">How it works</a> •
  <a href="#limitations">Limitations</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/dark.png">
  <img alt="Giff showing a branch in split view, with a file tree on the left" src="assets/light.png">
</picture>

Giff opens your git diff in the browser, laid out like GitHub's "Files changed" tab. Review your work the way your
reviewers will see it, before you push anything.

```bash
giff main
```

Git + Diff = Giff. Hard G, like in git.

## Features

- **Split and unified views**, with syntax highlighting and the changed words marked
- **File tree** with a filter: press <kbd>t</kbd> to jump to it
- **Viewed checkboxes**, remembered between runs and reset when the file changes
- **Expandable context** around every change
- **Everything since `main`**: commits and uncommitted work in a single diff, with `--all`
- **VS Code integration**: open a file at its first change, or pick lines and open them highlighted
- **Hide whitespace**, before/after **images**, and light and dark **themes**
- **One Python file, no dependencies**, and your code never leaves your machine

## Installation

```bash
git clone https://github.com/Zopsss/giff.git
mkdir -p ~/.local/bin
ln -s "$PWD/giff/giff" ~/.local/bin/giff
```

Run this from the folder you want to keep Giff in: the command is a link to the script, so `git pull` is all it takes to
update. If your shell can't find `giff`, add `~/.local/bin` to your `PATH`.

You need Python 3.8 or newer, git, and a recent browser. Giff is developed and tested on Linux with Python 3.12.

## Usage

Run it inside any git repository:

```bash
giff                        # uncommitted changes: staged, unstaged and untracked
giff main                   # what a pull request into main would show
giff main --all             # the same, plus your uncommitted changes
giff main my-branch         # a pull request from another branch
giff v1.0..v2.0             # two revisions, compared directly
giff --staged               # only what is staged
giff -c HEAD~2              # a single commit
giff main -- src/ docs/     # any of the above, limited to some paths
```

Your browser opens by itself. Reload the page to refresh the diff, and press <kbd>Ctrl</kbd>+<kbd>C</kbd> in the terminal
to stop. `giff --help` lists every option.

> [!TIP]
> Compare with `origin/main` rather than `main` if your local copy might be behind. Otherwise, commits that are already
> merged can show up as yours.

### In the page

| To | Do this |
|---|---|
| Filter files | Press <kbd>t</kbd> |
| Select lines | Click or drag on the line numbers, <kbd>Shift</kbd>+click to extend |
| Open the selected lines in VS Code | Right-click the selection |
| Clear the selection | Press <kbd>Esc</kbd> |

## VS Code

The button in each file's header opens that file at its first change. It works as soon as the `code` command is on your
`PATH`. VSCodium's `codium` is used if `code` is not there.

VS Code's command line can jump to a line, but not highlight several. To have the lines you select highlighted too,
install the tiny extension that ships inside Giff:

```bash
giff --install-vscode
```

VS Code asks for permission the first time. Tick "Do not ask me again for this extension", then click **Open**.

## How it works

Giff runs `git diff`, then serves the result from a small web server inside the script. The server only listens on
`127.0.0.1` and only answers at the private URL printed in your terminal. It makes no network requests and never changes
your repository.

Your layout choices and viewed files are kept in `~/.local/state/giff/state.json`.

## Limitations

- It is a viewer: there are no comments or approvals.
- Syntax highlighting is done with regular expressions, so unusual code may be coloured slightly wrong.
- Very large diffs, of thousands of files, take a few seconds to open.

## Contributing

Bug reports and pull requests are welcome. There is nothing to build: everything, including the page itself, is in the
[`giff`](giff) script. Edit it, then run `./giff` in a repository with some changes.

## License

Giff is released under the [MIT License](LICENSE).

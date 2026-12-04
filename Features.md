# Features

Git Light covers the local Git workflow: inspect history, manage refs, stage and commit, run remote operations — all through your own `git` binary.

## Repository handling

- Open an existing folder, clone a URL, or `git init` a new repository
- Folder discovery: open a subfolder and it resolves to the repo root; scan a parent folder to find nested repositories
- Recent repositories on the startup screen
- Multi-repo tabs with aliases, close others, reopen closed, and tab cycling
- Per-tab snapshot cache for fast switching, with a loading skeleton on cold switches
- Repo watcher: external edits trigger a scoped refresh automatically

## History and graph

- Commit graph with lanes, refs, search and keyboard navigation
- Virtualized graph for large histories
- Commit and file search (`Cmd/Ctrl+Shift+F`)
- Blame view and file history side panel
- Diff viewer with unified/split modes, syntax highlighting, and image diffs with zoom/pan/lightbox

## Branches and refs

- Branch sidebar with favorites, tags, stashes and worktrees
- Grouping, bulk folder delete, and drag-and-drop merge/rebase between branches
- Checkout, create, rename, delete, compare and integrate
- Open a repository in your external terminal

## Working tree and commits

- Hunk-level staging and unstaging
- Conflict editor with conflict markers and a dedicated operation panel during merge/rebase/cherry-pick/revert
- Commit message box with amend and sign-off
- GPG-signed commits through your existing Git configuration
- Diff viewer with per-hunk stage/discard, plus blame and file history

## Operations

- Merge, rebase, interactive rebase, cherry-pick, revert, bisect
- Fetch, pull, push and sync, including force-push with lease
- Stash create/apply/pop/drop
- Undo and redo backed by a Rust-side journal and reflog policy
- Cancellable long-running commands with progress in the status bar
- Git output log for every executed command

## Interface

- Command palette (`Cmd/Ctrl+K`) with searchable Git actions
- Custom, remappable keyboard shortcuts with conflict detection
- Built-in light and dark palettes, plus a custom palette with user-picked colors
- Adjustable font size, Basic/Advanced UI mode
- Resizable panes, collapsible sidebar, auto-refresh and auto-fetch
- Embedded terminal panel at the repo root (`Cmd/Ctrl+J`)
- Native app menu: About, Check for Updates, Help

## Platform and integrations

- LFS support
- Open on GitHub from parsed remotes
- GitHub commit-author avatars (public repositories, no OAuth)
- Auto-update check against GitHub Releases
- Interface in English, Portuguese (Brazil), Simplified Chinese, Spanish, French, German, Japanese, Italian, Korean, Russian, Turkish, Polish, Dutch, Indonesian and Vietnamese

## What Git Light is not

No hosting sign-in, no pull-request UI, no CI dashboard, no built-in editor, no AI features. See [[Out of Scope]].

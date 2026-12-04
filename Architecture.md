# Architecture

Git Light is a Tauri 2 desktop app with a Vue 3 renderer. The UI depends on a `GitService` interface; the renderer never talks to Git directly — it invokes typed Tauri commands backed by a Rust Git layer.

## Stack

| Layer | Technology |
|-------|------------|
| Shell | Tauri 2.12 (Rust backend + native window) |
| UI | Vue 3.5, Pinia 3, Tailwind v4, reka-ui |
| Build | Vite 7 + `tauri-cli` 2.12, TypeScript 6 |
| Git | Native `git` CLI spawned by Rust (`tokio::process`, argv arrays only) |
| Terminal | System terminal (external, via `git_open_terminal_external`) |
| File watch | `notify` crate → debounced `git:changed` events → scoped snapshot refresh |
| i18n | `vue-i18n` 11 (Composition API), JSON catalogs per feature domain |

## Process model

```
┌─────────────────────────────────────────────────────────────┐
│  Renderer (Vue)                                              │
│  features/ → stores/repository + repoDiff → lib/tauri/       │
│  tauriGitService                                             │
└───────────────────────────┬─────────────────────────────────┘
                            │ tauri::invoke (typed commands)
┌───────────────────────────▼─────────────────────────────────┐
│  Rust backend (src-tauri/)                                   │
│  main.rs commands → git.rs / log.rs / refs.rs / diff.rs /     │
│    actions.rs / watcher.rs / image.rs / repos.rs              │
│              → snapshot builder + parsers                     │
│              → tauri-plugin-dialog / opener / os              │
└─────────────────────────────────────────────────────────────┘
```

## Shared contracts

`shared/app/`:

| Module | Purpose |
|--------|---------|
| `metadata.ts` | App name, version, homepage, repository URL (from `package.json`) |
| `credits.ts` | App links, third-party attribution, About panel content |

`shared/git/`:

| Module | Purpose |
|--------|---------|
| `models.ts` | Wire types (ISO date strings, serializable snapshots) |
| `actions.ts` | `GitActionKind` + `GitAction` — single source of truth |
| `errors.ts` | `GitError` code taxonomy + serialized payloads |
| `refLabel.ts` | Branch/tag/ref display labels shared by renderer and parsers |
| `avatar.ts` | Avatar URL helpers and initials |
| `githubAuthors.ts` | Parse commit payloads into email → GitHub login maps |
| `md5.ts` | MD5 hex digest for Gravatar URLs |
| `rebase.ts` | Interactive rebase entry types and sequence helpers |
| `undoPolicy.ts` | Reflog-based undo/redo eligibility |
| `destructive.ts` | Shared destructive-action set |
| `snapshotScopes.ts` | Snapshot refresh scopes per action |
| `credentialHints.ts` | Recovery hints for auth/network errors |
| `githubUrl.ts` | Parse remotes and build GitHub browse URLs |

`shared/diff/`: `buildPatch.ts` (unified patches for hunk staging) and `guessLanguage.ts` (highlight.js language id).

## Renderer layers

- `src/lib/git/GitService.ts` — the interface the store depends on.
- `src/lib/tauri/tauriGitService.ts` — production implementation via `@tauri-apps/api` `invoke`.
- `src/lib/tauri/invoke.ts` — typed command wrappers (injectable invoker/listener).
- `src/lib/tauri/backendGate.ts` — holds repo-scoped commands until an in-flight `git_activate_repo` settles.
- `src/lib/tauri/commands.ts` — health/version/recents/open/clone/init/discover wrappers.
- `src/lib/tauri/appBridge.ts`, `appMenu.ts`, `updater.ts`, `favorites.ts` — opener, native menu, update check, pinned branches.
- `src/lib/keybindings.ts` — shortcut registry (`COMMAND_IDS`), defaults, conflict detection, persistence.
- `src/lib/avatarCache.ts`, `githubAvatarSync.ts` — avatar lookup cache and daily per-repo GitHub scan.
- `src/lib/themes.ts`, `applyTheme.ts` — theme catalog and CSS variable application.
- `src/lib/MockGitService.ts` — generated data for `VITE_USE_MOCK=true`.

`src/lib/backend.ts` (`isTauri()`) selects the Tauri service or the mock.

## Rust backend

| File | Role |
|------|------|
| `main.rs` | Tauri builder, `#[tauri::command]` handlers, plugins, update-check release flow |
| `repos.rs` | Clone/init validation, folder discovery |
| `git.rs` | Snapshot builder, repo validation, recents + favorites |
| `log.rs` | Commit log fetch/parse, author registry, avatar URLs |
| `refs.rs` | Branches/tags/stashes/worktrees/remotes/status parsers |
| `diff.rs` | Diff/commit files/search, conflict markers, rebase commits |
| `image.rs` | Binary image previews (size cap, data-URL sides for old/new) |
| `actions.rs` | Action router (`git_execute_action`), journal (undo/redo), cancellable runner, rebase editor bundle |
| `watcher.rs` | `notify` watcher → debounced scoped `git:changed` events |

## Stores

| Store | Role |
|-------|------|
| `repository` | Repo lifecycle, commits, branches, actions, commit box |
| `repoDiff` | Selected file, diff/conflict loading, commit/compare file lists |
| `selection` | Selected/hovered commit, shift-compare range |
| `branchDrag` | Branch drag-and-drop state and integrate dialog payload |
| `ui` | Layout prefs, graph columns, sidebar sections, theme |
| `interactiveRebase` | Interactive rebase dialog state |
| `prompt` / `toast` | Modal and toast UI |
| `repoTabs` | Open tabs, active tab, persistence, reopen closed, cycle |
| `repoTabCache` | Per-tab snapshot cache for fast switching |
| `gitOutput` | Per-repo command log + drawer state |

`repository` composes `src/stores/repo/`: `lifecycle`, `gitActions`, `commitBox`, `getters`, `graphLayout`, `refreshScheduler`, `diffReloadScheduler`, `tabPreload`, `actionHelpers`.

## Data flow

1. Open repo → `git_open_repo` → `resolve_repo_info` → `git::build_snapshot_with_info()` → full snapshot over `invoke`.
2. `wireAdapter` revives dates; the store runs `computeGraphLayout`.
3. Switching to a cached tab paints `repoTabCache` synchronously, calls `git_activate_repo` in the background; `backendGate` holds repo commands until it settles while inactive tabs are warmed with `git_preload_repo`.
4. Mutations dispatch a `GitAction` → Tauri command → git CLI → scoped `refreshSnapshot`.
5. External edits hit the watcher → same refresh path.
6. Undo/redo uses the Rust-side journal (checkpoint before each journalable action), with reset/checkout restore per `undoPolicy`.

## Persistence

| Key | Storage |
|-----|---------|
| `git-light:preferences` | localStorage — panel sizes, collapsed state, theme, graph/sidebar prefs, open tabs |
| `recent-repos` | App data `recent-repos.json` |
| `branch-favorites` | App data `favorites.json` |
| `git-light:update-snooze` | localStorage — skipped update version |

## Testing

- Frontend: `*.test.ts` next to code under `src/` and `shared/` (graph layout, diff helpers, Tauri bridges, shared contracts, stores).
- Rust: `#[cfg(test)]` modules (log/refs/diff parsers, journal policy, runner, live integration tests against temp repos).
- Run `npm run test` and `cargo test --manifest-path src-tauri/Cargo.toml`.

## Extension points

- **New Git operation:** add a kind in `shared/git/actions.ts`, route it in `src-tauri/src/actions.rs`, wire the UI.
- **New snapshot field:** extend the wire model + Rust parser + `wireAdapter` + store state.
- **Replace the CLI backend:** implement `GitService` without touching Vue features.

## Security notes

- The renderer has no Node access; Git runs only in Rust via argv arrays (no shell interpolation).
- The frontend allowlist lives in `src-tauri/capabilities/default.json`.
- Paths passed to Git are validated (`assertPathInsideRepo` in TypeScript, `validate_repo` in Rust).

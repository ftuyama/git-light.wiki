# Development

## Requirements

- Node.js 20+
- Rust stable via `rustup`, with `cargo`
- Git installed on your `PATH`

## Build from source

```bash
git clone https://github.com/ftuyama/git-light.git
cd git-light
npm install
npm run dev
```

`npm run dev` runs `tauri dev` (Vite on `:1420` plus a native window).

## UI-only mock mode

Run the generated AwesomeShop mock data without the Tauri backend:

```bash
VITE_USE_MOCK=true npm run dev
```

This is how the screenshots in the README and website are produced.

## Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Tauri dev window + Vite dev server |
| `npm run dev:tauri` | Vite only in Tauri mode (no native window) |
| `npm run build` | Frontend-only production build (`dist/`) |
| `npm run build:tauri` | Frontend build used by Tauri |
| `npm run dist:tauri` | Full Tauri bundle (`tauri build`) |
| `npm run icons` | Regenerate `src-tauri/icons/` from `docs/icon.svg` |
| `npm run preview` | Preview the production build |
| `npm run site` | Serve the generated website (`docs/`) at `localhost:4173` |
| `npm run site:build` | Render `site/` into `docs/` for every locale |
| `npm run site:check` | Fail when the generated site or locale catalogs are stale |
| `npm run typecheck` | TypeScript check (`vue-tsc --noEmit`) |
| `npm run i18n:audit` | Fail when hardcoded UI strings increase |
| `npm run test` | Unit tests (vitest) |
| `npm run test:watch` | Unit tests in watch mode |
| `npm run rust:check` | `cargo check` |
| `npm run rust:clippy` | `cargo clippy -- -D warnings` |
| `npm run rust:fmt:check` | `cargo fmt --check` |
| `npm run rust:test` | `cargo test` |
| `npm run check` | `typecheck` + `clippy` + `fmt:check` |
| `npm run sync-version` | Sync the `package.json` version to derived files and rebuild the site |
| `npm run wt:add -- <name>` | Create a branch at `worktrees/<name>` |
| `npm run wt:ls` / `wt:rm` / `wt:prune` | Manage worktrees |

## Checks before a PR

CI runs these gates on Linux (and Rust tests on Windows):

```bash
npm run typecheck
npm run test
npm run i18n:audit
npm run site:check
npm run sync-version -- --check
cargo fmt --check --manifest-path src-tauri/Cargo.toml
cargo test --manifest-path src-tauri/Cargo.toml
cargo clippy --manifest-path src-tauri/Cargo.toml -- -D warnings
```

Build the frontend before Rust checks that need `dist/` (Tauri's `generate_context!` reads it at compile time).

## Parallel checkouts (git worktrees)

Worktrees live in `worktrees/` at the repo root (gitignored). The root checkout stays on `main`; each worktree owns one branch.

```bash
npm run wt:add -- feature/graph-zoom --base main
cd worktrees/feature/graph-zoom
npm install
npm run dev
```

- `node_modules` and `src-tauri/target/` are per worktree; the first Rust build in a new worktree is a full rebuild.
- Never share `CARGO_TARGET_DIR` between worktrees built at the same time.
- Vite is `strictPort` on `:1420`, so only one Tauri dev window runs at a time. For a second worktree use `VITE_USE_MOCK=true npx vite --port 1421`, or `npx tauri dev --config '{"build":{"devUrl":"http://localhost:1421"}}'`.
- `npm run wt:rm -- <name> --delete-branch` also deletes the branch (uses `git branch -d`, so unmerged branches are kept).

## Project layout

| Path | Contents |
|------|----------|
| `src/` | Vue 3 UI, Pinia stores, Tauri bridges, themes, locales |
| `shared/` | Contracts shared by renderer and Rust-adjacent tooling |
| `src-tauri/src/` | Rust backend commands and parsers |
| `src-tauri/capabilities/` | Tauri permission allowlist |
| `site/` + `docs/` | Localized landing page source and generated GitHub Pages output |
| `scripts/` | Release/version sync, site build, installer, worktrees |
| `packaging/` | Scoop and winget manifests |

See [[Architecture]] for the module-by-module map.

## Translations

UI copy lives in `src/locales/<locale>/<domain>.json`. Components use `$t('domain.key')`; plain TypeScript calls `translate('domain.key', params)`. Dates go through `relativeTime()` / `fullTimestamp()` in `src/lib/format.ts`.

- `src/locales/GLOSSARY.md` defines terminology and the rules for new keys.
- `npm run test` includes a locale parity test that fails on missing or empty keys.
- `npm run i18n:audit` fails when the number of hardcoded UI strings grows past `scripts/i18n-baseline.json`.

Adding a language: copy `src/locales/en/` to `src/locales/<code>/`, add the code to `APP_LOCALES`, the label to `LOCALE_LABELS`, BCP-47 prefixes to `normalizeLocale()`, the `date-fns` locale to `DATE_FNS_LOCALES`, and the language names to `settingsSearch.ts`. For the website, copy `site/locales/en.json`, translate it, add the entry to `site/site.config.json`, then run `npm run site:build`.

## Adding a Tauri command

1. Add a `#[tauri::command]` in the relevant `src-tauri/src/` module.
2. Register it in `generate_handler!` in `main.rs`.
3. Add a typed wrapper in `src/lib/tauri/`.
4. Use argv arrays in Rust — never interpolate shell strings in the frontend.

Rust errors return `Result<T, GitError>` (`git::GitError`), not a bare `String`.

## Versioning

The version source of truth is `package.json`. Never edit `Cargo.toml`, `tauri.conf.json` or the docs version markers manually — run `npm run sync-version`. See [[Releasing]].

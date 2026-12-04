# Releasing

Releases are versioned with git tags (`v*`). Pushing a tag triggers GitHub Actions to build installers for **macOS, Windows and Linux** and publish them to a [GitHub Release](https://github.com/ftuyama/git-light/releases).

## Overview

```text
1. Update docs and bump the version in package.json
2. Run the checks
3. Commit → tag vX.Y.Z → push commit + tag
4. CI builds the bundles and publishes the release
```

## 1. Prepare

- Sync documentation with the code: `README.md`, `ARCHITECTURE.md`, the website template and locales. `docs/` is generated — never edit it by hand.
- Refresh screenshots if the UI changed. Use `VITE_USE_MOCK=true npx vite --port 1421 --strictPort` and capture at 1440×900.
- Verify the tree:

```bash
npm run typecheck
npm run test
```

## 2. Bump the version

Edit `"version"` in `package.json` only, then run:

```bash
npm run sync-version
```

This updates `package-lock.json`, `src-tauri/Cargo.toml`, `src-tauri/tauri.conf.json`, `docs/llms.txt`, `docs/llms-full.txt`, and rebuilds the website. Use [semver](https://semver.org/):

| Bump | Example |
|------|---------|
| Patch | `0.1.2` → `0.1.3` |
| Minor | `0.1.2` → `0.2.0` |
| Major | `0.1.2` → `1.0.0` |

Check that the tag does not already exist:

```bash
git tag -l 'v*'
```

## 3. Commit and tag

```bash
git add -A
git diff --cached --stat
git commit -m "Release vX.Y.Z

<short summary of what changed>"
git tag -a vX.Y.Z -m "Release vX.Y.Z"
```

## 4. Push and publish

```bash
git push origin main
git push origin vX.Y.Z
```

The [release workflow](https://github.com/ftuyama/git-light/blob/main/.github/workflows/release.yml) runs on the full OS matrix. It executes the typecheck/test/clippy/fmt gates, builds Tauri bundles with `tauri-apps/tauri-action`, and attaches them to the GitHub Release.

## 5. Verify

1. Confirm the assets are attached (`.dmg`, Windows installer, `.AppImage`/`.deb`).
2. Install the asset for your platform. Notarized macOS builds open normally; ad-hoc builds may need **Right-click → Open**.
3. Launch the app and use **Git Light → Check for Updates…** — it should report the latest version.

## Local bundle

```bash
npm run dist:tauri
```

Output lands in `src-tauri/target/release/bundle/`. Local builds use ad-hoc signing unless Apple certificate environment variables are set.

## Code signing

| CI secrets | Result |
|------------|--------|
| None | Ad-hoc signed DMG (first launch may need **Right-click → Open**) |
| Apple certificate only | Developer ID signed |
| Certificate + notarization | Signed and notarized (opens normally) |

Secrets used by Tauri at build time:

| Secret | Value |
|--------|-------|
| `APPLE_CERTIFICATE` | Base64-encoded `.p12` (`base64 -i cert.p12 \| pbcopy`) |
| `APPLE_CERTIFICATE_PASSWORD` | Password for the `.p12` export |
| `APPLE_SIGNING_IDENTITY` | Developer ID Application identity |
| `APPLE_ID` | Apple ID email for notarization |
| `APPLE_PASSWORD` | App-specific password from appleid.apple.com |
| `APPLE_TEAM_ID` | Team ID from Apple Developer → Membership |

For Windows, use an EV certificate via `TAURI_SIGNING_PRIVATE_KEY` and `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` for updater signatures. Linux `.deb`/`.AppImage` need no store signing.

Secrets live in GitHub repository settings, never in the tree. Never commit certificates, `.p12` files or Apple IDs; rotate `APPLE_PASSWORD` if it ever touches the tree or logs.

## Hardening

- Keep `src-tauri/capabilities/default.json` minimal — every added permission widens the signed bundle's attack surface.
- Git spawns use argv arrays, never shell interpolation.
- The renderer has no Node access.

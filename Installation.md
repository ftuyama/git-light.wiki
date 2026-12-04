# Installation

Git Light ships as native installers for macOS, Windows and Linux. The latest version is always on the [Releases page](https://github.com/ftuyama/git-light/releases/latest).

## Requirements

| Platform | Supported | Notes |
|----------|-----------|-------|
| macOS | 10.15 (Catalina)+, **Apple Silicon only** | Intel Macs are not supported by current builds |
| Windows | 10/11, x64 | NSIS `.exe` installer |
| Linux | x86_64 | `.AppImage` or `.deb` |

- **Git 2.x** must be installed and on your `PATH`. Git Light runs your own Git binary and does not bundle one.
- About 150 MB of disk space.
- No account, background service or telemetry.

## macOS

### Recommended: install script

```bash
curl -fsSL https://raw.githubusercontent.com/ftuyama/git-light/main/scripts/install.sh | sh
```

The script downloads the latest release, verifies it against `CHECKSUMS.txt`, and installs to `/Applications/Git Light.app`. Re-running it installs the latest version, so it also works as an updater.

Options:

```bash
sh install.sh --uninstall   # remove /Applications/Git Light.app
sh install.sh --no-open     # install without launching
sh install.sh --quiet       # less output
```

Because `curl` does not attach the `com.apple.quarantine` flag the way browsers do, macOS Gatekeeper never blocks the app, even though release builds are ad-hoc signed.

### DMG

Download the `.dmg` from [Releases](https://github.com/ftuyama/git-light/releases/latest), open it and drag **Git Light** to Applications.

### macOS Gatekeeper note

Builds are ad-hoc signed, so macOS 15+ may refuse a browser-downloaded app ("move to the Trash"). Nothing is wrong with the download. Either use the install script above, or run once:

```bash
codesign --force --deep --sign - "/Applications/Git Light.app"
xattr -dr com.apple.quarantine "/Applications/Git Light.app"
```

## Windows

Download the `.exe` installer from [Releases](https://github.com/ftuyama/git-light/releases/latest) and run it. Windows 10/11 x64 is supported.

## Linux

Download the `.AppImage` or `.deb` from [Releases](https://github.com/ftuyama/git-light/releases/latest):

```bash
# AppImage
chmod +x Git-Light_*.AppImage
./Git-Light_*.AppImage

# Debian/Ubuntu
sudo dpkg -i git-light_*.deb
```

## Updating

- **In the app:** **Git Light → Check for Updates…** in the menu bar. On macOS the app installs and restarts in place.
- **macOS install script:** re-run the install command — it always installs the latest release.
- **Manual:** download the newest installer from Releases.

Packaged builds also check for updates automatically on startup (no identifiers are sent). See [[Privacy]] for details.

## Uninstalling

- **macOS:** `curl -fsSL https://raw.githubusercontent.com/ftuyama/git-light/main/scripts/install.sh | sh -s -- --uninstall`, or drag the app to the Trash.
- **Windows:** uninstall **Git Light** from Settings → Apps.
- **Linux:** delete the AppImage, or remove the package with `sudo dpkg -r git-light`.

Your repositories are never touched by uninstalling. App data (recent repositories, branch favorites) lives in the OS app-data directory.

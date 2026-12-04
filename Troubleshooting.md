# Troubleshooting

## "Git Light is damaged" or macOS moves it to the Trash

Release builds are ad-hoc signed. macOS Gatekeeper treats browser-downloaded apps with a quarantine flag as untrusted. Either install with the script (which avoids the quarantine flag), or clear it once:

```bash
codesign --force --deep --sign - "/Applications/Git Light.app"
xattr -dr com.apple.quarantine "/Applications/Git Light.app"
```

See [[Installation]] for the recommended macOS install.

## Git Light can't find Git / Git operations fail immediately

Git Light does not bundle Git. Install Git 2.x and make sure `git` is on your `PATH`:

```bash
git --version
```

Then restart Git Light. On macOS, GUI apps may not inherit the same `PATH` as your terminal; if `git` only exists in a Homebrew or custom location, make sure it is visible to applications launched from Finder (for example via `/etc/paths` or a symlink in `/usr/local/bin`).

## Authentication fails on fetch, pull or push

Git Light uses your existing Git authentication — it never stores credentials itself.

- **HTTPS remotes:** rely on your configured credential helper (`git config --global credential.helper`). Test with `git fetch` in a terminal to confirm credentials work.
- **SSH remotes:** rely on your SSH agent and keys. Test with `ssh -T git@github.com`.
- Pull/push errors surface the Git output; the full command log is available in the in-app Git output drawer.

## Avatars are missing or requests are blocked

Avatars are optional. For repositories hosted on GitHub, Git Light reads the public commits API once per repository per day to map author emails to logins; private repositories fall back to Gravatar or initials. Turn off **Preferences → Appearance → Author avatars** to show initials only and skip all avatar network requests. See [[Privacy]].

## Update check says I'm offline or fails

The update check is a plain HTTPS request to the GitHub Releases API. Behind a proxy or firewall it can fail while Git itself still works. Manual updates are always available from [Releases](https://github.com/ftuyama/git-light/releases/latest).

## Intel Mac is not supported

Current macOS builds are `aarch64` only. The installer detects Intel and stops with a message. Windows x64 and Linux x86_64 builds are available.

## A command is taking a long time

Long-running operations show progress in the status bar and can be cancelled there. The Git output drawer shows exactly what ran, with stdout and stderr.

## Reporting a problem

Open an issue at <https://github.com/ftuyama/git-light/issues> with:

1. OS and version, and the Git Light version (**Git Light → About** or Settings).
2. What you did and what happened.
3. Relevant lines from the Git output drawer.
4. Your output of `git --version`.

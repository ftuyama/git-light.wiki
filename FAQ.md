# FAQ

**Is Git Light really free?**
Yes. MIT licensed, no paid tier, no trial, no ads, no feature gates. Every feature is available in the free build.

**Do I need a GitHub, GitLab or Bitbucket account?**
No. There is no sign-in, license key or telemetry. Git Light works with any repository on disk and with any remote your Git is already configured for, over HTTPS or SSH.

**Does it work offline?**
Yes. Browsing history, the commit graph, staging, diffs, commits, branches, merges, rebases and stashes are local. Only fetch, pull, push and clone need network access.

**Does it come with its own Git install?**
No. It runs your system `git`, so your existing config, aliases, credential helper, SSH keys, hooks and `.gitignore` behaviour apply unchanged.

**Can I use my existing repositories?**
Yes. Open any folder containing a `.git` directory, or clone/init a new one. Git Light adds no proprietary index and writes no extra files into your repository.

**Does it work on Apple Silicon and Intel Macs?**
Apple Silicon (arm64) is fully supported. Intel Macs are not supported by current builds — the release pipeline only produces an `aarch64` `.dmg`. Windows x64 and Linux x86_64 builds are available.

**macOS says the app is damaged or moves it to the Trash.**
That is Gatekeeper reacting to an ad-hoc signature, not a broken download. See [[Installation#macos-gatekeeper-note|the Gatekeeper note]].

**Which languages are supported?**
English, Portuguese (Brazil), Simplified Chinese, Spanish, French, German, Japanese, Italian, Korean, Russian, Turkish, Polish, Dutch, Indonesian and Vietnamese. The UI follows your OS language and can be switched in Settings.

**Does Git Light collect data?**
No telemetry, no analytics, no crash reporting. It makes only three kinds of network requests: public GitHub author lookups, avatar images, and the update check. See [[Privacy]].

**Can I use it in a team or enterprise environment?**
Git Light is a local Git client. There is no cloud sync, shared workspace or enterprise policy layer. See [[Out of Scope]] for the full list of non-goals.

**How do I report a bug or request a feature?**
Open an issue at <https://github.com/ftuyama/git-light/issues>. Include your OS, Git Light version and, if relevant, the Git output from the in-app output drawer.

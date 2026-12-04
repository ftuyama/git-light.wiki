# Out of Scope

Features Git Light deliberately does **not** plan to implement. The product direction is a focused local Git client for repositories you already have on disk — not a replacement for commercial clients with hosting, onboarding or enterprise collaboration layers.

## Onboarding and repository acquisition

| Not planned | Why |
|-------------|-----|
| In-app clone with hosting auth (OAuth token flows, private-host browsing) | Users authenticate with SSH keys or the system credential manager; in-app OAuth duplicates the host UI and adds token storage and API churn. |

**In scope instead:** recent repositories, open-folder dialog, `git clone` into a chosen folder (SSH/credential-manager auth, progress and cancel), `git init`, and folder discovery.

## Hosting and account integrations

| Not planned | Why |
|-------------|-----|
| OAuth sign-in (GitHub, GitLab, Bitbucket, Azure DevOps) | Large maintenance surface, API churn, token storage. |
| Pull request creation or management | Requires deep host APIs and workflow UI beyond local Git. |
| Issue tracker links | Host-specific; low value without OAuth. |
| CI pipeline status on commits | Requires host APIs, polling/webhooks and auth. |
| Multi-account / multi-org profiles | Enterprise multi-account territory. |

**In scope instead:** parse `remote -v` for basic "open on GitHub" deep links, and read public GitHub author avatars from the commits API (no OAuth, no token).

## Enterprise and team collaboration

| Not planned | Why |
|-------------|-----|
| Cloud patches / shared team workflows | Not a local-first Git client concern. |
| Conflict prevention via pre-merge policy checks | Enterprise feature depending on host integration. |
| AI-assisted conflict resolution | Commercial paid-tier feature with heavy ML coupling. |

## Niche Git surfaces

| Not planned | Why |
|-------------|-----|
| Submodule management UI | Parser awareness only; full UI is a separate product surface. |

## AI and automation

| Not planned | Why |
|-------------|-----|
| AI-generated commit messages | Out of product scope; editor/CLI tools already exist. |

## Explicit non-goals

- **Not a full commercial Git client clone** — core local workflows only.
- **Not a hosting client** — no substitute for github.com, GitLab or desktop auth flows.
- **Not an IDE** — no built-in editor or CI dashboard. The external terminal launcher is in scope; it opens the system terminal, it does not embed one.

For what *is* planned and shipped, see [[Features]].

The source list lives in [OUT_OF_SCOPE.md](https://github.com/ftuyama/git-light/blob/main/OUT_OF_SCOPE.md).

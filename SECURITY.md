# Security practices

This is the default security policy for the CoralGardeners GitHub organization. It applies to every repo unless that repo has its own `SECURITY.md`.

Last updated 18 December 2026. A few things below are still being rolled out — each one says so.

## Branch protection

Every live repo's default branch requires a pull request before merging, and blocks force-pushes and branch deletion. This applies org-wide now.

A handful of repos with more than one active maintainer (`reef-manager`, `cg-membership-web`, `cg-membership-backend`, `photogrammetry-server`, `coral-studio`, `reef-scheduler`, `reefos-backend`, `reefos-firestore-functions`, `restoration-ios`, `reef-map`) do not currently require a second person's approval before merging — that was a deliberate choice for now, not an oversight.

## Dependency scanning

Dependabot alerts and automatic security-update PRs are on for every repo that has dependencies. When Dependabot opens a PR bumping a vulnerable package, that repo's own maintainer reviews and merges it — there's no org-wide auto-merge.

## Secrets

- Never commit a real key, token, or password, even a dev/test one — use environment variables or a secrets manager instead. Several repos already do this well (a `.env` file with a comment like "the secrets are in this project's Secret Manager" instead of real values) — follow that pattern.
- If you find a secret already committed: **rotating or revoking it is what actually protects us, not removing it from the current code.** Git history keeps every old commit, and existing clones/CI caches keep it too — deleting the line doesn't undo the exposure. Rewriting history to scrub it is not worth doing in a shared repo: it breaks every existing clone, PR, and CI cache, and still doesn't help anyone who already has a copy.
- A key that's provider-side restricted (an HTTP-referrer-locked Firebase key, a URL-restricted Mapbox token, a Shopify Storefront token meant to be public) is fine to have in client-side code — that's expected, not a leak.

## Automatic checks on pull requests — coming soon

**Not live yet, pending team review.** The plan: one shared GitHub Actions workflow any repo can call, checking for hardcoded secrets, known-vulnerable dependencies, and running tests where they exist. It will launch in report-only mode (warns, never blocks a merge), piloted on one repo first, before ever becoming a required check anywhere. This section will be updated once that rollout actually starts.

## Reporting a problem

Found something that looks like a real exposure — a live leaked credential, a bypassable access rule, anything in that spirit? Flag it directly to whoever's leading the current security review rather than filing a public issue. Don't post the actual secret value anywhere, including in an issue or PR description — name what it is and where it is, and let that get rotated through the provider directly.

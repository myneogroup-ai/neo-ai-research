# Deployment

This page gives the engineering overview of how `neo-ai-research` reaches production,
how it is checked, and how it is rolled back. For the binding governance rules, see
[04_DEPLOYMENT.md](04_DEPLOYMENT.md), [05_ROLLBACK.md](05_ROLLBACK.md), and
[13_WAVE1_READINESS.md](13_WAVE1_READINESS.md).

## Current automation status

- `.github/workflows/release.yml` is implemented: on a `corpus-v*` tag it runs
  `verify_public.py --strict`, checks generated files, checks for remaining
  `content/**/_PENDING_IMPORT.md`, checks `CHANGELOG.md`, checks frozen slugs, and
  publishes a tarball + `SHA256SUMS` GitHub Release. It does **not** deploy.
- `.github/workflows/build.yml`, `.github/workflows/deploy.yml`, and
  `.github/workflows/rollback.yml` currently execute **placeholder `::notice::` /
  `::warning::` steps** rather than invoking `scripts/build_site.py` or uploading to a
  host.
- The hosting path for Phase A, and what must pass before it (Gates B and C), is in
  [13_WAVE1_READINESS.md](13_WAVE1_READINESS.md).

So running one of these three workflows today changes nothing on a public host.

## Deployment and rollback flow

The staged release, human-gated deployment phases, observation checks, and standing rollback path.

```mermaid
flowchart LR
  Tag["Tag corpus-v* (release.yml)"] --> Bundle["Tarball + SHA256SUMS"]
  Bundle -.->|"separate signed auth"| Stage["staging (noindex + auth)"]
  Stage -->|"rollback rehearsal < 30 min"| PhaseA["production-phase-a (unlinked)"]
  PhaseA -->|"verify live"| PhaseB["production-phase-b (nav linked)"]
  PhaseB -->|"wait >= 7 days, auth part 2"| PhaseD["Phase D (301/410 redirects)"]
  PhaseA -->|"T1-T8 trigger"| Rollback["rollback.yml (no approval gate)"]
  PhaseB -->|"T1-T8 trigger"| Rollback
  PhaseD -->|"T1-T8 trigger"| Rollback
```

Read from: `docs/04_DEPLOYMENT.md`, `docs/05_ROLLBACK.md`, `.github/workflows/release.yml`, `.github/workflows/deploy.yml`, `.github/workflows/rollback.yml`.

## Phases

The environments and their reviewers are what `deploy.yml` and the governance documents
expect. [13_WAVE1_READINESS.md](13_WAVE1_READINESS.md) lists which of them still have to be
created in the GitHub settings.

| Phase | GitHub Environment | Reviewers | Effect |
|---|---|---|---|
| Staging (`S`) | `staging` | None | `X-Robots-Tag: noindex, nofollow`, HTTP auth, no sitemap submitted |
| Phase A | `production-phase-a` | Required | Content live by direct URL, unlinked from navigation |
| Phase B | `production-phase-b` | Required | Linked into navigation; sitemaps submitted |
| Phase D | (Not in `deploy.yml` choice yet) | Authorisation part 2 | `301` redirects from retired routes, at least 7 days after Phase B |
| Phase E | - | Standing | 21-day observation against triggers `T1` to `T8` |

There is no Phase C (lettering matches the publication plan).

## Health checks

- `.github/workflows/link-check.yml` has two jobs:
  1. `links`: checks external HTTP(S) links with `lychee`, every week, on dispatch, and on
     pull requests that touch the watched paths (`content/`, `registers/`, `docs/`, root
     Markdown files).
  2. `identifier-routes` (weekly and on dispatch only): checks each publishable entry's canonical URL on
     `https://neoai.myneogroup.com`. While zero canonical pages return `200`, it logs
     "phase A not deployed" and passes. Once any canonical page returns `200`, it checks
     that every `/id/<PUBID>` returns `302`.
- **Pre-deploy local check**: run `make release` and `make site-check` from the
  repository root before tagging or preparing a host bundle.

## Rollback

Standing authority: executed on trigger (`T1` to `T8` in [05_ROLLBACK.md](05_ROLLBACK.md)),
reported afterwards. Run from any authenticated `gh` CLI context:

```bash
gh workflow run rollback.yml \
  -f trigger="T7 classified material on a public page" \
  -f scope="revert the build, phase B" \
  -f ref=corpus-v1.0.0
```

`corpus-v1.0.0` is an example: use the last good tag.

`rollback.yml` targets **no GitHub Environment** so it bypasses reviewer wait. Target
reversal time is under 30 minutes for Phase B/D (rehearsed in staging before
publication). Because `rollback.yml` currently only logs warnings and opens a GitHub issue,
it does not revert anything on a host: the executing officer must also do the real revert
where the site is hosted, until the workflow is wired to hosting.

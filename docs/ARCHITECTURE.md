# Architecture

`neo-ai-research` is a static research corpus and verification toolchain. It has no
application server, no runtime database, and no backend API. Everything is stored in Git
as Markdown, JSON, JSON-LD, XML, and plain text, and transformed by Python 3 scripts in
`scripts/`.

## Components

The main source folders, generators, verification gate, and outputs of the repository.

```mermaid
flowchart TB
  Content["content/ (Markdown corpus)"] --> Verify["scripts/verify_public.py"]
  Registers["registers/ (JSON truth)"] --> Verify
  Schema["schema/ (JSON-LD templates)"] --> Verify
  Registers --> Indexes["scripts/build_indexes.py"]
  Registers --> Seo["scripts/gen_seo.py"]
  Registers --> Site["scripts/build_site.py"]
  Content --> Site
  Indexes --> GenMd["registers/_generated/*.md"]
  Seo --> StaticOut["static/ (sitemaps, feeds, llms.txt)"]
  Site --> HtmlOut["_site/ (HTML + .htaccess)"]
  StaticOut -.->|"no automated upload yet"| Hosts["neoai.myneogroup.com & mickaelmosse.ai"]
  HtmlOut -.->|"no automated upload yet"| Hosts
```

Read from: `Makefile`, `scripts/verify_public.py`, `scripts/build_indexes.py`, `scripts/gen_seo.py`, `scripts/build_site.py`, `schema/README.md`, `docs/06_CANONICAL_URL_MAP.md`.

## Main request: build, verify, and publish flow

How a change to a publication or register is verified locally and in CI before reaching static hosting.

```mermaid
sequenceDiagram
  participant Dev as "Contributor"
  participant Git as "GitHub PR (main)"
  participant CI as "conformance & security-scan"
  participant Rel as "release.yml (corpus-v* tag)"
  participant Dep as "deploy.yml (manual)"
  Dev->>Git: "Push branch & open PR"
  Git->>CI: "Run verify_public, --check, gitleaks, semgrep"
  CI-->>Git: "Pass or block merge"
  Git->>Rel: "Tag corpus-v* after squash merge"
  Rel->>Rel: "Run --strict, slug check, build tar.gz bundle"
  Rel-->>Dep: "Separate authorised dispatch"
  Dep->>Dep: "Gate (--strict) + Environment approval"
```

Read from: `.github/workflows/conformance.yml`, `.github/workflows/security-scan.yml`, `.github/workflows/release.yml`, `.github/workflows/deploy.yml`, `docs/03_PUBLICATION_WORKFLOW.md`, `docs/04_DEPLOYMENT.md`.

Note: `.github/workflows/build.yml` and `.github/workflows/deploy.yml` currently emit
`::notice::` placeholder messages for static site generation and upload; actual HTML
rendering lives in `scripts/build_site.py` (`make preview`, `make site`). The state of the
hosting rollout is in [13_WAVE1_READINESS.md](13_WAVE1_READINESS.md).

## Data storage and entity model

There is no SQL or NoSQL database. Machine-readable state lives in JSON files under
`registers/` and is validated against `content/` and `schema/` by `scripts/verify_public.py`.

How the three JSON registers relate to content files, generated Markdown, discovery outputs, and JSON-LD schema.

```mermaid
erDiagram
  PUBLICATIONS_JSON ||--o{ ENTRY : "entries (9: 6 publish, 3 held)"
  PUBLICATIONS_JSON ||--o{ ROADMAP_ITEM : "registered_not_drafted (11)"
  ENTRY ||--|| CONTENT_MD : "content_path"
  CAPABILITIES_JSON ||--o{ CAPABILITY : "capabilities (51)"
  CAPABILITIES_JSON ||--o{ RETIRED_KEY : "retired (15)"
  VOCABULARY_JSON ||--o{ TERM : "locked_terms (30) + added (36)"
  VOCABULARY_JSON ||--o{ PROHIBITED : "prohibited_synonyms (6)"
  CAPABILITY ||--o{ CONTENT_MD : "key + S1-S5 verified by CAP-02"
```

Read from: `registers/publications.json`, `registers/vocabulary.json`, `registers/_generated/capability-register.md`, `scripts/verify_public.py`, `scripts/build_indexes.py`, `scripts/gen_seo.py`.

- `registers/publications.json`: 9 entries (6 `APPROVED_FOR_WAVE_1` with `publish: true`: `NEO-AI-P-001`, `NEO-AI-P-007`, `NEO-AI-R-009`, `NEO-AI-TN-001`, `NEO-AI-TN-002`, `NEO-AI-TN-003`; 3 held with `publish: false`: `NEO-AI-R-001`, `NEO-AI-R-003`, `NEO-AI-R-005`) plus 11 `registered_not_drafted` identifiers (20 total registered identifiers).
- `registers/capabilities.json`: v2.0, Founder-ratified on 2026-10-18, with 51 capabilities (S1: 1, S2: 9, S3: 15, S4: 15, S5: 11) and 15 retired keys mapped to successors.
- `registers/vocabulary.json`: v2.0, 66 terms (30 locked, 36 added by amendment), 6 prohibited synonyms, and 1 renamed term (`Validation Layer` to `Verification Layer`).
- `scripts/known_deferrals.json`: currently empty (`"deferrals": []`).

## Trust boundaries

| Boundary | Rule | Enforced by |
|---|---|---|
| Public repository vs internal NEO AI | Publish the mechanism, withhold the setting. No secrets, client names, financials, topology, or internal paths. | `docs/07_CLASSIFICATION_POLICY.md`, `scripts/verify_public.py` (`CLS-01` to `CLS-13`), `.github/workflows/security-scan.yml` (gitleaks, Semgrep) |
| Author vs independent reviewer | No author may approve their own publication (Gate B). | Human review process (`docs/03_PUBLICATION_WORKFLOW.md`), `.github/CODEOWNERS` |
| Tagging vs deploying | Cutting a `corpus-v*` tag never deploys to a public host. | Separate `release.yml` and `deploy.yml` workflows |
| Staging vs production | Staging carries `noindex` and HTTP auth; production Phase A/B require GitHub Environment reviewers. | `docs/04_DEPLOYMENT.md`, `deploy.yml` |
| Production vs emergency rollback | Rollback targets no GitHub Environment so it bypasses reviewer wait. | `rollback.yml`, `docs/05_ROLLBACK.md` |
| Held vs published Wave 1 docs | Only `publish: true` register entries are read by `build_site.py`. | `scripts/build_site.py` (`load_register()`) |

## External connections

- **GitHub Actions** (`.github/workflows/`): CI conformance, security scans, link checks, label sync, release bundle creation, deployment/rollback dispatch.
- **GitHub Releases API** (`softprops/action-gh-release@v2` in `release.yml`): uploads tarball and `SHA256SUMS` on `corpus-v*` tags.
- **External HTTP(S) citation targets** (`.github/workflows/link-check.yml`): checked weekly and on PRs with `lycheeverse/lychee-action@v2`.
- **Production canonical host** (`https://neoai.myneogroup.com`): checked weekly by `link-check.yml` (`identifier-routes` job) for `200` on canonical pages and `302` on `/id/<PUBID>`.
- **Gitleaks release download & PyPI** (`security-scan.yml`, `conformance.yml`): downloads pinned `gitleaks` v8.30.1 and installs pinned `semgrep==1.185.0`.
- **No connection to a product**: nothing in this repository calls a NEO AI product or service.

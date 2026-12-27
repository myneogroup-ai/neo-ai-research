# NEO AI Research

The public research corpus of the NEO AI Research Program.

This repository is the canonical public source for the Program's research papers,
institutional publications, technical notes, glossary, public architecture pages,
website content, and the SEO, structured data and AI discovery files that make all of
it machine readable.

Canonical host: **https://neoai.myneogroup.com**
Founder thesis layer: **https://mickaelmosse.ai**

Who this is for: researchers, reviewers, contributors, and developers who maintain the
texts, the registers and the scripts.

## State of the platform

NEO AI is an **Intelligence Operating System**: it orchestrates leading models,
autonomous agents, tools, data, memory, verification and compute as one coordinated
system. LILI is its conversational face. Open NEO. Ask LILI. Receive the result.

**NEO AI and LILI are in operational deployment inside My NEO Group and in controlled
pilot programmes with external users.** This is an operational MVP deployed at real
scale, not a design exercise. **General public availability, global, is targeted for
early 2027.** In register terms the core experience is `S2`; surrounding capabilities
are `S3` (implemented, in validation), `S4` or `S5`, row by row.

NEO x100, an improvement of orders of magnitude in verified intelligence per unit of
compute, is the long-term R&D objective. It is not a measured result.

The technology, product and architecture authority for this corpus is the document
*NEO AI x100, Intelligence Operating System* (My NEO Group, 2026). Its vocabulary is
the controlled vocabulary here: NEO Core, Dynamic Capability Routing, Verification,
Mixture-of-Agents, Adaptive Model Cascades, Semantic Compute Reuse, the Execution
Fabric and its four execution zones, NEO Edge Compute, FOCUS / NORMAL / JARVIS,
Intelligence Profiles, Human Gates, NEO Credits and the model sovereignty roadmap.

## What this repository does and does not do

This repository does **not** run NEO AI or LILI. It runs no service and processes no user
data. It holds texts, machine-readable registers, and the Python scripts that check them
and turn them into web pages for `neoai.myneogroup.com` and `mickaelmosse.ai`. The corpus
version is in the file `VERSION`.

From a change to a public page. The dotted arrow is a separate step that needs its own
authorisation.

```mermaid
flowchart LR
  Contrib["Contributor"] -->|"pull request"| Repo["neo-ai-research"]
  Repo --> CI["GitHub Actions checks"]
  Repo --> Scripts["Python scripts (scripts/)"]
  Scripts --> Static["Discovery files (static/)"]
  Scripts --> Pages["HTML pages (_site/)"]
  Static -.-> Hosts["Public hosts"]
  Pages -.-> Hosts
```

Read from: `Makefile`, `scripts/build_site.py`, `scripts/gen_seo.py`, `docs/04_DEPLOYMENT.md`.

## Start in 5 minutes

You need Git and Python 3 (CI uses Python 3.11). Run the first command from any folder and
the others from the repository root.

```bash
git clone https://github.com/myneogroup-ai/neo-ai-research.git
cd neo-ai-research
make check
```

Expected result: `Repository conformance: PASS.` `make check` uses only the Python
standard library.

To build the pages and read them in a browser, install one package first:

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install markdown
make preview
```

Expected result: a line starting with `build_site: preview` and ending with `OK`. Open
`_site/index.html`.

New here? Read [START_HERE.md](START_HERE.md): a guided first hour, a safe first change
and a glossary.

## How to read this corpus

Every material statement carries a claim class. The classes are the point of the
corpus, not decoration on it.

| Class | Meaning | What it obliges |
|---|---|---|
| `[E]` | Established | An external primary source is cited |
| `[A]` | Architectural interpretation | An inference the Program holds and has not proved |
| `[D]` | Design intent | Carries a capability status from the register |
| `[O]` | Open problem | Named and unsolved |

A claim may be weakened between an internal document and a public one. It is never
strengthened.

Capability statuses resolve from `registers/capabilities.json`.

| Status | Meaning |
|---|---|
| S1 | Operational and publicly available |
| S2 | Operational in a controlled pilot or limited deployment |
| S3 | Implemented, undergoing validation |
| S4 | Designed and specified |
| S5 | Planned or exploratory |

**Nothing in this corpus describes a deployed system unless its capability status says
so, and nothing in operation is described as if it were only a design.** The status is
stated on every page rather than left to be discovered, and the build fails when a
status token on any page disagrees with the register.

Register version 1.3 was Founder-ratified on 2026-08-13 as the approved public
representation of the Program's S1-S5 maturity classifications. Register version 2.0
(2026-10-18) restructures the register to the x100 architecture, records the Founder
determination on the operational state, retires the August keys with named successors,
and was **Founder-ratified on 2026-10-18**. Register-level ratification never means that every
capability has lifecycle status RATIFIED: individual lifecycle states remain separately
evidence-gated. No status has been verified by an independent third party.

## What is here

| Folder | Role |
|---|---|
| `content/papers/` | Research papers (`R`) |
| `content/institutional/` | Institutional papers (`P`) |
| `content/technical-notes/` | Technical notes (`TN`) |
| `content/site/neoai/` | `neoai.myneogroup.com` site content (home, platform, research) |
| `content/site/founder/` | `mickaelmosse.ai` site content (home, about, thesis, selections) |
| `registers/` | Machine-readable state: `publications.json`, `capabilities.json`, `vocabulary.json`, and `_generated/` ([registers/README.md](registers/README.md)) |
| `schema/` | JSON-LD entity graph and templates ([schema/README.md](schema/README.md)) |
| `scripts/` | Index, SEO, site-render, claim-count, slug, and conformance scripts ([scripts/README.md](scripts/README.md)) |
| `static/` | Authored `robots.*.txt` and generated sitemaps, Atom feeds, `llms.txt`, `capabilities.json` |
| `docs/` | Architecture, API, development, deployment, and workflow documentation ([docs/README.md](docs/README.md)) |
| `archive/` | Deployment packages and superseded build artefacts, kept unmodified ([archive/superseded/README.md](archive/superseded/README.md)) |
| `.github/` | Workflows, issue/PR templates, `CODEOWNERS`, branch protection, labels |

Note: `content/glossary/` (controlled vocabulary) does not exist yet. What waits for it is
in `docs/pending-import-backlog/glossary_PENDING_IMPORT.md`.

`make check` runs the conformance self-test, conformance gate, index drift check, and
SEO/discovery drift check. CI additionally runs full-history gitleaks, JSON parsing checks
(`conformance.yml`), Semgrep OSS (`security-scan.yml`), external link and `/id/` route
checks (`link-check.yml`), and the build workflow (`build.yml`), whose page-building steps are
placeholders today.
`scripts/count_claims.py` produces the claim-class counts that front matter must state.

## Documentation index

- [START_HERE.md](START_HERE.md) - onboarding guide, first hour, and safe first change
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) - components, build flow, register model, trust boundaries
- [docs/API.md](docs/API.md) - static routes, `/id/` resolver, external workflows (no runtime HTTP API)
- [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) - install, environment variables, commands, testing, debugging
- [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) - deployment phases, health check, rollback, workflow status
- [docs/00_INDEX.md](docs/00_INDEX.md) - full index of numbered workflow and policy documents (01 to 13)
- [docs/07_CLASSIFICATION_POLICY.md](docs/07_CLASSIFICATION_POLICY.md) - what may be published and what must not
- [scripts/README.md](scripts/README.md) - Python toolchain overview and tests
- [registers/README.md](registers/README.md) - register files and regeneration workflow
- [schema/README.md](schema/README.md) - structured data templates and validation rules
- [CONTRIBUTING.md](CONTRIBUTING.md) - contribution rules, house style, and PR process
- [CHANGELOG.md](CHANGELOG.md) - corpus-level release history
- [SECURITY.md](SECURITY.md) - private disclosure channel and response targets
- [SUPPORT.md](SUPPORT.md) - support and issue reporting
- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) - contributor conduct
- [CITATION.cff](CITATION.cff) - machine-readable citation metadata

## What is deliberately not here

This repository is public. The following never enter it, in any form, including in a
branch, a draft, a comment, a commit message or a test fixture.

- Internal programme stages and their audit trails
- The Engineering Constitution and the Data Program
- Confidential technical architecture: component contracts, schemas, service inventories,
  deployment topology
- Trade secrets: the router score vector, objective functions, coefficients, thresholds,
  admissible-set predicates, the cost model
- Internal registers, internal evaluation methodology, benchmark datasets
- Named pilot clients and financial figures

`docs/07_CLASSIFICATION_POLICY.md` states the rule in full and `scripts/verify_public.py`
enforces the machine-checkable part of it in CI.

**The governing principle: publish the mechanism, withhold the setting.** A public paper
may describe that the system selects a model against an objective. It may not publish the
objective, its coefficients or its thresholds.

## Claims this corpus does not make

The Program publishes no benchmark, holds no reproducible comparison against any other
system and claims none. No page in this repository asserts that NEO AI is more capable
than any named model or product. A pull request that introduces such a comparison is
closed rather than revised.

## How to cite

Use the publication identifier and version, and the permanent identifier route.

```
NEO AI Research Program. "A Note on Responsible AI Capability Claims."
NEO-AI-P-007 v1.0. https://neoai.myneogroup.com/id/NEO-AI-P-007
```

The identifier route issues a `302` to the current canonical URL. A version-pinned
archive URL is immutable, self-canonical, and is never redirected forward, because
redirecting a pinned version silently falsifies the citation record.

`CITATION.cff` carries the machine-readable form.

## Contributing

Corrections are welcome and errata are published rather than quietly fixed. See
`CONTRIBUTING.md`. The fastest useful contribution is a factual correction with a
primary source attached.

## Licence

Content is licensed **CC BY 4.0** (`LICENSE`). Code, scripts and schema templates are
licensed **MIT** (`LICENSE-CODE`). Attribution requirements are in both files.

## Security and disclosure

`SECURITY.md`. Report a suspected disclosure of classified material through the private
channel named there, not as a public issue.

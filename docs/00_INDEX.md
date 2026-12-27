# Repository documentation

## Core engineering documentation

| Document | Answers |
|---|---|
| [`../START_HERE.md`](../START_HERE.md) | Reading order, first hour, safe first change, rules, common traps |
| [`ARCHITECTURE.md`](ARCHITECTURE.md) | Components, build flow, register entity model, trust boundaries, external connections |
| [`API.md`](API.md) | Static routes offered, `/id/` resolver, external workflows called (no runtime HTTP API) |
| [`DEVELOPMENT.md`](DEVELOPMENT.md) | Install, environment variables, run, test, debug, frequent errors |
| [`DEPLOYMENT.md`](DEPLOYMENT.md) | Production deployment overview, health checks, rollback, workflow status |

## Numbered workflow and policy documents

| # | Document | Answers |
|---|---|---|
| 01 | [`01_BRANCH_STRATEGY.md`](01_BRANCH_STRATEGY.md) | Which branch, named how, protected how |
| 02 | [`02_RELEASE_STRATEGY.md`](02_RELEASE_STRATEGY.md) | Versioning, tags, what a release is and is not |
| 03 | [`03_PUBLICATION_WORKFLOW.md`](03_PUBLICATION_WORKFLOW.md) | How a document becomes a published page |
| 04 | [`04_DEPLOYMENT.md`](04_DEPLOYMENT.md) | How a build reaches a public host |
| 05 | [`05_ROLLBACK.md`](05_ROLLBACK.md) | How it is undone, and by whom, without asking |
| 06 | [`06_CANONICAL_URL_MAP.md`](06_CANONICAL_URL_MAP.md) | Every route on both hosts, and who is canonical for what |
| 07 | [`07_CLASSIFICATION_POLICY.md`](07_CLASSIFICATION_POLICY.md) | What may be published and what may not |
| 08 | [`08_GIT_COMMANDS.md`](08_GIT_COMMANDS.md) | The exact commands, in order |
| 09 | [`09_PRE_CREATION_CHECKLIST.md`](09_PRE_CREATION_CHECKLIST.md) | Everything to settle before the repository exists |
| 10 | [`10_SEO_AND_DISCOVERY.md`](10_SEO_AND_DISCOVERY.md) | Sitemaps, robots, feeds, `llms.txt`, crawler policy |
| 11 | [`11_STRUCTURED_DATA.md`](11_STRUCTURED_DATA.md) | The entity graph and the no-overclaim rule |
| 12 | [`12_SECURITY_SCANNING.md`](12_SECURITY_SCANNING.md) | Secret and static-analysis scans on every pull request |
| 13 | [`13_WAVE1_READINESS.md`](13_WAVE1_READINESS.md) | Wave 1 publication: done, built by an agent, and only a named person can do |

Three of these are worth reading before touching anything: **07**, because publishing the
wrong thing is the only failure here that cannot be undone; **06**, because a URL decision
made carelessly is expensive to reverse; and **09**, because several decisions in it are
much cheaper before the repository exists than after.

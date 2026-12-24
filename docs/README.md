# Documentation

Authoritative documentation for `neo-ai-research`. Documentation must evolve in the same change set as the content, registers, or scripts it describes.

## Core engineering docs

- [START_HERE.md](../START_HERE.md) - first page for a new contributor: tools, clone, first hour, first change
- [ARCHITECTURE.md](ARCHITECTURE.md) - repository components, build flow, register data model, trust boundaries, external connections
- [API.md](API.md) - static/machine-readable routes, `/id/` resolver, external workflows (no runtime HTTP API)
- [DEVELOPMENT.md](DEVELOPMENT.md) - prerequisites, environment variables, commands, testing, debugging, frequent errors
- [DEPLOYMENT.md](DEPLOYMENT.md) - deployment phases, health checks, rollback, and current workflow status

## Numbered workflow and policy docs

See [00_INDEX.md](00_INDEX.md) for the complete index of documents `01_BRANCH_STRATEGY.md` through `13_WAVE1_READINESS.md`.

## Actual directory structure

- `adr/` - Architecture Decision Records ([adr/README.md](adr/README.md))
- `rfc/` - Requests for Comments ([rfc/README.md](rfc/README.md))
- `pending-import-backlog/` - pending glossary reduction backlog (`glossary_PENDING_IMPORT.md`)

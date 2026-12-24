# Development

How to install, run, test, and debug `neo-ai-research` locally.

Run all commands from the repository root (`neo-ai-research/`).

## Prerequisites and install

- **Python 3.11** (version used in `.github/workflows/conformance.yml`, `build.yml`, `release.yml`, and `deploy.yml`).
- **Standard library only** for `verify_public.py`, `build_indexes.py`, `gen_seo.py`, `count_claims.py`, and `check_slugs_frozen.py`.
- **`python-markdown` 3.x** only if you run `build_site.py` (`make preview`, `make site`, `make site-check`):
  ```bash
  python3 -m venv .venv
  . .venv/bin/activate
  python3 -m pip install markdown
  ```
  Expected result: the last line starts with `Successfully installed markdown-3`. Do not
  commit the `.venv` folder.
- **Git**. [01_BRANCH_STRATEGY.md](01_BRANCH_STRATEGY.md) asks for signed commits.
- **`make`** (optional; every `Makefile` target wraps plain `python3 scripts/...` commands).

## Environment variables

No Python script in `scripts/` reads any environment variable.

GitHub Actions workflows pass the following environment variable names (values come from
GitHub Actions context or workflow inputs; never store secrets in the repository):

| Variable | Workflow | Purpose |
|---|---|---|
| `GITLEAKS_VERSION` | `security-scan.yml` | Pinned gitleaks version (`8.30.1`) |
| `SEMGREP_VERSION` | `security-scan.yml` | Pinned Semgrep OSS version (`1.185.0`) |
| `EVENT`, `BASE_REF`, `HEAD_SHA`, `GH_TOKEN` | `security-scan.yml` | PR diff mode and `semgrep report` check run |
| `TARGET`, `SITE`, `COMMIT_SHA`, `AUTHORISATION`, `ACTOR` | `deploy.yml` | Dispatch inputs passed safely via `env:` |
| `REF_NAME`, `TAG_INPUT` | `release.yml` | Release tag name passed safely via `env:` |
| `TRIGGER`, `SCOPE`, `REF`, `ACTOR` | `rollback.yml` | Rollback inputs passed safely via `env:` |

## Commands (from repository root)

| Command | Equivalent script | What it does |
|---|---|---|
| `make help` | - | Print available Make targets |
| `make verify` | `python3 scripts/verify_public.py --self-test && python3 scripts/verify_public.py` | Test detector rules, then run conformance gate |
| `make build` | `python3 scripts/build_indexes.py && python3 scripts/gen_seo.py` | Regenerate `registers/_generated/` and `static/` discovery files |
| `make check` | `make verify` + `build_indexes.py --check` + `gen_seo.py --check` | Local gate for conformance and generated-file drift |
| `make release` | `verify_public.py --self-test`, `--strict`, `--check` scripts | Release gate (deferrals count as failures) |
| `make preview` | `python3 scripts/build_site.py --preview` | Render private `noindex` HTML preview into `_site/` |
| `make site` | `python3 scripts/build_site.py` | Render production Wave 1 HTML and `.htaccess` into `_site/` |
| `make site-check` | `python3 scripts/build_site.py --check` | Build both preview and production into a temp dir and verify |
| `make clean` | `rm -rf _site build dist .cache` | Remove generated build directories |
| - | `python3 scripts/count_claims.py content/papers/<slug>.md` | Count `[E]`, `[A]`, `[D]`, `[O]` tags for front matter |
| - | `python3 scripts/check_slugs_frozen.py <prev-publications.json>` | Verify published slugs did not change |

Expected result of `make check`: the self-test reports `0 failed`, the gate reports no
finding, both drift checks say the files are current, and the command exits with code 0.

## Testing

There is no `pytest` or JS test suite. Testing consists of:

1. `make check` (runs `verify_public.py --self-test` against positive and negative withholding cases, full conformance checks, and drift checks for generated files).
2. `make site-check` (renders both preview and production modes to a temporary directory and confirms headings survive, canonical/`noindex` tags match, held docs are excluded, and `.htaccess` has every `/id/<PUBID>` rule).
3. JSON syntax check (matches `.github/workflows/conformance.yml`):
   ```bash
   for f in registers/*.json schema/*.jsonld schema/*.json; do
     python3 -c "import json,sys; json.load(open(sys.argv[1]))" "$f" || exit 1
   done
   ```

## Debugging

- Conformance failure: `verify_public.py` prints `FAIL <CHECK_ID> <path>:<line> <detail>` and the matching line. Check the rule prefix:
  - `CLS-*`: classification/secret/internal reference leak
  - `CMP-*`: prohibited vendor comparison or benchmark claim
  - `STY-*`: em/en dash, US spelling, or bad anchor text
  - `REG-*`: mismatch between `registers/*.json` and `content/`
  - `VOC-*`: prohibited synonym from `registers/vocabulary.json`
  - `CAP-*`: unknown (`CAP-01`), mismatched status (`CAP-02`), or retired (`CAP-03`) capability key
  - `CLM-*`: missing or sparse claim-class tags in a publication
  - `STR-*`: missing required file, multiple `# ` headings, or skipped heading level
  - `DEF-01`: stale entry in `scripts/known_deferrals.json`
- Drift failure: run `make build`, inspect `git diff`, then re-run `make check`.

## Frequent errors

- `build_site: python-markdown is required (pip install markdown)` -> activate the virtual environment and run `python3 -m pip install markdown`.
- `build_indexes --check: these generated files are stale or hand edited` -> do not edit `registers/_generated/*.md`; run `python3 scripts/build_indexes.py`.
- `gen_seo --check: these generated files are stale or hand edited` -> do not edit generated files in `static/`; run `python3 scripts/gen_seo.py`.
- `CAP-03` retired key error -> replace the key with the successor printed by `verify_public.py` (table in `registers/_generated/capability-register.md`).
- `STY-01` em/en dash error -> replace with a plain hyphen `-`, comma, or full stop in `content/`.
- `STY-04` bad anchor text -> replace `click here`, `read more`, `here`, `this paper`, or bare URLs with the exact publication title.

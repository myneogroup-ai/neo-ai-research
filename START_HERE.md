# Start here

This guide takes a new contributor from nothing to a checked pull request in
`neo-ai-research`. You need no other knowledge of the project. Words you may not know are
in the [glossary](#glossary) at the end.

## What you need

| Tool | Why | Check it | Expected result |
|---|---|---|---|
| Git | Get the code and propose a change | `git --version` | A version number |
| Python 3 (CI uses 3.11) | Every script is Python | `python3 --version` | `Python 3.` and a number |
| `make` | Short names for the script commands (optional) | `make --version` | A version number |
| GitHub CLI `gh` | Open a pull request from the terminal (optional, the website also works) | `gh --version` | A version number |

No account, key or password is needed to read, check or build this repository.

## Get the code

The repository is public. Run this from any folder of your choice:

```bash
git clone https://github.com/myneogroup-ai/neo-ai-research.git
cd neo-ai-research
```

Expected result: a new folder `neo-ai-research`, and `ls` shows `README.md`, `Makefile`,
`content`, `registers` and `scripts`. **Every command below runs from this folder**, the
repository root.

## Your first hour

### 1. Run the checks (minutes 0 to 10)

Folder: repository root. No third-party package is needed.

```bash
make check
```

Expected result, among the printed commands:

```
self-test: 17 checks exercised, 9 negative cases, 0 failed.
verify_public: 0 finding(s). 0 fail, 0 deferred.
Repository conformance: PASS.
build_indexes --check: 7 generated files are current.
gen_seo --check: 19 discovery files are current.
```

If a line starts with `FAIL`, see "Debugging" in [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).

### 2. Read the one rule that matters most (minutes 10 to 25)

Read [docs/07_CLASSIFICATION_POLICY.md](docs/07_CLASSIFICATION_POLICY.md). Everything you
push here is public, and publishing something by mistake cannot be undone. Then look at
[scripts/README.md](scripts/README.md) and [registers/README.md](registers/README.md).

### 3. Build the pages and look at them (minutes 25 to 40)

Folder: repository root. This step needs one Python package, `markdown`. A virtual
environment keeps it out of your system Python; `.venv/` is already ignored by Git.

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install markdown
make preview
make site-check
```

Expected result:

- `make preview` prints a line starting with `build_site: preview, 6 documents, 9 pages`
  and ending with `OK`.
- `make site-check` prints `build_site --check: OK`.

Open `_site/index.html` in a browser. You see the research library with six publications,
plus the Methodology and Capability Register pages. `_site/` is never committed.

### 4. See where the data lives (minutes 40 to 60)

Open `registers/publications.json` (the list of publications) and
`registers/vocabulary.json` (the terms that must be used exactly as written). Then read
[docs/13_WAVE1_READINESS.md](docs/13_WAVE1_READINESS.md): what is built, and what waits
for a named person.

## Reading order after the first hour

1. [README.md](README.md) - what this repository is, claim classes, folder map.
2. [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) - how the folders fit together.
3. [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) - commands, tests and frequent errors.
4. [CONTRIBUTING.md](CONTRIBUTING.md) and
   [docs/01_BRANCH_STRATEGY.md](docs/01_BRANCH_STRATEGY.md) - what is accepted, house
   style, branch names.
5. [docs/06_CANONICAL_URL_MAP.md](docs/06_CANONICAL_URL_MAP.md) - the web addresses.
6. [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) and
   [docs/05_ROLLBACK.md](docs/05_ROLLBACK.md) - how pages go online and come back.

## A safe first change

Fix a typing mistake or an unclear sentence in one of these files:

- `README.md` or `SUPPORT.md`
- `docs/README.md` or `docs/DEVELOPMENT.md`

Do **not** start with the argument of a published paper, a slug in
`registers/publications.json`, or `docs/07_CLASSIFICATION_POLICY.md`.

## How to propose your change

If you cannot push to this repository, first press **Fork** on its GitHub page and clone
your fork instead. The steps are then the same.

1. Create a branch. Folder: repository root.

   ```bash
   git switch main
   git pull --ff-only
   git switch -c docs/fix-readme-wording
   ```

   Expected result: `Switched to a new branch 'docs/fix-readme-wording'`.

2. Edit the file. If you changed anything in `registers/`, also run `make build`, which
   rewrites the generated files.

3. Run the checks again.

   ```bash
   make check
   ```

   Expected result: `Repository conformance: PASS.` and no line starting with `FAIL`.

4. Commit and push. `-S` signs the commit, which
   [docs/01_BRANCH_STRATEGY.md](docs/01_BRANCH_STRATEGY.md) asks for. It works only if
   Git already has a signing key.

   ```bash
   git add README.md
   git commit -S -m "docs(readme): clarify the quick start"
   git push -u origin HEAD
   ```

   Expected result: Git reports the new branch on GitHub.

5. Open the pull request against `main`, on the website or with:

   ```bash
   gh pr create --base main
   ```

   Expected result: `gh` prints the address of the pull request. Complete the template
   honestly, in particular the classification declaration. The checks start, and a code
   owner (`.github/CODEOWNERS`) reviews. Merges are squash merges.

## Key rules

- **Never add information about NEO AI internals that is not already published here.**
- **Never compare NEO AI with a named model or vendor** (checks `CMP-01` to `CMP-04`).
- **Never edit generated files by hand**: `registers/_generated/` and `static/`, except
  the two written files `static/robots.neoai.txt` and `static/robots.mickaelmosse.txt`.
  Run `make build`.
- **Never type claim-class counts by hand**: use `scripts/count_claims.py`. Capability
  statuses come from `registers/capabilities.json`.
- **Never change `archive/`**: its files are kept unmodified.
- **No author approves their own publication.**
- **House style in `content/`**: British spelling, no long dashes, one `# ` heading per
  file, no skipped heading level, dates as `YYYY-MM-DD`, link text is the exact title.

## Common traps

- **Editing `static/sitemap.xml` or `registers/_generated/*.md`**: `make check` and CI
  fail, because these files are compared with what the scripts generate.
- **Running `make preview` without the `markdown` package**: `build_site.py` stops with
  `build_site: python-markdown is required (pip install markdown)`.
- **Using a retired capability key** (for example `brain.router`): check `CAP-03` fails
  and prints the successor.
- **Using a refused synonym** (for example `Provider Independence`): check `VOC-01`
  fails. Use the term of `registers/vocabulary.json`.
- **Thinking that a tag puts the site online**: it does not, and there is no
  `make deploy`. See [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md).

## Glossary

| Word | Meaning |
|---|---|
| NEO AI, LILI | The system this research is about, and its conversational face. Neither runs from this repository |
| Corpus | All the texts in `content/` |
| Publication identifier (`PUBID`) | The permanent name of a document, for example `NEO-AI-P-007` |
| `R`, `P`, `TN` | Research paper, institutional publication, technical note |
| Claim class | The tag `[E]`, `[A]`, `[D]` or `[O]` on a statement. See [README.md](README.md) |
| Capability status | `S1` to `S5`, how mature a capability is. See [README.md](README.md) |
| Register | A JSON file in `registers/` that holds the official list of something |
| Slug | The last part of a page address. Frozen at first publication |
| Canonical URL | The one official address of a page |
| Gate A, B, C | The machine check, the independent read of one document, and the read of a whole release. See [docs/03_PUBLICATION_WORKFLOW.md](docs/03_PUBLICATION_WORKFLOW.md) |
| Wave 1 | The first group of six publications |
| Deferral | A known failure, declared in `scripts/known_deferrals.json`, that does not stop CI but stops a release |
| CI | Continuous integration: the checks GitHub runs on a pull request |
| JSON-LD | Structured data that search engines read, in `schema/` |
| SEO | Search engine optimisation: sitemaps, feeds and similar files |
| gitleaks, Semgrep | Two scanners, for secrets and for unsafe code |

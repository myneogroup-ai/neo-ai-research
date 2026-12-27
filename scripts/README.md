# Scripts

Python 3 scripts that validate, count, index, render, and check the `neo-ai-research`
corpus. All scripts except `build_site.py` use the Python standard library only.

## Main files

| File | Role | Third-party deps |
|---|---|---|
| `verify_public.py` | Conformance gate: classification (`CLS-*`), vendor comparisons (`CMP-*`), style (`STY-*`), register alignment (`REG-*`), vocabulary (`VOC-*`), capability keys/statuses (`CAP-*`), claim density (`CLM-*`), structure (`STR-*`), and deferral liveness (`DEF-01`). Supports `--self-test` and `--strict`. | None |
| `build_indexes.py` | Generates 7 Markdown index files under `registers/_generated/` from `registers/*.json`. Supports `--check`. | None |
| `gen_seo.py` | Generates sitemaps, Atom 1.0 feeds, `static/llms.txt`, and `static/capabilities.json`. Asserts no version-pinned `/v1.` URL enters a sitemap. Supports `--check`. | None |
| `build_site.py` | Renders the 6 `publish: true` Wave 1 documents plus Methodology, Capability Register, and `/research/` index into `_site/`. Supports `--preview`, default production mode (with `.htaccess` `/id/<PUBID>` 302 rules), `--out`, and `--check`. | `python-markdown` 3.x |
| `count_claims.py` | Counts `[E]`, `[A]`, `[D]`, and `[O]` tags in a publication file (excluding `| Claim-class counts` rows) for front matter. | None |
| `check_slugs_frozen.py` | Compares current `registers/publications.json` slugs against a previous release JSON file; fails if any slug changed or ID vanished. | None |
| `known_deferrals.json` | Declared temporary deferrals for `verify_public.py` (currently empty: `"deferrals": []`). `--strict` treats all deferrals as failures. | Data file |

## Environment variables

None of the Python scripts in this folder read environment variables.

## How to test

Run all commands from the repository root (`neo-ai-research/`):

```bash
# Self-test detector rules + conformance + index/SEO drift checks
make check

# Release-mode conformance (deferrals fail)
make release

# Test both preview and production HTML rendering in a temp directory
make site-check

# Check a single publication's claim-class counts
python3 scripts/count_claims.py content/papers/model-intelligence-to-system-intelligence.md
```

Exit codes: `verify_public.py` returns `0` (pass), `1` (failure), or `2` (missing
`content/` or `registers/`). `check_slugs_frozen.py` returns `0`, `1`, or `2` (bad CLI
args). All other scripts return `0` on success and `1` on failure.

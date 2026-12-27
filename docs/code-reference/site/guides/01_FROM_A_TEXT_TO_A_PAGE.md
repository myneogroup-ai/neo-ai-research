# From a text to a public page

> State described: `main` at `d410b188`, read on 2026-12-27. Written by Claude from the code.

This guide explains what each script does with a text of the corpus, and where the automatic part stops.

## The path

```mermaid
flowchart TD
  T[Text in content/] --> V[verify_public.py]
  R[Registers in registers/] --> V
  V -->|a finding| X[The check fails]
  V -->|no finding| G[build_indexes.py and gen_seo.py]
  R --> G
  G --> F[Generated files, kept in Git]
  T --> S[build_site.py]
  R --> S
  S --> P[Private preview]
  S --> W[Final site, in _site/]
```

A text is published only when its line in `registers/publications.json` says `"publish": true`. A text without a line in the register is refused.

## What each command does

| Command, from the root | Result |
|---|---|
| `make verify` | Tests the detectors, then checks the corpus |
| `make build` | Writes the indexes and the discovery files again |
| `make check` | Runs `verify`, then checks that the generated files are up to date |
| `make release` | The same, but an accepted exception is a failure |
| `make preview` | Builds the private reading copy. Needs the Python package `markdown` |
| `make site` | Builds the final site in `_site/`. Needs the same package |

## What the conformance check covers

| Code | Subject |
|---|---|
| `CLS` | Nothing private: credentials, machine paths, internal references |
| `CMP` | No comparison with another product, no measurement |
| `STY` | Writing rules: no long dash, British spelling, useful link texts |
| `REG` | Registers that agree with each other and with the files |
| `VOC` | The controlled vocabulary |
| `CAP` | Capability keys and statuses identical to the register |
| `CLM` | Claims marked in every publication |
| `STR` | Files that must exist, and headings in order |
| `DEF` | Accepted exceptions that no longer cover anything |

The writing rules cover `content/` only. The `CLS` and `CMP` checks also read `docs/` and the data files.

## Limits

- `deploy.yml` and `rollback.yml` print the steps and send nothing to a server. [Deployment](../../../DEPLOYMENT.md) says the same.
- Two steps of `build.yml` also print a message only: the reading without JavaScript, and the comparison of the structured data with the page.
- The date of the sitemaps and feeds is written by hand in `gen_seo.py`.
- The check recognises known forms of text. It does not understand meaning, so a person still reads each publication.

# Dasar Pemrograman Nim / Learning Nim

A bilingual book about the [Nim](https://nim-lang.org) programming language. The book is for readers
who write code in another language. It is also for readers who never used a language that compiles to
native code.

## What this is

The repository holds the full source of *Dasar Pemrograman Nim* and its English edition *Learning
Nim*. It assumes that you write code in some language. It focuses on what is different in Nim. The
topics are static types, `result`, semantics of values and references, macros, and the move from a
single file to a package.

The two editions stay side by side. A script checks that both editions keep the same shape: the same
chapter files, headings, and code blocks. The build compiles every example and compares the output on
each change, so the code in the book runs.

Read it online: [Indonesian](https://nim.qouver.com) and [English](https://nim.qouver.com/en).
Download: [ID PDF, 414 pages](https://nim.qouver.com/Dasar-Pemrograman-Nim.pdf),
[EN PDF, 406 pages](https://nim.qouver.com/en/Learning-Nim.pdf), or from
[GitHub Releases](https://github.com/nferdazel/nim-id/releases).

What it is not: it is not a reference manual for the standard library. It does not cover the C++ or
JavaScript backend, except the chapter that introduces them. The book is self-published, free online,
and has no ISBN.

## Status

The version is in `VERSION` at the root. Every release tags `vX.Y.Z`. Both editions cover the full
published chapter list. The parity gate keeps them in step. No chapter is half translated.

## Architecture

The book is a Quarto project. The build renders it twice, once per language, from one shared example
corpus:

| Part | Contents |
|---|---|
| `books/id/` | Quarto project for the Indonesian edition, site root |
| `books/en/` | Quarto project for the English edition, served at `/en/` |
| `examples/` | One program per code block, grouped by chapter, with expected output files |
| `assets/` | Shared CSS, Typst partials and skip-link pages, copied into each book at build |
| `tools/` | Build and verification scripts |
| `ops/` | Caddy block, VPS setup, static deploy script |

The text starts in Indonesian. A translation produces the English edition. Both editions share the
code; only the prose is translated. A parity script stops the build when the two editions do not have
the same shape.

Why it has this shape: Quarto with Typst is one source and two outputs, so the site and the PDF
cannot differ. The editions are two Quarto projects, not one project with a profile, because a Quarto
book needs `index.qmd` at the project root. Quarto ignores a per-format `output-dir`. Deployment uses
only the static part of the golden contract: ref guard, `flock`, fetch/reset, symlink swap, and
health check. A static site has no container, so there is no `:local`/`:prev` image to keep. For the
same reason there is no `apps/` and `modules/` split: a book has no backend and no database.

Inside the book:

| Part | Chapters | Topics |
|---|---|---|
| A: Fundamentals | 16 | installation, the edit-compile-run loop, types, `string`, control flow, `array`/`seq`, procedures, tuples, objects, enums and sets |
| B: Intermediate | 17 | modules, exceptions, iterators, closures, generics, templates, macros, concepts, references, memory management, the standard library, files and processes, testing, async, C FFI, the JavaScript backend |
| C: Practice | 10 | CLI tools, HTTP APIs, SQLite, Nimble packages, benchmarking, cross-compilation, regex, time and randomness, threads, a final project |
| Appendices | 5 | exercise answers, glossary, cheat sheet, Nim for programmers from other languages, further reading |

That is 43 chapters and 323 example programs.

## Repository layout

```text
books/     Quarto projects: id/ (site root) and en/ (served at /en/), same file names
assets/    shared ku.css, Typst partials, and skip-link pages, copied into each book at build
examples/  323 example programs grouped by chapter, with .expected / .expected-error files
tools/     build and verification scripts (see Quality gates)
ops/       Caddy block, VPS setup, and the static deploy script
docs/      writing guide, glossary source, publishing standards, release and VPS notes
public/    rendered site and PDFs (build output, not committed)
```

## Local development

### Prerequisites

[Quarto](https://quarto.org) 1.10.19, [Nim](https://nim-lang.org/install.html) 2.4.2, and Python 3. A
few examples also need Node (JavaScript backend) and libsqlite3 (the database chapter). If Quarto is
not on `PATH`, set `QUARTO=/path/to/quarto`.

### Quickstart

```sh
./task site       # render both editions into public/
./task pdf        # render both PDFs with Typst
./task check      # every gate: glossary, parity, examples, appendix, then the site
./task examples   # compile and verify every example
./task dev        # local preview of books/id with auto-reload
./task release    # bump VERSION from commit messages, then commit and tag
```

`./task help` lists the rest. `task` is a POSIX script, so the same command runs on a laptop and in
CI.

## Configuration

The build reads one environment variable: `QUARTO`. Set it to the path of the Quarto binary when
Quarto is not on `PATH`. No other setting exists and no secret is involved. The deploy script
`ops/scripts/deploy-static.sh` reads its variables from the host environment.

## Quality gates

`./task check` runs every gate below. CI runs the same scripts on each push and pull request.

| Script | Guards |
|---|---|
| `tools/verify-examples.sh` | Every example compiles and runs. The standard output matches `.expected`. A failure matches `.expected-error`. |
| `tools/check-parity.py` | Indonesian and English files keep the same headings, code blocks, and cross-file links. |
| `tools/lint-glossary.py` | Rejected terms do not appear in the Indonesian prose. |
| `tools/check-glossary-page.py` | Both glossary pages match the canonical list in `docs/glossary.md`. |
| `tools/check-appendix.py` | Every code block in the exercise answers still compiles. |

CI also runs the shared golden CI/CD contract check over `ops/`. A gitleaks job fails on its own if a
secret enters the repository.

## Deployment

A push to `main` starts the VPS webhook. `ops/scripts/deploy-static.sh` fetches that commit. It
waits for the `Gate` check of that exact SHA. Then it rebuilds both editions on the server. A failed
or missing check leaves the live site unchanged. Then it swaps a symlink to the new release. The
previous release stays available for rollback. `main` requires the `Gate` check. A `v*` tag runs the
same checks in CI and attaches both PDFs to a GitHub Release. Setup steps and the Caddy block are in
`ops/` and `docs/deploy-vps.md`.

## Documentation

- [`DESIGN.md`](DESIGN.md): the visual direction the web CSS and the PDF template follow.
- [`docs/writing-guide.md`](docs/writing-guide.md): chapter template, sentence rules, definition of done.
- [`docs/glossary.md`](docs/glossary.md): the canonical term list the glossary pages mirror.
- [`docs/publishing-standards.md`](docs/publishing-standards.md): what a published edition must satisfy.
- [`docs/release.md`](docs/release.md) and [`docs/deploy-vps.md`](docs/deploy-vps.md): release and VPS notes.
- [`CHANGELOG.md`](CHANGELOG.md): what changed in each published version.

## Security

This repository has no server application, so the attack surface is small: the repository, the CI
workflows, and the deploy script. A leaked credential is a security report. A workflow that can run
foreign code is also a security report. A factual error in a chapter is not. See
[`SECURITY.md`](SECURITY.md).

## Contributing

Open an issue, not a pull request. For anything larger than a typo, describe it in the issue first,
so two people do not write the same chapter. Change any chapter in both editions at the same time.
Keep `./task check` passing. Commit messages use Conventional Commits, because `./task release` reads
them to decide the version bump. The full rules are in [`CONTRIBUTING.md`](CONTRIBUTING.md).

## License

- Book text (`books/`, `docs/`): CC BY-SA 4.0, see [LICENSE](LICENSE).
- Example code (`examples/`, `tools/`, and every code block in the book): MIT, see
  [LICENSE-CODE](LICENSE-CODE).

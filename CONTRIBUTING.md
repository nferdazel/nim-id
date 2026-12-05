# Contributing

Reader corrections improve this book. The most useful reports are the small ones: an example that
stopped working, a confusing term, or a sentence with a typo.

## What you can send

| Type | How |
|---|---|
| Example fails on the latest Nim | Open an issue. Include the Nim version and the `nim r` output. |
| Typos, unclear sentences, inconsistent terms | Send a small pull request with one file. |
| Proposal for a new chapter | Open an issue first, so two people do not write the same chapter. |
| Translation | Open an issue first. A third language needs a structural decision, not only a translation. |

## Before you send

```sh
QUARTO=$HOME/.local/opt/bin/quarto ./task check
```

The command compiles every example in `examples/` and compares the output. Then it renders both
books. If it fails, fix it first. CI runs the same checks.

## Writing a chapter

1. Read [`docs/writing-guide.md`](docs/writing-guide.md): chapter template, sentence rules, and
   the Definition of Done.
2. Add new terms to [`docs/glossary.md`](docs/glossary.md) first. Then use them.
3. Every `{.nim}` block in a chapter must have a matching file in `examples/<chapter>/aNN_name.nim`.
   That file needs `.expected` or `.expected-error`. The conventions are in
   `tools/verify-examples.sh`.
4. Write the Indonesian version in `books/id/chapters/` and the English version in
   `books/en/chapters/`. Both files must have the same name, the same structure, and identical code
   blocks.
5. Code is always English: identifiers, comments, and text inside strings.

## Commit style

Commit messages use Conventional Commits prefixes. `./task release` reads them to decide the version
bump.

```
feat: modules chapter
fix: loops example prints the wrong output on Nim 2.4.2
docs: clarify the closure section
chore: tidy the build scripts
```

`feat!:` or a `BREAKING CHANGE:` line marks a breaking change. The full rules are in
[`docs/release.md`](docs/release.md).

## Branches and pull requests

Do not push directly to `main`. A push to `main` goes to production through the deploy webhook.
Create a branch. Open a pull request. Wait for CI to pass.

## Contribution license

By sending a contribution, you agree that the project license covers it. Book text uses CC BY-SA 4.0
([`LICENSE`](LICENSE)). Code samples use MIT ([`LICENSE-CODE`](LICENSE-CODE)). Do not send text or
code with a copyright that is not yours.

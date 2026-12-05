# Security policy

## Supported versions

The published site, the current `main` branch, and the latest release tag are supported. Older tags
receive no fixes.

## Reporting a vulnerability

Do not open a public issue for a security problem. Use GitHub private vulnerability reporting:

<https://github.com/nferdazel/nim-id/security/advisories/new> (the repository's **Security** tab, then
**Report a vulnerability**). That channel is enabled on this repository and is private between you
and the maintainer.

A useful report includes:

- What is affected: the site, a CI workflow, the deploy script under `ops/`, or a repository setting.
- What you did and what happened. Include the smallest reproduction.
- The impact that you believe it has. Include any suggested fix.

Do not include real credentials, personal data or a host dump.

## Scope

In scope:

- A committed secret, token or credential anywhere in the repository or its history.
- A workflow in `.github/workflows` that can execute code from a pull request, a fork, or an
  untrusted input.
- `ops/scripts/deploy-static.sh` and `ops/scripts/setup-vps.sh`, as written here.
- Content that is not what the repository claims to ship. One example is a PDF built from a different
  source than the site.
- Anything that can let a stranger publish to the site.

Out of scope:

- A factual error or a typo in a chapter. That is an errata issue, not a security report.
- The host itself: firewall, podman, systemd, Caddy, and TLS.
- The VPS provider and Cloudflare.
- The content of an example program. The examples run on the reader's machine with no privileges. A
  chapter that teaches an unwise action is an editorial problem, not a vulnerability.

## What happens next

The project has a single maintainer, no formal response deadline, and no bug bounty. The maintainer
fixes a confirmed report on `main`. If the fix changes the site, the next deploy publishes it. The
maintainer revokes a leaked credential first. The maintainer removes it from the history after the
revocation, never before.

## Handling

The repository is public and its whole history is public. Treat a secret that entered a commit as
leaked, even if a later commit removes it. `gitleaks` runs in CI on every push and pull request,
before a change reaches `main`.

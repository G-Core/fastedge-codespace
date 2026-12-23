# Security review: workflows and supply chain

This repository is a GitHub template for FastEdge Codespaces and publishes the
`ghcr.io/g-core/fastedge-codespace` image that every Codespace created from it pulls. A defect
in `.github/**` can publish an image nobody reviewed.

Check every change to `.github/**` against the classes below. `workflow-lint.yaml` checks the
classes marked *(linted)* on every pull request; the rest need a reader.

- **C1 PR code on trusted runners or near secrets** *(linted)*. This repository is
  public: no job runs on a self-hosted runner. `pull_request_target` or `workflow_run`
  that checks out PR code while secrets are available is a finding.
- **C2 Secrets handed to movable code** *(linted)*. Every action outside this repository
  is pinned to a full commit SHA (Dependabot keeps the pins current), above all one that
  receives a write token.
- **C3 Floating tools where secrets or publishing are** *(partly linted)*. What the image
  installs is chosen in `.github/codespace-image/`; anything fetched at build time comes
  from a named release, not a script piped to a shell.
- **C4 Untrusted text in scripts** *(linted)*. Workflow inputs and step outputs are never
  interpolated into a `run:` script with `${{ }}`; pass them through `env:`.
- **C5 Poisoned caches** *(partly linted)*. The publish job restores no cache.
- **C6 Secrets in the repository.** No credential in committed files or history. The image
  is pushed with the job's own `GITHUB_TOKEN`; the repository holds no secrets.
- **C7 Over-broad tokens** *(partly linted)*. `permissions:` are the least each workflow
  or job needs; checkouts set `persist-credentials: false`. No workflow uses Vault.
- **C8 Runner and repository settings** *(not lintable)*. Self-hosted runner groups must
  not accept public repositories. Checked in the organisation settings, not in this tree.

The image is published only from `main` (and its weekly rebuild), where the repository
variable `PUBLISH_CODESPACE_IMAGE` is `true`.

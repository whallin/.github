# Image pipeline

Reusable workflows in `.github/workflows/`, called from a repository's own workflow with `uses: whallin/.github/.github/workflows/<name>.yml@<commit>`. Pin to a commit (Renovate moves the pin with `default.json`). The local actions they use live in `.github/actions/`, and the lint and scan settings in `config/` (see `config/README.md`).

## Workflows

| Workflow | What it does | Main inputs |
| --- | --- | --- |
| `image-publish.yml` | Builds an image once, pushes it to ghcr.io by digest, scans it with Trivy, smoke-tests it, then tags it and signs it with keyless cosign. Four jobs: `build`, `verify`, `release`, `after-release`. | `image`, `context`, `file`, `target`, `build-args`, `tags-mode` (`auto`, `commit`, `release`), `version`, `tags`, `smoke`, `verify`, `ignore-file`, `runs-on` (default `ubuntu-24.04`) |
| `version.yml` | Versions a repository from Conventional Commits pull request titles with GitHub tags and releases. Outputs `released`, `version`, `tag`. | `tag-prefix`, `initial-version`, `version`, `draft` |
| `version-publish.yml` | Publishes the draft release `version.yml` made with `draft: true`. | `release-id`, `latest` |
| `security.yml` | actionlint, zizmor, TruffleHog, and optionally OSV-Scanner, Opengrep and a Trivy Dockerfile scan. A pull request fails only on findings it introduces. | `workflows`, `secrets`, `osv`, `opengrep`, `trivy-config`, `path`, `exclude`, `baseline`, `report-only` |
| `pr-hygiene.yml` | Conventional Commits PR title check and optional labeler. | `types`, `require-lowercase`, `product-paths`, `labeler` |
| `repo-health.yml` | Weekly housekeeping: missing standard files, stale issues and pull requests, old run logs and artifacts, old caches. | `dry-run`, `files`, `stale`, `runs`, `caches` |
| `trivy-image-scheduled.yml` | Lists every HIGH and CRITICAL finding of a published image in the job summary; never fails. | `image`, `ignore-file` |

`runs-on` is a plain runner label on every workflow (`ubuntu-slim`, or `ubuntu-24.04` for `image-publish.yml`).

## Publishing an image

The caller grants `contents: read`, `packages: write` and `id-token: write` (the signature). Version tags come only from a GitHub release: run `version.yml` first on a push to the default branch, then call `image-publish.yml` with `tags-mode: release` and `version: ${{ needs.version.outputs.version }}` when `released` is `true`, `tags-mode: commit` otherwise. Pull requests publish nothing.

The signing job runs no caller code and is the only one with `id-token: write`, so the certificate proves the image came from `image-publish.yml`, not from the caller's build steps.

## Verify a published image

The certificate names the reusable workflow, not the caller:

```sh
cosign verify ghcr.io/whallin/<repo>@<digest> \
  --certificate-identity-regexp '^https://github\.com/whallin/\.github/\.github/workflows/image-publish\.yml@' \
  --certificate-github-workflow-repository whallin/<repo> \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

SLSA v1 provenance and an SBOM are attached to the digest (`docker buildx imagetools inspect <image>@<digest>`).

## Renovate

`default.json` is the shared preset: `"extends": ["github>whallin/.github"]`. It groups non-major updates, pins action and image digests, keeps the pinned tool versions in `security.yml` and `trivy-image` current, and groups `whallin/.github` pin bumps into one pull request without automerge.

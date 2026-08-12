# Changelog

## 2026-08-11 - GitHub Owner Documentation Cleanup

- Updated active GHCR examples and accepted image-contract coordinates to the current `ytbits` owner.
- Updated both runtime images' OCI source labels to the current GitHub repository URL.

## 2026-06-30 - Runtime Dependency Refresh

- Updated both runtime images to `ghcr.io/multica-ai/multica-backend:v0.3.29`.
- Updated the Codex runtime image to `@openai/codex@0.142.4` and tagged it as `ghcr.io/<owner>/multica-runtime-codex:v0.3.29-codex-0.142.4-r1`.
- Updated the Claude runtime image to `@anthropic-ai/claude-code@2.1.197` and tagged it as `ghcr.io/tengyue4/multica-runtime-claude:v0.3.29-claude-2.1.197-r1`.
- Updated runtime build, smoke-test, runbook, workflow, and ADR documentation for the refreshed dependency set.

## 2026-05-25 - Runtime GitHub CLI Patch

- Added Alpine `github-cli` to both Codex and Claude runtime images so `gh` is available on `PATH`.
- Bumped the Codex image tag to `ghcr.io/<owner>/multica-runtime-codex:v0.3.6-codex-0.133.0-r3`.
- Bumped the Claude image tag to `ghcr.io/tengyue4/multica-runtime-claude:v0.3.6-claude-2.1.150-r2`.
- Updated runtime build, smoke-test, runbook, and ADR documentation for the unauthenticated GitHub CLI installation.

## 2026-05-25 - Codex Runtime Bubblewrap Patch

- Added Alpine `bubblewrap` to the Codex runtime image so Codex can find the Linux sandbox helper on `PATH`.
- Bumped the Codex image tag to `ghcr.io/<owner>/multica-runtime-codex:v0.3.6-codex-0.133.0-r2`.
- Updated Codex build, smoke-test, runbook, and ADR documentation for the distro-managed sandbox helper.

## 2026-05-25 - Claude Runtime Image Scaffold

- Added a Claude Code runtime image contract for Kubernetes-hosted Multica daemon runtimes.
- Added `docker/claude.Dockerfile` and `docker/claude-entrypoint.sh` for a non-root Multica daemon image based on `ghcr.io/multica-ai/multica-backend:v0.3.6` with `@anthropic-ai/claude-code@2.1.150`.
- Added a GHCR publish workflow for `ghcr.io/tengyue4/multica-runtime-claude:v0.3.6-claude-2.1.150-r1`.
- Scoped Codex and Claude publish workflows so each runtime image only builds when its own Dockerfile, entrypoint, or workflow changes.
- Documented build, pull, smoke-test, runtime environment, security, runbook, and ADR guidance for the Claude image.

## 2026-05-25 - Codex Runtime Image Scaffold

- Added the first Multica runtime image contract for a Codex-based Kubernetes runtime.
- Added `docker/codex.Dockerfile` and `docker/codex-entrypoint.sh` for a non-root Multica daemon image based on `ghcr.io/multica-ai/multica-backend:v0.3.6` with `@openai/codex@0.133.0`.
- Added a GHCR publish workflow for `ghcr.io/<owner>/multica-runtime-codex:v0.3.6-codex-0.133.0-r1`.
- Documented build, smoke-test, runtime environment, security, runbook, and ADR guidance for the first image.

## 2026-05-24 - Bootstrap Repository Guidance

- Added canonical shared contributor and agent guidance for the Multica runtime image repository.
- Documented that the current pass is guidance-only and intentionally defers Dockerfiles, build workflows, image publishing, and versioning policy until the first runtime image contract is defined.
- Clarified that future work should focus on Kubernetes-hosted agent CLI runtimes and avoid browser IDE assumptions.

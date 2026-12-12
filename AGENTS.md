# AGENTS.md

Guidance for AI coding agents working in `shaharia-lab/claude-utils`.

## Project Overview

A collection of self-contained utilities, configurations, and recipes for running Claude Code CLI in isolated or specialized environments. Each utility lives in its own top-level directory with its own `README.md`.

## Directory Layout

- `network-isolation/` — Docker Compose setup running Claude Code inside an internal-only Docker network with all outbound traffic filtered through a Squid allowlist proxy (`Dockerfile`, `docker-compose.yml`, `squid.conf`, `entrypoint.sh`, `workspace/`, `isolation-test.md`, `README.md`).

## Commands

There is no top-level build system or CI workflow. To test `network-isolation/` locally (requires Docker + Docker Compose v2):

```bash
cd network-isolation
docker compose build agent
docker compose up -d proxy
docker compose run --rm agent -p "print the claude version" --dangerously-skip-permissions
docker compose down
```

## Git hooks

Install the local pre-commit and pre-push hooks once per clone:

```bash
pre-commit install --install-hooks
```

- **Commit stage (`pre-commit`)**: hygiene checks (`check-merge-conflict`, `check-case-conflict`, `check-added-large-files`, `detect-private-key`, `check-yaml`, `no-commit-to-branch`) and `.env` file guard.
- **Push stage (`pre-push`)**: no CI workflows exist today; keep `.pre-commit-config.yaml` in sync if CI is added later.

## Conventions & Security

- Pin all container base images in `Dockerfile` and `docker-compose.yml` by immutable `@sha256:` digest (never unpinned `:latest`).
- Pin the `@anthropic-ai/claude-code` npm version in `network-isolation/Dockerfile` (`CLAUDE_CODE_VERSION` build arg) for reproducible images.
- Keep the host `~/.claude` / `~/.claude.json` read-only mounts clearly documented as a deliberate trust boundary in `network-isolation/README.md`.
- Every new utility must live in its own top-level directory with a `README.md` explaining prerequisites, usage, and security trade-offs.
- If a GitHub Actions workflow is ever added, set top-level `permissions: { contents: read }`, pin all actions by full 40-char commit SHA, and add `github-actions` to `.github/dependabot.yml`.

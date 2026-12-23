# AGENTS.md

## Repository purpose

This repository is a **prototype** for Git-based content publishing: a FastAPI service that writes a Markdown post into a local Git repository and commits/pushes it. It is being retained to evolve into a future publishing component.

## Current state

- Tracked source: `main.py` and `.gitignore` only.
- No dependency manifest, tests, CI, or license file exists.
- The endpoint is unauthenticated and uses hard-coded local paths.
- Prototype behavior and security limitations are documented in `README.md`; future work is in `PLAN.md`.

## Guidance for agents

- Clearly separate **current prototype behavior** from **future plans** in documentation and changes.
- Do not represent planned features (authentication, configuration, validation, tests) as already implemented.
- Keep changes consistent with the minimal single-file structure unless the task explicitly calls for broader work.
- Never commit secrets, credentials, tokens, or machine-specific private data.
- Do not claim a license or add licensing terms without an explicit decision from the repository owner.
- Keep documentation in English.
- Do not run builds or installs unless explicitly requested and justified.
- Preserve existing user work and avoid unnecessary rewrites.

## Known constraints to respect

- The API currently accepts all fields as query parameters.
- Front matter values are interpolated without escaping.
- Git operations occur directly against the service's configured working repository and `origin` remote.
- Error handling returns raw exception details.

## When changing the service in the future

Prioritize the security and reliability work in `PLAN.md`, especially authentication, input validation/front matter escaping, configurable settings, concurrency safety, and rollback/error handling. Add tests and dependency pinning before claiming production readiness.

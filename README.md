# git-update

![Status: prototype](https://img.shields.io/badge/status-prototype-orange)
![Python](https://img.shields.io/badge/Python-3-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-HTTP%20API-009688)
![GitPython](https://img.shields.io/badge/GitPython-repository%20operations-F05032)

A small **prototype** FastAPI service that writes a Markdown post into a local Git repository, commits it, and pushes it to the `origin` remote.

> **Prototype status:** This is an early, single-file prototype (`main.py`, tagged `v.0.1`). It is intended to be retained as a starting point for future Git-based content publishing. It is not hardened for production and should not be exposed to untrusted networks.

## Current behavior (prototype)

`main.py` defines one endpoint:

```text
POST /git_commit_push/?author=...&title=...&description=...&text=...
```

The endpoint:

1. Reads a hard-coded repository path and content directory from the source:
   - repository: `/Users/adiom/Canfly/b`
   - posts: `content/posts/adiom`
2. Creates the posts directory if missing.
3. Generates a random Markdown filename using a UUID hex string.
4. Writes a file with quoted YAML-style front matter (`title`, `description`, `author`, `date`) followed by the post text.
5. Stages and commits the file with GitPython.
6. Pushes to the `origin` remote and returns the generated filename and path.

Russian-language comments and messages are present in the current source; this README describes the behavior in English.

## Running locally (prototype)

No dependency manifest or lockfile is tracked in this repository. The source imports:

- FastAPI
- GitPython
- Python standard library modules

Before running, you would need to install those dependencies yourself, have a non-bare Git repository at the configured path with an `origin` remote and working credentials, and update the hard-coded paths in `main.py`. Running, building, and installing are intentionally out of scope for the current documentation-only change.

## Security limitations

This prototype is **not safe for exposure**:

- **No authentication or authorization.** Anyone who can reach the endpoint can create commits and trigger pushes.
- **Input comes from query parameters** and is not validated, length-limited, or rate-limited.
- **Front matter injection risk.** `author`, `title`, and `description` are interpolated directly into quoted front matter without escaping. Quotes, newlines, or crafted content can break the front matter or inject additional fields.
- **No content sanitization.** `text` is written as-is.
- **Hard-coded local paths** tie the service to one machine and user account; repository initialization failures happen at import time.
- **No concurrency control.** Simultaneous requests can race on the working tree, Git index, commits, and pushes.
- **No transactional rollback.** A failed stage, commit, or push can leave the file or repository in a partial state.
- **Push behavior is implicit.** It pushes the current branch configuration to `origin`; there is no branch allowlist, conflict handling, or retry logic.
- **Information disclosure.** Error responses include raw exception details, and successful responses reveal an absolute filesystem path.
- **Secrets are not managed by the service.** Git credentials are assumed to be available to the process; no secret handling, rotation, or least-privilege configuration is implemented.
- **No tests, CI, linting, dependency pinning, or license file** are tracked.

## Future direction

The project is being retained for subsequent Git-based content publishing work. Planned areas are documented in [PLAN.md](PLAN.md) and include authentication, safer input handling, configurable repository settings, concurrency handling, and operational hardening. These are **future plans, not current capabilities**.

See [AGENTS.md](AGENTS.md) for repository guidance.

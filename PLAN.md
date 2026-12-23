# PLAN.md

This plan distinguishes the **current prototype** from **future work**. Nothing below is implemented in the current tracked source unless explicitly stated under "Current prototype".

## Current prototype (implemented)

- Single FastAPI endpoint `POST /git_commit_push/` in `main.py`.
- Accepts `author`, `title`, `description`, and `text` as query parameters.
- Writes a UUID-named Markdown file with unescaped front matter under a hard-coded repository/content path.
- Stages and commits the file with GitPython, then pushes to `origin`.
- Returns the filename and absolute path, or raw error details on failure.

## Direction

Retain this repository as the basis for **Git-based content publishing**. Evolve the prototype deliberately, with security and configuration work first. Do not treat it as production-ready until the items below are addressed and verified.

## Future work (not implemented)

### 1. Authentication and authorization

- Add an authentication mechanism appropriate to the deployment environment (for example, API keys or signed tokens).
- Enforce authorization for publishing and Git push actions.
- Define credential handling and least-privilege access for Git remotes.
- Avoid exposing authentication details in logs or errors.

### 2. Configuration

- Remove hard-coded paths; load repository path, content path, branch, and remote from configuration/environment variables.
- Validate configuration at startup with clear errors.
- Document required repository layout and remote setup.
- Support explicit branch targeting rather than implicit current-branch pushes.

### 3. Input validation and content safety

- Move sensitive inputs out of query strings as appropriate and define request/response schemas.
- Validate and limit lengths of all fields.
- Escape or safely serialize front matter values to prevent injection and malformed metadata.
- Decide how post text is sanitized or constrained.
- Generate safe filenames and prevent path traversal.

### 4. Git reliability and concurrency

- Serialize or lock publishing operations to avoid index/working-tree races.
- Handle push conflicts, retries, and network failures explicitly.
- Define rollback or cleanup behavior for partial failures.
- Ensure pushes target a configured branch and respect repository state.

### 5. Error handling and observability

- Return safe, structured errors without exposing raw exceptions or absolute paths.
- Add logging that avoids secrets and sensitive content.
- Add basic health and readiness endpoints if operationally useful.

### 6. Project hygiene

- Add a dependency manifest and lockfile.
- Add automated tests covering validation, Git operations, and failure paths.
- Add CI checks and static analysis/linting.
- Decide on licensing explicitly; no license file is currently present.
- Keep documentation in English and clearly distinguish prototype behavior from planned features.

## Non-goals for now

- Building or installing dependencies as part of documentation-only updates.
- Changing application behavior or licensing without an explicit request.
- Storing secrets or credentials in the repository.

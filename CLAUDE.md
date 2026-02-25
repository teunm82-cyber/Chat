# CLAUDE.md

This file provides guidance for AI assistants (Claude and others) working in this repository.

## Repository Overview

**Repository**: teunm82-cyber/Chat
**Status**: Freshly initialized — no source code added yet.
**Remote**: `http://local_proxy@127.0.0.1:60956/git/teunm82-cyber/Chat`

The repository currently contains only a `.gitkeep` placeholder. This CLAUDE.md serves as the foundational documentation to be updated as the project grows.

---

## Git Workflow

### Branch Conventions

- Feature branches must follow the pattern: `claude/<description>-<SESSION_ID>`
- Never push directly to `main` or `master`
- Always use `git push -u origin <branch-name>` when pushing

### Commit Conventions

- Use clear, imperative commit messages (e.g., "Add authentication middleware")
- Reference the Claude session URL at the end of commit messages:
  ```
  https://claude.ai/code/session_<SESSION_ID>
  ```
- Stage specific files rather than `git add -A` to avoid accidentally committing secrets

### Safe Git Practices

- Never skip hooks with `--no-verify`
- Never force-push to `main`/`master`
- Prefer creating new commits over amending published ones
- Resolve merge conflicts rather than discarding changes

---

## Development Principles

### Code Quality

- Keep solutions simple — only add complexity when the task requires it
- Do not add features, refactors, or improvements beyond what is explicitly requested
- Avoid over-engineering: three similar lines is better than a premature abstraction
- Do not add docstrings, comments, or type annotations to unchanged code
- Only validate at system boundaries (user input, external APIs) — trust internal guarantees

### Security

- Never introduce command injection, XSS, SQL injection, or other OWASP Top 10 vulnerabilities
- Do not commit secrets, credentials, or `.env` files
- Avoid hardcoded credentials in source code

### File Management

- Prefer editing existing files over creating new ones
- Read files before modifying them
- Do not create documentation files (`.md`) unless explicitly requested

---

## Project Structure (to be updated as files are added)

```
Chat/
├── .gitkeep          # Placeholder — remove once real files are added
└── CLAUDE.md         # This file
```

As the project grows, update this section to reflect:
- Source directories and their purpose
- Configuration files
- Entry points
- Test locations

---

## Technology Stack (to be determined)

Document the following once the stack is chosen:

| Area | Technology |
|------|-----------|
| Language | TBD |
| Framework | TBD |
| Package manager | TBD |
| Testing | TBD |
| Linting/Formatting | TBD |
| Database | TBD |

---

## Common Commands (to be filled in)

### Install dependencies
```bash
# Add once a package manager is configured
```

### Run development server
```bash
# Add once a framework is in place
```

### Run tests
```bash
# Add once a test framework is configured
```

### Lint / format
```bash
# Add once linting is configured
```

### Build for production
```bash
# Add once a build process is set up
```

---

## Environment Variables

Document required environment variables here as they are introduced. Use a `.env.example` file in the repo and never commit a real `.env`.

```
# Example format:
# DATABASE_URL=
# API_KEY=
# PORT=
```

---

## AI Assistant Instructions

When working in this repository:

1. **Read before editing** — always read a file before modifying it
2. **Minimal changes** — only change what is needed for the task
3. **Ask on ambiguity** — if requirements are unclear, ask rather than guessing
4. **No destructive actions without confirmation** — `git reset --hard`, `rm -rf`, force pushes, etc. require explicit user approval
5. **Update this file** — after significant structural changes, update the relevant sections in CLAUDE.md to reflect the new state

---

*Last updated: 2026-02-25 — initial creation on empty repository*

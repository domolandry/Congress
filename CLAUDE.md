# CLAUDE.md — Congress Repository

This file provides guidance for AI assistants (Claude and others) working in this repository.

## Repository Status

This repository is currently in its **initial state** — no source files, dependencies, or configuration have been committed yet. This CLAUDE.md should be updated as the project takes shape.

- **Remote:** `http://local_proxy@127.0.0.1:40921/git/domolandry/Congress`
- **Owner:** `domolandry`
- **Active branch:** `claude/add-claude-documentation-jn5TA`

---

## Development Branch Convention

Branch names follow the pattern:

```
claude/<short-description>-<session-id>
```

Always develop on the branch specified in your task context. Never push to `main` or another branch without explicit permission.

```bash
# Push to the designated branch
git push -u origin claude/<branch-name>
```

If a push fails due to a network error, retry with exponential backoff: 2s → 4s → 8s → 16s.

---

## Project Overview

> **TODO:** Update this section once the project is initialized.

The repository is named **Congress**, which may relate to:
- Legislative data (US Congress bills, votes, members)
- A web application or API for congressional tracking
- Data pipelines ingesting public data from sources like congress.gov or ProPublica

---

## Codebase Structure

> **TODO:** Document directories and their purposes once source files exist.

Expected structure (to be confirmed):

```
Congress/
├── CLAUDE.md           # This file
├── README.md           # Human-facing project documentation
├── .env.example        # Environment variable template
├── src/                # Application source code
├── tests/              # Test suite
├── scripts/            # Utility/automation scripts
└── docs/               # Extended documentation
```

---

## Getting Started

> **TODO:** Fill in setup instructions when the project stack is chosen.

```bash
# Clone the repo
git clone <remote-url>
cd Congress

# Install dependencies (update command for chosen stack)
# npm install | pip install -r requirements.txt | cargo build | go mod download

# Copy and configure environment variables
cp .env.example .env

# Run the application
# npm start | python main.py | cargo run | go run .
```

---

## Running Tests

> **TODO:** Update once the test framework is established.

```bash
# Run all tests
# npm test | pytest | cargo test | go test ./...

# Run with coverage
# npm run test:coverage | pytest --cov | cargo tarpaulin
```

Always run tests before committing changes.

---

## Environment Variables

> **TODO:** Document required environment variables once `.env.example` exists.

Sensitive values must never be committed. Use `.env` locally (already in `.gitignore`) and CI secrets for deployment.

---

## Coding Conventions

Until project-specific conventions are established, follow these defaults:

- **Commits:** Use clear, imperative commit messages (`Add X`, `Fix Y`, `Remove Z`).
- **Branches:** Use `claude/<description>-<id>` for AI-driven work.
- **Files:** Prefer editing existing files over creating new ones.
- **Secrets:** Never commit API keys, tokens, or passwords.
- **Complexity:** Keep solutions simple — only add abstractions when there are at least three concrete use cases.
- **Comments:** Only comment where logic is non-obvious; let names speak for themselves.

---

## Key Workflows for AI Assistants

1. **Before making changes** — read the relevant files first; never modify code you haven't seen.
2. **After making changes** — run tests and linters if available.
3. **Commit messages** — be descriptive and reference the issue/task when applicable.
4. **Push** — always push to the designated `claude/` branch.
5. **Security** — avoid introducing command injection, XSS, SQL injection, or other OWASP Top 10 issues.
6. **Scope** — only change what was asked; avoid refactoring unrelated code.

---

## Updating This File

Update CLAUDE.md whenever:
- A new language, framework, or tool is added to the project
- Build, test, or deployment commands change
- New coding conventions are adopted
- The directory structure changes significantly

Keep this file concise and accurate — it is the primary onboarding document for AI assistants.

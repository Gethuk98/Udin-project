# CLAUDE.md

This file provides guidance for AI assistants (Claude Code and others) working in this repository.

## Project Overview

**Repository:** `Gethuk98/udin-project`
**Status:** Early initialization — no technology stack has been committed yet.

The project has a single initial commit and a bare `README.md`. All structural and architectural decisions are still to be made. Update this file whenever the stack, conventions, or workflows are established.

---

## Repository Layout

```
/
├── README.md      # Project title only — expand as the project grows
└── CLAUDE.md      # This file
```

As directories and files are added, document them here.

---

## Branch Strategy

| Branch | Purpose |
|--------|---------|
| `main` | Stable, production-ready code |
| `claude/*` | AI-assisted feature/task branches |

- **Always develop on a feature branch**, never directly on `main`.
- Current AI working branch: `claude/add-claude-documentation-9QT2s`
- Branch naming convention: `<author-or-type>/<short-description>` (e.g., `feat/user-auth`, `fix/login-bug`)

---

## Git Workflow

```bash
# Start new work
git checkout -b feat/<description>

# Commit with descriptive messages
git commit -m "feat: add user authentication module"

# Push and set upstream
git push -u origin <branch-name>
```

### Commit Message Style

Use [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>: <short summary>

[optional body]
```

| Type | When to use |
|------|-------------|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation only |
| `refactor` | Code change that neither fixes a bug nor adds a feature |
| `test` | Adding or updating tests |
| `chore` | Tooling, dependencies, config |
| `ci` | CI/CD changes |

---

## Development Setup

> This section will be filled in once the technology stack is decided.

Placeholder checklist for when setup is established:
- [ ] Document prerequisites (Node version, Python version, etc.)
- [ ] Document install steps (`npm install`, `pip install`, etc.)
- [ ] Document how to run the dev server
- [ ] Document environment variables (create `.env.example`)

---

## Testing

> This section will be filled in once a test framework is chosen.

Placeholder:
- [ ] Document how to run the full test suite
- [ ] Document how to run a single test file
- [ ] Document coverage requirements

---

## Code Style & Linting

> This section will be filled in once linting/formatting tools are configured.

General principles to follow until tooling is set up:
- Keep functions small and focused on a single responsibility.
- Prefer explicit over implicit.
- Name things clearly — avoid abbreviations unless universally understood.
- Do not add comments that restate what the code does; only comment *why* when logic is non-obvious.

---

## AI Assistant Guidelines

When working in this repository, AI assistants should:

1. **Read before editing.** Never modify a file without reading it first.
2. **Stay in scope.** Do not refactor or "improve" code that was not part of the requested change.
3. **No speculative abstractions.** Do not create helpers, utilities, or wrappers for one-off operations.
4. **No unsolicited comments or docstrings.** Only add documentation where explicitly asked or where logic is genuinely non-obvious.
5. **Prefer editing over creating.** Avoid creating new files unless absolutely necessary.
6. **Confirm before destructive actions.** Always ask before deleting files, force-pushing, or modifying shared infrastructure.
7. **Small, targeted commits.** Each commit should represent one logical change.
8. **Update this file** whenever you establish or change a convention, add a major dependency, or define a new workflow.

---

## Environment & Secrets

- Never commit `.env` files, secrets, API keys, or credentials.
- Provide an `.env.example` with placeholder values when environment variables are required.
- Add `.env` to `.gitignore` as soon as environment variables are introduced.

---

## Contact & Repository

- **GitHub:** `gethuk98/udin-project`
- **Primary branch:** `main`

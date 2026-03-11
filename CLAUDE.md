# CLAUDE.md

This file provides context and guidance for AI assistants (Claude and others) working in this repository.

## Repository Overview

- **Remote**: `myxin1/Claude` (hosted at local proxy)
- **Status**: New repository — no source files committed yet
- **Primary branch**: `main` (or as established by first commit)
- **Working branch pattern**: `claude/<task-id>-<slug>` for AI-driven work

## Development Branch Convention

When working on tasks as an AI assistant:

1. Develop on the designated feature branch (e.g. `claude/claude-md-mmljurbgqfg7i793-EtCky`)
2. Commit with clear, descriptive messages
3. Push to the same branch: `git push -u origin <branch-name>`
4. Branch names must start with `claude/` for AI sessions

## Git Workflow

```bash
# Check current branch before making changes
git branch

# Stage and commit changes
git add <files>
git commit -m "descriptive message"

# Push to remote
git push -u origin <branch-name>
```

### Commit Message Style

- Use imperative mood: "Add feature" not "Added feature"
- Keep the subject line under 72 characters
- Reference the task or context when relevant

## Project Structure

> This section will be updated as the codebase grows.

Currently the repository contains only:
- `CLAUDE.md` — this file

## Development Workflows

### Adding New Code

When source files are added, update this document to reflect:
- Project language and framework
- Directory layout and key modules
- How to install dependencies
- How to run tests
- How to build or start the project

### Testing

Document test commands here once a test framework is in place. Always run tests before committing.

### Linting / Formatting

Document linter and formatter commands here once tooling is configured. Follow the established code style strictly.

## Key Conventions for AI Assistants

- **Read before editing**: Always read a file before modifying it.
- **Minimal changes**: Only change what is needed; avoid unnecessary refactors.
- **No invented structure**: Do not create files or directories that weren't requested.
- **Security**: Never introduce command injection, XSS, SQL injection, or other OWASP vulnerabilities.
- **No secrets**: Never commit credentials, tokens, or `.env` files.
- **Update this file**: When the project structure or workflows change significantly, update CLAUDE.md.

## Updating This File

When the codebase evolves, revisit and update the following sections:
1. **Repository Overview** — purpose, language, framework
2. **Project Structure** — directory tree and key files
3. **Development Workflows** — install, run, test, build commands
4. **Key Conventions** — language-specific or framework-specific patterns

# CLAUDE.md — AI Assistant Guide for PandaSub-IL

This file provides guidance for AI assistants (Claude Code and others) working in this repository.

## Project Overview

**PandaSub-IL** is a project in early/bootstrap stage. As of the initial commit, no source code, dependencies, or configuration files have been added yet. This document will grow as the project evolves.

- **Repository**: `matan230595/pandasub-il`
- **Primary branch**: `main`
- **Current state**: Empty scaffold (README only)

## Git Conventions

### Branch Naming
Feature branches follow the pattern `claude/<feature-slug>-<ID>` for AI-generated branches. Prefer kebab-case for all branch names.

### Commit Signing
All commits are **signed with SSH keys**. Never skip signing (`--no-gpg-sign`) unless the user explicitly requests it.

### Commit Messages
Write clear, imperative-mood commit messages:
- Good: `Add user authentication flow`
- Bad: `added some stuff`, `WIP`, `fix`

Always append the Claude Code session URL at the end of AI-generated commit messages.

### Push Workflow
Always push with tracking: `git push -u origin <branch-name>`

Retry on network failure up to 4 times with exponential backoff (2s, 4s, 8s, 16s).

## Development Workflow

Since the project is in its bootstrap phase, the first contributor to set up the stack should:

1. Initialize the package manager / dependency file (`package.json`, `pyproject.toml`, `go.mod`, etc.)
2. Add a `.gitignore` appropriate for the chosen tech stack
3. Create a `.env.example` documenting all required environment variables
4. Set up a basic CI/CD configuration (GitHub Actions recommended)
5. Update this `CLAUDE.md` with the actual stack, commands, and conventions

## For AI Assistants

### Before Making Changes
- Always read a file before editing it
- Do not add features or refactor beyond what is explicitly requested
- Do not create files unless absolutely necessary
- Prefer editing existing files over creating new ones

### Security
- Never commit secrets, API keys, or credentials
- Validate all user input at system boundaries
- Avoid introducing OWASP Top 10 vulnerabilities (XSS, SQL injection, command injection, etc.)

### Code Style (Update When Stack Is Chosen)
This section should be populated once a language/framework is decided. Typical entries include:
- Formatter and linter commands
- Naming conventions (camelCase, snake_case, PascalCase)
- Import ordering rules
- File naming conventions

### Testing (Update When Stack Is Chosen)
This section should be populated once a testing framework is set up. Typical entries include:
- Command to run all tests
- Command to run a single test file
- Where test files live and their naming convention
- Coverage requirements

## Updating This File

Whenever a significant structural change is made to the project (new tech stack, new tooling, new conventions), update the relevant section of this file so it reflects the current state of the codebase.

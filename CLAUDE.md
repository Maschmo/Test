# CLAUDE.md

## Repository Overview

This is a test repository (`Maschmo/Test`). It currently contains no application source code, build configuration, or CI/CD pipelines. It serves as a sandbox/test workspace.

## Current State

- **Files:** `README.md` (note: currently contains RTF markup, not Markdown), `.DS_Store`
- **Commits:** 3 total, dating from November 2012
- **Author:** Martin Schmöller

## Project Structure

```
/
├── README.md       # Project readme (needs conversion from RTF to Markdown)
├── .DS_Store       # macOS metadata (should be gitignored)
└── CLAUDE.md       # This file
```

## Known Issues

- `README.md` contains RTF (Rich Text Format) content instead of valid Markdown. It should be rewritten with actual project description content.
- `.DS_Store` is committed to the repository. It should be added to `.gitignore`.

## Development Guidelines

### Git Conventions

- Commit messages should be concise and descriptive.
- Avoid committing OS-specific metadata files (`.DS_Store`, `Thumbs.db`).

### For AI Assistants

- There is no build system, test suite, or linter configured.
- No language or framework has been chosen yet — confirm with the user before adding any.
- When adding new code or tooling, create a `.gitignore` appropriate for the chosen language/framework.

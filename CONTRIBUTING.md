# Contributing

Thanks for contributing to JARVIS.

## Branching Model
- main: release-ready only.
- dev: integration branch for upcoming changes.
- feature/<name>: new features (branch from dev).
- fix/<name>: bug fixes (branch from dev).
- hotfix/<name>: urgent fixes off main, then merge back to dev.

## Pull Requests
- PRs required for non-trivial changes.
- Keep PRs small and focused.
- All checks must pass before merge.

## Commit Style
Use Conventional Commits:
- feat: new feature
- fix: bug fix
- docs: documentation
- chore: tooling or maintenance

Examples:
- feat: add wake word sensitivity config
- fix: handle missing microphone device
- docs: update roadmap

## Local Setup (Short Version)
- Python 3.11+ for backend.
- Node.js 20+ and Rust for desktop.
- Ollama installed locally for LLM.

## Code Style
- Python: ruff + mypy.
- TypeScript: eslint + prettier.

## Review Checklist
- Code compiles and runs locally.
- Tests updated or added when relevant.
- No secrets or personal data committed.

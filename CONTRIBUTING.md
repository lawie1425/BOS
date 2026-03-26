# Contributing to BOS

Thank you for your interest in contributing to BOS. This document explains the preferred workflow for issues, branches, commits, and pull requests to keep contributions consistent and reviewable.

## Workflow

1. Fork the repository and clone your fork.
2. Create a branch with a descriptive name. Examples:
   - `docs/readme-update`
   - `fix/typo-setup`
   - `feat/add-health-check`
3. Make small, focused commits with clear messages. Use a concise prefix like `docs:`, `fix:`, or `feat:`.
4. Push your branch to your fork and open a Pull Request (PR) against `bos-com/BOS:main`.

## Pull Request checklist

- Title follows `type: short description` (e.g., `docs: improve README quick start`).
- The PR description includes a short summary, related issue (if any), and testing steps.
- Keep changes small and focused; prefer multiple PRs for unrelated changes.
- Ensure documentation is updated when behavior or setup steps change.

## Issue guidelines

- Search existing issues before opening a new one.
- Provide steps to reproduce and expected vs actual behavior for bugs.
- For feature requests, explain the problem and the proposed solution.

## Coding standards and tests

If you add code, include tests where applicable and ensure existing tests continue to pass. Include any setup or test commands in the PR description.

## Code of conduct

By contributing you agree to follow the project's code of conduct. Be respectful and constructive.

---
If you have questions, open an issue tagged `help wanted` or contact the maintainers via the repository discussion area.

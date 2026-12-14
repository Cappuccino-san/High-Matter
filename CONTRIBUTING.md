# Contributing to High-Matter

Thank you for your interest in contributing to **High-Matter**!

## Project Structure

High-Matter is a zero-build, single-file HTML5 Canvas & vanilla JavaScript application (`high_matter.html`).

## Development Workflow

1. Fork the repository and create a short-lived branch from `main` (e.g., `feat/my-feature` or `fix/my-fix`).
2. Make your changes in `high_matter.html` or supporting documentation.
3. Use [Conventional Commits](https://www.conventionalcommits.org/) for all commit messages:
   - `feat(missions): add new Rust async mission`
   - `fix(canvas): resolve laser target alignment on resize`
   - `docs(readme): update keyboard shortcuts`
   - `chore(ci): update workflow dependencies`
4. Open a Pull Request against `main` using the PR template and ensure all CI checks pass.

## Verification

Before opening a PR:
- Open `high_matter.html` in a modern browser (Chrome, Firefox, Edge, or Safari) and verify there are no console errors.
- Run a quick syntax check on the embedded JavaScript if you have Node.js installed.
- Ensure no `.env*`, credentials, or temporary files are staged.

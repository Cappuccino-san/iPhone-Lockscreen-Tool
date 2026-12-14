# Contributing to iPhone Lockscreen Tool

Thank you for your interest in contributing! This project is a zero-build, single-file HTML5/JavaScript application (`iphone-lockscreen-tool.html`) that runs 100% locally in the browser.

## Development Workflow

1. Fork the repository and create a branch off `main`:
   ```bash
   git checkout -b feat/your-feature
   ```
2. Make your changes in `iphone-lockscreen-tool.html` (and `README.md` if applicable).
3. Use **Conventional Commits** for all commit messages:
   - `feat(export): add WebP export option`
   - `fix(trim): handle off-black letterbox bars`
   - `docs(readme): update supported iPhone models`
4. Open a Pull Request targeting `main` and complete the PR template checklist.

## Verification

Before opening a PR:
- Open `iphone-lockscreen-tool.html` in a modern browser (Safari, Chrome, or Firefox).
- Click **Run tests** under the download controls and confirm all built-in self-checks pass.
- Ensure CI checks pass on your Pull Request.

## Branch Protection Policy (`main`)

`main` is the production branch. Direct pushes should be avoided in favor of Pull Requests requiring:
- Passing **CI** status checks (`.github/workflows/ci.yml`)
- At least one approving PR review when collaborating

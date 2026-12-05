# Contributing to Ninja Duel

Thank you for helping improve Ninja Duel. Contributions of code, documentation, testing, and well-scoped ideas are welcome.

## Before you start

- Read the [Code of Conduct](CODE_OF_CONDUCT.md).
- Check existing issues and pull requests to avoid duplicate work.
- For a large or behavior-changing proposal, open a feature issue before implementation.
- Keep changes focused. Do not mix unrelated fixes or formatting cleanup.

## Development setup

The project has no package manifest or build step.

```bash
python3 -m http.server 8080
```

Open `http://localhost:8080`. A modern browser with Canvas and `localStorage` support is recommended.

## Making changes

1. Create a branch from `main`.
2. Make the smallest complete change for the requested behavior.
3. Test the relevant browser interactions:
   - movement, jumping, blocking, attacks, and parries
   - difficulty selection and pause/resume
   - rematches and opponent menu
   - fresh and pretrained AI modes
   - AI memory reset and browser refresh persistence
   - desktop and mobile viewport behavior
   - PWA caching when testing a localhost or HTTPS deployment
4. Keep JavaScript consistent with the existing plain-script style.
5. Update README or in-game text when controls or behavior change.
6. Ensure added assets are appropriately sized and licensed.

## Pull requests

Use the pull request template and provide:

- a clear summary of the change
- the problem or issue it addresses
- manual test steps and browser(s) used
- screenshots or short recordings for visual changes
- migration or reset guidance for saved AI data, if applicable

Do not add secrets, credentials, tracking, or generated personal data. Use no external network dependencies unless a proposal clearly requires and documents them.

## Reporting bugs

Use the bug report issue form and include:

- browser and operating system
- exact reproduction steps
- expected and actual behavior
- screen size or device
- console errors or screenshots, when useful

Do not paste private keys or other sensitive information.

## Proposing features

Use the feature request issue form. Explain the player benefit, expected behavior, alternatives considered, and whether the change requires assets or persistence.

## Security

Do not disclose a suspected vulnerability in a public issue. Follow [SECURITY.md](SECURITY.md).

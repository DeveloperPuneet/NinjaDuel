# Support

## Getting help

Before requesting help:

1. Re-read the controls in [README.md](../README.md).
2. Confirm that your browser supports Canvas, `localStorage`, and service workers.
3. Test a private/incognito window to rule out stale service-worker or browser-storage state.
4. Try the latest version from `main`.

## Common issues

### The game does not load

- Use a current version of Chrome, Edge, Firefox, or Safari.
- Run a local server instead of opening the file with an unsupported `file://` configuration.
- Check the browser console for asset or script errors.
- Disable browser extensions that may block scripts or Canvas.

### Progress or AI memory disappeared

Q-learning data and match statistics are stored in browser `localStorage`. Clearing site data, private browsing, changing browsers, or switching devices will reset or separate that data.

### The old version is still shown

The service worker caches the PWA assets. Reload the page, close existing game tabs, or clear the site's cached storage, then reopen it.

## Report a bug

Create a [bug report](https://github.com/DeveloperPuneet/NinjaDuel/issues/new?template=bug_report.yml) with reproduction steps and browser details.

## Request a feature

Create a [feature request](https://github.com/DeveloperPuneet/NinjaDuel/issues/new?template=feature_request.yml).

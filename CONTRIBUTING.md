# Contributing

Thanks for your interest in improving TIAMOK ACADEMICS.

## Before you start

- Check existing issues and pull requests to avoid duplicate work.
- For a significant change, open an issue first to discuss the approach.
- Keep changes focused and explain the user problem they solve.

## Development

This is a static, no-build project. Open `index.html` through a local HTTPS-capable development server (or localhost) to test browser features such as IndexedDB and the service worker.

## Pull requests

Please include:
- A clear summary of the change and its motivation.
- Screenshots for visible UI changes where useful.
- Browser/device details for bug fixes.
- A test checklist covering the affected flows.
- Notes about any data-format or migration impact.

Avoid committing personal study data, exported backups, credentials, or other private information.

## Quality checklist

- Test desktop and narrow/mobile layouts.
- Check keyboard navigation and visible focus states.
- Respect `prefers-reduced-motion`.
- Verify JSON backup/restore and CSV export when data handling changes.
- Check offline behavior after the app has been loaded once.

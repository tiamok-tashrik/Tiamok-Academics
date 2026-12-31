# TIAMOK ACADEMICS

**Your academic life, under control.**

TIAMOK ACADEMICS is a browser-based study and academic planning workspace from **Tiamok Technology**. It brings study planning, revision, deadlines, notes, and focus sessions into one installable interface.

- **Live website:** https://academics.tiamok-technology.workers.dev/
- **Source repository:** https://github.com/tiamok-tashrik/Tiamok-Academics

## Features

- **Dashboard:** daily goal, tasks, chapter progress, revision queue, and academic overview.
- **Subjects and chapters:** track learning status and schedule spaced revision at 3, 7, 14, and 30 days.
- **Tasks:** priorities, categories, deadlines, time estimates, and completion states.
- **Calendar:** monthly view of planned work, completed lessons, and revision dates.
- **Study journal:** record sessions, duration, and understanding ratings, with filters.
- **Focus tools:** Pomodoro timer, breaks, and count-up stopwatch; sessions can be added to the journal.
- **Notes:** searchable academic notes with pinning and autosave.
- **Statistics:** study time, seven-day activity, subject totals, and streak tracking.
- **Data portability:** JSON backup/restore and CSV exports.
- **Personalisation:** Midnight, AMOLED, Light, and Auto themes, plus a custom accent colour.
- **Command palette:** use `Ctrl/Cmd + K` or `/` to navigate and find items.
- **Installable PWA:** offline-capable app shell and home-screen shortcuts.

## Source availability

The repository currently contains the project documentation and license. The application source bundle (`index.html`, `sw.js`, `manifest.webmanifest`, and `icon.svg`) is being added separately; until those files appear in the repository, use the downloadable source package supplied by the maintainer. The live website is available at the link above.

## Getting started

Once the application files are present, no package manager, build process, server, or external API is required for the static app.

1. Clone or download this repository.
2. Open `index.html` in a modern browser, or serve the folder from a static web server.
3. For the installable/offline experience, serve it over HTTPS (or localhost) so the service worker can register.
4. Use the in-app backup tools to export your data regularly.

## Data and privacy

- Academic data is stored locally in the browser using IndexedDB.
- There is no user account, remote database, or cloud synchronisation in this version.
- Data stays in the browser profile and origin where it was created. Clearing browser storage or changing domains can make it unavailable.
- Export a JSON backup before clearing site data, changing browsers, or moving to another domain.
- The app may import compatible data from the earlier TIAMOK Academics v3 LocalStorage format when it is available on the same origin.

## Project structure

| File | Purpose |
| --- | --- |
| `index.html` | Main application, styles, and client-side logic |
| `manifest.webmanifest` | PWA metadata and shortcuts |
| `sw.js` | Service worker and offline cache |
| `icon.svg` | Application icon |
| `_headers` | Static-host response headers (supported by Cloudflare Pages) |

## Deployment

### Cloudflare Pages

1. Create a Pages project and choose **Direct Upload**.
2. Upload the contents of the project folder (not the parent folder).
3. Leave the build command empty; use the project folder as the output directory.
4. Attach your custom domain if desired.

The live `workers.dev` address above is the currently shared deployment. A Pages deployment is a separate hosting configuration; uploading this repository does not automatically update that live Worker. Configure your own deployment pipeline or upload the static files to the appropriate Cloudflare project.

### Other static hosts

Any HTTPS static host that serves the files from the same directory can host the app. Ensure `index.html`, `manifest.webmanifest`, `icon.svg`, and `sw.js` remain at the expected paths.

## Development notes

The project intentionally has no build step or runtime dependencies. Before submitting changes, test the main flows in a current browser, including creating and editing subjects, tasks, notes, timer sessions, exporting/importing a backup, and offline reload after the first visit.

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. For security concerns, see [SECURITY.md](SECURITY.md).

## License

Released under the [MIT License](LICENSE). See the license file for permissions and conditions.

---

Built and maintained by **Tiamok Technology**.

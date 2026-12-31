TIAMOK ACADEMICS - VERSION 1
Your Academic Life, Under Control.
By TIAMOK Technology

DEPLOYMENT (Cloudflare Pages)
1. Extract the ZIP file.
2. Open Cloudflare Dashboard > Workers & Pages > Create > Pages.
3. Choose Direct Upload / Upload assets.
4. Upload the contents of this folder (index.html, manifest.webmanifest, icon.svg, sw.js, _headers).
5. No build command is required. Use the root directory as the output.

FEATURES
- Exam Reminders: mark exam, test or deadline dates; every upcoming date pops up each time you open the app, appears on the dashboard and on the calendar
- New TIAMOK Academics logo (icon.svg), used in the sidebar, the reminder pop-up and as the installed app icon
- Dashboard with academic overview, daily goal, tasks, chapter progress and revision queue
- Subjects and chapters with status tracking and spaced revision (3, 7, 14, 30 days)
- To-do lists with priority, category, deadlines, estimates and completion states
- Monthly study calendar with planned tasks, completed lessons and revision dates
- Study journal with filters, durations and understanding ratings
- Focus / Pomodoro timer, breaks and count-up stopwatch
- Timer sessions can be logged into the study journal
- Searchable academic notes with pinning and autosave
- Statistics: study time, seven-day activity, subject totals and streak
- JSON backup/restore and CSV exports
- Themes: Midnight (dark), Black (AMOLED), Light and Auto (follows your device), plus a custom accent color
- Command palette (Ctrl/Cmd+K or "/") to jump to pages, create items, or find tasks, notes and lessons
- Daily goal ring, backup reminder, priority and overdue tags, study heatmap and insights
- Timer: sound, vibration and notification on finish, live countdown in the tab title, Space to start/pause
- Calendar "Today" button, Esc closes dialogs, persistent-storage request to protect your data
- Installable offline-capable PWA with home-screen shortcuts

DATA & MIGRATION
The app stores data locally in IndexedDB. Data remains in the browser/device where it was created; there is no account or cloud sync.
On first launch, it automatically imports the previous TIAMOK Academics v3 LocalStorage subjects, chapters, tasks, notes, sessions and daily goal when that data is available on the same site origin. It also initializes the default subject list if no subjects exist.
For safety, export a JSON backup regularly before clearing browser data or changing domains.

NOTES
- To preserve existing browser data, deploy this version to the same domain/origin as the previous app.
- If you change the domain, export a backup from the old site and import it into the new site.
- Service worker caching is enabled for offline use. The cache version is updated for this release.
- No npm, build step, server, or external API is required.

FREE HOSTING
Everything is static (no server, build or paid API), so it fits Cloudflare Pages free plan. Any static host works the same way.
Upgrading on the same domain keeps all data: the database name is unchanged and a new "reminders" store is added automatically.

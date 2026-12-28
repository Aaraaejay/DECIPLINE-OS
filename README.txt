DISCIPLINE OS 2.4 UPDATE

What's new
- The entire focus log is read-only: no edit or delete controls, and edit/delete handlers are guarded. Forgotten sessions cannot be manually added.
- Focus logs preserve exact active seconds and a Started / Paused / Resumed / Stopped & saved event trail for new timer sessions.
- Manual backfill has been removed. Older 2.3 manual entries are retained and labelled as legacy, not timer-verified, read-only records.
- Study intelligence: weekly focus-hour chart, subject-wise study totals for the last 30 days, current and best study streaks, and a rolling 7-day performance review.
- Focus timer presets: open stopwatch, 25/5, 50/10 and 90/15 focus/break targets. The timer records actual elapsed focus time and does not discard extra time.
- Body progress charts: weekly averages for weight, waist, chest, arms and thighs.
- Training analytics: weekly training volume chart, exercise-specific strength chart and first-to-latest strength comparisons.
- Nutrition trends: daily calories, protein, carbohydrates and fat charts.
- Clear empty states explain what data is needed before a chart can show a meaningful trend.
- Existing calendar, historical editing, targets, training split, session history, daily activity, sleep/journal and backup features are retained.

Data and upgrade safety
- Existing localStorage key remains disciplineOS_v1. Do not clear site data or uninstall the PWA during this update.
- Backup export identifies appVersion 2.4 and backupVersion 5. The import flow continues to accept older compatible backups and merges defaults for newer fields.
- Existing 2.3 measurements remain valid; new chest, arms and thighs fields are optional.
- The service-worker cache is bumped to discipline-os-v7 so the new app shell can be fetched.

Important limitations
- Focus-log edit/delete controls are removed and guarded in the app UI. Because this is a local-first PWA with no server-side audit log, it is not tamper-proof against someone who can modify browser storage or the app source.
- Health Connect, NoiseFit and Strava remain unconnected; no automatic sync is claimed.
- Export a fresh backup before updating. Keep the backup somewhere safe outside the phone.

Deployment
- Upload all six files to the repository root, replacing files with the same names.
- Keep GitHub Pages on the existing main branch and root folder.

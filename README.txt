DISCIPLINE OS 2.1 — UPDATE PACKAGE

WHAT'S NEW
- Training split is now a compact collapsible section, reducing scrolling.
- Choose Push, Pull, Legs, Upper or Lower inside the expanded training section.
- Edit training-day names (3–7 days) and customize each day's exercise list.
- Existing exercise sets, previous performance and workout history remain supported.
- New daily activity dashboard: steps, distance, active duration and average pace.
- Manual activity entry is available until a verified device integration is implemented.
- Daily dashboard now includes a step target (default 10,000), editable in More.
- History includes average steps for the selected period and activity in each date's detail.
- Exports are tagged with backupVersion and appVersion metadata.
- Import remains compatible with the older 2.0 JSON backup structure and preserves existing records.
- Service worker cache version updated for the new release.

IMPORTANT
- Keep the existing GitHub Pages repository and URL. Upload these files into the repository root, replacing files with the same names.
- Do not uninstall the installed app or clear Chrome/site storage.
- Export a fresh 2.0 backup before updating and keep it outside the phone.
- After publishing, open the site once in Chrome with ?v=2.1 and verify the new version before reopening the installed app.
- The PWA currently does not automatically read Android Health Connect, Google Fit, NoiseFit or Strava. The activity fields are manual in this release; automatic integration requires a verified supported bridge/native component.

DATA
- Uses the same localStorage key: disciplineOS_v1.
- Existing 2.0 records remain in the same local data store.
- New fields are additive: stepTarget, activities, splitDays, backupVersion/appVersion in exported backups.

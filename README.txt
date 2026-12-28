DISCIPLINE OS 2.0 — UPDATE PACKAGE

WHAT'S NEW
- Refreshed AMOLED-black interface with improved cards, spacing, progress bars and navigation.
- Dashboard with daily discipline score, focused study, workouts, protein and latest weight.
- Study start / pause / resume / stop timer. Completed sessions are saved automatically.
- Five training days: Push, Pull, Legs, Upper and Lower.
- Starter exercise lists, custom exercises, editable sets, weights and reps.
- Previous-session performance is shown beside each exercise for progressive overload.
- Daily nutrition totals and editable calorie / macro targets.
- Weight and waist history.
- Weekly, monthly, yearly and all-time summaries, calendar history and day-by-day details.
- Existing local data format and localStorage key are retained for backward compatibility.
- Service-worker cache updated so the installed PWA can fetch this version.

IMPORTANT DATA NOTE
The app stores data locally on the device/browser. Before updating, use More > Export backup and keep the JSON file somewhere safe. Do not clear Chrome/site data, uninstall the app, or reset the phone. The update is designed to keep the existing data when the same GitHub Pages address and storage origin are retained.

HOW TO UPDATE
1. On GitHub, open the existing repository aaraaejay/DECIPLINE-OS.
2. Open the repository's root folder (the page where index.html, manifest.webmanifest and sw.js are visible).
3. Choose Add file > Upload files.
4. Upload all six files from this package: index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png and README.txt.
5. Confirm GitHub says the files will replace the existing files with the same names. Do not create a new folder.
6. Commit the changes to the main branch.
7. Open the installed Discipline OS app while connected to Wi-Fi. If the old screen remains, fully close the app and reopen it after a short wait; the service worker will fetch the new app shell.

The app remains a free, local-first PWA. Automatic MyFitnessPal, NoiseFit, Google Fit or Health Connect sync is not included; enter the daily nutrition totals manually for now.

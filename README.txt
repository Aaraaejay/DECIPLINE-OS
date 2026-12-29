DISCIPLINE OS 3.2.0 — UNIFIED DASHBOARD PREVIEW

This is a visual and interaction preview built on the existing Discipline OS 3.0.0 PWA foundation. It preserves the existing localStorage database key (disciplineOS_v1) and existing study, workout, nutrition, habit, measurement, backup and history features.

WHAT'S NEW
- Today dashboard redesigned around steps, focused study time, calories/macros and today's habits.
- Today no longer shows the global date selector; historical dates remain available on the other sections.
- Fitness dashboard gives steps and distance prominent circular meters.
- Heart rate and sleep are compact indicators; stress and SpO2 are inside the expandable recovery section.
- Detailed activity, heart/recovery, workout and analytics information remains expandable.
- Nutrition dashboard keeps calorie and macro progress visible and adds a roadmap section for food lookup, barcode scanning, gram-based quantities and recipe calculations.
- Updated service worker cache to v20.

IMPORTANT LIMITATIONS
- Watch/Health Connect data is not connected in this PWA preview. Heart rate, sleep, stress, SpO2 and watch calories are not fabricated; they remain unavailable until a verified native Android integration exists.
- Food database lookup, barcode scanning and AI recipe estimation are roadmap items, not active features in this build.
- The current PWA still uses local browser storage and does not synchronize data between devices.
- This package does not replace or delete the existing app or its data. Keep the 2.9/3.0 backups.

INSTALL / GITHUB PAGES UPDATE
1. Download and extract the ZIP on your computer.
2. Open the existing GitHub repository: aaraaejay/DECIPLINE-OS.
3. Upload/replace the files at the repository root: index.html, sw.js, manifest.webmanifest, icon-192.png, icon-512.png.
4. Commit the changes to the main branch. Do not delete the repository or create a new branch.
5. Open https://aaraaejay.github.io/DECIPLINE-OS/ in Chrome on the Galaxy M53.
6. If the installed PWA still shows the old version, open the URL in Chrome, refresh once, close and reopen the installed app. The service worker cache is bumped to v20.

DATA SAFETY
- Existing localStorage key disciplineOS_v1 is retained.
- Do not clear Chrome site data, uninstall the PWA, or reset the phone during testing.
- Export a fresh JSON backup from the primary M53 before testing the update. Keep the existing M31 copy intact.

VERSION
Discipline OS 3.2.0 — Unified Dashboard Preview

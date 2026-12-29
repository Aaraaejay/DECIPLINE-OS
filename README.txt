DISCIPLINE OS 3.2.1 — PHONE PREVIEW

This is a test build based on the Discipline OS 3.2.0 unified dashboard preview. It is intended to be deployed beside the live app, not over it.

CHANGES IN 3.2.1
- Today: score typography now makes the earned score smaller than the /100 target.
- Study: removed the global date selector; focus sessions are recorded only when actually completed.
- Ambient focus sound remains available as an optional collapsed control.
- Fitness: removed the redundant top date; Daily Activity always means today. Workout date selection is inside the expandable Training Split section.
- Nutrition: daily goal progress appears first; Daily Nutrition has its own calendar button for backdated entries. The nutrition date resets to today whenever the app is reopened.
- More: removed the ambiguous global date control; the Activity Calendar remains the history viewer.
- Visible dates use DD-MM-YYYY.

IMPORTANT — ISOLATED PREVIEW DATA
- This phone-preview build uses the separate localStorage key disciplineOS_321_preview. It does not read or overwrite the live app's disciplineOS_v1 data.
- The preview will initially look like a fresh app. If you want your existing records in the preview, first export a JSON backup from the live app, then import that backup into the preview using More → Backup & Data.
- Do not clear Chrome site data or uninstall the live app. Keep the M31 copy and your existing backups untouched.
- This preview does not implement Health Connect, native app blocking, watch syncing, food database lookup or barcode scanning. Those remain future native/integration work.

SAFE GITHUB PAGES TEST
1. Extract this ZIP on your Windows laptop.
2. In the existing repository aaraaejay/DECIPLINE-OS, create a folder named preview-3.2.1 at the repository root.
3. Upload the files from this ZIP into that folder (not the repository root): index.html, sw.js, manifest.webmanifest, icon-192.png and icon-512.png. README.txt is optional.
4. Commit the new folder to main. The existing live app files at the repository root remain untouched.
5. Open https://aaraaejay.github.io/DECIPLINE-OS/preview-3.2.1/ on the Galaxy M53 and test it in Chrome. You can install this preview separately if Chrome offers the install option.
6. Keep using the live app for real records until the preview is approved. The preview has its own storage key and service-worker cache namespace.

VERSION
Discipline OS 3.2.1 — isolated phone preview build. Before promoting to the live app, we will restore the production storage key disciplineOS_v1 and verify compatibility with the live repository source and a fresh backup.

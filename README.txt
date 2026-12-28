DISCIPLINE OS 1.1 — ANDROID PWA UPDATE

UPLOAD ALL SIX FILES IN THIS FOLDER TO THE ROOT OF YOUR EXISTING GITHUB REPOSITORY, REPLACING THE EXISTING FILES WHEN ASKED:
- index.html
- manifest.webmanifest
- sw.js
- icon-192.png
- icon-512.png
- README.txt (optional)

The update adds proper 192px and 512px app icons, an explicit standalone display mode and scope, and a versioned service worker that updates the app shell and removes the previous cache. Your existing dashboard features and local data model are preserved.

After GitHub Pages finishes deploying, open the site in Chrome, refresh it, then open Chrome menu. Look for Install app. If it still only offers Add to Home screen, use that option and check whether Chrome offers an install-style shortcut; availability can vary by Chrome version/device.

IMPORTANT: Before updating, use Discipline OS > More > Export backup. This update does not intentionally clear localStorage, but keep a backup. Do not clear site data after installing unless you have exported your records.

This remains a free PWA, not a native APK. It stores records locally in the browser/app origin. Export backups regularly. It does not automatically read health sensors or block other apps.

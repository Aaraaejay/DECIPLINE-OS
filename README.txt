DISCIPLINE OS 2.2 UPDATE

This update adds workout history details, training analytics (logged set volume and heaviest logged sets), and a weight trend with weekly averages and an editable target weight.

INSTALLATION
1. Export a fresh backup from your current Discipline OS 2.1 app and keep it safe.
2. Upload all six files in this ZIP to the ROOT of your existing GitHub repository, replacing files with the same names.
3. Commit the changes and wait for GitHub Pages deployment to succeed.
4. Open the published app and verify your existing records before continuing.

DATA SAFETY
- The localStorage key remains disciplineOS_v1; the app uses the same on-device data store.
- Existing workout records remain readable. Older workout records without set details will still appear in history, but cannot contribute missing set-level volume or PR data.
- No automatic cloud sync or wearable integration is added.
- Never clear site data or uninstall the app as part of this update.
- Export backups regularly.

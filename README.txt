DISCIPLINE OS 2.5 UPDATE

This is an upgrade to the existing Discipline OS PWA. It preserves the existing app origin and localStorage key: disciplineOS_v1.

What's included
- Pomodoro duration dial with drag/touch control and 5-minute increments, plus Open Focus stopwatch mode.
- Daily weight entry and weekly waist check-in. Legacy chest, arm and thigh values are retained in existing records but hidden from the active interface.
- Compact nutrition multi-series trend chart for calories, protein, carbohydrates and fat. Each line is independently normalised; compare direction, not absolute values.
- More compact analytics and responsive mobile layout.
- Pinch-to-zoom disabled in the app viewport to reduce accidental zooming.
- Consistent study-duration formatting retained (hours, minutes and seconds).
- Daily priorities, planned rest/recovery days, evening review, sleep-window calculation and consistency streak.
- Backup age reminder. Export a fresh JSON backup regularly and keep it outside the phone.
- Activity source status now reflects verified facts: Google Fit -> Health Connect phone step data was tested; NoiseFit write permission is enabled but live watch sync is not yet verified; Discipline OS import is not yet built.

Integration status and limitations
- Google Fit recorded phone-based steps and Health Connect showed a same-day Google Fit record (117 steps in the test).
- NoiseFit has Health Connect write permissions, but no live watch sync was tested because the watch was uncharged.
- A static GitHub Pages PWA cannot directly read Health Connect Android records. A separate Android companion app with Health Connect read permissions is still required for automatic import. This release does not pretend that import is active.
- Source reconciliation and duplicate prevention are required before merging Google Fit and NoiseFit records. Their totals must not be blindly added.
- Strava is not integrated.

Data safety
- Existing storage key remains disciplineOS_v1. Do not uninstall the PWA, clear Chrome/site data, or clear app data during this update.
- Importing a backup replaces current local records; export first.
- Legacy measurement fields are not destructively removed.
- Completed focus records remain read-only in the app UI. Local browser storage is not tamper-proof against direct modification.
- Keep at least one JSON backup outside the phone (for example, cloud storage or a computer).

Deployment
- Upload all six files to the existing GitHub repository root, replacing same-named files.
- Keep GitHub Pages on branch main and root folder.
- Service-worker cache is bumped to discipline-os-v8.
- Existing app URL remains https://aaraaejay.github.io/DECIPLINE-OS/.
- Export a fresh backup from the currently installed 2.4 app before deploying 2.5.

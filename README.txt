DISCIPLINE OS 2.6 — PROGRESS & INSIGHTS

This update is built on the refined 2.5 package. It preserves the existing GitHub Pages URL and localStorage key (disciplineOS_v1). Existing records are retained; no data migration or reset is required. Export a fresh JSON backup before deployment and keep it outside the phone.

2.6 changes:
- Renamed History to Progress.
- Added Week, Month, Year and All time overview metrics: average discipline, average study time per study-logged day, total study time, average steps per activity-logged day, weight change, waist change, current consistency streak and best streak. Missing days are not counted as zero in averages. Includes period comparisons against the previous equivalent period and best discipline/study days.
- Consolidated Daily Discipline, Study Hours, Body Weight and Waist trends, consistency/streak information and activity calendar into Progress.
- Weight chart uses actual saved weight entries; waist trend groups actual waist measurements by week or month depending on the selected period and lists exact dates/values.
- Removed duplicate weight and waist trend charts from Fitness while retaining the measurement entry fields and underlying records.
- Standardised study duration summaries to rounded hours and minutes (for example, 23h 41m) rather than decimal minutes.
- Backup export filename and appVersion now identify 2.6.

Integration status remains unchanged: Google Fit phone steps were observed in Health Connect; NoiseFit live watch sync remains unverified; the static PWA still cannot directly read Health Connect.

Deployment:
1. Export a fresh backup from the running app.
2. Replace the six files in the existing repository root on the same branch.
3. Keep the same GitHub Pages URL. Do not uninstall the PWA or clear site/app/browser data.
4. Reopen the installed app and verify Today, Study, Fitness, Progress, targets and historical records.
5. Export another backup after successful verification.

Service worker cache is incremented to discipline-os-v10.


Version 2.6.1 — Accuracy & Refinement
- Unified the daily discipline score calculation across Today, Progress, calendar, and historical details.
- The shared score uses Habits 40%, Study 40%, and Protein target 20%. Workout records remain visible in fitness and history but do not alter the discipline score.
- Existing local records and the localStorage key are preserved. No historical records are rewritten.
- Service-worker cache updated to v11.

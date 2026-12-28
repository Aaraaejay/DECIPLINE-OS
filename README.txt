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


Version 2.6.2 — Accuracy & Refinement
- Unified the daily discipline score calculation across Today, Progress, calendar, and historical details.
- The shared score uses Habits 40%, Study 40%, and Protein target 20%. Workout records remain visible in fitness and history but do not alter the discipline score.
- Existing local records and the localStorage key are preserved. No historical records are rewritten.
- Service-worker cache updated to v11.

2.6.2 refinements: measurement entries retain their selected calendar date and can be added at any interval; removed the duplicate measurement list from Fitness; measurement deletion uses an in-app Discipline OS confirmation dialog.

DISCIPLINE OS 2.7 — VISUAL REDESIGN

This release combines the 2.6.1 score-consistency fix and 2.6.2 measurement refinements with a visual redesign. It preserves the GitHub Pages origin and localStorage key (disciplineOS_v1). Existing user records are retained; no reset or migration is performed.

2.7 changes:
- Refined AMOLED visual system: deeper black background, clearer card hierarchy, more consistent spacing, typography, borders, gradients and touch feedback.
- Updated bottom navigation for clearer active-state feedback and improved mobile safe-area spacing.
- Improved visual consistency across cards, metrics, date selector, forms, charts, accordions and confirmation dialog.
- Retained the orange fitness/action accent, green completion accent and purple study/chart accent.
- Preserved the unified discipline score: Habits 40%, Study 40%, Protein target 20%, consistently used by Today, Progress, calendar and historical details.
- Preserved flexible, date-specific body weight and waist entries. Measurements are stored against the selected entry date and do not require a seven-day interval.
- Fitness contains measurement entry only; measurement history and trends remain in Progress.
- Measurement deletion uses the in-app Discipline OS confirmation dialog.
- Updated export appVersion and backup filename to 2.7.0.

Deployment:
1. Export a fresh JSON backup from the currently installed app and keep it outside the phone.
2. Replace the six files in the existing repository root on the same branch.
3. Keep the same GitHub Pages URL. Do not uninstall the PWA or clear site/app/browser data.
4. Reopen the installed app and verify Today, Study, Fitness, Nutrition, Progress, More and historical records.
5. Export another backup after successful verification.

2.7.1 visual refinements:
- Reduced bottom navigation to five destinations: Today, Study, Fitness, Nutrition and More.
- Moved Progress into More as an expandable section; calendar, trends and history remain available there.
- Grouped Daily Habits, Sleep Log, Daily Note, Connected Data Sources, Backup & Data, and Targets into expandable More sections.
- Backup export/import and Delete All App Data are tucked inside Backup & Data rather than exposed on the More landing view.
- Added section-specific visual identities: warm amber Today, neon violet Study/Pomodoro, emerald Fitness, coral Nutrition, cyan Progress, and neutral graphite More.
- Increased bottom navigation icon size and added book, dumbbell and nutrition symbols.
- Removed the generic D/star-like branding mark. The header is intentionally kept clean until the user's custom RAJ monogram is supplied.
- Preserved the existing localStorage key, all records, and the 2.7.0 data model. Export appVersion is now 2.7.1.

Deployment:
1. Export a fresh JSON backup from the currently installed app and keep it outside the phone.
2. Replace the six files in the existing repository root on the same branch.
3. Keep the same GitHub Pages URL. Do not uninstall the PWA or clear app/site/browser data.
4. Reopen the installed app and verify the five-item navigation, More expandable sections, Progress charts/calendar, and the neon Pomodoro dial.
5. Export another backup after successful verification.

Service worker cache: discipline-os-v14.


Version 2.7.2 — Navigation polish
- Replaced the Study bottom-navigation emoji with a crisp single-book outline icon. Kept the Fitness dumbbell and Nutrition icon as approved.
- Replaced More section emoji markers with consistent line-art icons.
- Reordered More sections: Targets, Progress, Daily Habits, Sleep Log, Daily Note, Connected Data Sources, Backup & Data.
- Sleep Log remains inside More; no Today shortcut added.
- Preserved localStorage key disciplineOS_v1 and all existing records.
- Service-worker cache updated to discipline-os-v15.


2.7.3 — Study, Fitness & Nutrition refinement
- Fitness and Nutrition navigation now use outline SVG icons matching Study.
- Study Intelligence shows subject-wise time for the selected day; weekly focus hours remain only in Progress/History.
- Workout History is limited to the last 7 days; older workout records remain stored and continue contributing to lifetime analytics.
- Nutrition goal tiles are replaced by live neon circular progress rings for calories, protein, carbs and fat, using targets from More → Targets.
- Rings preview input as it is entered; over-target values complete the ring and show a red overrun arc.
- Nutrition trend graph keeps one distinct series per metric, with point markers for clarity.
- Existing local data key and historical records are preserved. Service-worker cache v16.


2.8.0 — Intelligence & Insights
- Nutrition trend series now use their own metric colors across every point and connecting line: calories orange, protein green, carbohydrates purple, and fat red.
- Added a data-grounded Intelligence & Insights panel to Progress, summarising study time, workout days, average logged calories/protein against targets, and discipline score for the selected period.
- Existing daily subject-wise Study Intelligence remains on the Study page; the weekly study-hours trend remains in Progress only.
- Insights are calculated from existing records and show an empty state when data is insufficient; no historical records are fabricated or rewritten.
- Preserved localStorage key disciplineOS_v1 and all existing records. Service-worker cache updated to discipline-os-v17. Backup export version updated to 2.8.0.


2.9.0 — Automation & Focus Mode foundation
- Added optional locally generated ambient focus audio: soft rain-style filtered noise, white noise, pink noise and brown noise, with volume control. No streaming service or subscription is required.
- Added focus-session visibility event logging when the Discipline OS page is backgrounded or the screen is locked, and when the user returns. This records context only; it does not identify which other app was opened and does not pause/block apps.
- Ambient audio is stopped when the focus session is stopped and saved. Browser/Android background audio may be suspended by device policies.
- Strict Focus Shield app blocking with a 30-second emergency override remains planned for a separate native Android companion; it is not implemented by this PWA update.
- Preserved localStorage key disciplineOS_v1 and existing records. Cache updated to discipline-os-v18. Backup export appVersion and filename updated to 2.9.0.

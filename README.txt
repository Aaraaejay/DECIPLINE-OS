DISCIPLINE OS 2.5 — REFINED UPDATE

This update keeps the existing GitHub Pages address and localStorage key (disciplineOS_v1).
It is designed to preserve existing records when deployed over the current app. Export a JSON
backup before replacing files, and keep that backup outside the device.

UI refinements in this package:
- Today: removed the duplicate Quick Actions card; bottom navigation remains the primary shortcut.
- Study: two focus modes only (Open Focus and Pomodoro). Pomodoro duration is selected by rotating
the circular dial in 5-minute increments. Focus log and Study Intelligence are collapsible.
- Study durations are rounded to whole minutes and displayed as hours + minutes.
- Fitness: workout timer is part of the Training Split. Start the workout timer, enter sets/reps/
weights in the selected split, then Finish & Save. Duration and exercise details are stored together.
- Removed the separate Session Details and Recent Training cards. Workout History and compact Training Analytics are collapsible; the large training-volume and
strength-progression charts are hidden to reduce clutter.
- Body measurements show daily weight and optional weekly waist; the existing weight/waist trend
area is left unchanged pending the next design discussion. Legacy chest/arm/thigh values remain
stored but are not shown in the active measurement list.
- History: discipline, study and body-weight trends are grouped together. Weight entries show exact
dates and values in the compact list; chart bars expose the date/value in their title.
- More: Study, steps, body-weight and nutrition targets are grouped in one Targets accordion.
- More: planning, reminders and reflection are consolidated into one Daily Note. Existing journal,
priority and review records are retained in local data; the new note view does not erase them.

Integration status:
- Google Fit -> Health Connect: user-tested for phone-based steps (117-step record observed).
- NoiseFit -> Health Connect: write permissions were enabled; live watch sync remains unverified.
- Discipline OS cannot directly read Health Connect from this static PWA. A separately developed
Android companion with Health Connect read permissions is still required for automatic import.
No automatic import is claimed in this package.

Deployment:
1. Export a fresh JSON backup from the current app and keep it outside the phone.
2. Replace the six files in the existing GitHub repository (same branch, same folder, same URL).
3. Do not uninstall the PWA, clear site data, or clear Chrome/app data.
4. Reopen the existing app and verify the data, timer, workouts, targets and history.
5. Export another backup after confirming the updated app works.

The service-worker cache version is incremented so the new app shell can be fetched.

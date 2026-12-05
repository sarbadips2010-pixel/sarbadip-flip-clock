# Sarbadip Flip Clock — Version 7.0

V7.0 retains the V6.0 features and adds:
- Digital and animated Flip display styles shared by the main clock, stopwatch, focus session timer, countdown timer, and compact dashboard timers. Analog remains available for the main clock; timer displays use the selected Digital or Flip style.
- Completed focus sessions are recorded with completion date/time and focused duration. A running total is shown, and records are saved locally in the browser.
- Focus history can be cleared from the Study section.

Existing features retained: calendar events by date, 12/24-hour clock with AM/PM, show/hide seconds, analog clock, seven colour themes plus custom accent colour, stopwatch, focus/break timer, alarm, countdown, to-do list, notes, logo, creator footer, and offline PWA support.

## Publish on GitHub Pages
1. Extract this ZIP.
2. Upload all five files (`index.html`, `sw.js`, `manifest.webmanifest`, `icon.svg`, and `README.md`) to the root of your GitHub repository, replacing the old files.
3. Commit the changes and wait for GitHub Pages deployment to finish.
4. Open the site online once, then refresh. If an installed app shows the old version, close it and reopen it after the service worker updates.

## Data and alarm notes
Focus history, calendar events, tasks, notes, and preferences are stored in local storage on this browser/device; they do not automatically sync to other devices. Alarm reminders require the app/page to remain open and the device to stay awake.

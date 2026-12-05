# Sarbadip Flip Clock — Version 8.2

V8.2 retains the V6.0 features and adds:
- The main clock now uses the same high-contrast animated Flip card renderer as the stopwatch, focus timer, countdown timer, and compact displays. The selected Digital or Flip mode is shared across all these displays; Analog remains available for the main clock.
- Focus history now shows each completed session date, start time (when available), completion time, planned duration, actual focused duration, total focused time, completed-session count, and average session duration. Records remain saved locally and can be cleared from the Study section.

Existing features retained: calendar events by date, 12/24-hour clock with AM/PM, show/hide seconds, analog clock, seven colour themes plus custom accent colour, stopwatch, focus/break timer, alarm, countdown, to-do list, notes, logo, creator footer, and offline PWA support.

## Publish on GitHub Pages
1. Extract this ZIP.
2. Upload all five files (`index.html`, `sw.js`, `manifest.webmanifest`, `icon.svg`, and `README.md`) to the root of your GitHub repository, replacing the old files.
3. Commit the changes and wait for GitHub Pages deployment to finish.
4. Open the site online once, then refresh. If an installed app shows the old version, close it and reopen it after the service worker updates.

## Data and alarm notes
Focus history, calendar events, tasks, notes, and preferences are stored in local storage on this browser/device; they do not automatically sync to other devices. Alarm reminders require the app/page to remain open and the device to stay awake.


V8.2 visual update: increased the main clock substantially in BOTH Digital and Flip modes, with responsive sizing for smaller screens. The stopwatch, focus timer and countdown displays keep their existing sizing. Stopwatch, focus timer, countdown and other tools retain their existing display sizing.

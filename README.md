# Sarbadip Flip Clock — Version 6.0

Updated productivity dashboard with:
- Calendar events saved per date (add and delete)
- Digital, Flip, and Analog clock styles with corrected live time display
- Automatic AM/PM in 12-hour mode
- Seven selectable colour themes plus a custom colour picker
- Prominent app logo and bold creator footer
- Precision stopwatch (hours, minutes, seconds and hundredths), study timer, alarm, countdown, to-do list, notes and PWA offline support

## Publish on GitHub Pages
Replace the existing `index.html`, `sw.js`, `manifest.webmanifest`, and `icon.svg` in your repository root with these files. Keep the files together in the root. Commit the changes and wait for GitHub Pages to update.

Open the website online once to let the updated service worker cache the new version. If an old version remains, close the installed app/browser tab and reopen it after the page refreshes.

## Notes
Calendar events, tasks, notes, and preferences are stored in this browser on this device. Alarm reminders require the app/page to remain open and the device to be awake; a web app cannot guarantee alarms while the browser is closed or the computer is asleep.


Version 6.0 update: Stopwatch now displays only hours, minutes, and whole seconds in HH:MM:SS format. Hundredths/milliseconds are no longer displayed. The offline cache version is updated to v6.

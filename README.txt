MY CYCLING TRAILS — FIRST VERSION

This is a personal, installable web app (PWA). It stores records in the browser's IndexedDB on the device where it is used.

Included:
- Add, edit, view and delete completed trail sections
- Country, province, region, trail, section, start/end, year, date, km
- Surface, condition, hills, scenery, comments
- Optional photos and GPX attachment
- Search, filters and sorting
- Dashboard totals
- JSON backup/restore and CSV export
- Basic offline app shell

IMPORTANT:
- Keep JSON backups. Clearing browser website data can erase the journal.
- The app currently stores data locally in the browser. It does not synchronize between devices.
- Maps and GPX track visualization are planned for a later version.
- Photo and GPX attachments are included in JSON backups, not CSV exports.

TO RUN LOCALLY:
A PWA/service worker requires HTTPS or localhost. On a computer with Python installed:
  python -m http.server 8000
Then open http://localhost:8000 in a browser. For iPhone installation, publish the folder to an HTTPS host such as GitHub Pages, then open the URL in Safari, tap Share, and choose Add to Home Screen.

For an iPhone-only personal app, do not clear Safari website data. Export a JSON backup regularly.

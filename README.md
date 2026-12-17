# Job application tracker

A single web page for tracking job applications: company, title, site, date, status, salary and notes. It shows how many applications got a reply and flags ones to follow up after 7 days.

Everything stays in your browser's local storage. Nothing is uploaded. Use **Export CSV** to back up or open the data in a spreadsheet, and **Import CSV** to load an export again.

Open `docs/index.html`, or enable GitHub Pages for the `/docs` folder.

## Notes

- Clearing browser data or using another browser or device means starting empty, so export now and then.
- CSV cells that start with `=`, `+`, `-` or `@` are prefixed with an apostrophe on export so spreadsheets do not run them as formulas.
- The repository contains no personal data; the data lives only in your own browser.

MIT licence.

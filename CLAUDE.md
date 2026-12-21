# CLAUDE.md

Braiseworth bin collection calendar, hosted on GitHub Pages so calendar apps can subscribe to the `.ics` feed.

## Files
- `braiseworth-bins.ics` - the calendar feed. **Must keep CRLF line endings** (RFC 5545); `.gitattributes` enforces this. Do not reformat it or let an editor convert line endings.
- `index.html` - landing page. `.nojekyll` - disables Jekyll on Pages.

## Rules
- Dates come from the council's published collection schedule, including bank-holiday shifts. Check the council source before changing any date; never guess.
- Keep each event's `UID` stable and bump `SEQUENCE`/`DTSTAMP` on edits so subscribed calendars update.
- No build step or tests. Validate the `.ics` by importing it into a calendar app before pushing.

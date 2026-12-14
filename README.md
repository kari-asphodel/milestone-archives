# The Milestone Archives

Static COS119 submission portal. Upload index.html, style.css, app.js and config.json to a GitHub repository and enable Pages from its main branch root. No backend or credentials needed. For local testing run `python3 -m http.server 8000` and open http://localhost:8000.

## Before publishing
Edit config.json: set term and all four week start/end timestamps using ISO 8601 with explicit timezone offsets. End is exclusive (e.g. Monday midnight following a Sunday deadline). Dates are intentionally null because the actual term calendar was not supplied. Until configured, weekly commit, Issue and merged PR checks are Unverified. Update term and dates each month.

## Limitations
Public GitHub REST API only; unauthenticated requests are rate-limited. Errors and incomplete data are unverified. Main is inspected at a captured SHA; workflow checks use live API data. Source scan is heuristic and limited to 12 files. Week 1 documentation identity, screenshot contents, weekly stand-up identity, meaningful work, board access and actual program behavior need instructor review. Reports are editable and not proof of completion. The Week 2 filename is derived from first initial and last name. Browser storage keeps form data locally; clear form removes it. No student credentials are requested. Download is permitted with findings or without inspection. A valid name and URL-shaped links are required by the form.

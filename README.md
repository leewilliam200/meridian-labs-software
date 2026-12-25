# meridianlabssoftware.com

The Meridian Labs website. Published by **GitHub Pages** from the `main` branch of this repository (moved from Netlify on
12 Nov 2026; the old Netlify deploy ran from the retired Seatwright repo and is no longer used).

- **Anything merged to `main` is live within about a minute.** Work on a branch and merge only finished pages.
  Drafts that must not go live yet stay on their branch.
- `_config.yml` keeps internal records (PRODUCT.md, DESIGN.md, DESIGN.json, this README) off the public site.
- `CNAME` must stay `meridianlabssoftware.com`.
- `/s/` holds screenshots embedded in accessibility outreach emails that were already sent: keep them, or those emails break.
- `/servicem8/` holds the live pages for the Job Pipeline and One Invoice add-ons.
- `/summit/` and `/brokemap/` hold app privacy and terms pages that the app stores link to: never move them.
- `/bimi/meridian-labs.svg` is the sender logo that inbox providers fetch for admin@ (BIMI DNS record).
- `/demo/` is a short notice: the Seatwright demos were retired; `404.html` sends old `/demo/<venue>` links there.
- `/brand/` holds the logo (option A "Arches", chosen 17 Nov 2026): SVG masters, PNG sizes, favicon. `/favicon.ico` and `/bimi/meridian-labs.svg` are built from it.
- `/`, `/websites/`, `/templates/` and `/apps/` share `/studio/site.css` and `/studio/img/` (25 Dec 2026, same family as the Framer
  studio page). They are written by `~/side-income-research/framer/setup-offer/site-uplift/main-site-2026-12-25/build.py`; change that, not the pages.
- The app, privacy, terms, data tools and 404 pages share the same look. `old.py` in that folder wraps the words from commit bdeebcb: to change
  their words, edit there. Order: `build.py`, `old.py`, `compare.py` (words, links and ids kept), `check.mjs`, `form-check.mjs`.
- The font is served from `/studio/fonts/` (Manrope, licence beside it), so no page calls Google Fonts.
- The form on `/websites/` is the Framer page `/website-enquiry` (project 51Vli3McvQ69BkMLdR9i) in a frame. If it can't load, people get an email button.
- `/easeoff/` and `/bookpuff/` hold app privacy, terms and delete-account pages the stores link to: never move them.
- The accessibility audit pages were removed on 25 Dec 2026 (work stopped 8 Oct).

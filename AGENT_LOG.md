# Agent log

## 2026-12-23 09:19 - Add Lottie's Coffee Van website
- What changed: First version of the one-page site: opening times, menu, map, phone number and social links, plus a picture for link previews.
- Why: To give the van a simple web presence alongside Facebook and Instagram.
- Files: index.html, share.png, README.md, AGENT_LOG.md, .gitignore
- Tests run and results: No automated tests or coverage figure. The site is HTML and CSS with no program code.
- Dev test steps and result: Opened the page in Chrome at desktop (1280px) and iPhone 16 (393px, 3x) sizes. Opening times, map and all section links worked, nothing overflowed sideways, no page errors. Failure case: blocked Google Fonts, and the page stayed readable with fallback fonts. The directions link opened Google Maps at the van. Passed.
- Assumptions or open issues: Postcode HG4 2SE is from Google Maps; Facebook shows HG4 2JT. Monday is assumed closed. Opening times do not update from Facebook. Not tested on a physical phone.

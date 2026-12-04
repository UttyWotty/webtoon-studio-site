# Tech debt

Open items, newest first. Recorded 2026-12-04 from a read of the code, tests and build.

- **Duplicate video in the repository**: `assets/fiverr/gig-video-sample.mp4` and `assets/social/pride-en-reel.mp4`
  are the same 5.6 MB file (identical SHA-1).
- **Marketing files served with the site**: `assets/fiverr/` (5.7 MB) and `assets/social/` (14 MB, three MP4 files)
  are not used by any page but sit in the GitHub Pages tree and make up most of the 22 MB `.git`.
- **README structure is incomplete**: it leaves out `assets/fiverr/`, `assets/social/`, `tests/` and `package.json`.
- **Orders depend on the visitor's email app**: `ORDER_ENDPOINT` in `assets/config.js` is empty, so the form only
  builds a `mailto:` link; a visitor with no mail app set up cannot send an order.
- **Only the order logic is tested**: `tests/order.test.mjs` (14 tests) covers `assets/order.js`; the language
  switch, price rendering and form wiring in `assets/app.js` and the text tables in `assets/i18n*.js` have no tests.
- **No hosted CI**: there is no `.github/workflows`; the tests run only by hand or through the local harness.

Checks run: `node --test tests/*.test.mjs` 14 passed. No TODO or FIXME markers; no file over 500 lines (largest
`index.html`, 199).

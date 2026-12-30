# NERC 2027 website

Static two-page site (home and FAQ) for NERC (National Engineering Robotics
Contest), organized by the Department of Mechatronics Engineering, NUST College
of E&ME. Published with GitHub Pages from `main`, `/docs` folder, at `/nerc27/`.
Audience: school and university students in Pakistan, teachers and sponsors.
The maintainer is a beginner, so explain changes in plain language.

## Privacy and Git

- Never commit participant names, CNICs, phone numbers or emails. The public
  contact address nerc@ceme.nust.edu.pk is fine.
- Never use `git add -A` (or `git add .`). Stage files by name and check
  `git status` before committing.
- The maintainer has approved publishing checked changes straight to `main`
  without a pull request. For important updates (final rules, dates, fees),
  show them the change first. Never force-push `main`.
- Keep `data/`, `output/`, `*.xlsx` and `*.zip` in `.gitignore`.

## Content

- Do not invent dates, fees, venues, prizes, sponsors or statistics.
- Do not copy from or link to dmtsnust.com. That site has been hacked.
- The NUST and E&ME logos are supplied. Do not add other logos unless the maintainer supplies them. Keep the marked
  `LOGO AREA` in `docs/index.html`.
- The page keeps: the heading "NERC 2027" with the full contest name below it;
  the message "Dates and registration will be announced soon." until the
  maintainer supplies them; a short "What is NERC?" paragraph in
  original words; the contact email; links to
  https://www.facebook.com/nerc.eme/ and https://www.instagram.com/nerc.official;
  and a footer with the department name and 2027.

- Theme details come from the maintainer's draft Indigenous
  category theme v0.9 (December 2026), which replaces the older v1.1.
  Keep the yellow draft notice and "draft" labels until the maintainer confirms the final version. The objects are
  called "packages", not "pallets". Still to be confirmed, so do not state them:
  package dimensions, the hook's size (which also means the package's overall
  height and weight) and storage-box wall thickness.
- Confirmed by the maintainer (30 December 2026): the pick zone is the top three
  rows of the grid; the red-package penalty applies when that package leaves its
  platform; storage boxes are 5 inches high, the same as the platforms; packages
  have an open steel screw hook on top, not a ring.
- The maintainer asked for both YouTube videos to play inside the page. Use the
  privacy-enhanced player (`youtube-nocookie.com`) with `loading="lazy"`, and
  keep the plain link under each one. No other embeds.
- The NERC 2026 video and photos stay directly below the banner. The photos
  (`past-*.jpg`) are all from 2026. They have no heading or visible captions, but
  keep their `alt` text.
- `docs/images/arena-top-view.png` is Figure 2 of the theme document, and
  `arena-top-view.gif` is the same drawing with the red card and the bay colours
  changing in a loop. The page shows the GIF, or the PNG to visitors who turned
  off animations. Replace both whenever that drawing changes. It has no caption,
  at the maintainer's request, and links to the GIF so that phone users can open
  it at full size.
- The PDF in `docs/files/` is the maintainer's v0.9 (rebuilt 30 December 2026),
  which already uses this site's address. Check every new PDF for dmtsnust.com
  before publishing it.
- The theme says FAQs on this site are part of the rules. Every rules answer in
  `docs/faq.html` must come from the theme document. Never make one up.
- In photos, team and robot names are fine to show, so do not blur them. Crop
  out children in the background.
- Get the maintainer to choose photos of people. Do not pick them yourself.

## Technical

- Plain HTML and CSS only: `docs/index.html`, `docs/faq.html`, `docs/styles.css`, pictures in
  `docs/images/`, the theme PDF in `docs/files/`, and an empty `docs/.nojekyll`.
- No frameworks, build step, trackers, forms or external fonts. The two
  YouTube players are the only exception.
- Use relative links (`styles.css`, not `/styles.css`), because the site is
  served from `/nerc27/`.
- After changing `styles.css`, raise the number in `styles.css?v=N` in both HTML
  files, so visitors do not get an old saved copy.
- Keep the page title, meta description, readable contrast and an original,
  modern robotics-inspired design.
- Check the page at phone and desktop widths after every visual change.

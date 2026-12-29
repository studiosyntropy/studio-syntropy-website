# Studio Syntropy website

Website for studio-syntropy.com. Open to search engines since 12 November 2026 (`LAUNCH = True` in `build/build.py`).

Fonts are hosted on the site itself in `fonts/` (Fontsource copies of Atkinson Hyperlegible Next, Bricolage Grotesque and Noto Sans TC, SIL Open Font License); the site makes no requests to Google.

Every change saved to this repository is published to Vercel automatically within about a minute.

## Replacing a photo

1. **Prepare the photo.** JPG, landscape, 1600–2000 px wide, under about 500 KB.
   On a Mac: open it in Preview → Tools → Adjust Size (width 1800 px) → File → Export → JPEG, quality about 80 %.
2. **Rename it** to exactly the file name in the table below (lower case, same ending `.jpg`).
3. **Upload it.** On GitHub open this repository → folder `img` → **Add file** → **Upload files** → drag the photo in → **Commit changes**.
   A file with the same name replaces the old photo.
4. **Check it.** After about a minute, reload the test address in your browser.

The page crops each photo to the shape in the table, keeping the centre, so keep the main subject near the middle.
For the before/after pairs, both photos must be taken from the same spot with the same framing.
If the new photo shows something else (another place, another date), ask Claude to update its caption and its description for screen readers.

| File in `img/` | Where on the page | Shape on the page |
|---|---|---|
| `hero-chili-gft.jpg` | Full-screen photo at the top, behind the headline (keep the lower half calm and not too bright) | fills the screen |
| `s-gft-2024-11.jpg` | Story step 1 (November 2024) | 16 : 7 |
| `bed-syn.jpg` | Story step 2 | 3 : 1 |
| `hero-gengfutian-2026-04.jpg` | Story step 3 | very wide, 4.3 : 1 |
| `gft-ba-before.jpg` / `gft-ba-after.jpg` | Story step 4, before/after slider | 16 : 9, same view |
| `bio-bee.jpg` / `bio-moth.jpg` | Story step 5 | 3 : 4 (portrait) |
| `dqm-before.jpg` / `dqm-after.jpg` | Ching Mei's Food Forest, slider (held back since 21 Dec 2026, see `_held`) | 4 : 3, same view |
| `hda-ba-before.jpg` / `hda-ba-after.jpg` | HDARES, slider | 16 : 9, same view |
| `hda-jian-setup.jpg` / `hda-jian-perilla.jpg` | HDARES Ji'an, two small photos | 4 : 3 |
| `hda-oc-alleys.jpg` | HDARES Organic Center, large photo | 16 : 9 |
| `hda-oc-first-day.jpg` / `hda-oc-cassava.jpg` | HDARES Organic Center, two small photos (not the same view, so no slider) | 4 : 3 |
| `kira-aerial.jpg` | Malaysia, large photo | 4 : 3 |
| `kira-treeline.jpg` | Malaysia, small photo left | 4 : 3 |
| `kira-design.jpg` | Malaysia, tree line drawing | 4 : 3 (shown whole) |
| `wenlin-garden.jpg`, `bw-nests.jpg`, `dqm-after.jpg`, `farach-garden.jpg` | More projects, small photo beside each entry (Wenlin Village, Bliss and Wisdom Senior High School, Ching Mei's Food Forest, Farach Residence) | 4 : 3 |
| `s-bio-mushroom.jpg`, `s-bio-grasshopper.jpg`, `s-bio-pollinators.jpg` | Research, "Life above ground" | 16 : 9 |
| `teach-course.jpg`, `teach-students.jpg`, `ngm-group.jpg`, `teach-guidebook.jpg` | Teaching | 4 : 3 |
| `tobias-field.jpg` | About, portrait | 4 : 3 |
| `blog/…` | Photos inside the blog posts | as in the post |

Rules: every photo appears only once on the home page; before/after pairs are always taken from the same spot and shown with a slider.

## How the site is built

- `src/index.html` is the one source page with English and Chinese side by side.
- `content/blog/` holds the blog posts, one file each (title, date, description, cover photo, then the text).
- `build/build.py` turns these into the published pages: `index.html` (English), `zh/index.html` (Chinese), the Research and Courses & talks pages (`research/`, `teaching/`, each also under `zh/`), `blog/index.html` and one page per post under `blog/`, plus `sitemap.xml` and `robots.txt`.
- In `src/index.html`, sections wrapped in `<!--PAGE:name--> … <!--/PAGE-->` become their own page instead of appearing on the home page.
- Introduction (`#method`, "What is syntropic agroforestry?"): one short text between the first screen and Services, in the same two columns as the first screen; the dark of the photo runs on behind it. The first screen carries no photo caption, only a fine line (29 Dec 2026).
- Services (`#services`) stands on the sun band, numbered 01–03, with "A living perspective on spatial design" as the line below its heading; the former Approach section is out, the introduction covers it (29 Dec 2026).
- Projects stays on paper in dark mode too (class `onpaper`), so the page goes dark, sun, dark, paper (29 Dec 2026).
- About (`#about`): photo, short text and three figures; no CV list, the CV is sent on request (29 Dec 2026).
- Projects (`#projects`): each card has `.proj-head` (number, tag, title), `.proj-media` (photos) and `.proj-text` (text and facts). Wide screens show the photos beside the head and text; on phones and tablets (900 px wide and less) a card reads head → photos → text, and three short lines separate the cards (21 Dec 2026).
- New blog post: put the Word or Google Doc in "02_Post materials" and ask Claude to publish it.
- Changed blog post: add a line `updated: YYYY-MM-DD` under `date:` at the top of the post; the page then shows "Updated …" beside the date.
- Photo descriptions: `alt` is the English description, `data-alt-zh` beside it the Chinese one; the build puts each on its own language page (29 Dec 2026).
- Contact: the email button comes first, with phone, LINE and place beside it (29 Dec 2026).
- Visitor statistics: Vercel Web Analytics (cookieless, Vercel Pro plan), loaded by a small script at the end of the `<style>` block in `src/index.html`. The same script counts PDF downloads and clicks on links to other sites as custom events ("PDF download", "Outbound link"). The footer Privacy panel describes this; update it if the statistics change.

## Field Days · 田間日

Public page: https://studio-syntropy.com/field-days (and `/zh/field-days`). The main menu and footer link to it as "Join us · 參與"; the home page has the button "Join a field day · 參加田間日" between "Our services" and "Contact". Admin page (Vercel sign-in required): https://studio-syntropy-website-studiosyntropys-projects.vercel.app/admin/field-days

- Page text lives in `src/index.html` (`<!--PAGE:field-days-->` block); the list of days and the application form are built by `js/fd.js` (English and Chinese strings at the top).
- `api/fd.js` is the server part (Vercel Function, Tokyo region). Data is one encrypted file in the private Vercel Blob store `field-days` (Tokyo); fitness and safety answers are kept in separate encrypted files and deleted after the day. Key: environment variable `FD_KEY`. Never change or delete it, or the data cannot be read.
- Admin actions only work on the Vercel-protected address above; on studio-syntropy.com they are refused.
- Day types: learning day, volunteer day (organiser: Tzu Chi University USR Center), paid work (asks for the right to work in Taiwan; applications reviewed), course.
- Places go in order of application; when a confirmed person cancels, the first on the waiting list moves up. Hours count once marked "Attended" on the admin page. Levels: Pioneer (first day), Secondary (10 h), Climax stage (50 h).
- Gengfutian Farm directions: the Field Days page has a "Getting to Gengfutian Farm" section (`#getting-there`) with the map `img/gengfutian-directions.png` (made from OpenStreetMap data, credit required), written directions and Google Maps links (entrance: https://maps.app.goo.gl/kjoQpfYQiZW8n7XJ6; food forest: 23.9950603, 121.5615374). Any day whose place mentions Gengfutian / 耕福田 automatically links to it on the page, and its confirmation email (HTML) shows the linked place, the entrance address and the map.
- Personal record: every applicant gets a private link (`/field-days#me=…`, a long random key per person) in their confirmation email. It shows their hours, level and days, and lets them cancel upcoming days. The "Send me my link" form on the page emails it again (at most once per 10 minutes per person; same answer for unknown addresses). The admin page's prefilled emails include the link too.
- The studio notice (to `FD_NOTIFY`) is the only email that contains the admin address; applicants never receive it, and the admin page only opens after signing in to Vercel.
- Automatic emails are on since 12 November 2026 (Resend, domain studio-syntropy.com verified, region Tokyo): environment variables `RESEND_API_KEY`, `FD_FROM` (`Studio Syntropy <fielddays@studio-syntropy.com>`) and `FD_NOTIFY` (`studiosyntropy@proton.me`, also the reply-to address). Without them the admin page offers prefilled email links.

## Media register

- Register page: https://claude.ai/artifact/AGjnAWLRhzq9wdUWUKjkDm (private to Tobias).
- `content/media-origins.json`: where each website file came from (original on the Mac, date taken, source).
- `build/media_register.py` reads the built pages and the origins file and writes `media-register.json` (where each file is used).
- `content/media-thumbs.json`: thumbnail addresses in the register page.
- After every website change Claude runs `build/build.py`, then `build/media_register.py`, and copies the result into the register page.
- Moved or renamed originals: Claude rescans the Mac folders on request (a daily scheduled check is pending approval).

## Held-back research content

The folder `_held` keeps the research data, the strata × succession table and the figures removed on 26 October 2026, until the researchers and institutions agree and the studies are published. It also keeps the Ching Mei's Food Forest project card, removed on 21 December 2026. It is not part of the published site. Ask Claude to restore a block.

## Logo

Header and footer carry the signature of design system 2.0.3 (since 20 December 2026): the logo mark with 趨合工作室 and Studio Syntropy set in type, so the name stays readable at every size. `img/v8-mark-color.svg` (light pages) and `img/v8-mark-reversed.svg` (dark mode and footer) are the mark of logo version 8 "Print", 23 October 2026, taken unchanged from the v8 horizontal files. The signature is sized in px, so the header keeps its layout with A+ and A++; with larger text the menu folds into the Menu button sooner.

`img/v8-horizontal-color.svg` and `img/v8-horizontal-reversed.svg` (the drawn full logo, no longer on the pages), `favicon.ico`, `img/v8-favicon.png` and `img/v8-app-icon.png` belong to the same set. Replace them only with files from the same logo set, keeping these names.

## Before launch

- In `build/build.py` set `LAUNCH = True` and rebuild: this removes the noindex tags and opens `robots.txt`.
- Register the site and `sitemap.xml` in Google Search Console and Bing Webmaster Tools.
- Create a Google Business Profile for the studio.
- Connect studio-syntropy.com in Vercel and lift the deployment protection.

# MiniTankForge Project Handoff

Last updated: 2026-08-04

This document is for future Codex sessions. Read this first before making changes.

## Project Identity

MiniTankForge is a browse-only showcase site for 3D printed miniature tanks, sets, and game-ready packs.

Owner:
- Davorin, from Croatia
- Etsy shop: Quali3DPrints
- Main site: https://minitankforge.com
- Etsy section used across the site: https://www.etsy.com/shop/Quali3DPrints?section_id=58368275

Core business rule:
- Customers cannot order directly on this site.
- The site helps people browse, compare scale/finish, and then either contact Davorin with a request or continue to Etsy.
- Direct request flow: customer contacts Davorin, details are confirmed, then payment is handled separately by PayPal.
- Etsy remains an option, but the site should clearly explain the direct-request option.

Tone:
- Practical, clear, warm, and hobby-friendly.
- Avoid corporate filler.
- Avoid making the site feel like a checkout/cart system.

## Current Work State

The July/August 2026 vacation period was used primarily for Instagram and
short-form video work. The account is active, several posts were prepared or
published, and a reusable Tortoise campaign was completed. The detailed record
is in `docs/worklog-2026-08-04-vacation-social.md`.

Important current status and actions:

- The latest complete `minitankforge unpushed` folder was copied to the regular
  computer on 2026-08-04. Git intentionally does not contain the social media,
  raw video, or production-tool files.
- Review the Tortoise Reel's 72-hour Instagram Insights and record non-follower
  reach, shares, watch time, profile visits, and follows.
- The Reddit Tortoise cut is ready, but publication has not been confirmed.
- Test print the completed British 6-pounder and two-figure PIAT team models for
  Mike Lambo's *Lone Panther*. That project was paused until the vacation ended.
- Continue follower growth through two strong Reels and one carousel per week,
  selective account engagement, and one relevant Collab attempt every two
  weeks. Do not use mass-following or follow/unfollow tactics.

## Current Tech Shape

This is a static site.

Important root files:
- `index.html` - homepage
- `tanks.html` - browse tanks page
- `tank.html` - single tank page shell
- `sets.html` - browse sets page
- `set.html` - single set page shell
- `how-this-works.html` - browse-only/direct request explanation
- `finish-guide.html` - unpainted vs base coat explanation
- `scale-comparison.html` - scale reference page
- `gallery.html` - photo gallery
- `reviews.html` - testimonial/review page
- `about.html` - warmer about/process page
- `faq.html` - FAQ page
- `tank-requests.html` - general request/contact form

Important assets:
- `assets/css/styles.css` - all site styling
- `assets/js/app.js` - rendering/filter/selection logic
- `assets/js/tanks-data.js` - tank catalog data
- `assets/js/sets-data.js` - set/game pack catalog data
- `assets/img/tanks/` - final tank photos used by site
- `assets/img/sets/` - final set/game pack photos used by site
- `D:\Sites\minitankforge unpushed\assets\img\unused\` - local sibling archive for original photos and backups; not part of the repo
- `assets/img/textures/` - texture assets, including hero/button textures
- `D:\Sites\minitankforge unpushed\assets\unused\logo-concepts\` - archived logo concept explorations, not referenced by the site
- `assets/img/minitankforge-hex-logo-transparent.png` - full-resolution transparent source logo
- `assets/img/minitankforge-hex-logo-home.webp` - optimized 256px homepage hero mark
- `docs/workflows/add-new-tank-photos.md` - saved workflow for adding tank photos
- `docs/workflows/make-etsy-listing-packet.md` - saved workflow for Etsy listing packets
- `<unpushed-root>/stledits/` - local workspace for miniature STL edits, edited STL files, and their workflows. For fragile tracks, start with `stledits/reinforce-miniature-stl-tracks.md` in the unpushed workspace.
- `docs/tank-popularity-sorting.md` - research notes and maintenance guidance for the default tank browse order
- `docs/marketing-plan-2026.md` - concrete 90-day marketing plan for Etsy sales and MiniTankForge traffic
- `<unpushed-root>/social/` - required portable workspace for all social-media assets, captions, drafts, outreach notes, and production scripts; `<unpushed-root>` means the local unpushed folder on the current computer, and these files must not be added to the main repository
- `<unpushed-root>/social/planning/traffic-content-plan.md` - concrete traffic-content workflow for Instagram, Pinterest, Facebook groups, BoardGameGeek, and YouTube Shorts
- `<unpushed-root>/social/instagram/docs/instagram-launch-kit-2026.md` - Instagram profile setup, launch-grid captions, tracked links, and upload asset list
- `<unpushed-root>/social/HANDOFF-2026-08-04.md` - detailed portable social workspace status, final Tortoise edit decisions, posting status, transfer checklist, and next actions
- `docs/worklog-2026-07-07.md` - dated notes for the Etsy shop positioning, logo concepts, transparent logo assets, and homepage logo update
- `docs/worklog-2026-08-04-vacation-social.md` - dated summary of the vacation social campaign, Lone Panther model status, follower-growth plan, and regular-computer handoff

Static generated pages:
- Individual tank pages live under `tanks/[slug]/index.html`.
- Individual set pages live under `sets/[slug]/index.html`.
- `scripts/generate-static-product-pages.js` regenerates those static pages from `assets/js/tanks-data.js`, `assets/js/sets-data.js`, and shared generator logic.
- After changing tank/set data, product-page rendering, detail-page tag logic, internal links, or generated-page metadata, run:
```powershell
& "$env:USERPROFILE\.cache\codex-runtimes\codex-primary-runtime\dependencies\node\bin\node.exe" scripts\generate-static-product-pages.js
```
- If Node is available on PATH, `node scripts\generate-static-product-pages.js` is also fine, but do not assume PATH is configured on this Windows machine.

Local development server:
- The local static server is `scripts/local-static-server.mjs`.
- It serves the repo root at `http://127.0.0.1:8000/`.
- Start/check helper: `scripts/start-local-server.mjs`.
- VS Code auto-start support exists in `.vscode/tasks.json` and `.vscode/start-local-server.cmd` using `runOn: folderOpen`.
- `.codex/` is local Codex state and must not be committed. If Codex hooks are needed, recreate them locally; do not track browser profiles, logs, caches, or hook experiments in Git.

Cloudflare deployment:
- `wrangler.jsonc` deploys static assets from the repo root.
- `worker.js` handles `/api/*` routes before static assets. The order-confirmation route is implemented in `functions/api/order-confirmation.js`; `.assetsignore` prevents Worker source, tests, local files, and secrets from being uploaded as public assets.
- The project has used Cloudflare Workers/Pages static assets.
- Domain is served through Cloudflare DNS.
- Porkbun was the original registrar; Cloudflare DNS nameservers are used.
- Cloudflare Crawler Hints was enabled on 2026-09-03.
- Cloudflare Web Analytics/RUM is enabled in the privacy-preserving mode that excludes visitor data from the EU.
- Training-only AI crawlers remain blocked. Mixed-purpose crawlers, including crawlers that can support search, are configured to remain allowed after Cloudflare's 2026-09-15 policy change.
- `_headers` sets one-year immutable browser caching for versioned CSS and JavaScript, and 30-day caching with stale-while-revalidate for images and video. HTML keeps Cloudflare's default revalidation behavior.
- Asset query-string versions are centralized in `assetVersions` inside `scripts/generate-static-product-pages.js`. Bump the relevant value whenever a cached CSS or JavaScript file changes, then rerun the generator so every HTML reference stays in sync.
- `assets/img/minitankforge-hex-logo-home.webp` is the optimized homepage logo. Keep `assets/img/minitankforge-hex-logo-transparent.png` as the full-resolution source rather than serving it on the homepage.
- Cloudflare Workers static assets have a hard per-file size limit of 25 MiB. Because `wrangler.jsonc` uses the repo root as the assets directory, any deploy-visible file anywhere in the repo can break deployment.
- Keep only deployment-ready videos in the repo. Put raw, draft, or oversized video files under `D:\Sites\minitankforge unpushed\assets\Videos\unused\`.
- Before deploying video changes, check for oversized deploy-visible assets:
  ```powershell
  Get-ChildItem -Path . -Recurse -File |
    Where-Object {
      $_.Length -gt 26214400 -and
      $_.FullName -notmatch '\\assets\\Videos\\unused\\' -and
      $_.FullName -notmatch '\\assets\\img\\unused\\' -and
      $_.FullName -notmatch '\\.git\\'
    } |
    Select-Object FullName,Length
  ```
- If a gallery video is just over the limit, recode that specific video slightly under 25 MiB rather than swapping it for a different clip. Leave the public filename stable when possible so existing page references keep working.

Contact:
- Requests & Questions posts to `/api/requests` and the Request Basket posts to `/api/order-requests`.
- The Worker saves requests and email jobs to D1. It uses Resend for owner notifications and basket customer confirmations, with scheduled retries for failed sends.
- One-time Resend and Cloudflare setup is documented in `docs/customer-confirmation-email-setup.md`.
- Mailto fallback sends to `quali3dprint@gmail.com`
- Cloudflare Email Routing was also configured for `requests@minitankforge.com` forwarding. Both forms offer a direct email fallback.

## Collaboration Rules From The Owner

Always follow these:
- Before coding, explain which files you plan to change.
- Keep changes minimal and high-confidence.
- After coding, summarize exactly what changed.
- Do not guess on visual/cropping work. Inspect source files, make previews, and ask if uncertain.
- Do not skip steps in Etsy listing packets. The owner wants full copy-paste blocks.
- Do not add direct checkout/cart/order behavior to the site.
- Do not overwrite user work or unrelated changes.

Before doing any non-trivial work:
1. Run `git status --short`.
2. Read the relevant data/rendering files.
3. State the planned changed files.
4. Patch only what is needed.
5. Verify with `git diff` or targeted checks.

## Design Direction

The site uses a warm tabletop/military-miniatures look:
- Parchment/off-white backgrounds.
- Subtle paper/hero texture.
- Brown/olive/metal button treatment.
- Orange Etsy CTA button.
- Card borders should look intentional, not hard/pasted.
- Filters should be styled, not generic white browser selects.
- Keep the visual language consistent across pages.

Important UI notes:
- Header navigation is split into two rows on wider pages.
- Footer/header links should remain consistent across all pages.
- Mobile footer navigation should remain visible; this was previously a bug.
- Browse Tanks and Browse Sets use a textured top area above the cards.
- Tank cards and set cards are the main content; avoid excessive empty vertical space above them.
- Tank cards use one visible chip/tag row only. Do not show a second row of separate metadata badges beneath it.

### Tank Site Tags

The site uses visible tank tags as browsing/sales cues, not Etsy keyword tags.

Current best-case structure:
- Tank cards show one compact row: `nation`, `type`, then 1-2 high-value highlight tags.
- Tank detail pages show a fuller row: `nation`, `era`, `type`, then highlight tags.
- Do not duplicate concepts in different words. Avoid `US armor` next to `USA`, `German armor` next to `Germany`, or `Heavy tank` appearing twice.
- `WoT` is allowed as a quiet background signal, but it should be near the end of the detail-page tag list, not the primary card focus.
- Highlight tags should be genuinely useful for browsing or buyer interest, such as:
  - `Iconic`
  - `Beginner pick`
  - `Game-famous`
  - `Meme tank`
  - `Late war`
  - `What-if`
  - `Prototype`

Implementation:
- Shared browser-side tag logic is in `assets/js/app.js`.
- Static detail-page tag logic is mirrored in `scripts/generate-static-product-pages.js`.
- If changing tag behavior, update both files and regenerate static product pages.
- Card tags are rendered by `buildTankCard()` in `assets/js/app.js`.
- Detail tags are rendered by the dynamic tank detail renderer in `assets/js/app.js` and by `writeTankPage()` in `scripts/generate-static-product-pages.js`.

### Tank Browse Sorting

The default `Featured first` sort on `tanks.html` uses researched tank-enthusiast popularity scores, not only the boolean `featured` flag.

- The full popularity order list and fallback scorer live in `assets/js/app.js`.
- Research and maintenance notes are in `docs/tank-popularity-sorting.md`.
- New tanks are automatically placed by fallback scoring, but use `browsePriority` in `assets/js/tanks-data.js` when a new vehicle has an obvious popularity position.
- The `featured` flag still controls the homepage featured strip.

## Data Model Notes

### Tanks

Primary data lives in `assets/js/tanks-data.js`.

Important conventions:
- Tank names use `Common name (Official name)` format where available.
- Tank card/main image should generally use the base-coat side detail image.
- Unlisted tanks should have price `0` until an Etsy listing exists.
- Listed tanks should have direct `etsyUrl` to the listing, not just the shop section.
- Tanks support scale, finish, and pack-size selection on the site.
- Site price is informational only; final purchase still happens on Etsy or by direct request.

Tank photo naming:
```text
[slug]-base-coat-side-detail.jpg
[slug]-base-coat-quarter-detail.jpg
[slug]-base-coat-front-detail.jpg
[slug]-unpainted-side-detail.jpg
[slug]-unpainted-quarter-detail.jpg
[slug]-unpainted-front-detail.jpg
```

Tank detail gallery order in `app.js`:
1. base coat side
2. base coat quarter
3. base coat front
4. unpainted side
5. unpainted quarter
6. unpainted front

Behavior:
- Page initially opens on image 1, base coat side.
- Clicking `Base coat` finish switches the main image to image 2, base coat quarter.
- Clicking `Unpainted` switches the main image to image 5, unpainted quarter.
- Thumbnail clicks still replace the large image manually.

### Sets

Primary data lives in `assets/js/sets-data.js`.

Set types currently include:
- Starter sets
- Tank sets
- Tank destroyer sets
- Early war set
- Experimental set
- Game-ready packs

Non-game set prices are standardized:
```text
1:160 Unpainted EUR 22.00 / Base coat EUR 29.00
1:180 Unpainted EUR 19.00 / Base coat EUR 25.00
1:200 Unpainted EUR 16.00 / Base coat EUR 21.00
1:250 Unpainted EUR 14.00 / Base coat EUR 19.00
1:285 Unpainted EUR 13.00 / Base coat EUR 18.00
```

Non-game set photo naming:
```text
[set-slug]-base-coat-side.jpg
[set-slug]-base-coat-quarter.jpg
[set-slug]-base-coat-front.jpg
[set-slug]-unpainted-side.jpg
[set-slug]-unpainted-quarter.jpg
[set-slug]-unpainted-front.jpg
```

Etsy primary images for sets use:
```text
[set-slug]-etsy-primary.jpg
```

Game-ready packs have option-specific photos. The page chooses the matching image based on pack contents and finish. The scale button is active even when there is only one available scale.

Game pack scale/pricing:
- Hellcat Tankers Pack: 1:285 only
- Lone Sherman Pack: 1:250 only
- Lone Sherman Pacific Pack: 1:250 only

## Image Processing Rules

Pillow is installed locally under `.python-packages` in this workspace.

Use this before Python image scripts:
```powershell
$env:PYTHONPATH="$PWD\.python-packages"
```

General image rules:
- Use real product photos; do not invent product images.
- Use Pillow for deterministic crop/resize/quality work.
- Use `view_image` or preview contact sheets before accepting uncertain visual work.
- Do not leave temporary preview sheets in final assets.
- Store original/backup photos under `D:\Sites\minitankforge unpushed\assets\img\unused\...`.
- The sibling `minitankforge unpushed` archive is outside the repo and must never be added to Git or deployment uploads.

Tank crop rule:
- Do not crop every tank to fill the frame.
- The scale authority is a canonical `1600×900` frame representing `16.0×9.0 m`, or `100 output px/m` horizontally.
- Measure and normalize all six source photos independently. Never inherit one crop size across a tank group because camera distance changes between shots.
- Side photos use real hull/body length excluding the barrel. Front photos use real vehicle width. Quarter photos transfer physical scale from the same-finish side view using matching tabletop texture, as documented in `docs/workflows/add-new-tank-photos.md`; four chassis corners are only a sanity check or fallback.
- Existing tank photos are sanity-check references only; legacy crops may be wrong and must not override the canonical calculation.
- Do not blindly use online "length" if it includes the gun/barrel; barrel-inclusive dimensions can make long-gun vehicles look too small.
- Treat scale and framing as separate approval checks. A crop can be the right size but still bad if the vehicle is clipped, too high/low in frame, or too crowded.
- Examples:
  - Heavy tanks compare to Tiger II / Tiger.
  - Medium tanks compare to Panther / T-34 / Sherman.
  - Super-heavy tanks compare to Jagdpanzer E 100 / Maus-class expectations.
  - Small Japanese tanks should remain visibly smaller.
- Same-family sanity checks matter:
  - KV-1 and KV-2 should have similar hull scale; KV-2 is much taller but not much longer.
  - Sherman / Firefly / M10 / Achilles should remain visually coherent.
  - Panzer III / StuG III should remain visually coherent; Panzer IV / Jagdpanzer IV should remain visually coherent.
  - Churchill variants should read as long heavy infantry tanks, not Sherman-sized.
- If unsure about expected real/model size, stop and ask.
- Use `scripts/prepare-tank-photo-crops.py` with an audited manifest. It refuses to write proposals directly into `assets/img/tanks`.
- Create the per-photo audit, all-six preview sheets, canonical side-view lineup, and related-family comparisons before writing final cropped images.

Set/game Etsy primary image rule:
- Etsy thumbnails do not work well with very wide 16:9 site images.
- Create natural 4:3 primary images from original `4000x3000` photos when available.
- Preferred output size: `2400x1800`.
- Avoid artificial blurred padding unless the owner explicitly asks for it.
- Prefer base-coat full/quarter group photos for main Etsy listing images.

## Existing Workflow Docs

Use these instead of rebuilding process from memory:

### Add Tank Photos

File:
- `docs/workflows/add-new-tank-photos.md`

Use when adding new tank photo batches. It contains the hard rule about scale-consistent cropping, preview sheets, final filenames, and cleanup.

### Make Etsy Listing Packet

File:
- `docs/workflows/make-etsy-listing-packet.md`

Use when creating an Etsy listing packet for a tank. It is tank-oriented, but the same spirit applies to sets:
- Recommend a listing to copy so the correct variation structure and pack-size nouns carry over. Match product type before nation or model similarity: tank-like AFVs use `tank`; armored cars, trucks, half-tracks, and tractors use `vehicle`; towed artillery uses its established artillery noun; and sets copy compatible sets. Other product classes must use a same-class template or be flagged as nonstandard.
- Verify the actual live Etsy `Scale / finish` and `Pack size` dropdown values. Do not rely on the title or description: a description can say `vehicle` or `artillery piece` while the live options still say `tank`.
- When no fully correct template exists, name the closest template, explain the mismatch, and include the exact replacement labels in a `Nonstandard setup` section.
- Provide full description, not partial edits.
- Provide exact photo multi-open string.
- Keep tags 20 characters or fewer.
- Provide the final 13 tags as one copy-paste block; do not include a tag-replacement map.
- Omit separate materials and scale-attribute sections because those settings do not change in the normal flow.
- Omit standard variations and prices; include them only when a listing needs a nonstandard exception.
- Stop and ask if unsure.

Important owner correction:
- Do not skip description or other packet sections.
- Listing packets should be easy to copy/paste.
- Always paste complete Etsy listing packets directly into the chat response. A saved file is optional and must not be the only delivery.

## Etsy Listing Conventions

### Tank Listings

Tank listing variations:
- `Scale / finish`
- `Pack size`

Scale / finish values:
```text
1:160 Unpainted
1:160 Base coated
1:180 Unpainted
1:180 Base coated
1:200 Unpainted
1:200 Base coated
1:250 Unpainted
1:250 Base coated
1:285 Unpainted
1:285 Base coated
```

Pack size values:
```text
1 tank
5 tanks
10 tanks
```

Tank listing prices:
```text
1:160 Unpainted - 1 tank EUR 3.50, 5 tanks EUR 14.00, 10 tanks EUR 23.50
1:160 Base coated - 1 tank EUR 4.50, 5 tanks EUR 18.00, 10 tanks EUR 30.00

1:180 Unpainted - 1 tank EUR 3.50, 5 tanks EUR 14.00, 10 tanks EUR 23.50
1:180 Base coated - 1 tank EUR 4.50, 5 tanks EUR 18.00, 10 tanks EUR 30.00

1:200 Unpainted - 1 tank EUR 3.00, 5 tanks EUR 12.00, 10 tanks EUR 20.00
1:200 Base coated - 1 tank EUR 4.00, 5 tanks EUR 16.00, 10 tanks EUR 27.00

1:250 Unpainted - 1 tank EUR 2.50, 5 tanks EUR 10.00, 10 tanks EUR 17.00
1:250 Base coated - 1 tank EUR 3.50, 5 tanks EUR 14.00, 10 tanks EUR 23.50

1:285 Unpainted - 1 tank EUR 2.50, 5 tanks EUR 10.00, 10 tanks EUR 17.00
1:285 Base coated - 1 tank EUR 3.50, 5 tanks EUR 14.00, 10 tanks EUR 23.50
```

Etsy materials:
- Use `Resin`.
- Etsy rejected/does not allow `ABS-like resin` as a material field. Mention ABS-like resin in the description text instead.

Etsy scale attribute:
- Etsy only allows one scale field in the attribute area.
- Use `1:160` unless the listing is game-specific with a fixed scale.

### Set Listings

Non-game set variations:
- `Scale`
- `Finish`

Set finish labels:
- `Unpainted`
- `Base coat`

Use full descriptions and exact photo multi-open strings.

### Game Pack Listings

Game pack variations usually use:
- Fixed `Scale` with only one option
- Pack option / contents
- Finish

Keep nomenclature consistent:
- Use `Unpainted`, not `Raw Print`
- Use `Base coat`, not `Base color`

Fixed game scales:
- Hellcat Tankers Pack: 1:285
- Lone Sherman Pack: 1:250
- Lone Sherman Pacific Pack: 1:250

## Important Existing Content

About page facts:
- Davorin is from Croatia.
- This started as a hobby, then became extra profit for the home.
- Resin printing is used.
- Resin is ABS-like, tougher and more resistant to damage than standard brittle resin.
- Models arrive fully assembled with fixed turrets.
- Supports are removed before shipping; prints are washed and fully cured, and generally need no further cleanup.
- Models are made from scratch or heavily modified from simple online models.
- Mike Lambo games inspired game sets.
- Three YouTube endorsement links were added/discussed:
  - https://www.youtube.com/watch?v=8Bs7_AGLYaU
  - https://www.youtube.com/watch?v=c82884c8DCU
  - https://www.youtube.com/watch?v=fPNNeSwEu5w

Finish Guide facts:
- Options are Unpainted and Base coat.
- The Base coat is the colored primer layer; it is not a separate paint layer applied over primer.
- Base coat defaults by nation:
  - German tanks: grey
  - US tanks: brown
  - British tanks: brown
  - Russian/Soviet tanks: green
  - Japanese tanks: khaki/olive-khaki direction
- Customers can contact Davorin to request different paint/base coat options.

Game-pack compatibility facts:
- Each Mike Lambo Full Pack covers all model counters in the named game.
- State and status counters such as loaded, crew, and turret-damage markers are not included.
- The packs are compatible with all currently available editions of their named games.
- Do not invent additional setup or gameplay advice; none was supplied by the owner.
- Rare print variations do not need a general warning in customer-facing copy.

FAQ/request messaging:
- Site is browse-only.
- For direct requests, customer sends details, Davorin confirms, payment is handled afterward by PayPal.
- Etsy remains available for checkout.

## SEO / Routing Notes

SEO tags were added across pages:
- `title`
- meta description
- canonical URL
- Open Graph tags

Canonical/redirect issues were previously caught by Seobility. Be careful not to create loops between extensionless URLs and `.html`.

Current canonical style generally points to extensionless public URLs:
```text
https://minitankforge.com/about
https://minitankforge.com/tanks
```

If changing routes:
- Check `sitemap.xml`.
- Check `robots.txt`.
- Avoid self-referential redirect/canonical loops.

## Development Commands

This is static HTML/CSS/JS, but generated product pages should be refreshed after catalog/rendering changes.

Useful checks:
```powershell
git status --short
git diff -- assets/js/tanks-data.js
git diff -- assets/js/sets-data.js
Select-String -Path assets/js/sets-data.js -Pattern "slug: 'example-slug'" -Context 0,40
Select-String -Path assets/js/tanks-data.js -Pattern "slug: 'example-slug'" -Context 0,40
```

Regenerate product pages:
```powershell
& "$env:USERPROFILE\.cache\codex-runtimes\codex-primary-runtime\dependencies\node\bin\node.exe" scripts\generate-static-product-pages.js
```

Start/check local server:
```powershell
& "$env:USERPROFILE\.cache\codex-runtimes\codex-primary-runtime\dependencies\node\bin\node.exe" scripts\start-local-server.mjs
```

Open locally:
```text
http://127.0.0.1:8000/
http://127.0.0.1:8000/tanks.html
http://127.0.0.1:8000/tanks/stug-iii/
```

Pillow check:
```powershell
$env:PYTHONPATH="$PWD\.python-packages"
python -c "from PIL import Image; print(Image.__version__)"
```

## How Future Codex Should Start

Recommended first response/action pattern:
1. Acknowledge the task.
2. Say which file(s) you plan to inspect/change.
3. Run `git status --short`.
4. Inspect relevant data/rendering/assets.
5. Make the smallest safe change.
6. Verify with diff or preview.
7. Summarize exactly what changed.

For image-heavy tasks:
- Generate preview sheets before finalizing when there is any uncertainty.
- Show previews with `view_image`.
- Do not write final output until both relative size and framing/crop are checked.
- For tank photos, follow `docs/workflows/add-new-tank-photos.md`: side views use hull length, front views use vehicle width, and quarter views use same-finish tabletop-texture calibration. Use nearby vehicles only as visual sanity checks; separately check clipping, headroom, and awkward placement.

For Etsy listing tasks:
- Use `docs/workflows/make-etsy-listing-packet.md`.
- Normal packets include only:
  - Recommended listing to copy
  - Photo multi-open string
  - Title
  - Full description
  - Final 13 tags
- Do not include tag-replacement maps, materials, scale attributes, standard variations, or standard prices.
- Add variation or price information only for a genuine nonstandard exception.

For Etsy link updates:
- Edit only `etsyUrl` in `assets/js/tanks-data.js` or `assets/js/sets-data.js`.
- Use slug-specific context to avoid placing a URL on the wrong item.
- Verify the diff carefully before final response.
- Regenerate static product pages after updating direct Etsy URLs so generated detail pages and JSON-LD use the current listing link.

## Known Gotchas

- Original photos live in `D:\Sites\minitankforge unpushed\assets\img\unused\`; do not copy them back into the repo unless they are being promoted into final site assets.
- Oversized/raw video drafts live in `D:\Sites\minitankforge unpushed\assets\Videos\unused\`. Do not reference files in that archive from public pages.
- Cloudflare deploys fail if any deploy-visible asset is over 25 MiB. This already happened with MP4s under `assets/Videos`; keep public videos below the limit before pushing.
- Some old workflows produced temporary preview images. Clean previews up unless the owner wants to keep them.
- The owner cares strongly about correct tank scale in photos. Do not crop tanks to identical visual size.
- The owner also cares strongly about framing. Do not accept a crop just because scale is correct; check that barrels, fascines, tracks, wheels, artillery parts, and tall turrets are not cut off or jammed against the edge.
- Etsy tag limit is 20 characters per tag. Check tags before giving them.
- Etsy material should be `Resin`, not `ABS-like resin`.
- Etsy scale attribute can only be one value, even if variations include multiple scales.
- Do not call game pack finishes `Raw Print` or `Base color`; use `Unpainted` and `Base coat`.
- Direct Etsy variant URL automation was considered too much manual work because listing variation IDs are unique per listing.
- The site should say "choose the same options on Etsy" rather than trying to deep-link every variant.
- The vehicle formerly labeled `stug-iv` was corrected to `stug-iii`. Do not reintroduce StuG IV naming unless there is a separate actual StuG IV model/photo set.
- StuG III image filenames use `stug-iii-...`.
- Because product pages are generated, a data/render change can touch many `tanks/*/index.html` files. That is expected after running `scripts/generate-static-product-pages.js`.

## Current External Etsy Listing Coverage

Many individual tanks already have direct Etsy listing URLs in `assets/js/tanks-data.js`.

Set/game direct URLs currently exist for:
- German Starter Set
- USSR Starter Set
- US Starter Set
- German Tanks Set
- USSR Tanks Set
- German Tank Destroyers Set
- USSR Tank Destroyers Set
- German Early Years Set
- German Experimental Set
- Hellcat Tankers Pack
- Lone Sherman Pack
- Lone Sherman Pacific Pack

When the owner provides a new Etsy URL, update the matching `etsyUrl` only.

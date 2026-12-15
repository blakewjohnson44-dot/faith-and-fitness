# Photos

All real photos, pulled from @faithandfitness_422 on Instagram (and one
group photo cropped from a post with a verse overlay):

- `assets/logo.jpg` → nav + footer logo (from the Instagram profile photo)
- `assets/hero-1.jpg`, `hero-2.jpg`, `hero-4.jpg`, `hero-6.jpg`, `hero-5.jpg` → homepage hero auto-carousel (`hero-6` is a worship still from the Sept 26 recap reel) (candid photos, natural aspect ratio — nothing tied to a specific class date)
- `assets/moments/june-26.jpg`, `july-24.jpg`, `august-28.jpg`, `september-26.jpg` → Past Classes auto-carousel (one real flyer per past class, chronological, 4:5)
- `assets/moments/community.jpg` → portrait group photo next to the Hebrews 10:24 quote
- `assets/merch/tee-orchid.jpg`, `tee-ivory.jpg` → cropped from the merch preorder graphic
- `assets/merch/preorder-graphic.jpg` → the original uncropped merch graphic, kept for reference
- `assets/wordmark-flyer.png` → source art for the OG/link-card image
- `assets/ff-wordmark-white.png` → white, transparent-background Faith & Fitness wordmark (made from `wordmark-flyer.png`) used big in the homepage hero
- `assets/flyers/` → one flyer per class (named by date, e.g. `2026-11-21.jpg`), shown in the "Save your spot?" popup via `flyer` in `NEXT_CLASS`
- `assets/speakers/` → guest speaker headshots (square, ~320px, e.g. `marley-capper.jpg`), shown in the next-class card via `speakerPhoto` in `NEXT_CLASS`
- Homepage hero background → `assets/coaching.jpg`, `assets/hero/group.jpg`, `assets/hero/lift-1.jpg`, `assets/hero-6.jpg` (worship), `assets/hero/class.jpg`, `assets/hero/lift-2.jpg`, cross-fading in that order every 6 seconds. The `assets/hero/` photos are from troikastrengthandfitness.com. To add or remove one, edit the `<img>` list inside `.hero-bg` in `index.html` (only the first keeps `class="is-active"`); use photos without text on them.
- `assets/og-image.jpg` → social share link-card image (1200x630)
- `assets/favicon-16.png`, `favicon-32.png`, `apple-touch-icon.png` → browser tab / home-screen icons
- `assets/troika-logo.png` → Troika's own logo (pulled from troikastrengthandfitness.com), used in the hero ("Troika Strength & Fitness presents") and the membership plug

To replace any of these, drop a new file in and update the matching `<img src>` — no other changes needed.

Both carousels (`.hero-carousel`, `.moments-carousel`) auto-scroll continuously and pause on
wheel/touch/drag interaction, resuming a couple seconds after the user lets go (see
`initAutoScroll` in `js/main.js`). To add a slide, add a new `.auto-slide` block inside the
`.auto-carousel-track` **and** its duplicate later in the same track (content is doubled once
for a seamless loop — keep both copies in sync, same order). Past Classes should only ever hold
one real flyer per actual past class; general/candid photos belong in the hero carousel instead.

The next class's date, time, booking link, coffee vendor, and flyer (shown in the "Save your spot?" popup) all live in the `NEXT_CLASS` block at the top of `js/main.js` — update that one block each month. For a special class, also fill in `title` (e.g. "Christmas Edition"), `speaker`, and `speakerPhoto`; leave them "" on a regular month and those extras stay hidden.

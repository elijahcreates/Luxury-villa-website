# Villa Serena: Vacation Rental Website (Demo)

A premium, single-page website preview for an 8-bedroom, 8-bathroom family villa in
Orlando, Florida. **This is a demo for client review.** It is not deployed, has no
domain or hosting, and takes no payments.

## Preview locally

Requires [Node.js](https://nodejs.org) 18.17 or newer. There are no packages to install.

```bash
npm run dev
```

Then open **http://localhost:3000**. The page reloads automatically when you save a
file (CSS changes apply instantly without a reload). Stop the server with `Ctrl+C`.
Use another port with `PORT=4000 npm run dev`.

## Deploying to Vercel (when approved)

The project is a static site, so Vercel needs no build step; `vercel.json` handles
the settings. Only the website files are uploaded: `.vercelignore` excludes `tools/`,
`scripts/`, `photo-review/` and the README.

- **From GitHub:** in Vercel choose *Add New → Project*, import this repository, keep
  the Framework Preset as **Other**, and deploy.
- **From the command line:** `npx vercel` (creates a preview URL) and, later,
  `npx vercel --prod`.

## SEO

The site is open to search engines: `robots.txt` allows everything and points to
`sitemap.xml`. Each page has its own title, meta description and canonical URL, and the
home page has JSON-LD structured data (`House` + `WebSite`; Google's `VacationRental` type needs a street address, map coordinates and a listing ID, so add those and switch back if they become available).

All absolute URLs use `https://luxuryvillaflorida.vercel.app`. **If the site moves to a
custom domain**, find and replace that address in `index.html`, `terms.html`,
`privacy.html`, `robots.txt` and `sitemap.xml`, and update `<lastmod>` in the sitemap.

Photos and `js/vendor/` are cached for a year (`vercel.json`). Photos are versioned with
`?v=`; if a vendor library is ever updated, give the file a new name.

## Structure

```
index.html            page markup (all sections)
package.json          npm scripts (dev server)
scripts/dev-server.mjs  local preview server with live reload
vercel.json           Vercel settings (static site, headers)
.vercelignore         files kept out of Vercel deployments
robots.txt            blocks search engines during the preview phase
css/styles.css        design system + responsive layout
js/main.js            nav, gallery, lightbox, booking placeholder
js/motion.js          scroll animations (smooth scroll, photo reveals, cursor)
js/vendor/            GSAP + ScrollTrigger 3.12.5, Lenis 1.1.13 (bundled, no CDN)
assets/img/           responsive WebP + JPEG photos (metadata/GPS stripped)
assets/favicon.svg
tools/enhance.py      natural photo enhancement (global corrections only)
tools/build_images.py resize/compress photos into assets/img
tools/polish.py       second light polish pass (brighter midtones, vibrance, clarity)
photo-review/         2 enhancement samples (before/after) for approval
```

## Before going live: placeholders to replace

| Item | Where | Notes |
|---|---|---|
| **Booking link** | `BOOKING_URL` at the top of `js/main.js` | Every "Book Now" / "Check Availability" button links to it automatically, and the dashed "Demo placeholder" box disappears. |
| **Villa name** | "Villa Serena" in `index.html` | Placeholder brand name. |
| Contact details | not included | No phone, email or address added (none provided). |

## Photos

All 25 photos have been enhanced with `tools/enhance.py`: global, natural corrections
only (white balance, exposure, gentle contrast, light vibrance and clarity, chroma
noise reduction, mild sharpening). Nothing is added, removed or reshaped. The 6
lower-resolution images (about 1200px wide) are screenshots in the source folder; the
other 20 are full-resolution iPhone photos.

To rebuild from the source photos (`photos/original/01.jpg` … `26.jpg`, not committed):

```bash
mkdir -p photos/enhanced
for f in photos/original/*.jpg; do
  python3 tools/enhance.py "$f" "photos/enhanced/$(basename "$f")" --max 2560 --quality 92
done
python3 tools/build_images.py photos/enhanced
```

### Later edits

- `tools/polish.py` was run on all web photos: a light, global brightness / vibrance /
  clarity pass. Nothing added or removed.
- **bedroom-twin-beds:** now an AI-enhanced photo with the wall shown white (owner is repainting). Earlier note: the mustard accent wall behind the bed was recoloured to white
  because the owner is repainting it. Only the wall colour changed; the room's light and
  shadow, furniture and decor are as photographed. Retake this photo once the wall is
  painted.
- **pool-deck:** rebuilt from the original export with `tools/clean_photo.py` (compression
  blocking smoothed, gentle contrast) instead of the polish pass, which made it look crunchy.
- **pool-deck-tall:** the tall pool photo in the amenities section is a separate, higher-quality
  image supplied later (1086x1448). `tools/pool_tall.py` is the older fallback built from `03.jpg`.
- **bathroom-vanity:** replaced with an AI-enhanced version supplied by the owner's side
  (1448x1086). Note it adds a plant and redraws some details; retake or revert if needed.
- **pool-lanai:** enhanced version, centered on the back door, with the real cornhole boards
  composited back in from the original photo.
- The duplicate bathroom photo (`bathroom-glass-shower`, same room as `bathroom-vanity`)
  was removed from the gallery.

Re-running `tools/build_images.py` from the original files would undo these edits; run
it, then repeat the polish and the wall recolour.

### Photo caching

Browsers keep photos for a day (see `vercel.json`). When a photo changes, bump the
version tag so visitors get the new file right away: `IMG_V` at the top of `js/main.js`
and every `?v=` in `index.html` (find and replace `?v=37` with `?v=38`).

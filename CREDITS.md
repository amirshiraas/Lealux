# Credits

Every third-party file used on lealuxlanka.lk, with its source and license.

## Photos

All photos come from Pexels under the [Pexels License](https://www.pexels.com/license/): free to use, no attribution required, and modifying them is allowed.
Each was downloaded from `images.pexels.com`, cropped, resized and converted to WebP.
Every photo was checked for visible logos, readable brand names and identifiable faces, and cropped where needed.

Authors are as listed on each photo's Pexels page. The pages themselves couldn't be opened from the build environment, so the names come from search listings of those pages.

| File | Used for | Source | Author | License | Changes |
|---|---|---|---|---|---|
| `assets/img/hero-port.webp` | Hero background | https://www.pexels.com/photo/seaport-during-golden-hour-3057960/ | Tom Fisk | Pexels License | Cropped to 16:9, 1600 x 900 |
| `assets/img/service-import.webp` | Import Solutions | https://www.pexels.com/photo/drone-shot-of-stacks-of-cargo-containers-9716365/ | Kindel Media | Pexels License | Cropped to remove a container with lettering, 800 x 600 |
| `assets/img/service-export.webp` | Export Solutions | https://www.pexels.com/photo/directly-above-a-fully-loaded-cargo-ship-on-a-sea-12530458/ | K | Pexels License | Cropped to 4:3, 800 x 600 |
| `assets/img/service-sourcing.webp` | Global Sourcing | https://www.pexels.com/photo/close-up-of-a-handshake-7693144/ | Yan Krukau | Pexels License | Cropped to the handshake, 800 x 600 |
| `assets/img/service-coordination.webp` | Trade Coordination | https://www.pexels.com/photo/close-up-of-hands-working-with-laptop-and-documents-4968561/ | Kaboompics.com | Pexels License | Cropped to 4:3, 800 x 600 |
| `assets/img/service-markets.webp` | Market Connections | https://www.pexels.com/photo/close-up-og-pins-in-a-world-map-8828584/ | Lara Jameson | Pexels License | Cropped to 4:3, 800 x 600 |
| `assets/img/service-partnerships.webp` | Business Partnerships | https://www.pexels.com/photo/unrecognizable-hands-handshaking-over-table-9870223/ | Ron Lach | Pexels License | Cropped to remove part of a face at the edge, 800 x 600 |
| `assets/img/cat-consumer.webp` | Consumer Goods | https://www.pexels.com/photo/stacked-boxes-in-a-warehouse-10834810/ | Ihsan Adityawarman | Pexels License | Cropped to remove branded packaging, 800 x 600 |
| `assets/img/cat-food.webp` | Food & Agriculture | https://www.pexels.com/photo/assorted-spices-in-burlap-sacks-on-natural-linen-28608103/ | Rajib Chowdhury | Pexels License | Cropped to 4:3, 800 x 600 |
| `assets/img/cat-industrial.webp` | Industrial Products | https://www.pexels.com/photo/industrial-warehouse-with-steel-pipe-storage-36878025/ | Zakhar Vozhdaienko | Pexels License | Cropped to 4:3, 800 x 600 |
| `assets/img/cat-specialty.webp` | Specialty Products | https://www.pexels.com/photo/man-with-black-gloves-looking-at-checklist-5532844/ | cottonbro studio | Pexels License | Cropped to the gloved hands and clipboard, face removed, 800 x 600 |

## Other files

| File | Source | Author | License |
|---|---|---|---|
| `assets/fonts/inter-var-latin.woff2` | [Inter](https://rsms.me/inter/), via the npm package [`@fontsource-variable/inter`](https://www.npmjs.com/package/@fontsource-variable/inter) v5.3.2 | Rasmus Andersson | SIL Open Font License 1.1 (`assets/fonts/LICENSE-Inter.txt`) |
| `assets/img/og-image.jpg` | Made for this site from the Lealux Lanka logo (`logoName.png`) and Inter. No stock photo. | Lealux Lanka / AAA Digital Labs | Owned by the client |
| Inline SVG icons in `index.html` | Drawn for this site | AAA Digital Labs | Owned by the client |
| Map embed (contact section) | Google Maps embed | Google | [Google Maps Terms](https://www.google.com/intl/en_lk/help/terms_maps/) |

## Not used yet: hero video

The site shows the hero photo only. The video file couldn't be downloaded from the build environment.

Suggested clip: https://www.pexels.com/video/a-trade-port-under-a-sunset-sky-13378528/ (trade port at sunset, Pexels License). Check it shows no ship or container company names.

To add it:

1. Trim it to 15 s, 1280 px wide, H.264, no audio, under 6 MB (needs `ffmpeg`):

   ```bash
   ffmpeg -ss 5 -t 15 -i downloaded.mp4 -an -vf "scale=1280:-2" -c:v libx264 -preset slow -crf 28 -pix_fmt yuv420p -movflags +faststart assets/video/hero-port.mp4
   ```

2. Replace the hero photo with a frame from the same clip, so the poster matches the video:

   ```bash
   ffmpeg -ss 5 -i downloaded.mp4 -frames:v 1 -vf "scale=1600:900:force_original_aspect_ratio=increase,crop=1600:900" -c:v libwebp -q:v 75 assets/img/hero-port.webp
   ```

3. In `index.html`, set `HERO_VIDEO_SRC = "assets/video/hero-port.mp4"`.
4. Add a row for it to the tables above.

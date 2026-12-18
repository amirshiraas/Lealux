# Credits

Every third-party file used on lealuxlanka.lk, with its source and license.

## In use

| File | Source | Author | License |
|---|---|---|---|
| `assets/fonts/inter-var-latin.woff2` | [Inter](https://rsms.me/inter/), via the npm package [`@fontsource-variable/inter`](https://www.npmjs.com/package/@fontsource-variable/inter) v5.3.2 | Rasmus Andersson | SIL Open Font License 1.1 (`assets/fonts/LICENSE-Inter.txt`) |
| `assets/img/og-image.jpg` | Made for this site from the Lealux Lanka logo (`logoName.png`) and Inter. No stock photo. | Lealux Lanka / AAA Digital Labs | Owned by the client |
| Inline SVG icons in `index.html` | Drawn for this site | AAA Digital Labs | Owned by the client |
| Map embed (contact section) | Google Maps embed | Google | [Google Maps Terms](https://www.google.com/intl/en_lk/help/terms_maps/) |

## Pending: stock media to download

The development environment could not reach Pexels, so these files have not been downloaded yet.
Until they are added, the site shows a navy panel in each image slot and no hero video.

Before using each file:

1. Open the page and check the image matches the description. These pages were found by search, and the images themselves have not been seen yet.
2. Check that there are no visible logos, brand names, ship or container company names, or identifiable faces. If there are, pick another image from the same Pexels search.
3. Check the license on the page says "Free to use" (Pexels License).
4. Fill in the author in the table below and move the row to **In use**.

| Save as | Used for | Asset page | Notes |
|---|---|---|---|
| `assets/video/hero-port.mp4` | Hero background video | https://www.pexels.com/video/a-trade-port-under-a-sunset-sky-13378528/ | Trade port at sunset. Trim to 10-20 s, 1280-1920 px wide, no audio, under 6 MB |
| `assets/img/hero-port.webp` | Hero image and video poster | Best: one frame from the video above. Alternative: https://www.pexels.com/photo/seaport-during-golden-hour-3057960/ | 1600 x 900 |
| `assets/img/service-import.webp` | Import Solutions | https://www.pexels.com/photo/stacked-cargo-containers-6585817/ | Stacked containers in a yard. Container company names must not be readable |
| `assets/img/service-export.webp` | Export Solutions | https://www.pexels.com/photo/directly-above-a-fully-loaded-cargo-ship-on-a-sea-12530458/ | Loaded container ship from above |
| `assets/img/service-sourcing.webp` | Global Sourcing | https://www.pexels.com/photo/close-up-of-a-handshake-7693144/ | Handshake over documents, no faces |
| `assets/img/service-coordination.webp` | Trade Coordination | https://www.pexels.com/photo/close-up-of-hands-working-with-laptop-and-documents-4968561/ | Hands, laptop and documents, no faces |
| `assets/img/service-markets.webp` | Market Connections | https://www.pexels.com/photo/close-up-og-pins-in-a-world-map-8828584/ | Pins on a world map |
| `assets/img/service-partnerships.webp` | Business Partnerships | https://www.pexels.com/photo/unrecognizable-hands-handshaking-over-table-9870223/ | Handshake over a table, faces out of frame |
| `assets/img/cat-consumer.webp` | Consumer Goods | https://www.pexels.com/photo/stacked-boxes-in-a-warehouse-10834810/ | Packed cartons. Box brand names must not be readable |
| `assets/img/cat-food.webp` | Food & Agriculture | https://www.pexels.com/photo/assorted-spices-in-burlap-sacks-on-natural-linen-28608103/ | Spices in burlap sacks |
| `assets/img/cat-industrial.webp` | Industrial Products | https://www.pexels.com/photo/industrial-warehouse-with-steel-pipe-storage-36878025/ | Steel pipes in a warehouse |
| `assets/img/cat-specialty.webp` | Specialty Products | https://www.pexels.com/photo/man-with-black-gloves-looking-at-checklist-5532844/ | Gloved hands and an inspection checklist. Crop out the face if one is visible |

If an image doesn't match its description, update its `alt` text in `index.html` too.

### Converting the files

Images (needs `cwebp`): crop to 4:3 for cards and 16:9 for the hero, then:

```bash
cwebp -q 78 -resize 800 0 downloaded.jpg -o assets/img/service-import.webp
```

```bash
cwebp -q 75 -resize 1600 0 downloaded.jpg -o assets/img/hero-port.webp
```

Video (needs `ffmpeg`): 15 s, 1280 px wide, H.264, no audio:

```bash
ffmpeg -ss 5 -t 15 -i downloaded.mp4 -an -vf "scale=1280:-2" -c:v libx264 -preset slow -crf 28 -pix_fmt yuv420p -movflags +faststart assets/video/hero-port.mp4
```

Poster frame from the same video:

```bash
ffmpeg -ss 5 -i downloaded.mp4 -frames:v 1 -vf "scale=1600:900:force_original_aspect_ratio=increase,crop=1600:900" -c:v libwebp -q:v 75 assets/img/hero-port.webp
```

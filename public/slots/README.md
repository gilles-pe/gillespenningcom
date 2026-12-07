# Image slots

A file named `<slot>.webp` in this folder replaces the placeholder on that surface.
No file means the placeholder stays. Full table and style brief: `DESIGN.md`.

| Slot | Aspect | Minimum size |
|---|---|---|
| ai-wall-1 | 2:1 landscape | 1200 x 600 px |
| ai-wall-2 | 2:1 landscape | 1200 x 600 px |
| projects-board-1 (Wimmelbild) | 4:3 landscape | 1200 x 900 px |
| projects-board-2 (AI Monitor) | 4:3 landscape | 1200 x 900 px |
| projects-board-3 (Praxisfaden mascot) | 4:3 landscape | 1200 x 900 px |
| projects-board-4 (hDRG-Kompass) | 4:3 landscape | 1200 x 900 px |
| projects-board-5 (Elbstrand) | 4:3 landscape | 1200 x 900 px |
| writing-table-1 (MedTech Signal) | 4:3 landscape | 800 x 600 px |
| writing-shelf-1 (Speaking photo) | 3:4 portrait | 768 x 1024 px |
| about-wall-1 | 3:4 portrait | 900 x 1200 px |

## How to prepare & replace a slot image
1. Follow the visual brief in `DESIGN.md` and `docs/brand/GP_CI_Master_2026.md` Section 6 (authentic photo, real screenshot, or flat warm-cream/editorial artwork; no baked-in UI copy or neon clichés).
2. Crop/resize with `sharp` to the target aspect ratio and at least the minimum size above, exporting as WebP (quality ~80–84, aim for `< 200 KB`) at `public/slots/<slot>.webp`.
3. Run `node scripts/make-overview-thumbs.mjs` to generate/refresh `public/slots/<slot>-sm.webp` (`≤256 px`, q78) for the lightweight post-first-paint Overview.
4. Visually inspect both Overview and the room close-up in the browser, then run `npm run test:inspection`.

## Supplied files

Source for the initial slots: local checkouts of the owner's projects, owner-supplied photos, and published publication art (captured/prepared Nov 2026).

- `ai-wall-1.webp` (1600 x 800): Wimmelbild, crop of the hidden-object scene (river, bridge, plaza and fountain), cut from `dist/assets/wimmelbild-20261107.jpg` of the medizin-wimmelbild checkout. 2026-11-16.
- `ai-wall-2.webp` (1600 x 800): AI in Medicine Monitor, main progress chart (1980 to 2030, lines and "2026 Today" marker), light theme, English, Playwright capture of the expanded chart from the ai-in-medicine-monitor checkout. Stray right-edge label fragments blanked. 2026-11-16.
- `projects-board-1.webp` (1200 x 900): Wimmelbild, full artwork fitted in the 4:3 frame.
- `projects-board-2.webp` (1200 x 900): AI in Medicine Monitor, close crop of the steep part of the progress chart (2010 to 2030), light theme, English, from the ai-in-medicine-monitor checkout. 2026-11-16.
- `projects-board-3.webp` (1200 x 900): Praxisfaden mascot teaser artwork (`Coming soon`).
- `projects-board-4.webp` (1200 x 900): hDRG-Kompass (`hdrg-kompass.de`).
- `projects-board-5.webp` (1200 x 900): Elbstrand (`penning.info`), 4:3 crop of `assets/elbstrand-v2.webp`. 2026-11-17.
- `about-wall-1.webp` (900 x 1200): Owner-supplied running photo from Porto (bib 8490), cropped to 3:4 portrait and subtly warm-graded for the cream/brass palette. 2026-11-17.
- `writing-table-1.webp` (800 x 600): MedTech Signal / Substack publication cover on the round table in Writing & Speaking. 2026-11-17.
- `writing-shelf-1.webp` (768 x 1024): Owner-supplied keynote speaking photo from Marburg ("KI, Daten und die Apotheke der Zukunft", 14.11.2026), standing on the shelf in Writing & Speaking. 2026-11-17.

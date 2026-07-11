# Philips Ingenia 1.5T — Installation Flyer (v2)

A self-contained, print/social-ready flyer announcing the Philips Ingenia 1.5T
MRI installation at Vinayaga Mission Hospital & Medical College, installed and
commissioned by **BMEC Imaging Pvt. Ltd.**

This is a faithful, framework-free implementation of the
**`Ingenia Flyer v2.dc.html`** design from the BMEC Imaging design system
(dark theme). All design tokens (brand teal + amber on navy), typography
(Archivo / IBM Plex Mono), and components — status pill, spec tags, seal badge,
media frames, scan strips, feature cards, and the teal footer band — are
reproduced in plain HTML/CSS.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The complete flyer. Open directly in any browser — 1080 px wide canvas, all styles inlined. |
| `assets/` | Drop-in location for the installation photography and scan images (see below). |

## Viewing

Open `index.html` in a browser, or serve the folder:

```bash
npx http-server . -p 8080   # then visit http://localhost:8080
```

The flyer canvas is 1080 px wide — the standard BMEC social/print flyer size.

## Photography (`assets/`)

The flyer references seven images. Until the real files are present, each frame
shows an on-brand placeholder (subtle gradient + subject icon), so the layout is
always presentable. Drop a file with the matching name into `assets/` and it
appears automatically — no code change needed (each `<img>` reveals on load and
hides its placeholder on error).

| Filename | Content | Suggested aspect |
| --- | --- | --- |
| `bmec-logo-square.png` | B-MEC Imaging logo mark | square |
| `room-hero.png` | Installed MRI suite, wide hero shot | ~445 × 576 (portrait) |
| `room-front.png` | 60 cm wide-bore, front view | ~505 × 279 (landscape) |
| `room-side.png` | Patient table & gantry, side view | ~505 × 279 (landscape) |
| `scan-brain.png` | Brain T2 axial series | ~337 × 368 |
| `scan-spine.png` | Lumbar spine T1 sagittal | ~337 × 368 |
| `scan-knee.png` | Knee T2 sagittal | ~337 × 368 |

> **Note on the source assets:** the original high-resolution photographs live in
> the Claude Design project (`Ingenia Flyer v2.dc.html`). They could not be
> pulled down through the design API because each exceeds its 256 KiB
> per-file read cap, so this build ships with the branded placeholders. Add the
> licensed originals under the names above to complete the flyer.

## Editing content

All copy lives directly in `index.html` in clearly labelled sections
(`HEADER`, `HEADLINE BLOCK`, `INSTALLATION PHOTOGRAPHY`, `IMAGE QUALITY`,
`FEATURE GRID`, `APPLICATIONS LINE`, `FOOTER BAND`). Colours, fonts, radii, and
shadows are defined once as CSS custom properties in the `:root` / `.bmec-dark`
token blocks at the top of the `<style>`.

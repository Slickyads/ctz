# Citizens School — Monthly Performance Report (report/)

This folder holds the **stitched multi-section HTML report** for Citizens School (META + Google Ads paid-media, Nov 2026). It is separate from the main slide-deck (`index.html` at repo root, governed by `CLAUDE.md`); this report is a single self-contained HTML file built from individual section sources.

## Files

| File | Purpose |
|------|---------|
| `wrapper.html` | Stitched output — the single self-contained report (8 page-sections). Open this in a browser to view/print. |
| `layout/section1.html` … `layout/section8.html` | Individual section source files. These are stitched together into `wrapper.html`. |
| `layout/old/` | Retired/previous section versions. |
| `pdf/` | Exported PDF output. |
| `README.md` | This file. |

## Sections (8)

| # | ID | Name | Content |
|---|----|------|---------|
| 1 | section-1 | Campaign Overview | Cover / period & channels |
| 2 | section-2 | Performance Overview | Spend overview + breakdown (META vs Google) |
| 3 | section-3 | META Overview | META chapter head + metrics |
| 4 | section-4 | Active Campaigns | Active + paused campaign lists, Total by Type & Analysis, Meta Ads Spend |
| 5 | section-5 | Most Performing Assets | Top assets with hook-rate bars |
| 6 | section-6 | Performance Details | Campaign table + lead/traffic/other distribution |
| 7 | section-7 | Report Summary | Summary bullets |
| 8 | section-8 | Action Plan | Meta vs Google action columns |

## How it works

- **One file, no build step.** `wrapper.html` is self-contained (Tailwind via CDN, Google Fonts, Material Symbols, inline base64 logo). No server, no external assets except fonts/CDN.
- **Fixed 1920×1080 canvas.** Each section scales via `fit()` (`transform: scale(...)`) to fit the window, capped at 1× — content clips, never reflows, nothing scrolls.
- **Dark/light branding.** Citizens School colors: Meta = vermillion, Google = ink; "IN GOOD COMPANY" footer on dark sections.
- **Print to PDF.** Browser print renders each `.page-section` as exactly one full-bleed 1920×1080 page (`@page { size: 1920px 1080px; margin: 0 }`). Enable "Background graphics" in the print dialog.

## Editing

1. Edit the relevant `layout/sectionN.html` file.
2. Re-stitch into `wrapper.html` (the section block between `<section class="page-section" id="section-N">` and the following `</section>`).
3. Verify nothing is clipped: open `wrapper.html`, resize the window — the slide should scale down to fit and never overflow or scroll.
4. For text-heavy sections (especially section-4 campaign lists), avoid `<ul>`/`<li>` + `truncate` (list markers + default list-item styles clip in PDF print). Use `<div>` rows instead.

## Typography & style guide

The report uses a single, consistent typographic scale across all 8 sections (sections 4–8 have been normalized to this). All sizes are Tailwind arbitrary values so they render identically at the fixed 1920×1080 canvas and scale down together via `fit()`.

| Element | Class (mobile / 2xl) | Notes |
|---------|----------------------|-------|
| Section title (H1) | `text-[22px] 2xl:text-[26px] font-semibold leading-tight` | One per section, top of `<main>` |
| Section subsection (H2) | `text-[18px] 2xl:text-[22px] font-semibold leading-tight` | Card / panel headings |
| Body text | `text-[14px] 2xl:text-[17px] leading-relaxed` | Paragraphs, bullets |
| Body text (compact) | `text-[12px] 2xl:text-[14px]` | Tight lists, captions |
| Big figures / metrics | `text-[20px] 2xl:text-[24px] font-semibold tabular-nums` | Big AED / count numbers |
| Section panel header (chip) | `text-[11px] 2xl:text-[13px] font-semibold uppercase tracking-wider` | Small caps label on colored pill |
| Stat delta / change | `text-[12px] 2xl:text-[13px] font-medium` | e.g. `↓ -45.7%` |
| List item gap | `gap-2 2xl:gap-2` (bullets) / `gap-3 2xl:gap-3` (rows) | Vertical rhythm between items |
| Card gap | `gap-3 2xl:gap-4` / `gap-4 2xl:text-[22px]` | Between cards within a section |
| Section outer gap | `gap-2 2xl:gap-3 min-w-0` | Main container vertical rhythm |

**Colors / channel language**
- Meta accent: `#047857` (emerald / vermillion) — used for META pills, progress, takeaway
- Google accent: `#D97707` (amber) — used for Google pills, progress
- Dark canvas: `#0B0F0E` / `#101413` — dark sections (cover, chapter heads)
- Light canvas: `#F3EFE4` / `#F7FAF8` — light sections (4–8)
- Text: `text-light-on-surface` / `text-dark-on-surface` depending on background

**Layout rules**
- Slide canvas is fixed `w-[1920px] h-[1080px]`. `fit()` scales via `transform: scale(...)` capped at `1×`, rerun on load + resize — nothing clips or scrolls.
- Each `.page-section` = exactly one PDF page (`@page { size: 1920px 1080px; margin: 0 }`).
- Avoid `<ul>`/`<li>` + `truncate` for text-heavy lists (list markers + `truncate` clip in PDF print). Use `<div>` rows instead.
- Never hardcode a number, label, or sentence into a slide template — every displayed value must come from DATA via the helper functions (`edT`, `edN`, `roN`, `cpl`). This is the core contract.

## Data

All figures/labels are hardcoded in the section templates (this report is not data-driven like the main deck). To update next month's report, edit the values in `layout/sectionN.html` directly, keeping to the typography scale above.

## Related

- Root deck: `/Users/aamhkh/Sites/claude-app/citizens/index.html` + `CLAUDE.md` (the 14-slide Google-Slides-style deck driven by a single DATA object).
- Google Sheets source: `https://docs.google.com/spreadsheets/d/1Cwf8B_QZyuz5Wvw8B3vF3R5OrmSgLZ8p2pu7IEChp8M/edit?usp=sharing`

# Citizens School Report — Data Update Guide

## Problem Encountered

The `wrapper.html` file is the **stitched output** — it contains all 8 report sections combined into one self-contained HTML file. However, the **source section files** (`layout/section1.html` → `layout/section8.html`) also contain the same data independently.

If you only edit `wrapper.html`, the numbers look updated in `wrapper.html`, but when anyone re-stitches from the `layout/` sources, the old September values overwrite your changes. That's why the November numbers didn't stick — they were missing from `layout/section2.html`.

---

## Two Places That Must Be Updated

Every number appears in **two** locations:

| File | Role |
|------|------|
| `report/wrapper.html` | Stitched output — what users open/print |
| `report/layout/sectionN.html` | Source section files — used to rebuild `wrapper.html` |

**Both must be updated every time.**

---

## How to Update the Report for Next Month

### Step 1: Open the correct section file

Identify which section(s) contain the numbers you need to change:

| Section ID | File | Content |
|------------|------|---------|
| Section 1 | `layout/section1.html` | Campaign Overview (cover, period & channels) |
| Section 2 | `layout/section2.html` | Performance Overview (spend overview + breakdown) |
| Section 3 | `layout/section3.html` | META Overview |
| Section 4 | `layout/section4.html` | Active Campaigns |
| Section 5 | `layout/section5.html` | Most Performing Assets |
| Section 6 | `layout/section6.html` | Performance Details (campaign table) |
| Section 7 | `layout/section7.html` | Report Summary |
| Section 8 | `layout/section8.html` | Action Plan |

### Step 2: Update the numbers in `layout/sectionN.html`

Find each figure and replace it with the new month's value. Example from `section2.html`:

```html
<!-- OLD (September) -->
<span ...>11,334 AED</span>
<span ...>9,243 AED</span>

<!-- NEW (November) -->
<span ...>7,866.55 AED</span>
<span ...>13,280 AED</span>
```

Always keep the same class names and structure — only change the text/number content.

### Step 3: Update the same numbers in `wrapper.html`

Apply the identical changes to `report/wrapper.html`. Search for the old value (e.g., `11,334 AED`) and replace all occurrences with the new value.

Example commands (run from `report/`):

```bash
# Search for old values before replacing
grep -n "11,334 AED" wrapper.html layout/section2.html

# After editing both files, verify no old values remain
grep -n "11,334 AED" wrapper.html layout/section2.html
# Should return nothing
```

### Step 4: Re-stitch `wrapper.html` (optional)

`wrapper.html` is built by stitching the `layout/sectionN.html` blocks together. If you updated both sources correctly, no re-stitching is needed — but if you want to regenerate `wrapper.html` from scratch:

1. Open each `layout/sectionN.html` file
2. Copy the `<section>` block content
3. Replace the corresponding section block in `wrapper.html`
4. Verify the script block at the bottom of `wrapper.html` is preserved

---

## Checklist Before Marking Complete

- [ ] Update `layout/sectionN.html` for each affected section
- [ ] Update `wrapper.html` with identical values
- [ ] Grep both files for old values — zero results expected
- [ ] Open `wrapper.html` in a browser and verify numbers display correctly
- [ ] Check the PDF export (`pdf/`) if printing

---

## Golden Rule

> **Never edit `wrapper.html` alone.** Every change to `wrapper.html` must be mirrored in the corresponding `layout/sectionN.html` file, or the next re-stitch will revert your changes.

## Color Changes (Meta Section)

The Meta channel color was changed from emerald green to blue (#0B57A4). If you need to change brand colors:

| Color Token | Old Value | New Value | Files |
|-------------|-----------|-----------|-------|
| `brand-emerald` | `#047857` | `#0B57A4` | All sectionN.html + wrapper.html |
| `light-primary` | `#005D42` | `#0B57A4` | All sectionN.html + wrapper.html |
| `light-primary-container` | `#047857` | `#0B57A4` | All sectionN.html + wrapper.html |
| `dark-primary` | `#7BD8B1` | `#0B57A4` | All sectionN.html + wrapper.html |
| `dark-primary-container` | `#047857` | `#0B57A4` | All sectionN.html + wrapper.html |
| `dark-inverse-primary` | `#006C4E` | `#0B57A4` | All sectionN.html + wrapper.html |
| `light-inverse-primary` | `#7BD8B1` | `#0B57A4` | All sectionN.html + wrapper.html |

Also update any hardcoded SVG `stroke="#005D42"` or `stroke="#4185f5"` values to `stroke="#0B57A4"` in section files and wrapper.html.

## Section 4 Pie Chart Colors (Meta Ads Spend)

Section 4's pie chart uses blue shades matching Image #6:

| Color Role | Hex Code | Usage |
|------------|----------|-------|
| Meta (dark blue) | `#0B57A4` | Primary brand color, largest pie slice |
| Medium blue | `#4A90D9` | Secondary pie slice |
| Light blue | `#A8CBE8` | Tertiary pie slice |

**SVG pie chart stroke colors:**
```
#0B57A4 → Meta slice (largest, ~50%)
#4A90D9 → Medium slice
#A8CBE8 → Light slice (smallest)
```

## Section 4 Layout & Image Changes (Image #9)

### Right Side Image Strip
The right side campus image used a broken Googleusercontent URL. Replace with a local text placeholder:

**In section4.html (lines 364-367) and wrapper.html (equivalent lines):**
```html
<!-- Before (broken): -->
<aside class="hidden lg:block w-40 2xl:w-52 shrink-0 overflow-hidden">
  <img src="https://lh3.googleusercontent.com/aida/..." alt="Citizens School Campus" class="w-full h-full object-cover">
</aside>

<!-- After (working): -->
<aside class="hidden lg:block w-40 2xl:w-52 shrink-0 overflow-hidden flex items-center justify-center bg-light-surface-container-low">
  <div class="w-full h-full bg-[#D9D1BE] flex items-center justify-center p-4">
    <span class="font-body text-[16px] 2xl:text-[20px] font-semibold text-light-on-surface text-center leading-relaxed">
      Citizens School<br>Campus
    </span>
  </div>
</aside>
```

### Graph Stats Boxes (Bigger Containers + Larger Text)
All three chart sections (Leads, Age, Meta Ads Spend) were enlarged:

| Element | Before | After |
|---------|--------|-------|
| Container padding | `p-3 2xl:p-4` | `p-6 2xl:p-8` |
| Meta Ads Spend padding | `p-3 2xl:p-5` | `p-6 2xl:p-10` |
| Chart title | `text-[16px] 2xl:text-[20px]` | `text-[18px] 2xl:text-[24px]` |
| Legend labels | `text-[12px] 2xl:text-[14px]` | `text-[14px] 2xl:text-[16px]` |
| Stats numbers | `text-[12px] 2xl:text-[14px]` | `text-[14px] 2xl:text-[16px]` |
| Meta Ads labels | `text-[13px] 2xl:text-[15px]` | `text-[15px] 2xl:text-[17px]` |
| SVG size | `w-24 h-24` | `w-28 h-28` |
| Meta Ads SVG | `w-28 h-28` | `w-32 h-32` |

### Files Affected
- `layout/section4.html` — Source section file
- `wrapper.html` — Stitched output (must mirror section4.html)


**Inline CSS:**
- Progress bar gradient: `#0B57A4, #D97707`
- Export progress gradient: `#0B57A4, #D97707`
- PDF button background: `rgba(11,87,164,0.8)`, border: `#0B57A4`
- PDF button hover: `#0B57A4`

**Google colors remain unchanged** (amber `#D97707`, `#FE932C`, `#9FFDD3`).

---

## Files in This Folder

```
report/
├── wrapper.html          # Stitched output (open this in browser)
├── layout/
│   ├── section1.html     # Source: Campaign Overview
│   ├── section2.html     # Source: Performance Overview
│   ├── section3.html     # Source: META Overview
│   ├── section4.html     # Source: Active Campaigns
│   ├── section5.html     # Source: Most Performing Assets
│   ├── section6.html     # Source: Performance Details
│   ├── section7.html     # Source: Report Summary
│   └── section8.html     # Source: Action Plan
├── pdf/                  # Exported PDF outputs
└── README.md             # Original project README
```

---

## Related

- Main slide deck: `/Users/aamhkh/Sites/claude-app/citizens/index.html` + `CLAUDE.md`
- That deck is **data-driven** via a single `DATA` object (Google Sheets import) — different from this report, which has hardcoded section values.
- September 2026 Google Sheet source: `https://docs.google.com/spreadsheets/d/1Cwf8B_QZyuz5Wvw8B3vF3R5OrmSgLZ8p2pu7IEChp8M`

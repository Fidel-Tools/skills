---
name: unslop-ui
description: Audit and fix UI components, pages, CSS, and animations against the Fidel UI standard (fidel-ui) and the 20 Design Slop Indicators. Use after building UI or to test whether a frontend matches Fidel Tools' light-first, anti-slop, fully micro-animated design language.
---

# Unslop UI

Audit any frontend page, component, or stylesheet against [`fidel-ui`](../fidel-ui/SKILL.md) and strip out AI design slop. Report concrete file/line findings first, then apply fixes.

---

## 1. Slop Audit Checklist (Fail Fast)

Inspect the target UI code (and rendered DOM/styles if running locally) for these **20 Design Slop Indicators**:

1. **Tags & pills everywhere** — decorative status pills, category chips, or badge clusters where plain text or spacing works.
2. **Containers with borders everywhere** — random cards/boxes wrapping every section instead of grouping with whitespace.
3. **Overusing dividers** — horizontal rules between every item where spacing suffices.
4. **Verbose, redundant text** — bloat copy, repeating what the UI already shows, or filler labels.
5. **Eyebrows** — tiny uppercase kicker text above every heading.
6. **ALL CAPS subtitles** — screaming uppercase subheadings.
7. **Section numbering** — `01.`, `02.`, `03.` prefixes on headings/cards.
8. **Periods in titles** — trailing `.` on headings or hero titles.
9. **Excessive italics** — italicized emphasis scattered through body copy or headings.
10. **Instrument Serif** — generic AI serif usage (use `Newsreader` for editorial or `Plus Jakarta Sans` / `Loga`).
11. **Negative kerning** — over-tightened `tracking-tighter` / negative letter-spacing on headings.
12. **Excessive mono fonts** — monospace used for labels/UI instead of code, tokens, and numeric data.
13. **Code breadcrumbs** — fake `~/app/src > ...` decorative paths.
14. **Gradient backgrounds** — mesh/radial/linear hero gradients or glowing blobs.
15. **Color shades & opacities clutter** — muddy layered `bg-white/5`, `text-white/40` soup instead of crisp semantic tokens.
16. **Over-the-top detailed UI / Overly detailed diagrams** — decorative fake dashboards, noisy charts, or cluttered illustrations instead of showing the actual product.
17. **Squircles / Dithering / ASCII images** — gimmicky shapes or retro-slop textures.
18. **Dark-by-default** — verify **light theme is the default** (`fidel-theme` defaults to `"light"`).

---

## 2. Craft & Unslop Fixes (20 Checks)

Verify the UI passes every craft rule:

- [ ] **Show the actual product** & **enlarge the main feature**
- [ ] **Group with spacing** (not random cards/borders)
- [ ] **Specific headlines**, **wrapped cleanly** (`text-wrap: balance`), **no periods in titles**
- [ ] **Emphasize the primary CTA** with **one clear accent colour**
- [ ] **Delete filler badges** & **drop redundant labels**
- [ ] **Unitalicize random words** & **remove embellishments**
- [ ] **Mono only where needed** + **`tabular-nums`** on all numbers/metrics
- [ ] **Inner radius = outer radius - padding**
- [ ] **Consistent icon set** & **high text contrast** on light surfaces
- [ ] **Align by eye, not pixels** (especially mixed Latin + Ge'ez/Ethiopic text with `Noto Sans Ethiopic` / `Loga`)
- [ ] **Loading states** present & **Doherty threshold** (`< 400ms` feedback)

---

## 3. Micro-Interaction & Motion Audit

Check that overall motion is **minimal and subtle**, while **every micro-interaction is animated fully**:

- [ ] **Entrances:** `ease-out`; **Moves:** `ease-in-out`; **Exits:** 20% shorter than entrances
- [ ] **Dropdowns:** `150–250ms`; **Popovers:** start at `scale(0.95)`, enter from & exit to trigger
- [ ] **Press feedback:** `scale(0.97)` on press; **no bounce** on everyday UI; **pulse** to confirm success
- [ ] **Lists & state swaps:** `30ms` row stagger, overlap old & new states, crossfade icons + blur, reuse layout (`layoutId`)
- [ ] **Direct manipulation:** don't tween while held; rubber band past bounds; 12% stretch on moving knobs
- [ ] **Hit areas:** generous Fitts's law targets (`>= 40px` interactive area)
- [ ] **Reduced motion:** `prefers-reduced-motion: reduce` / `<MotionConfig reducedMotion="user">` respected

---

## Output Format

1. **Slop Found:** Bullet list of exact files/components and which slop indicator(s) or motion gaps they hit.
2. **Fixes Applied (or Recommended):** Concise summary of removals, spacing/typography adjustments, and micro-interaction animations added.
3. **Pass/Fail:** Confirm light-theme default, Ethiopic/Latin legibility, and zero remaining slop indicators.

---
name: fidel-ui
description: Design and build UI components, pages, and layouts matching the Fidel Tools design language ("Ethiopic Editorial Minimalism") used across fidel-tools, fidel-nlp, and bemereja. Light theme by default, minimal layout without random cards/pills, full micro-interaction animation, and strict anti-slop rules.
---

# Fidel UI — Ethiopic Editorial Minimalism

Use this skill whenever building or updating frontend interfaces across **Fidel Tools**, **Fidel NLP**, **Bemereja**, or any new Fidel product. All products share a calm, light-first, typography-driven, bilingual (Latin + Ge'ez/Ethiopic) aesthetic with purposeful micro-interactions.

---

## 1. Theme & Surface Mode

- **Light theme is the default.** Dark mode is optional/secondary (class-based `@custom-variant dark (&:where(.dark, .dark *));`, `localStorage` key `"fidel-theme"` defaulting to `"light"`).
- **Two surface modes** on Tailwind CSS v4 (`@import "tailwindcss";`):
  1. **Editorial & Developer Console** (`fidel-tools`, `fidel-nlp`):
     - Light: `--bg: #fafaf9`, `--fg: #111110`, `--fg-secondary: #666661`, `--fg-tertiary: #9a9a94`, `--hairline: rgba(17, 17, 16, 0.09)`, accent `#3b82f6` (hover `#2563eb`).
     - Dark (optional): `--bg: #080809`, `--fg: #f4f4f5`, `--fg-secondary: #8e8e93`, `--fg-tertiary: #52525b`, `--hairline: rgba(255, 255, 255, 0.09)`.
     - Flat surfaces, no drop shadows (`--shadow-*: none`), tight technical radii (`2px`–`8px`).
  2. **Data Journalism & Open Data** (`bemereja`):
     - Light-first canvas: `--color-parchment: #ffffff`, `--color-surface-tint: #f2f8fc`, `--color-ink: #0c2638`, `--color-muted: #4e6a7e`, `--color-faint: #7a95a8`, `--color-rule: #d4e4f0`, `--color-accent: #144b6e` (hover `#0e3854`, soft `#dff2fe`), data accents `#1f8a70` / `#2d7fb8` / `#0d9488`.
     - Subtle `--shadow-soft` only where a floating/data surface genuinely needs separation; `--radius-card: 14px`, `--radius-control: 10px`.
- **Nested radius rule:** Always compute `inner radius = outer radius - padding` (e.g. a `14px` container with `6px` padding gets an `8px` inner element).

---

## 2. Typography & Ethiopic Script

- **Display / Brand (`--font-loga`):** `"Loga"` (`weight: 300`) for Ethiopic brand marks (`ፊደል`), fallback `"Plus Jakarta Sans", sans-serif`.
- **UI & Body (`--font-sans`):** `"Plus Jakarta Sans"` + `"Noto Sans Ethiopic"` (`--font-ethiopic`) so Ge'ez glyphs (`በመረጃ`, `ፊደል`) never fall back to mismatched system fonts.
- **Editorial Serif (`--font-serif`):** `"Newsreader"` (never Instrument Serif) for data-journalism / long-form headings.
- **Mono (`--font-mono`):** `"JetBrains Mono"` — **mono only where needed** (code, API keys, raw tokens, benchmark numbers), never for decorative labels.
- **Numbers & Headlines:**
  - Always use `tabular-nums` (`font-variant-numeric: tabular-nums`) on numbers, counters, and tables.
  - Wrap headlines cleanly (`text-wrap: balance`), use `line-height: 1.55+` for mixed Latin/Ethiopic copy, and **align by eye, not just raw pixel math**.

---

## 3. Layout & Anti-Slop Discipline

Keep layouts simple, calm, and focused on the actual product:

### Do
1. **Show the actual product** and **enlarge the main feature** rather than wrapping marketing fluff around tiny previews.
2. **Group with spacing**, not bordered boxes or random cards everywhere.
3. **Make headlines specific** and **emphasize the primary CTA**.
4. **Add one clear accent colour** and **improve text contrast** across light surfaces.
5. **Keep icons consistent** (single weight/family, aligned to text).
6. **Delete filler badges** and **drop redundant labels**.
7. **Unitalicize random words** and **remove embellishments**.
8. **Add loading states** and **animate useful feedback** (Doherty threshold: respond within 400ms).

### Don't (Design Slop Indicators)
Never ship:
- Random cards all over the place or **containers with borders** everywhere
- **Tags & pills** everywhere
- **Verbose, redundant text** or bloat copy
- **Eyebrows** above every heading, **section numbering** (`01.`, `02.`), or **periods in titles**
- **ALL CAPS subtitles**, **code breadcrumbs**, or **excessive mono fonts**
- **Excessive italics**, **Instrument Serif**, or **negative kerning**
- **Overusing dividers**, **color shades & opacities** clutter, or **gradient backgrounds**
- **Over-the-top detailed UI**, **overly detailed diagrams**, **squircles**, **dithering**, or **ASCII images**

---

## 4. UX Laws & Motion Principles

Minimal, subtle overall animation—**but every micro-interaction must be animated fully**:

### UX Foundations
- **Fitts's law & Bigger hit areas:** Make interactive targets generous (`>= 40px` hit area, even when the visible icon/label is compact).
- **Hick's law & Miller's law:** Limit choices and chunk visible items (`5 ± 2`) so decisions stay effortless.
- **Doherty threshold:** Instant optimistic/loading feedback (`< 400ms`).
- **Postel's law:** Be liberal in what input formats you accept, strict and clean in what you output.
- **Jakob's law & Frequency of use:** Follow familiar conventions; keep frequent actions closest and fastest.

### Motion & Timing Rules
Apply Disney/UI physics selectively—subtle, crisp, never cartoonish:
- **Entrances & Exits:**
  - Use **ease-out** for entrances (`cubic-bezier(0.16, 1, 0.3, 1)`).
  - Use **ease-in-out** for state/position moves.
  - **Make exits 20% shorter** than entrances.
  - **Enter from the trigger** and **exit to the trigger**.
  - **Start popovers at `scale(0.95)`**; **dropdowns at `150–250ms`**.
- **Micro-Interactions & Tactile Physics:**
  - **Scale to `0.97` on press** (`active:scale-[0.97]`).
  - **Don't tween while held**—let drag/press track 1:1 with the pointer, and **rubber band past bounds**.
  - **Stretch moving knobs 12%** during rapid travel (squash & stretch, anticipation wind-up, follow-through, moving in arcs for object travel).
  - **No bounce on everyday UI** (reserve spring/overshoot only for deliberate playful/success moments; **pulse to confirm success**).
- **Choreography & Continuity:**
  - **Stagger list rows by `30ms`** and **stagger as details settle** (staging & secondary action).
  - **Overlap old & new states** and **crossfade icons + subtle blur** on state swaps.
  - **Masks for reveals & colour** transitions.
  - **Reuse the same layout** (`layoutId` / shared-element continuity) instead of cutting between unrelated views.
- Always respect `prefers-reduced-motion: reduce` (`<MotionConfig reducedMotion="user">`).

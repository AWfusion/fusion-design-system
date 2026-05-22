# Fusion Audio + Video — Design System

A brand + UI system for **Fusion Audio + Video**, a residential and commercial low-voltage integration firm founded in 2003 by three friends from Greenville, South Carolina, now headquartered in Bluffton, SC. Fusion designs and installs AV, home theater, lighting and shading, automation, security, surveillance, and networking systems — thoughtfully planned, custom built, and integrated to work in harmony with the architecture and the people who rely on it.

This system codifies everything a designer or agent needs to produce on-brand work: color, type, spacing, logos, component primitives, and a click-through UI kit of the marketing site.

---

## Sources

- **Fusion Brand Guidelines v1** (10.14.2025) — primary source of truth.
- **fusionaudiovideo.com** — live site reference.
- **Self-hosted variable fonts** — Mona Sans (`MonaSans-VF.ttf`), League Spartan (`LeagueSpartan-VF.ttf`), Noto Serif (`NotoSerif-VF.ttf`) plus italic VFs. No external (Google Fonts) dependency.
- **Uploaded logos** — `Fusion-Logo.svg`, `Fusion-Logo-medgray.svg`, `Fusion-Logo-white.svg`, and three "F" icon marks (red/black/white).
- **Brand contact:** Hays Bacon, Marketing Director — hays@fusionaudiovideo.com — (843) 405-9259.
- **Address:** 115 Persimmon Street, Unit 103, Bluffton, SC 29910.

---

## Index

- `README.md` — this file.
- `SKILL.md` — Agent-Skills-compatible entry point.
- `colors_and_type.css` — single CSS to include. Tokens + semantic type rules.
- `fonts/` — self-hosted Mona Sans, League Spartan, Noto Serif (TTF) with face declarations.
- `assets/` — logos and F-mark icons.
- `preview/` — Design System tab cards (colors, type, spacing, components, brand).
- `ui_kits/website/` — click-through marketing-site UI kit.

---

## Brand story (per guide)

Fusion was founded on the belief that technology should be **thoughtfully planned, custom built, and integrated** to work in harmony with both the environment and the people who rely on it. The work spans theaters and simulators, lighting and shading, automation, security and surveillance, and networks — delivered as tailored solutions that complement a space's design rather than distract from it. An in-house service team supports clients every hour of every day.

**Core values:** Integrity · Loyalty · Communication · Stewardship.

**Positioning:** A strategic partner trusted by builders, architects, interior designers, homeowners, and business leaders who value aesthetics and performance.

---

## Voice + messaging

Fusion's copy is professional but approachable — confident without boasting, warm without being casual. Framed around what the technology does for the client, not specs.

**Casing.** Sentence case in body. UI labels, eyebrows, button text are UPPERCASE with 0.06em tracking. Headlines mixed case — never ALL CAPS for display.

**Person.** Client = **you**. Fusion = **we**. First-person plural, never third-person.

**Rhythm.** Short declarative sentences. Occasional one-word italic emphasis inside a headline (single word, Fusion Red, Noto Serif italic).

**Audience splits (per guide):**
- **Residential** — quality of life · performance · simplicity · peace of mind. Lived-in, warm.
- **Commercial** — true partnership · design consideration · value addition · process expertise. Tighter, more precise.

**Do not use.** Tech-brochure vocabulary: _seamless, effortless, cutting-edge, next-generation, proprietary, ecosystem._ No emoji.

**In-voice examples:**
- Headline: "Technology that *disappears* into the architecture."
- Body: "Thoughtfully planned, custom built, and integrated to work in harmony with your space."
- CTA: START A CONVERSATION.
- Eyebrow: HOME THEATER · LIGHTING · CONTROL

---

## Color (per brand guide p.23, 25)

### Primary palette
Used across logos, marketing, stationery, packaging, and core brand materials.
- **Black** `#000000` — RGB 0,0,0 · CMYK 0,0,0,100 · PMS Black 3 C / Black 6 U
- **Dark Gray** `#414042` — RGB 65,64,66 · CMYK 68,62,58,46 · PMS Cool Gray 11 C / 433 U
- **Cool Gray** `#939598` — RGB 147,149,152 · CMYK 45,36,35,1 · PMS Cool Gray 8 C / Cool Gray 9 U
- **Light Gray** `#D1D3D4` — RGB 209,211,212 · CMYK 17,12,12,0 · PMS Cool Gray 2 C / Cool Gray 2 U
- **Fusion Red** `#C1272D` — RGB 193,39,45 · CMYK 17,98,93,7 · PMS 200 C / 3517 U

### Secondary palette
Strategic complement — social media, e-newsletters, internal documents, accents.
- **Navy** `#2A4562` · PMS 2378 C / 295 U
- **Light Blue** `#CEE2FF` · PMS 2707 C / 2707 U
- **Green** `#457A3E` · PMS 7741 C / 362 U
- **Gold** `#C5A757` · PMS 4019 C / 4020 U

### Color rules
- **Avoid heavy use of black** (per guide p.37 — "keep the overall look bright and approachable"). Dark surfaces use Dark Gray `#414042`. Pure black is reserved for text and the FUSION wordmark.
- Backgrounds are overwhelmingly white or near-white (`#FFFFFF`, wash `#F4F4F5`).
- Use Pantone whenever possible for print. RGB/HEX for web.

---

## Typography (per brand guide p.28–30)

The brand guide assigns four type roles. Helvetica is **logo only** — it does not appear in marketing copy.

| Role                  | Font                   | Weight  | Tracking      |
|-----------------------|------------------------|---------|---------------|
| Logo lockup           | Helvetica              | —       | —             |
| Headline              | **Mona Sans Bold**     | 700     | 25/1000em     |
| Subheadline + Quote   | **Noto Serif Regular** | 400     | 25/1000em     |
| Paragraph / body      | **League Spartan Regular** | 400 | 10/1000em     |

### Pairing rules
- Mona Sans Bold anchors the headline — modern, confident.
- League Spartan Regular sets all paragraph copy — clean and balanced.
- Noto Serif (regular + italic) handles subheadings and pull-quotes — adds elegance and contrast.
- One display headline per view. Italic accent inside an H1 = Noto Serif italic in Fusion Red, single word only.

### Web scale
H1 72 / H2 48 / H3 36 / Subhead 24 / Body 18 / UI 14 / Meta 12. Body line-height 1.55, headlines 1.05–1.15.

---

## Logo + brand marks

Per guide:
- **Primary logo** = stationery, website header, marketing materials. Use whenever possible.
- **Primary mark (F icon)** = favicons, social avatars. Standard sizes 100px / 400px.
- **Secondary mark** = small spaces / merchandise where the primary mark isn't legible. Limited use.
- **Exclusion zone** on all four sides = X (the cap-height of the "F"). Built into supplied logo files.
- **Minimum size:** 1" print, 150–200px digital. Scales up freely as long as proportions and clear-space hold.

**Logo misuse — never:**
1. Rotate the logo. 2. Distort or warp. 3. Recolor. 4. Add effects. 5. Display with limited legibility. 6. Display as outline.

**File types:** EPS / SVG for print + scalable; JPG for web (no transparency); PNG for web with transparency.

**Files in `assets/`:**
- `Fusion-Logo.svg` — primary lockup, full color.
- `Fusion-Logo-medgray.svg` — single-color (medium gray) variant.
- `Fusion-Logo-white.svg` — reverse lockup for dark surfaces.
- `F-Icon-red.svg` / `F-Icon-black.svg` / `F-Icon-white.svg` — circular F mark.

---

## Iconography (per brand guide p.32–33)

Thin, clean **outline-style** icons that align with the brand's modern, tech-forward aesthetic. Categories used in brand materials: Contact · Services · Audio + Video · Residential · Commercial · Industry expertise · Leadership.

Fusion's in-house icon set ships in `assets/icons/` (100 SVGs, recolored to `currentColor` for CSS-driven theming).

**Rules:** stroke 1.75px @ 24px · round caps and joins · `currentColor` · scale 16 / 20 / 24 / 32 / 48.

---

## Visual style (per brand guide p.35–39)

### Photography
- **Residential** — wide frames showcasing multiple AV/lighting/shading solutions working together in a comfortable, lived-in space. Light, airy, warm and inviting.
- **Commercial** — tighter compositions, the featured solution as focal point. Conveys precision, sophistication, reliability.

### Advertising
- **Generous white space.** Bright, lighter feel; brand message and visuals stand out.
- **Avoid heavy use of black.**
- Photography reflects light-and-airy style with warmth.

### Promotional
- Shirts/polos use core primary colors; secondary palette (navy, green) optional for variety. Subtle patterns only — embroidered logo must remain clear.
- Water bottles + hats can use neutral secondary tones; etched/engraved logo for high-end finish.

### Spacing + layout
- Generous whitespace is a brand rule. Section vertical padding defaults to `var(--space-2xl)` (128px) on desktop.
- 12-col grid, 1200px max container.
- Body copy capped at ~68ch for readability.

### Backgrounds + imagery
- Photographic, not illustrated. No gradients as backgrounds. No AI-looking washes. No film filters or grain.

### Dividers
- The **Fusion Red divider** is a brand signature: 64×3px, `#C1272D`. Anchors a section above eyebrows/H2s.
- Hairlines use `var(--border)` (`#D1D3D4`), never black.

### Corner radius
- `--radius-sm: 4px` (buttons, inputs, chips) · `--radius-md: 8px` (cards) · `--radius-lg: 16px` (imagery, large panels) · `--radius-full: 999px` (avatars, F-icon contexts only).

### Shadows
Soft, three levels: `--shadow-sm` (subtle cards) · `--shadow-md` (default card hover, hero image) · `--shadow-lg` (modals). Never colored, never inner shadows.

### Hover + press
- **Primary red CTA** — hover darkens to `#A31F24`; press translates 1px down.
- **Secondary dark-gray** — hover to pure black.
- **Outline** — hover fills with Light Gray.
- **Links** — at rest no underline; hover draws 1px Fusion Red underline.
- **Cards** — hover raises `sm → md` over 200ms.
- All transitions: `cubic-bezier(0.2, 0.8, 0.2, 1)`, 120–200ms.

### Motion
Restrained — fades, ease-out only. No bounces, no parallax, no scroll-linked theatrics. Reduced-motion users get fades.

### Transparency + blur
Effectively unused. The brand reads as **physical and architectural**, not glassy/digital. Sticky header may use `rgba(255,255,255,0.96)` — no blur.

---

## UI kits

- `ui_kits/website/` — **Fusion marketing website** click-through prototype: Home / Residential / Commercial / Contact.

---

## Notes + caveats

- Fonts are **self-hosted variable fonts** in `fonts/` (Mona Sans, League Spartan, Noto Serif — plus italic VFs). No external Google Fonts dependency.
- The `colors_and_type.css` file is cache-busted via `?v=20260506a` — bump the version when you edit it to force re-fetch in preview cards.
- Icons are Fusion's in-house set in `assets/icons/`.
- No sample photography was provided. UI kit renders warm-gray placeholder tiles with image-description labels.
- Brand contact for source assets: **Hays Bacon, hays@fusionaudiovideo.com**.

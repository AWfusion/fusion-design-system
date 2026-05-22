# Fusion Audio + Video — Design System Bundle

This folder is the canonical, portable copy of the Fusion design system. Drop the entire `fusion-design-system/` folder (or the contents of it) into any new Open Design project that needs to be on-brand — slide decks, proposals, one-pagers, landing pages, social posts.

## What's in here

```
fusion-design-system/
├── HOW-TO-USE.md             ← you are here
├── SKILL.md                  ← entry point — defines the brand skill
├── README.md                 ← human-readable overview of the system
├── colors_and_type.css       ← single stylesheet with every brand token
├── docs/
│   ├── Fusion-Brand-Guidelines.pdf   ← visual rules (logo, color, type, icons, layout)
│   └── Fusion-Brand-Messaging.pdf    ← voice, tone, vocabulary, audience pillars
├── fonts/                    ← self-hosted variable fonts (League Spartan, Mona Sans, Noto Serif)
│   └── brand-fonts.css       ← @font-face declarations
├── assets/                   ← logos + F-marks (6 color variants each) + 99 brand icons
│   ├── Fusion-Logo.svg               (black + red)
│   ├── Fusion-Logo-white.svg         (reverse)
│   ├── Fusion-Logo-medgray.svg       (1-color gray)
│   ├── F-Icon-*.svg                  (6 secondary-mark variants)
│   └── icons/                        (audio, video, contact, residential, commercial, service)
├── preview/                  ← rendered preview cards for every system layer
└── ui_kits/website/          ← click-through reference site applying the system
```

## How to use it in a new project

### Option A — Register as a design system (preferred)

If your Open Design install supports "Use as design system" on this project (look in the project's settings menu), enable it. Then when you create a new project, pick **Fusion Audio + Video** from the design system list. The agent will load `SKILL.md`, the tokens, and the assets automatically.

### Option B — Manual upload (universal fallback)

1. Create a new project in Open Design (Deck / Presentation, or whatever you need).
2. Upload the entire contents of this `fusion-design-system/` folder into the new project.
3. In your first message to the agent, say something like:

   > "Use the attached Fusion design system. SKILL.md, colors_and_type.css, the brand guide PDF, and the messaging guide PDF are the source of truth for everything visual and verbal."

The agent will read `SKILL.md` first, then pull tokens / fonts / assets / voice rules as needed.

## What the agent will (and won't) do automatically

**Will:**
- Use Fusion Red `#C1272D` as the accent, Fusion Gray `#939598` + Black for typography
- Pull headlines from Mona Sans and body from League Spartan (Noto Serif for editorial pull-quotes)
- Respect logo minimum sizes (150 px digital), F-Icon minimum (100 px), and reverse rules
- Use the brand's icon library from `assets/icons/`
- Avoid messaging-guide blocklist words ("seamless," "cutting-edge," "best-in-class," etc.)
- Lead with messaging-guide tone pillars (partnership / design consideration / value / process for B2B; quality of life / performance / simplicity / peace of mind for B2C)

**Won't (without you asking):**
- Invent new colors, fonts, or mark variants
- Use the F-Icon below 100 px
- Use the logo below 150 px digital
- Recolor logos outside the six approved variants

## Source of truth, in priority order

1. `docs/Fusion-Brand-Guidelines.pdf` — visual rules
2. `docs/Fusion-Brand-Messaging.pdf` — voice and tone
3. `SKILL.md` — agent-readable summary
4. `colors_and_type.css` — implementation tokens
5. `preview/*.html` — rendered examples

If two sources disagree, the PDF wins; the tokens and previews should be corrected to match.

## Updating this bundle

When the brand guide or messaging guide is revised:
1. Replace the PDF in `docs/`
2. Update the relevant section of `SKILL.md`
3. Update the relevant tokens in `colors_and_type.css`
4. Update the matching preview card in `preview/`
5. Re-zip and re-distribute

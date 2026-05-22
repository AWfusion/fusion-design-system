# Fusion Audio + Video — Website UI Kit

Pixel-faithful recreation of the Fusion marketing site, based on the upload-bundle components (`Button.tsx`, `Hero.tsx`, `Section.tsx`) and the tokens + type rules in `colors_and_type.css`.

## Files
- `index.html` — click-through demo. Four routes: **Home / Residential / Commercial / Contact.** Use the top nav.
- `components.jsx` — shared components (`SiteHeader`, `SiteFooter`, `Button`, `Hero`, `Section`, `ServiceCard`, `ProjectCard`, `Eyebrow`, `Divider`, `ContactCTA`).
- `pages.jsx` — page compositions (`HomePage`, `ResidentialPage`, `CommercialPage`, `ContactPage`).

## Visual notes
- No photography was provided. Imagery slots render a warm gray placeholder with an eyebrow label; swap in real photos when available.
- Icons are inline Lucide-style SVGs (thin outline, 1.75px). Substitute with Fusion's in-house set when delivered.

## Caveats
- The 2026 fusionaudiovideo.com rebuild was referenced in source docs but not attached as code or screenshots. This kit matches the tokens, type system, and component contracts defined in the upload bundle. Expect to tighten proportions against the live site when it's available.

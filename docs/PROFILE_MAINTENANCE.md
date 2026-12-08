# GitHub Profile Maintenance Guide

## Repository Structure

```text
donam1209/
├── README.md
├── assets/
│   ├── branding/
│   │   ├── hero-dark.svg
│   │   ├── hero-light.svg
│   │   └── brand-mark.svg
│   └── diagrams/
│       ├── architecture-dark.svg
│       └── architecture-light.svg
└── docs/
    ├── BRAND_GUIDELINES.md
    └── PROFILE_MAINTENANCE.md
```

## Updating Content

1. **Adding New Public Projects:** When an engineering tool or research repository is ready for public release, add it to the **Selected Engineering Initiatives** table in `README.md` with an accurate status label and link, then pin it on the GitHub profile (up to 6 pinned repositories).
2. **Adding Verified Links:** Update the **Professional Activity & Contact** section and GitHub Profile Settings once a personal portfolio domain or LinkedIn profile is published.
3. **Editing SVG Assets:**
   - Keep all SVGs self-contained (no `<script>` tags, no external `<image>` URLs, no `@import` font rules).
   - Always maintain paired `-dark.svg` and `-light.svg` variants and reference them via `<picture>` with `prefers-color-scheme` media queries.
   - Include `@media (prefers-reduced-motion: reduce)` in animated SVGs for accessibility.

## Security & Confidentiality Checklist

Before committing any update to this public profile repository, verify that **none** of the following appear in Markdown, SVG, or documentation files:

- API keys, tokens, passwords, or `.env` values.
- Internal LAN IP addresses, PLC network configurations, or server hostnames.
- Employer names, customer identities, project codes, or proprietary schematics.
- Names, source code, or internal architecture details copied from private repositories.
- Unverified third-party links or fabricated metrics.

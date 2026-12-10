# Sparkly Piggy Bank

This repository is the working source import of the existing Sparkly Piggy Bank app.

## Imported application files
- `index.html` — current app interface and interaction logic, copied from the existing S3 deployment source.
- `manifest.webmanifest` — installable web app manifest.
- `sw.js` — service worker registration/cache behavior.

## Project guardrails
- Preserve the five approved characters: Original Sparkly Piggy, Auggy Skies (Air), Pearly Drop (Water), Lily Poppy (Earth), and Sapphires (Fire).
- Preserve approved original artwork and accessory files. Do not redraw or replace them with generated substitutes.
- Keep each elemental accessory assigned to its own character.
- Accessory fit must be calibrated against the piggy body with responsive anchors and correct layering; do not use floating screen overlays or restore legacy drag-position overrides.
- Keep the free/original piggy as the initial and return state.
- Do not change Stripe/account/subscription behavior or deploy to production without explicit approval.
- Never commit credentials, API keys, tokens, or environment secrets.

## Current import status
The app source and PWA support files are imported. Approved character, background, and accessory image assets are being added as a separate asset import so the code and binary artwork remain traceable.

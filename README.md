# Dex — website

Single-file site for the **Dex** Discord bot. No build step, no dependencies, no CDN —
everything (fonts stack, icons, animations, 157 command mockups, avatar and banner) is
embedded in `index.html`.

## What's in it

| | |
|---|---|
| Landing | Hero with the banner, animated ticker, 12 feature cards, **8 animated command demos**, 3-step setup, free/premium comparison, FAQ |
| Commands | All **417** commands with search and 35 category filters |
| Dashboard | Design mockup — not connected to a bot |

## Details

- **Theme**: burgundy + gold, matching the bot's avatar and banner. Light/dark toggle, remembered per browser.
- **Motion**: scroll reveals, count-up stats, banner parallax, card tilt, magnetic buttons, cursor spotlight, shimmering headline. All of it respects `prefers-reduced-motion`.
- **Counts**: 417 commands across 35 categories, 41 modules, 99 slash commands.
- **Demos**: 8 GIFs (typing → bot typing → reply), ~113 KB total, shown on the landing page and on their own command cards.
- **Size**: ~1.5 MB, mostly the 157 command mockups and the GIFs.
- **Links**: the invite and the support server (https://discord.gg/wRuENsqzaF) are both live.
- **Placeholder**: only the "Top servers" table waits on a real stats endpoint.

## Hosting

This repo is **Dex-web**. To publish it, enable GitHub Pages
(Settings → Pages → Deploy from branch → `main` / root), which serves it at:

    https://shadow99-web.github.io/Dex-web/

Or drag `index.html` onto Netlify or Cloudflare Pages — it is one file, no build step.

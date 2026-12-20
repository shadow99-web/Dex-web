# Dex — website

Single-file site for the **Dex** Discord bot. No build step, no dependencies, no CDN —
everything (fonts stack, icons, animations, 157 command mockups, avatar and banner) is
embedded in `index.html`.

## What's in it

| | |
|---|---|
| Landing | Hero with the banner, animated ticker, 12 feature cards, 3-step setup, free/premium comparison, FAQ |
| Commands | All 374 commands with search and 34 category filters |
| Dashboard | Design mockup — not connected to a bot |

## Details

- **Theme**: burgundy + gold, matching the bot's avatar and banner. Light/dark toggle, remembered per browser.
- **Motion**: scroll reveals, count-up stats, banner parallax, card tilt, magnetic buttons, cursor spotlight, shimmering headline. All of it respects `prefers-reduced-motion`.
- **Size**: ~1.35 MB, mostly the 157 command mockups.
- **Placeholders**: the support-server link and the "Top servers" table both wait on real data.

## Hosting

Drag `index.html` onto Netlify or Cloudflare Pages, or enable GitHub Pages for this repo
(Settings → Pages → Deploy from branch → `main` / root).

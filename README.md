# Dex — website

Single-file site for the **Dex** Discord bot. No build step, no dependencies, no CDN —
everything (fonts stack, icons, animations, 157 command mockups, avatar and banner) is
embedded in `index.html`.

## What's in it

| | |
|---|---|
| Landing | Hero with the banner, animated ticker, 12 feature cards, **8 animated command demos**, 3-step setup, free/premium comparison, FAQ |
| Commands | All **509** commands with search and 36 category filters |
| Dashboard | Design mockup — not connected to a bot |

## Details

- **Theme**: burgundy + gold, matching the bot's avatar and banner. Light/dark sun-moon switch, remembered per browser.
- **Motion**: the headline splits into words at load and each one rises out of its own mask, out of focus and in (a blur-to-focus stagger); scroll reveals, count-up stats, banner parallax, card tilt, magnetic buttons, a pointer spotlight and a turning gold edge on each card, a copy that confirms itself on the badge, a search box with a clear button and a `/` shortcut, and a back-to-top button, shimmering headline. All of it respects `prefers-reduced-motion`.
- **Ripple & bloom**: every keystroke in the commands search box sends a ring out from the pointer (or the centre); the *Add to Discord* button blooms on hover and throws ten gold sparks from the click point. Both are plain DOM + CSS keyframes, and both switch off under `prefers-reduced-motion`.
- **Glass**: the feature cards are frosted glass — a specular sheen, a hairline edge, and a backdrop blur so the fluid canvas shows through them; tokens (`--glass-*`) are defined per theme, so light mode gets its own.
- **Counts**: 509 commands across 36 categories, 61 modules, 99 slash commands.
- **Art**: the banner and the avatar are the bot's own animations, converted to animated WebP
  (480×270 banner, 96px avatar) — 8.4 MB of GIF became 794 KB + 75 KB.
- **Icons**: the 12 feature icons are 3dicons.co renders (CC0) in `assets/icons/`, 128px WebP, ~4 KB each.
- **Demos**: 8 GIFs (typing → bot typing → reply), ~113 KB total, shown on the landing page and on their own command cards.
- **Size**: ~1.5 MB, mostly the 157 command mockups and the GIFs.
- **Links**: the invite and the support server (https://discord.gg/wRuENsqzaF) are both live.
- **Placeholder**: only the "Top servers" table waits on a real stats endpoint.

## Hosting

This repo is **Dex-web**. To publish it, enable GitHub Pages
(Settings → Pages → Deploy from branch → `main` / root), which serves it at:

    https://shadow99-web.github.io/Dex-web/

Or drag `index.html` onto Netlify or Cloudflare Pages — it is one file, no build step.

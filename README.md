# Blast Mo — Photo to 3D Atmosphere

**Blast a photo into a 3D atmosphere.** Upload a picture and watch it split into floating depth layers — fog, drifting light, a glow behind the brightest spot — and slowly breathe as you drag around it. No API keys, no uploads, no AI: the depth is guessed from the photo itself, right in your browser.

Blast Mo is OpenX Project 47, inspired by [neilsonnn/image-blaster](https://github.com/neilsonnn/image-blaster) (MIT) — one photo in, a 3D environment out. The original needs Claude Code plus paid World Labs and FAL keys and a terminal. Blast Mo is the pocket version: the same idea, rebuilt as a single self-contained web page that runs entirely client-side.

**Live demo:** https://openx-mo.vercel.app/blast-mo/

![Blast Mo](screenshot.png)

## What it does

- **Upload or demo** — Drop your own photo onto the stage (or use the file picker), or play with the built-in demo scene: a procedural sunset over mountains, drawn on a canvas in-browser — zero external images.
- **Depth layers** — The photo is sliced into depth planes by a documented heuristic: nearer = darker and lower in the frame, farther = brighter and higher (`depth = 0.55·(1 − luminance) + 0.45·(y / height)`). Each band becomes a plane at its own depth, so dragging the camera produces real parallax. Layers are dilated 2px so smooth gradients (sun glow, horizon) don't split into crescent gaps.
- **Atmosphere** — Exponential fog, 600 drifting dust/light particles, a soft radial glow sprite blooming over the brightest part of your photo, and a CSS vignette + colour grade over the top.
- **Moods** — Day, Dusk, Night change fog, light, particles and glow colours at once. Neon (magenta/cyan) is Pro.
- **Gentle camera** — Drag to look around; when you stop, the camera eases into a slow ±0.35 rad sway. It never spins a full circle — a flat layered photo viewed edge-on disappears, so the sway keeps the picture in view.
- **Ambient sound** — A WebAudio drone (two detuned sine oscillators + filtered noise, breathing through a slow LFO). Off by default; starts only when you tap it.
- **Export** — Snapshot the current view to PNG (1024px free, 2048px Pro).
- **Persists** — Mood, layers, orbit and sound preference live in localStorage (`blastmo-v1`); a small uploaded photo (< 800 KB) is remembered too. Your photo never leaves the browser.

## Free vs Pro

| | Free | OpenX Pro |
|---|---|---|
| Moods | Day, Dusk, Night | + Neon |
| Depth layers | 3–5 | 6–8 |
| PNG export | 1024px | 2048px |
| Scene save / load (JSON) | — | Yes |

Pro keys are validated against the OpenX license endpoint (`https://openx-mo.vercel.app/api/pro/validate`); the key is stored per-device and revalidated on load (offline grace keeps Pro until a check succeeds). Checkout is Paddle (Monthly US$9.99 / Yearly US$88 / Lifetime US$166).

## Run it

Open `index.html` in any modern browser — no build step, no backend. The only external requests are Google Fonts, the Paddle checkout script and the Three.js CDN.

## How it was built

Single self-contained `index.html`, Three.js 0.160.0 via CDN importmap. Depth is a per-pixel luminance + vertical-gradient heuristic over a ≤ 640px working copy of the image; each depth band is drawn to its own canvas and textured onto a plane (`alphaTest` cut-outs, `depthWrite` on so nearer layers occlude farther ones). Fog is `FogExp2`; the glow is an additive sprite placed at the brightest-pixel centroid just in front of the nearest layer (behind the layers it would be occluded by the opaque sky and never show). The demo sunset is painted with canvas 2D gradients, ridges and birds.

## Credits

Inspired by [image-blaster](https://github.com/neilsonnn/image-blaster) by Neilson Koerner-Safrata (MIT) — the image-to-world idea, re-imagined as a free, keyless, client-side toy. Blast Mo shares no code with it.

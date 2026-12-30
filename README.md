# Three.js Portfolio — Nitesh Yadav

Interactive Three.js experiments by **Nitesh Yadav** ([@Niteshydv8](https://github.com/Niteshydv8)).
Every piece is a single self-contained HTML file (Three.js loaded from CDN) — no build step.

## Pieces

| Piece | File | What it is |
|---|---|---|
| 🌙 Night-Garden Portfolio | [`portfolio.html`](portfolio.html) | My full portfolio inside a glowing Three.js night garden — roses, moon, dotted hearts, fireflies, lanterns and a stone path; the camera travels through the garden as you scroll. Reel pieces are built in as live previews. Inspired by Bruno Simon, @madeitat2am, @toha.did and @arpita_techai. |
| 🌸 I Love You Flower | [`flower.html`](flower.html) | A blooming rose made of exactly **22,000** tiny "I love you" texts in **120 languages** (incl. Nepali, Hindi, Maithili), with stem, leaves, a scrolling language code window, Bloom / Scatter / Read-words modes, and a 2D fallback for weak devices. |
| ✨ NITESH Particles | [`name-particles.html`](name-particles.html) | "NITESH" formed by thousands of glowing particles. Mouse/touch repels them; they spring back and reform. |
| ❤️ Particle Heart | [`heart.html`](heart.html) | A beating 3D particle heart with a soft halo. Drag to rotate (with inertia). |
| 🌍 Particle Globe | [`globe.html`](globe.html) | A rotating particle Earth with city markers, glowing connection arcs and travelling pulses. Drag to rotate. |
| 🌌 Spiral Galaxy | [`galaxy.html`](galaxy.html) | Tens of thousands of stars in three spiral arms, warm core fading to pink and blue edges, over a starfield. Drag to rotate. |
| 🧬 DNA Helix | [`dna.html`](dna.html) | A glowing teal-and-pink double helix with rungs and floating dust. Drag to rotate. |
| 🌊 Particle Wave | [`wave.html`](wave.html) | An ocean grid of light particles with layered sine waves; mouse/touch sends expanding ripples. |
| 🪐 Saturn | [`saturn.html`](saturn.html) | A banded golden planet (procedural canvas texture) wrapped in particle rings with a Cassini gap. Drag to rotate. |
| 🌀 Torus Knot | [`torus.html`](torus.html) | A metallic torus knot with wireframe shell that morphs and pulses under violet/cyan lights, orbiting sparks. Drag to rotate. |
| 🎆 Fireworks | [`fireworks.html`](fireworks.html) | Click/tap to launch particle firework bursts with gravity and drag over a starry sky; auto-launches too. |
| 🌹 Night Garden | [`garden.html`](garden.html) | A glowing rose field (pink/red/white/blue) under a full moon and stars, dotted pink hearts floating up, sparkling cursive “for you” particle text, fireflies and drag parallax. Inspired by [@arpita_techai](https://www.instagram.com/arpita_techai/). |
| 🏠 Landing | [`index.html`](index.html) | Portfolio home page — editorial index of all pieces, hero rose modelled and rendered in Blender (Cycles), embedded in the page. |

## How to run

Just open `index.html` in a browser — or serve the folder for the smoothest experience:

```bash
# any static server works, e.g.
npx serve .
# or
python3 -m http.server 8000
```

Then visit `http://localhost:8000`. Works on mobile too; each piece adapts particle counts and resolution for small/weak devices.

## Tech

- [Three.js](https://threejs.org) (CDN, r128) — WebGL points, additive blending, custom spring/repel physics
- Vanilla HTML/CSS/JS — no framework, no bundler
- Canvas-sampled text geometry for the particle name; parametric heart surface; Fibonacci-sphere globe

## Credits

Created by **Nitesh Yadav** — GitHub: [Niteshydv8](https://github.com/Niteshydv8)

## License

MIT © 2026 Nitesh Yadav — see [LICENSE](LICENSE).

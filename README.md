# ✨ The Eras Archive

**Every era. Every story.**

A cinematic, scroll-driven journey through every Taylor Swift studio album in release order, from the 2006 debut to *The Life of a Showgirl* (2025) and its expanded edition, *The Encore* (2026).

Scrolling feels like walking through a concert. Each album is its own colour-coded world, and the whole page re-colours itself smoothly as you cross from one era to the next.

> An unofficial, non-commercial fan project. See the [disclaimer](#disclaimer).

---

## Highlights

- **One world per era.** Each section has its own palette, background scenery, particle "weather" and an original abstract emblem drawn in SVG.
- **Colour that flows.** GSAP tweens the CSS custom properties `--bg`, `--bg2`, `--accent` and `--text`, so the page blends between albums instead of jumping.
- **Era dial.** A fixed side dial shows all 12 albums as glowing dots, plus a star for The Encore. Click any dot to fly to that era.
- **Special moments:**
  - **Opening night:** a dark stage, a single spotlight that follows your cursor, and a title that writes itself.
  - **Speak Now:** velvet curtains part as you scroll in.
  - **reputation:** the screen glitches into darkness, then slowly reveals silver.
  - **folklore → evermore:** the colour drains to monochrome and the fog thickens as you walk into the woods.
  - **Midnights:** a pinned clock counts 11:59 → 12:00 with your scroll, then the sky fills with stars.
  - **The Life of a Showgirl:** a pinned spotlight sequence that ends in a confetti explosion.
  - **The Encore:** a curtain call with a final spotlight, confetti and four glowing "new song" stars.
- **Taylor's Version badges** on Fearless, Speak Now, Red and 1989.
- **Details:** split-text title reveals, song-title pills, 3D tilt cards with an accent glow, film grain, soft bloom, frosted glass, a sparkle cursor trail and an optional ambient soundtrack.

## The eras

| # | Album | Year | Mood | Effect |
|---|-------|------|------|--------|
| 01 | Taylor Swift | 2006 | Teal & soft green, country-road warmth | Fireflies |
| 02 | Fearless | 2008 | Gold & champagne, fairytale glow | Gold dust |
| 03 | Speak Now | 2010 | Deep purple & violet, theatre curtains | Sparkles |
| 04 | Red | 2012 | Crimson & burgundy, autumn | Falling leaves |
| 05 | 1989 | 2014 | Sky blue & white, city skyline | Seagulls |
| 06 | reputation | 2017 | Black, silver & green, newsprint | Glitch & static |
| 07 | Lover | 2019 | Pastel pink, lilac & baby blue | Hearts & butterflies |
| 08 | folklore | 2020 | Grey, black & white, misty forest | Fog |
| 09 | evermore | 2020 | Rust & burnt orange, winter woods | Snow |
| 10 | Midnights | 2022 | Navy, indigo & lavender | Stars |
| 11 | The Tortured Poets Department | 2024 | Cream, sepia & charcoal, typewriter | Ink & letters |
| 12 | The Life of a Showgirl | 2025 | Orange, mint & glitter, stage lights | Confetti |
| ★ | The Encore | 2026 | Curtain call | Confetti & sparkles |

## Tech

Everything lives in a single, self-contained `index.html`: HTML, CSS and JavaScript, with no build step.

| Library | Used for |
|---------|----------|
| [GSAP 3](https://gsap.com/) + ScrollTrigger | All scroll animation, pinned scenes and CSS-variable colour tweens |
| [Lenis](https://lenis.darkroom.engineering/) | Smooth scrolling, synced with ScrollTrigger on GSAP's ticker |
| [Three.js](https://threejs.org/) | A soft bokeh field of glowing points tinted by the current era |
| Canvas 2D | Era-specific particles and the cursor sparkle trail |
| Web Audio API | Generated ambient tones (no audio files) |

The libraries load from the jsDelivr CDN. Fonts are Playfair Display, Cormorant Garamond, Caveat, Inter and Special Elite from Google Fonts.

## Run it locally

Clone the repo and open `index.html` in a modern browser. An internet connection is needed for the CDN libraries and fonts.

```bash
git clone https://github.com/maitreemistry/the-eras-archive.git
cd the-eras-archive
```

If your browser is strict about local files, serve the folder instead:

```bash
python -m http.server 5178
```

Then visit <http://localhost:5178>.

## Deploy to GitHub Pages

1. Open the repo's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch `main` and folder `/ (root)`, then save.

After a minute or two the site is live at `https://maitreemistry.github.io/the-eras-archive/`.

## Customise

All album content is stored in the `ALBUMS` array near the top of the script. Each entry looks like this:

```js
{
  id: 'red', title: 'Red', year: 2012, released: 'Oct 2012',
  colors: { bg: '#2a0508', bg2: '#721220', accent: '#ff5a4e', text: '#ffecea' },
  moodLine: 'Autumn in full colour: …',
  songs: ['All Too Well', 'State of Grace', 'I Knew You Were Trouble'],
  effectType: 'leaves',        // particle weather for this era
  taylorsVersion: 2021,        // or null
  note: 'all the colours of fall', motif: 'falling leaves',
  chord: [220.00, 261.63, 329.63]  // ambient sound chord (Hz)
}
```

The sections, dial dots and timeline ruler are all generated from this array. Each era's emblem lives in `EMBLEMS` and its background scenery in `DECO`. To name the four Encore songs, edit the labels generated for `.enc-stars`.

## Performance & accessibility

- Animation uses transforms and opacity wherever possible, and everything runs on a single shared animation loop.
- Particle counts are capped, and the WebGL pixel ratio is capped at 2.
- **On mobile:** a single-column layout, fewer particles, no hover tilt and no custom cursor.
- **With `prefers-reduced-motion`:** no smooth scrolling, no particles or autoplaying motion, and instant colour changes.
- If the libraries fail to load, the page falls back to a fully readable static archive.
- Semantic headings, labelled controls and keyboard-focusable navigation.

## Disclaimer

The Eras Archive is an unofficial, non-commercial fan project. It is not affiliated with, authorised or endorsed by Taylor Swift, her management or any record label.

No album artwork, photographs, logos or lyrics are used. Song titles appear for reference only, the mood lines are original writing, and every visual is original abstract art made with code.

---

<p align="center"><em>made with GSAP, Lenis, Three.js &amp; a lot of glitter</em></p>

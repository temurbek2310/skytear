# Sky Tear

A landing page with a sky you can rip open. Move your cursor and the clouds tear like paper, showing an oil painting behind them. Then the holes heal.

**[Open the live site](https://skytear.vercel.app)**

[![A cloudy sky torn open like paper, with a painted eye and hand behind it](docs/hero.jpg)](https://skytear.vercel.app)

The page is a design concept for Halden, a made-up CRM for sales teams. The company, its customers and its numbers are fictional.

## Try this

- **Move across the sky** to tear it. Click to leave a bigger mark, or drag with a finger on a phone.
- **Scroll to the last banner**, where the same effect splits day from night.
- **Open the feature tabs.** They change on their own, pause when you hover and stop when you choose one.

| Features | Day into night |
|---|---|
| ![Feature tabs beside a statue collage and a weekly chart](docs/features.jpg) | ![A daytime sky torn along a slanted edge into a starry night](docs/night.jpg) |

## How it works

Everything is in one file, [`index.html`](index.html). It has no framework, no build step and no JavaScript libraries.

The torn paper is a WebGL fragment shader written for this page:

1. **Shape.** The opening, the cursor and up to 18 recent tears are distance fields, blended so that nearby holes join smoothly.
2. **Edge.** Three layers of noise make the outline ragged. A thin off-white band adds the paper fibres.
3. **Depth.** A lifted lip, an inner shadow and opposite movement between layers separate the sky from the painting.
4. **Healing.** Each tear has a start time, so it closes by itself.

The day and night banner uses the same shader with a slanted split instead of a hole.

### Performance and access

- Each canvas is drawn only while it is on screen, at no more than 1.5× pixel density.
- Motion is reduced for visitors who ask their device for less of it.
- Browsers without WebGL get a still image.
- The layout adapts at 860 px and 480 px.

<img src="docs/phone.jpg" alt="The page on a phone" width="260">

## Run it on your computer

You need [Node.js](https://nodejs.org).

```bash
git clone https://github.com/temurbek2310/skytear.git
cd skytear
npx serve .
```

Open the address it prints. Use a local server instead of double-clicking the file, because WebGL needs the pictures to load over HTTP. You also need to be online: the pictures and fonts load from the web.

## Make it yours

| To change | Look in `index.html` for |
|---|---|
| Colours and fonts | The variables in `:root`, at the top of the styles |
| The tear effect | `FRAG_SRC`, the fragment shader |
| Text and sections | The `hero`, `intro`, `features` and `night-band` sections |

## Built with

HTML, CSS, JavaScript and WebGL. Fonts are [Inter Tight](https://fonts.google.com/specimen/Inter+Tight) and [Newsreader](https://fonts.google.com/specimen/Newsreader).

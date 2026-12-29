# OpenMotion · Motion design playground

Browse 120+ templates and explore eight live CSS animations in a single HTML file. Built by and for the [WhatTheWeb](https://whattheweb.co.in/) community.

**Try it locally** · [Download the ZIP](https://github.com/vinita-byte/openmotion/archive/HEAD.zip), unzip it and open `index.html` in your browser. Enter “Make every word move” and click **Create** to watch the words spring into place. The preview uses a simulated generator, so you can try it without an API key.

[Read the source](index.html) · [More creative coding projects](https://github.com/vinita-byte)

## What's inside

- **Prompt-to-motion UI** — prompt box, model picker, and a generation flow with a simulated preview (animates your prompt word-by-word with spring easing)
- **120+ template gallery** — live search + category filters (Text, Graphics, Logos, Social, Charts, Money, App, UI, Launch)
- **8 live animation cards** — hand-written CSS keyframes, no libraries: pixel text, photobooth drop, spinning vinyl, year flip, chart draw, terminal typing, toggle, trend line
- **Fully responsive** — desktop, tablet, and mobile layouts

## Run it

Open `index.html` in a browser. That's it.

Prefer a server?

```sh
python3 -m http.server 8912 --directory .
```

## Deploy it

It's a static site — deploy anywhere:

- **Vercel:** import the repo at [vercel.com/new](https://vercel.com/new) (no config needed), or `npx vercel --prod`
- **Netlify / GitHub Pages:** point them at the repo root

## Make the AI real

The Create button ships with a **simulated** generator. To wire a real model,
edit the clearly marked `generate()` function in `index.html` and call your
favorite API (Anthropic, your own server, anything that returns motion code).

## Add templates

- **Poster card:** append one line to the `T` array in `index.html`
- **Live card:** copy any `.card` block with a `lv-*` class and write your own keyframes

## Credits

- UI layout inspired by [swishy.ai](https://www.swishy.ai) — rebuilt from scratch in vanilla HTML/CSS/JS. Not affiliated with or endorsed by Swishy.
- Initial scaffold created with the Website Cloner Skill v2.0 by [Sami Bajwa](https://samioutic.com).

## License

[MIT](LICENSE) — free forever. Fork it, remix it, ship it.

---

[Follow Vinita on GitHub](https://github.com/vinita-byte) for new browser animation experiments, or [try WebPuppet](https://webpuppet.vercel.app/) to animate a character with your webcam.

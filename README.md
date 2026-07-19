# OpenMotion ✦

A free, open-source **AI motion-designer front-end** — built by and for the **What the Web** community.

One HTML file. Zero build tools. MIT licensed.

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

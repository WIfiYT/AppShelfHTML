# AppShelfHTML

A shelf of apps in one HTML page. Click an app and its site opens **inside** the page.

## Try it

Open `index.html` in a browser. For the embedded mini-apps (Pong, Memory, Sketch, Calculator), serve the folder instead of double-clicking the file — browsers block frames between local files.

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## What you get

- **Play** — Pong, Memory, and Sketch, included in `embeds/`
- **Learn** — PhET science sims (circuits, orbits, atoms, states of matter)
- **Explore** — a Colorado map and NASA’s solar system
- **Tools** — a calculator and the Desmos graphing calculator
- **Add an app** — paste an `http://` or `https://` address. It is saved in this browser only. Some sites refuse to be embedded; if the frame stays blank, use the open button.

## Files

- `index.html` — the shelf and the embedded viewer
- `embeds/` — small apps that always load inside the shelf

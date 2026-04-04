# Blank — A Meditation World Hub

A browser-based 3D meditation experience powered by Gaussian Splatting. Load `.spz` scenes, explore them in real time, and discover zone-triggered narration, ambient audio, and a built-in meditation guide.

Built at a hackathon using the World Labs Marble API, React, Vite, and Three.js.

---

## Quick Start

Splat files require a local server (no `file://`):

```bash
python3 -m http.server 8080
# or: npx serve .
```

Then open `http://localhost:8080`.

## Adding Worlds

Register scenes in the `WORLDS` array in `index.html`:

```js
window.WORLDS = [
  {
    id: 'zen-garden',
    name: 'The Zen Garden',
    file: 'zen-garden.spz',   // place file next to index.html
    tags: ['zen', 'peace'],
    emoji: '☮️',
    description: ''           // leave blank — AI will fill this in
  },
];
```

You can also drag-and-drop `.spz` / `.ply` / `.splat` files at runtime via **+ Add World**.

## Zones

Zones are spatial triggers that show lore text, adjust audio, and optionally open the meditation guide. Press `F` to open the coordinate explorer, walk to your spot, copy the coords, then add a zone:

```js
window.ZONES = {
  'zen-garden': [
    {
      id: 'shrine',
      name: 'The Buddha Shrine',
      sub: 'A place of stillness',
      lore: 'The stone figure sits in perfect stillness...',
      center: [0.086, 0.219, -2.023],
      radius: 1.5,
      sfxVolume: 0.05,
      onEnter: 'meditation',  // opens the meditation guide panel
    },
  ]
};
```

## Controls

| Input | Action |
|---|---|
| Left-drag | Orbit |
| Scroll | Zoom |
| Right-drag | Pan |
| `E` | Worlds panel |
| `M` | Minimap |
| `F` | Coordinate explorer |
| `Escape` | Dismiss |

## Stack

- [`@mkkellogg/gaussian-splats-3d`](https://github.com/mkkellogg/GaussianSplats3D) — WebGL splat renderer
- [Three.js](https://threejs.org/) — 3D engine
- [Anthropic Claude API](https://www.anthropic.com/) — AI world descriptions

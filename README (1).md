# 🐦 Flapsy — A Flapping Bird Game

A polished, browser-based Flappy Bird clone built with pure HTML5 Canvas and JavaScript. No dependencies, no build tools — just open and play.

![Game Preview](https://img.shields.io/badge/Status-Playable-2ecc71?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

## 🎮 How to Play

- **Click**, **tap**, or press **Space / ↑** to flap
- Navigate through the pipes without hitting them
- Each pipe pair you pass earns 1 point
- Your best score is saved automatically

## ✨ Features

- Smooth pixel-art inspired visuals with a night sky aesthetic
- Animated bird with wing flap physics
- Particle effects on flap and on death
- Screen shake on collision
- Flash effect on death
- Scrolling ground and parallax clouds
- Persistent best score via `localStorage`
- Medal system (💀 → 🥉 → 🥈 → 🥇 → 🏆)
- Fully responsive canvas
- Mobile touch support

## 🚀 Getting Started

### Play instantly
Just open `index.html` in any modern browser. No server needed.

```bash
git clone https://github.com/YOUR_USERNAME/flapsy.git
cd flapsy
open index.html   # macOS
# or double-click index.html on Windows/Linux
```

### Host on GitHub Pages
1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Set source to `main` branch, root `/`
4. Your game will be live at `https://YOUR_USERNAME.github.io/flapsy/`

## 🗂 File Structure

```
flapsy/
└── index.html    # The entire game — self-contained
└── README.md     # This file
```

## 🛠 Customization

All game constants are at the top of the `<script>` tag in `index.html`:

| Constant | Default | Description |
|---|---|---|
| `GRAVITY` | `0.45` | Downward pull per frame |
| `JUMP` | `-8.5` | Upward velocity on flap |
| `PIPE_SPEED` | `2.8` | Horizontal scroll speed |
| `PIPE_GAP` | `155` | Gap between top and bottom pipes |
| `PIPE_INTERVAL` | `1600` | Milliseconds between pipe spawns |

## 📄 License

MIT — free to use, modify, and distribute.

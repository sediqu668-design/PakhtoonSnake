# 🐍 Pakhtoon Snake

A beautiful Highland-themed Snake game built with pure HTML, CSS, and JavaScript. No dependencies, no frameworks — just one file.

## 🎮 Play It Live

> Deployed on Vercel — link available after deployment.

## ✨ Features

- **5 unique arena shapes** — a new obstacle layout every level (Open Plains, Stone Cross, Corner Keeps, Serpent Pass, The Gauntlet)
- **4 difficulty modes** — Easy, Medium, Hard, Extreme
- **Speed control 1–5** — choose your starting pace; speed climbs as you level up
- **Bonus food** — golden ★ worth +3 points, disappears after 7 seconds
- **Wall modes** — Walls Kill or Wrap Around
- **On-screen D-pad** — touch-friendly controls outside the playing field
- **Keyboard support** — Arrow keys / WASD to move, ESC / P to pause, M for menu
- **Swipe support** — swipe on the canvas to steer on mobile
- **Per-difficulty high scores** — saved in localStorage

## 🚀 Deploy to Vercel

### Option 1 — Vercel CLI
```bash
npm i -g vercel
vercel
```

### Option 2 — Vercel Dashboard
1. Push this repo to GitHub
2. Go to [vercel.com](https://vercel.com) → **Add New Project**
3. Import your GitHub repo
4. Leave all settings as default — Vercel auto-detects static files
5. Click **Deploy**

## 🗂️ Project Structure

```
pakhtoon-snake/
├── index.html      ← The entire game (single file)
├── vercel.json     ← Vercel deployment config
└── README.md       ← This file
```

## 🕹️ Controls

| Action | Keys |
|--------|------|
| Move   | Arrow keys or WASD |
| Pause  | ESC or P |
| Menu   | M |
| Touch  | D-pad buttons or swipe |

## 📄 License

MIT — free to use, modify, and share.

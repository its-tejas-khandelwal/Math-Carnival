# 🎪 Math Carnival — Number Ring Toss

A 10-level, carnival-themed math game for kids, built as an installable Progressive Web App (PWA) using vanilla HTML, CSS, and JavaScript — no frameworks, no build tools, no dependencies.

## Project Definition

**What it is:** A browser-based mini-game that teaches arithmetic (addition, subtraction, multiplication, and division) to kids through a timed, arcade-style "ring toss" format. Each question is a ring to "land," and clearing all 5 questions in a level pops a collectible badge.

**Why it exists:** To demonstrate the ability to design and build a complete, polished, kid-friendly educational mini-app from scratch — covering UI/UX design, game logic, progressive difficulty, reward systems, and modern web app packaging (PWA) — as a portfolio piece for roles building interactive math games for children.

**Who it's for:** Kids roughly ages 6–12 practicing core arithmetic, and recruiters/engineers evaluating front-end and game-design skill in a portfolio.

## Features

- **10 progressive levels** — from "Warm-up Round" to "Grand Finale," each introducing harder operations and bigger numbers (addition → subtraction → multiplication → division, with increasing number ranges).
- **Badge collection system** — a unique badge (🥉🥈🥇🏆💎🎖️🌟🚀⚡👑) unlocks at the end of each level, displayed on a visible badge shelf with a pop-in animation.
- **Score + streak system** — correct answers in a row increase a streak bonus multiplier.
- **Countdown timer per question** — a shrinking timer bar that speeds up the pressure as levels increase, with a visual color change as time runs low.
- **Instant feedback** — mascot reactions (🦊 / 🙈), color-coded correct/wrong button states, and confetti bursts on correct answers and level completion.
- **Fully responsive** — playable on mobile, tablet, and desktop.
- **Installable PWA** — works offline after first load, has its own app icon, and can be installed to a phone/desktop home screen via the in-app **Install App** button.
- **Unique carnival visual identity** — coral, mustard, and teal palette with a candy-stripe background, intentionally avoiding generic blue/violet UI defaults.

## Tech Stack

- HTML5
- CSS3 (custom properties, animations, no framework)
- Vanilla JavaScript (ES6+, no libraries)
- Web App Manifest + Service Worker (PWA / offline support)

## Project Structure

```
math-carnival-pwa/
├── index.html        # game markup, styles, and game logic
├── manifest.json      # PWA manifest (app name, icons, theme colors)
├── sw.js               # service worker for offline caching
├── icons/
│   ├── icon-192.png
│   ├── icon-512.png
│   └── apple-touch-icon.png
└── README.md
```

## Running Locally

Because service workers require a server context (not `file://`), don't just double-click `index.html`. Instead, serve the folder locally:

```bash
# Option 1: Python
cd math-carnival-pwa
python3 -m http.server 8000

# Option 2: Node
npx serve math-carnival-pwa
```

Then open `http://localhost:8000` in your browser. You should see an **⬇ Install App** button appear in the header (Chrome/Edge desktop and Android); on iOS Safari, use Share → "Add to Home Screen" instead, since iOS doesn't support the install prompt API.

## Deploying

This is a static site, so any static host works. Recommended for a portfolio:

### GitHub Pages
1. Push this folder's contents to a GitHub repo (root of the repo, or a `/docs` folder).
2. Go to **Settings → Pages**, set the source branch/folder, save.
3. Live at `https://yourusername.github.io/repo-name/`.

### Netlify / Vercel
1. Drag-and-drop the project folder onto Netlify, or connect the GitHub repo to either platform.
2. It auto-deploys and gives you a public URL.

> Note: the manifest and service worker use relative paths (`./`), so the project works whether it's deployed at a domain root or a sub-path like `/repo-name/`.

## How to Play

1. Solve the arithmetic problem shown in the ring before the timer runs out.
2. Tap the correct answer from the four choices.
3. Build a streak for bonus points.
4. Clear 5 questions to finish a level and unlock its badge.
5. Collect all 10 badges to complete the carnival.

## Possible Extensions

- Replace the 2D ring with a Three.js 3D ring-toss/prize-wheel scene.
- Add Web Audio sound effects (correct/wrong/level-up chimes) with a mute toggle.
- Add a local leaderboard (high score, fastest level clear) using `localStorage`.
- Add more game modes (e.g., fractions, telling time, word problems) as additional "tents" in the carnival.

## License

Free to use and modify for personal portfolio or educational purposes.

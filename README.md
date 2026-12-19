# The Pocket Arcade 🎮

A playful personal playground website built for Avishkar — six tappable mini-toys in one page, tied together by a Joy Points score.

## What's inside

- **Reflex game** — test your reaction time and chase your best score
- **Bubble wrap** — poppable bubbles, because some joys are simple
- **Fortune slot machine** — spin the reels and get a fortune
- **Rainbow pocket piano** — tap the keys and play (includes Nachi's jingle)
- **Catch the Comet** — a 20-second chase game
- **Decision Orb** — ask a question, get an answer

Everything you play earns **Joy Points**, taking you from *Curious Tapper* all the way up to *Legend of the Arcade*. There are confetti cannons, sound effects with a mute toggle, and a compliment prize waiting at the bottom.

## Run it locally

No build step or dependencies needed. Just open `index.html` in your browser:

```bash
git clone https://github.com/Avishkar0308/Fun-Stress-Buster.git
cd Fun-Stress-Buster
open index.html   # or double-click the file
```

Or serve it with any static server, e.g.:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Tech

- Single self-contained HTML file (`index.html`) with inline CSS and JavaScript
- Works on desktop and mobile, in light and dark mode

## Deploy

This is a static site, so it can be hosted anywhere — GitHub Pages, Netlify, Vercel, or any static host. For GitHub Pages: go to **Settings → Pages** in this repo and deploy from the `main` branch.

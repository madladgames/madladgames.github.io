# Mad Lad Studios - Games for Kids

Welcome to **Mad Lad Studios**! This repository contains fun browser games for kids, made by a kid (and AI).

Jumping cars, collector crabs, fire trucks, and more!

## How to Play

1. Open any of the HTML files in your browser (e.g., `firetruck-game.html`) or visit [madladstudios.com](https://madladstudios.com/).
2. Follow the on-screen instructions for controls and gameplay.
3. Enjoy!

## Deployment

This site is deployed via GitHub Pages. Repo `madladgames.github.io` is the
**org Pages repo**, so its output IS madladstudios.com (the `CNAME` file pins
the custom domain). Branch-based Pages from `master` — no workflow file, no
build step; committed files ship as-is. Verify the live URL after pushing;
Pages builds can fail silently.

## Structure and conventions

- One self-contained HTML file per game (31 games + `index.html` launcher),
  kebab-case `-game.html` filenames. Game dirs (e.g. `crab-game/`) hold
  per-game assets.
- `scripts/` — repo maintenance scripts (`update-game-links.js`,
  `game-keyboard.js`), not site runtime deps.
- `robots.txt` + `sitemap.xml` (one URL per game) — add new games to both.
- Every page carries meta description + og/twitter tags (`og-image.jpg`,
  1200x630); Tailwind loads from `cdn.tailwindcss.com`; Plausible is the only
  analytics.
- **No ad code** (placeholder AdSense was removed site-wide in Nov 2026) and
  no affiliate links.
- Naming rule: page title, card, and JSON-LD must all use the same game name
  (a game was once titled "Racetrack" in some places and "Drag Race" in
  others); canonical/og:url must point at the REAL filename.
- `llms.txt` is the machine-readable summary — keep claims accurate (it once
  said "no tracking" while Plausible was installed).

## License

All games and code are © 2026 Mad Lad Studios.  
For personal and educational use only.

---

**Games for kids, made by a kid (and AI).**
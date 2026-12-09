# AGENTS.md — orientation for agents working in this repo

Mad Lad Studios ([madladstudios.com](https://madladstudios.com/)) — 31
browser mini-games for kids, one self-contained HTML file per game, plus an
`index.html` launcher. Vanilla HTML/CSS/JS; Tailwind via the pinned CDN; no
build step.

## Working here

- Clone, edit the game's HTML file, test in a browser at desktop + 390px
  mobile width (games run on iPads; canvases must fit the viewport — the
  `#gameCanvas` needs `max-width:100%; height:auto`, and never re-add
  `.game-container { max-width:none !important }`, which forced 800px-wide
  canvases off-screen on phones).
- Zero console errors is the bar; check the launcher too.
- `scripts/` contains repo maintenance helpers (`update-game-links.js`,
  `game-keyboard.js`), not runtime dependencies.

## Deploy

- This is the madladgames **org Pages repo**: its output IS madladstudios.com
  (`CNAME` pins the domain). Branch-based Pages from `master` — no workflow,
  no build. Verify the live URL after pushing; Pages builds fail silently.

## Conventions and gotchas

- **No ad code, no affiliate links.** Placeholder AdSense was removed from 13
  pages in Nov 2026; don't reintroduce ad snippets.
- **Naming consistency**: a game's title, launcher card, JSON-LD, and
  other-games links must all use the same name (Racetrack/Drag Race drifted
  once). canonical + og:url must point at the actual filename — stale ones
  pointed at renamed files that 404'd.
- New game checklist: kebab-case `-game.html` file, meta description, og/twitter
  tags (image: `og-image.jpg`), entry in `index.html`, `sitemap.xml`, and
  `robots.txt`. Game-count claims (31) must match the file count — recount.
- `llms.txt` claims must be true: it says no ads/no tracking, and Plausible is
  the only analytics installed — keep that accurate or fix the wording.
- Default branch is `master`.

## Sitekeeper handoff notes (2026-12-09)

- llms.txt analytics wording is current and accurate: commit 222be3c (2026-11-21) updated
  it to "The site uses Plausible, a privacy-friendly analytics tool that collects no
  personal data", which matches what loads on every page (verified 2026-12-09). Analytics
  wording in llms.txt is still owner-sensitive — do not reword it without the owner.
- The canvas gotcha mirrors rob-toys and has bitten here twice: generic canvas /
  `.game-container { max-width:none !important }` rules blanked Letter Trace (rob-toys)
  and pushed 800px canvases offscreen on 3 of these games (fixed 2026-12-02). Keep
  styles scoped to #gameCanvas.
- The 2026-12-02 re-audit was clean apart from the above; prior fixes hold (no AdSense
  anywhere, sitemap's 32 URLs live, Drag Race naming consistent).

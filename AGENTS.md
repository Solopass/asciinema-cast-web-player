# AGENTS.md — CastStudio (Asciinema Cast Web Player)

Standalone single-file HTML/JS web application (`CastStudio — Pro Asciinema Player & Editor`) imported into `D:\Workspace\asciinema-cast-web-player`.

## Stack
- Static HTML + vanilla JavaScript (`index.html`, 2,384 lines)
- External CDN dependencies: Tailwind CSS, Font Awesome 6.4.0, xterm.js 5.3.0 (+ `fit`, `web-links`, `search` addons), `gifshot` 0.4.5, Google Fonts

## Key Files
- `index.html` — complete player/editor UI, styling, and application logic
- `README.md` — project summary

## Running Locally
- Open `index.html` directly in a browser, or serve on loopback:
  `python -m http.server 0 --bind 127.0.0.1`

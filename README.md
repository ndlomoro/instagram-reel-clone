# Instagram Reel Clone

Static clone of Instagram reel page [`DaDs9UKAPkJ`](https://www.instagram.com/reel/DaDs9UKAPkJ/).

## What this is

A pixel-perfect, dark-mode recreation of Instagram's reel page UI. The embedded iframe loads the actual reel content from Instagram's servers, so you see the real post with its caption, media, and engagement data.

## Features

- **Dark mode** Instagram UI — faithful to the current design
- **Instagram embed** — the reel renders natively via iframe
- **Interactive like & bookmark** buttons (local state only)
- **Double-tap to like** with animated heart overlay
- **Responsive** — works on mobile and desktop
- **Zero dependencies** — single HTML file, no build step

## Usage

Just open `index.html` in a browser. No server required.

```bash
# Or serve locally:
python3 -m http.server 8080
# → http://localhost:8080
```

## Structure

```
instagram-reel-clone/
├── index.html      # The clone page (all CSS + JS inline)
├── favicon.svg     # Instagram-style gradient favicon
└── README.md       # This file
```

## Notes

- The Instagram embed requires an internet connection to load the actual reel content
- Like/bookmark state is not persisted (no backend)
- Built as a static clone for archival/reference purposes

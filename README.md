# Christmas Episodes 🎄

A responsive, zero-build holiday TV episode guide. Pick a show, see its Christmas episodes, mark them watched, save favorite shows, or choose a random episode. No user account, tracking, server, or API key needed.

## Run locally

Open `index.html` in a browser or run `python3 -m http.server 8000` and visit `http://localhost:8000`.

## Deploy

Cloudflare Pages: connect this repository, select **no framework**, leave the build command empty, and set output directory to `/` (repository root). For `weirdflex.online/christmas/`, either configure a dedicated deployment route or copy these files into a `/christmas/` subfolder in your existing site’s published output. Relative CSS/JS links support subpath hosting.

## Edit the episode catalog

`data.js` contains `window.SHOWS` records. Each episode is `[season, episode, title, optional description]`. For TV specials without regular season numbering, use episode `0`; the UI displays `SPECIAL`. Some streaming services combine two-part episodes or renumber specials; editorial updates are welcome. `app.js` includes the optional TMDB poster-path dictionary; replace paths as needed. Broken or unavailable posters automatically fall back to designed typography covers.

The initial dataset is a curated starting point, not an exhaustive listing for every show. Some entries describe holiday-adjacent episodes, identified in descriptions. Check seasonal episode numbers against the particular distributor before relying on them as a definitive catalog.

## Artwork and credits

Poster art is served via TMDB's image CDN, where available. This product uses TMDB content but is not endorsed or certified by TMDB. Poster image rights remain with their respective owners; use subject to relevant rights and TMDB terms.

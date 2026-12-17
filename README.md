# Open Quantum Systems Reading Group

Static site (plain HTML/CSS, no build step).

## Publish on GitHub Pages

1. Create a new GitHub repo (e.g. `ut-oqs-reading-group`) and push this folder to `main`.
2. In the repo: Settings → Pages → Source: "Deploy from a branch", Branch: `main`, folder `/ (root)`.
3. Site appears at `https://<username>.github.io/ut-oqs-reading-group/` after a minute.

## Preview locally

    python3 -m http.server 8000

Then open http://localhost:8000.

## Editing

Everything marked TBD lives in `index.html` (search for `class="tbd"`).

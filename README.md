# Moss & Moon Library

My Tarot and Mei Hua Yi Shu learning journal and reading studio.

## Preview locally
Double-click `index.html`, or run `python3 -m http.server` in this folder and open http://localhost:8000.

## Publish (GitHub Pages)
1. Create a new public repository on GitHub, e.g. `moss-moon-library`.
2. Upload everything in this folder (`index.html`, `cards/`, `README.md`, `CLAUDE.md`).
3. Repository → Settings → Pages → Source: "Deploy from a branch" → `main` / root → Save.
4. After a minute the site is live at `https://<your-username>.github.io/moss-moon-library/`.

Every change pushed to `main` goes live automatically.

## Edit
- **With Claude Code:** open a terminal in this folder, run `claude`, and describe the change ("add a new journal entry about the Three of Cups in English and Chinese"). Claude reads `CLAUDE.md` for the project rules. Then commit and push.
- **By hand:** text lives in `index.html`. Search for the words you want to change. Journal posts are in the `ENTRIES` list, services in `SVC`, FAQ in `FAQ`.
- **On GitHub's website:** open `index.html`, click the pencil icon, edit, and "Commit changes". The site updates in about a minute.

## Credits
Card images: Rider-Waite-Smith deck, illustrated by Pamela Colman Smith, published 1909 by William Rider & Son. Public domain.

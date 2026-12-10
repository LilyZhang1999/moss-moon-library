# Moss & Moon Library — project guide for AI assistants

A static, single-page website (no build step, no framework). Open `index.html` in a browser to preview.

## Files
- `index.html` — the whole site: CSS in `<style>`, all content and logic in one `<script>` at the bottom.
- `cards/` — 78 Rider-Waite-Smith card images (1909 Pamela Colman Smith originals, public domain), named `m0.jpg`–`m21.jpg` (Major Arcana) and `wands-1.jpg`…`pentacles-14.jpg` (Ace=1 … King=14), plus `back.jpg`.

## How the page works
- Pages are `<section class="view" id="v-…">` blocks, shown by the URL hash: `#home`, `#tarot`, `#meihua`, `#journal`, `#booking`, `#about`.
- Language: every visible text has both versions: `<span class="en">…</span><span class="zh">…</span>`. In script, use the helper `T('English','中文')`. The `body.zh` class hides English and vice versa. Keep English mode purely English and Chinese mode purely Chinese.
- Data lives in arrays in the script: `MAJ` (Major Arcana meanings), `MIN` (Minor Arcana keywords), `SUITS`, `SPREADS`, `TRI` (trigrams), `HEXRAW` (64 hexagrams), `ENTRIES` (journal posts), `SVC` (reading services), `FAQ`, `BOUNDS`, `ABOUT`.
- User progress, card notes and new journal notes are saved in the visitor's own browser (localStorage) only.
- Booking is a demo: it never sends anything. Real booking needs a service such as Cal.com or Calendly.

## Style
Colours: forest #344E41, sage #A3B18A, cream #F6F1E7, brown #8B7355, gold #C5A46D, lavender #B7A6C9. Headings: Cormorant Garamond / Noto Serif SC. Body: Karla / Noto Sans SC.

## Rules when editing
- Keep it one `index.html` plus the `cards/` folder; no build tools.
- Always add both English and Chinese text for anything new.
- Escape any user-entered text with `esc()` before inserting into HTML.
- Do not present readings as guaranteed predictions; keep the disclaimer.

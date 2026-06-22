# Team Explorer

A lightweight, zero-backend visibility board that answers one question:
**"who on the team is exploring what, and how far along?"**

It's not a task tracker. It's a level *above* task tracking — for the work that's still
"someone's thinking about it / building it / stuck / ready to show", which standard agile
boards assume away. One glance, five minutes before a meeting.

Each **exploration card** is one thing one person is moving forward, in one of four states:

`thinking` → `building` → `sharing` — plus `blocked`, a "stuck, need help" flag that can
happen at any point along the way (and usually goes back to `building` once unstuck).

## How it works

- **Data** lives in a single **Google Sheet** (one row per card). No database, no backend.
- **Members** edit their own row in the Sheet — a `status` dropdown, no code, no git.
- **The board** is one self-contained `index.html` that reads the Sheet's published CSV and
  renders a four-column status board. Host it on GitHub Pages, or just open the file.
- **(Optional) AI top-up** — a prompt (`prompts/card_extractor.md`) turns your meeting notes
  into proposed card updates that you review and paste in.

```
Member edits their row ─┐
AI suggests from notes ─┼─►  Google Sheet (source of truth)  ──►  index.html board  ──►  everyone
   (you confirm)        ─┘        published as CSV
```

## Quick start

1. Open the board now: just open `index.html` in a browser — with no Sheet configured it shows
   built-in sample data so you can see the layout immediately.
2. To connect your own data, follow [`docs/sheet_setup.md`](docs/sheet_setup.md): create the Sheet,
   make the `status` column a dropdown, **File → Share → Publish to web → CSV**, and paste that
   link into `CONFIG.csvUrl` at the top of `index.html`.
3. To host it: enable **GitHub Pages** on this repo (Settings → Pages → deploy from branch, root).
   Your board will be at `https://<you>.github.io/<repo>/`.

## Heads-up before you make this public

- **GitHub Pages output is public even from a private repo.** Because the page fetches your
  Sheet's published CSV, anyone with the page URL can read that Sheet's published tab. Only put
  data there you're comfortable being world-readable, and never add a sensitive column.
- The `…/d/e/2PACX-…/pub` link is a separate *publish* token — it gives read-only view of the
  board, **not edit access** to your Sheet.
- If you fork this, replace `CONFIG.csvUrl` in `index.html` with your own published-CSV link.

## Files

| Path | What |
|---|---|
| `index.html` | The board (self-contained: config + sample fallback + render) |
| `data/cards.sample.csv` | Sample rows (generic), matches the in-file sample |
| `docs/sheet_setup.md` | One-page Sheet setup + how members edit their row |
| `prompts/card_extractor.md` | Prompt to turn meeting notes into card suggestions |

## License

MIT — see [`LICENSE`](LICENSE).

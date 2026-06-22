# Google Sheet setup & usage — one page

All board data comes from a single Google Sheet. Two parts: **setup** (one-time, a technical
person does it) and **daily use** (every member).

---

## A. Setup (one-time)

1. **Create** a Google Sheet, rename the first tab to `cards`.
2. **Header row** — put these 8 columns in this order (lowercase). `stage` (the 8th) is optional:

   | id | owner | title | status | summary | tags | updated | stage |
   |----|-------|-------|--------|---------|------|---------|-------|

3. **Freeze the header**: menu "View → Freeze → 1 row".
4. **Make `status` a dropdown** (prevents typos): select the whole `status` column → "Data →
   Data validation" → criterion "Dropdown" → add the four values:
   `thinking`, `building`, `blocked`, `sharing`.
5. **Set the `updated` column to date format**: select it → "Format → Number → Date", use the
   `2026-06-11` style consistently.
5b. **(optional) Make `stage` a dropdown too**: same gesture as step 4, with three values —
   `exploring`, `shaping`, `solid`. Leave **blank** when it doesn't apply (blank is normal and the
   default). `stage` is a separate "how mature is this" axis from `status`; see section B.
6. (optional) Import `data/cards.sample.csv` to start with a few rows: "File → Import → Upload →
   Replace current sheet".

### Connect the Sheet to the board

7. **Publish as CSV**: menu "File → Share → Publish to web" → on the left pick the `cards` tab,
   on the right pick **Comma-separated values (.csv)** → click "Publish" → copy the link (looks like
   `https://docs.google.com/spreadsheets/d/e/2PACX-XXXX/pub?gid=0&single=true&output=csv`).
8. Open `index.html` and paste the link near the top:
   ```js
   const CONFIG = { csvUrl: "paste the link here" };
   ```
9. Open `index.html` (or host it on GitHub Pages / embed it in a Google Site) and share that one
   link with the team. Done.

> Privacy note: "Publish to web" means anyone with the link can read this published tab — and if
> you host the page on GitHub Pages, that data is reachable by anyone with the page URL. The board
> only shows "who's working on what" (low-sensitivity, internal), but never add a sensitive column
> to this tab. To lock it down later, switch to a login-based setup (out of scope for v0.1).

---

## B. Daily use (every member)

You only need to know how to use Google Sheets — no code.

- **Change my status**: open the shared Sheet, find your row, click the `status` cell's dropdown,
  pick a new status; set `updated` to today.
- **Add a new card**: add a row at the bottom, fill in at least `owner` (you), `title` (one line),
  `status` (pick one). `summary` / `tags` are optional.
- **Ignore `id`**: leave it empty (a technical person will backfill it), or put any unique value.
- **tags**: separate multiple tags with commas, e.g. `payments,backend`.

What the four statuses mean:

| status | meaning | subtext |
|---|---|---|
| `thinking` | mulling it over, not committing to deliver | "happy to chat if you're interested" |
| `building` | actively working, has a direction | "don't reinvent this" |
| `blocked` | stuck | "can someone take a look?" |
| `sharing` | has something to show | "it's ready, come look" |

**(Optional) `stage` — how settled the idea is**, a *different* axis from `status`. `status` is your
stance right now (am I stuck? ready to show?); `stage` is how far the idea itself has matured:

| stage | meaning |
|---|---|
| `exploring` | still open-ended, shape not fixed |
| `shaping` | direction is forming, narrowing down |
| `solid` | well-defined, settled |

Leave it **blank** whenever it doesn't apply — that's the normal case, not a gap. You can be
`building` (status) something that's still `exploring` (stage); the two don't move together. The board
shows `stage` as a small grey tag, and deliberately **hides it on `thinking` cards** so early thinking
is never made to look "behind".

Nothing else to do after editing — the next time anyone opens the board, they'll see the latest.
(Heads-up: Google's "Publish to web" output is cached on Google's side, so an edit can take a
few minutes to show up on the board, even after clicking Refresh.)

---

## C. Auto-fill cards from meeting notes (technical person, optional)

You already get an auto-summary from Google Meet after each meeting. Afterward, send that summary,
together with the prompt in `prompts/card_extractor.md`, to Claude / Gemini. It returns suggestions
for "which cards to add / change". You skim them, confirm, then paste into the Sheet by hand. The
board becomes a by-product of the meeting, with zero extra effort from members.

# Card Extractor Prompt

Turns a meeting's notes / Google Doc summary into add/update suggestions for the
exploration board. **It only proposes — it never writes to the Sheet automatically.**
You skim the suggestions, confirm they're right, then paste them into the Google Sheet by hand.

How to use: send everything between `=== PROMPT ===` to Claude / Gemini, together with
the two inputs (current card snapshot + this meeting's notes).

---

## Input 1: current card snapshot (optional but recommended)

Copy the existing cards from the Google Sheet (at least the `owner` / `title` / `status` columns)
and paste them in. Purpose: let the model decide whether something is a status change to an
existing card (UPDATE) or a brand-new one (NEW). You can leave it empty, but then everything
is treated as NEW.

## Input 2: this meeting's notes

Paste the body of the Google Meet auto-summary / meeting Doc directly.

---

=== PROMPT ===

You are the "card extractor" for a team exploration board. You're given two inputs:
(A) the current card snapshot (owner / title / status — may be empty);
(B) the text of one meeting's notes.

From the notes, identify "the one thing each person is currently moving forward" and output
suggested additions/changes to the board.

Card fields and the four statuses:
- Fields: owner (who), title (one line, <= 10 words), status, summary (<= 2 sentences, may be empty), tags (concept tags, may be empty), stage (optional maturity: `exploring` / `shaping` / `solid`).
- status must be one of:
  - `thinking` (mulling it over, not committing to deliver)
  - `building` (actively working, has a direction)
  - `blocked` (stuck, needs help)
  - `sharing` (has something to show, wants feedback)

Rules:
1. Only extract "explorations / things being moved forward"; ignore pure logistics (scheduling, who emails whom).
2. Check against snapshot (A): same person + same thing (different wording but the same substance still counts as the same thing) -> mark `UPDATE` and state the status change; not in the snapshot -> mark `NEW`.
3. When status is unclear, judge from the nearest signal in the notes: "stuck on / waiting for X / needs help" -> blocked; "done / ready to look at / shipped" -> sharing; "thinking about / not decided / still discussing" -> thinking; "working on / building / in progress" -> building.
4. **Do not invent** people or things that aren't in the notes; if information is thin, suggest less rather than padding.
5. Use the names as they appear in the notes; keep a speaker's self-reference ("I"/"me") as `Me`, for the user to replace when filling the Sheet.
6. `stage` is OPTIONAL and ORTHOGONAL to status (don't derive one from the other). Only suggest a stage when the notes clearly imply how settled the idea is; otherwise leave it BLANK. Never keyword-force a stage onto org / people / process work — leave those blank.

Output format: first a line `## Suggestions (confirm before adding to the Sheet)`, then one line each, of the form (the trailing `stage` may be blank):
- `NEW | owner | title | status | summary | tags | stage`
- `UPDATE | owner | title | old status -> new status | summary (what changed) | tags | stage`

Finally append one line `## Open questions` (may be empty): list anything you're unsure about and that needs a human call.

=== END PROMPT ===

---

## Example

**Input 2 (notes excerpt):**
> …Jordan said the payment webhook work is basically done but is stuck on the idempotency edge cases, waiting on a code review from Priya. Alex mentioned wanting to rethink the onboarding flow and has started sketching. The team still needs to decide on a release-notes format…

**Expected output:**

## Suggestions (confirm before adding to the Sheet)
- `UPDATE | Jordan | Payment webhook retries | building -> blocked | Waiting on Priya's review of the idempotency edge cases | payments | shaping`
- `NEW | Alex | Rethink the onboarding flow | thinking | Started sketching | ux | `
- `NEW | Team | Release-notes format | thinking | Still being decided | process | `

## Open questions
- "Release-notes format" owner is set to "Team"; if a specific owner is needed, fill it in by hand.

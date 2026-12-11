---
name: positioning-messaging
description: Turn raw customer interview transcripts, sales call notes, and product specs into a positioning canvas, persona messaging matrix, and verbatim buyer language bank.
---

# Positioning & Messaging Builder

## Step 1: Load context and audit inputs
1. Read `context/product-context.md` and `context/pmm-guardrails.md` if available. If either is missing, proceed but flag it in the sanity check.
2. Read the user's raw inputs (interview transcripts, call notes, or specs).
   - **Ask up to 3 clarifying questions first if:** the input lacks buyer pain points, lacks product capabilities, or names no personas.
   - **Do not ask** if the input is sufficient — make a reasonable call and note it in the sanity check.
3. Extract and record before building:
   - **Status-quo alternatives** — what buyers do today instead (spreadsheets, manual work, legacy tools, "nothing").
   - **Trigger events** — what pushes them to look for a change.
   - **Personas mentioned** — champion, economic buyer, end user. Note which are explicitly named and which are inferred.
   - **Verbatim quotes** — exact phrases describing pain, trigger, or desired outcome. Copy them word-for-word; do not clean up grammar.
   - **Proof present in the input** — metrics, results, or outcomes stated. If none, say "no proof in input."

## Step 2: Build the 3 core deliverables
Follow the matching template for each section. Apply `context/pmm-guardrails.md` and the repo's global rules — especially *outcomes over features* and *verbatim beats tidy*.

1. **Positioning Canvas** (`templates/positioning-canvas.md`): competitive alternatives, unique capabilities, differentiated value, best-fit segment, market category.
   - Every unique capability must pair with the outcome it creates.
   - Every differentiated value claim must trace to a capability or a quote.

2. **Messaging Matrix** (`templates/messaging-matrix.md`): 3 core value pillars × 2–3 personas (pain, core message, supporting feature, proof/metric, objection handler).
   - Each cell must be filled or explicitly marked `[PROOF NEEDED]` / `[INFERRED — verify]`.
   - No cell may contain a metric that isn't in the input or `product-context.md`.

3. **Verbatim Language Bank** (`templates/verbatim-bank.md`): exact buyer quotes grouped by theme (pain, switching trigger, desired outcome).
   - Quotes stay word-for-word. No grammar cleanup, no merging, no paraphrasing.
   - Every quote carries its attribution (role + source) or is marked `[ATTRIBUTION NEEDED]`.
   - Paraphrases and our own framing go in a clearly separated "not verbatim" section, not the bank.

## Step 3: Output
- **In Claude web / Projects:** Return all 3 deliverables in one structured reply with clear headings.
- **In Claude Code / Cowork:** Save inside `outputs/YYYY-MM-DD-[slug]/`:
  - `01-positioning-canvas.md`
  - `02-messaging-matrix.md`
  - `03-verbatim-bank.md`
  - `00-sanity-check.md` (the Step 4 check, written to file)

## Step 4: PMM sanity check
Before finishing, verify and record:
- **"So what?" test:** every value pillar ties to time saved, risk reduced, or revenue protected. List any pillar that fails and why.
- **Outcome pairing:** every capability in the canvas has its outcome named. List any unpaired capability.
- **Proof status:** missing metrics are tagged `[PROOF NEEDED]`, not guessed. Count how many.
- **Verbatim integrity:** every quote is exact and attributed. Flag any that were edited or unattributed.
- **Inferred vs. stated:** list anything labeled `[INFERRED]` so the user knows what came from the input and what didn't.
- **The 3 recommendations:**
  1. Strongest positioning wedge — and why it fits the best-fit segment.
  2. Biggest messaging gap — which pillar or persona is thinnest, and what proof would fill it.
  3. One discovery question to ask on the next sales call — tied to the weakest cell.

## Rules
- **Zero fabricated proof.** Never invent metrics, quotes, or competitor claims. Mark gaps `[PROOF NEEDED]`.
- **Outcomes over features.** Never list a capability without its operational or financial result.
- **Verbatim beats tidy.** Never edit a buyer quote, even to fix grammar.
- **Flag, don't fill.** When a cell is uncertain, mark it `[INFERRED — verify]` rather than writing something plausible.

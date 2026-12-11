
# Positioning & Messaging Builder (Claude)

Turn raw customer interview transcripts, sales call notes, and product specs into a structured B2B positioning canvas, a persona-segmented messaging matrix, and a verbatim buyer language bank.

## What you get
- **Positioning canvas** — competitive alternatives, unique capabilities, differentiated value, best-fit segment, market category, plus an internal positioning statement.
- **Persona messaging matrix** — 3 value pillars × 2–3 personas, each with pain, headline, supporting capability, proof, and objection reply.
- **Verbatim buyer language bank** — exact quotes grouped by pain, trigger, and desired outcome, with a separate "not verbatim" section so our framing never gets laundered into the buyer's words.
- **Evidence tagging** — every claim carries `[PROOF NEEDED]`, `[INFERRED — verify]`, or a source. Nothing is invented to fill a cell.
- **A sanity check** — "so what?" tests, proof counts, and three recommendations, saved as `00-sanity-check.md`.

## What this showcases (Product Marketing)
- **Outside-in positioning:** Anchors value pillars in real buyer friction and competitive alternatives rather than internal feature lists.
- **Persona segmentation:** Separates economic buyer outcomes from day-to-day user workflows — and flags when two personas get identical messaging.
- **Evidence discipline:** Flags unverified claims instead of inventing customer proof, and preserves hedges ("almost delayed" stays "almost delayed").
- **Verbatim integrity:** Buyer quotes stay word-for-word, with attribution required and paraphrase quarantined in its own section.

## Requirements
- Claude.ai (web/desktop) with Projects, **or** Claude Code / Cowork.
- No API keys or dependencies.
- A filled-in `context/product-context.md` and `context/pmm-guardrails.md` (templates included).

## Easiest setup (no coding, ~2 minutes)

1. In Claude, go to **Projects** -> **New project** -> name it `Positioning & Messaging Builder`.
2. Open `.claude/skills/positioning-messaging/SKILL.md`, click **Copy raw file**, and paste it into **Project instructions** (skip the `---` front matter block at the top).
3. Upload these files to **Project knowledge**:
   - `context/product-context.md`
   - `context/pmm-guardrails.md`
   - All 3 files inside `.claude/skills/positioning-messaging/templates/`
4. Start a chat in that project and paste raw call notes or a product spec (or test with `inputs/example-discovery-notes.md`).

On a free plan? Paste `SKILL.md`, both `context/` files, and the three templates into a normal chat along with your notes — the skill reads all of them.

## Claude Code / Cowork setup

1. Clone this repo:
   ```bash
   git clone https://github.com/[your-org]/positioning-messaging-builder-skill.git
   cd positioning-messaging-builder-skill

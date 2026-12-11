# Global Repository Instructions

These rules apply to every skill in this repo. When a skill's `SKILL.md` conflicts with this file, the skill wins for format — these rules win for accuracy and honesty.

## Accuracy
- **Zero fabricated proof.** Never invent metrics, customer quotes, case study results, or competitor claims. If proof is missing, mark it `[PROOF NEEDED]`.
- **Placeholders are named, not blank.** `[PROOF NEEDED: metric]`, `[PROOF NEEDED: customer quote]` — say what kind of evidence is missing, not just that something is.
- **Preserve the source's confidence.** "Customers say X" stays "customers say X" — don't upgrade it to "X% of customers" without a number.
- **Distinguish fact from positioning.** A claim about the market is a bet; a claim about the product should be checkable. Don't blur them.

## Outcomes over features
- **Pair every capability with an outcome.** Never list a technical feature without the operational or financial result it creates. "Real-time sync" → "cuts the weekly status meeting" is a start; the actual outcome is better.
- **Name the mechanism.** An outcome without a "because" is a slogan. Say *how* the feature produces the result.
- **No unmeasured superlatives.** "Fastest," "cheapest," "most reliable" need a source or a qualifier ("fastest we tested").

## Buyer language
- **Keep exact phrases intact.** Preserve verbatim language from call notes inside quotation marks when building the verbatim bank. Don't clean up grammar or merge two quotes.
- **Attribute every quote.** Name or role + source (call, ticket, survey) — a quote with no attribution can't be used.
- **Don't paraphrase into the bank.** The verbatim bank holds what buyers said, not what we'd have said. Paraphrase belongs in messaging, clearly separated.

## Format
- **Match templates.** Keep the exact headings and table columns from `.claude/skills/positioning-messaging/templates/`. Do not add, rename, reorder, or drop columns.
- **Templates are the contract.** If a column feels wrong, flag it in the output rather than changing it unilaterally.
- **Preserve structure unless asked.** Don't merge sections or "improve" the template's shape mid-task.

## Output mode
- **Claude web / Projects:** reply in chat.
- **Claude Code / Cowork:** save files under `outputs/YYYY-MM-DD-[slug]/`.
- **Always include the audit/checklist** when the skill defines one — saved as a numbered file in Code/Cowork, or a final section in chat.

## When rules conflict
- **Accuracy beats format.** If a template column would force an invented proof point, leave it `[PROOF NEEDED]` rather than filling it.
- **Verbatim beats tidy.** If cleaning up a quote would change its meaning, keep it messy and quote it exactly.
- **Buyer language beats house style.** In the verbatim bank, never edit a quote to match `brand-voice.md` — the buyer's words win.

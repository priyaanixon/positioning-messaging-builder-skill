# Discovery Call Notes: Mid-Market B2B SaaS (140 Employees)

**Attendees:** Maya (Security & Compliance Lead — Champion), David (VP of Engineering — Economic Buyer)
**Date:** [YYYY-MM-DD]
**Source type:** Discovery call notes
**Product spec context:** Auto-fills enterprise security questionnaires using verified SOC 2 docs and past approved answers, flagging low-confidence responses for human review.

## Raw notes
- **Maya (Security Lead):** "Every time enterprise sales gets a prospect past stage two, a 250-question Excel spreadsheet lands in my Slack. I spend 6 to 8 hours copying and pasting from old spreadsheets and bugging engineers on Slack for architecture answers."
- **David (VP Eng):** "My biggest headache isn't the spreadsheet—it's pulling two senior engineers out of sprint work every week to verify encryption details. Plus, last quarter a stale answer almost delayed a $120K renewal."
- **Current setup:** Google Drive folder with 14 past questionnaires, Notion wiki that's half out of date, and a shared Slack channel.
- **What they evaluated:** Looked at an enterprise GRC suite, passed because implementation took 3 months and cost $45K/year.
- **Must-have:** "If the tool guesses an answer and gets it wrong, I lose trust with our legal team immediately. I need to see which doc each answer came from."

---

## Extraction (for repurposing)

### Status-quo alternatives (in their words)
- **250-question Excel spreadsheet** dropped in Slack at stage two.
- **Copy-paste from 14 old questionnaires** in a Google Drive folder.
- **Half-outdated Notion wiki.**
- **Manual Slack requests to engineers** for architecture answers.
- **Do nothing:** they evaluated a GRC suite and passed — staying on the manual process is a live alternative.

### Trigger events
- A prospect gets past **stage two** of enterprise sales → the spreadsheet lands.
- A **stale answer almost delayed a $120K renewal** last quarter → the risk became visible.
- **Enterprise deals** create the questionnaire load; not SMB.

### Personas
- **Maya — Champion (Security & Compliance Lead):** carries the work, feels the hours, needs answer provenance to defend to legal.
- **David — Economic Buyer (VP Eng):** carries the cost — senior engineers pulled from sprints, and a $120K renewal at risk. Note: his pain is *not* the spreadsheet; it's the engineer time and the near-miss.

### Verbatim quotes (word-for-word — do not edit)
- **Pain:** "Every time enterprise sales gets a prospect past stage two, a 250-question Excel spreadsheet lands in my Slack."
- **Pain (cost):** "I spend 6 to 8 hours copying and pasting from old spreadsheets and bugging engineers on Slack for architecture answers."
- **Pain (buyer's own reframe):** "My biggest headache isn't the spreadsheet—it's pulling two senior engineers out of sprint work every week to verify encryption details."
- **Risk:** "Last quarter a stale answer almost delayed a $120K renewal."
- **Objection / trust requirement:** "If the tool guesses an answer and gets it wrong, I lose trust with our legal team immediately."
- **Must-have:** "I need to see which doc each answer came from."
- **Attribution:** Maya (Champion) and David (Economic Buyer), this call, [date]. Complete.

### Proof present in input
- **6–8 hours** per questionnaire (Maya, stated — no baseline given, don't compute a %).
- **Two senior engineers** pulled weekly (David, stated).
- **$120K renewal** nearly delayed (David, stated — "almost," not "lost").
- **14 past questionnaires** in the Drive folder (stated).
- **$45K/year and 3 months** for the GRC suite they rejected (stated — a competitor alternative, not our proof).
- **"250-question"** spreadsheet (stated).
- **Not in input:** win rates, time-to-complete after using the product, customer count, any post-purchase metric. → `[PROOF NEEDED]`

### Objections & hesitations
- **Trust in automated answers:** "If the tool guesses an answer and gets it wrong, I lose trust with our legal team immediately." → needs source provenance, not confidence scores.
- **Implementation cost/time:** rejected GRC suite at 3 months / $45K a year. → implies a low-setup, low-price expectation.
- **Legal defensibility:** answers must be traceable to a doc.

### Notes for the positioning skill
- **David's pain ≠ Maya's pain.** The matrix must differentiate: Maya = hours and provenance; David = engineer time and revenue risk. Do not give them the same headline.
- **"Almost delayed" ≠ "delayed."** Preserve the hedge — do not upgrade to "$120K renewal saved."
- **The GRC rejection is a competitive alternative, not proof of our value.** Use it in the canvas's alternatives row, not the proof row.
- **One persona pair, no end user.** Operator/end-user language is absent from this call — flag as a coverage gap, don't invent it.

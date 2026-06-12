---
name: postmortem-synthesizer
description: Use after any bug that took >30 minutes to diagnose, needed multiple attempts, or made you think "we had this before". Writes a short, checklist-style postmortem so future-you skips the same bug in 30 seconds.
---

After any bug that took >30 minutes to diagnose, write a short postmortem so future-me doesn't repeat it. Keep it brief — checklists beat essays.

FORMAT (memory/postmortems/<area>.md or docs/postmortem-<area>.md):

---
name: feedback-<area>
description: "1-sentence scar text"
---

## Symptom
What was broken? 1-2 sentences.

## Root cause
What was actually wrong? 1 sentence.

## Fix
What repairs it? Code snippet if useful.

## Preventive rule
ONE rule that protects future-me from the same bug.

TRIGGERS TO WRITE
- The bug took longer than 30 minutes.
- You said "we had this before" while debugging.
- The bug came from a non-obvious interaction (e.g. cookie comma-joining, async/sync confusion, encoding quirk).
- A library or platform behaved differently than its docs suggest.

GOOD EXAMPLES from the source project
- feedback_pdf_unicode.md (WinAnsi encoding traps in pdf-lib)
- feedback_browser_rendering.md (11-layer CF puppeteer debug session)
- feedback_pages_deploy.md (always use --branch staging)

GOAL
A new contributor (or future-me after a sabbatical) reads the index and skims past the same bug in 30 seconds instead of 3 hours. Before any debugging session, check this folder first.

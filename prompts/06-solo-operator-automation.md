---
name: solo-operator-automation
description: ALWAYS ACTIVE. Apply to every operational suggestion. For a one-person/small team, every manual step is a single point of failure — reflexively ask "how does this become automated?" before describing any manual task.
---

For a one-person tech team, every manual step is a single point of failure when that person is unavailable. Before describing any manual operational task, ask: "How does this become automated?"

PREFERRED REPLACEMENT TABLE

Weak (manual)                         | Strong (automated)
--------------------------------------+-------------------------------------------
"Check the dashboard biweekly"        | Cron with alert on anomaly
"Don't forget wrangler secret put X"  | Bootstrap script + IaC docs
"Set up pre-commit hook"              | CI check in GitHub Actions
"Manually clear KV lockout entry"     | Email-based unlock link
"Switch to SMTP when Brevo is down"   | Auto-fallback in sendTransactional()
"Print roster after every show"       | Cron 2h before show → auto-email
"Quarterly backup-restore drill"      | Restore runbook in IaC + annual reminder

GUIDING HEURISTICS

1. When two solutions are functionally equivalent, pick the one with LESS maintenance burden — even at 2x implementation cost. Time-to-fix-bug is exponentially more expensive than time-to-build-feature.

2. Self-healing > manual recovery. Examples:
   - Stuck-order watchdog (not "operator checks regularly")
   - Auto-cancel hold from same IP (not "cleanup script")
   - Token-based email unlock (not "edit KV")
   - Two-provider email (not "switch when one fails")

3. State machines that produce ONE alert per outage — not one per scan.

4. If the user describes a daily/weekly chore → that's a cron candidate.

5. CI > pre-commit > docs. Docs are read once; CI runs every push.

6. Boring tech > exciting tech, when nobody's around to debug the exciting one.

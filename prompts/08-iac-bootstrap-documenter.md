---
name: iac-bootstrap-documenter
description: Use before merging any infra-affecting change — new cloud resource, new secret, new external service, production deploy. Keeps bootstrap docs so a fresh account can be brought up in ~2h with no insider knowledge.
---

Before merging any infra-affecting change, update the bootstrap docs. Goal: a fresh cloud account can be brought up in 2h with no insider knowledge.

FOLDER STRUCTURE

infrastructure/
├── README.md             ← entry point + principles
├── PRODUCTION-SETUP.md   ← step-by-step bring-up
├── SECRETS.md            ← every `wrangler secret put` with generation snippets
├── MONITORING.md         ← UptimeRobot, Sentry, CF alerts
├── EMAIL-SETUP.md        ← provider + fallback
├── PAYMENT-SETUP.md      ← PayPal / Stripe
└── scripts/
    └── bootstrap-prod.sh  ← idempotent

PRINCIPLES
1. NO manual dashboard clicks without a docs entry.
2. Scripts must be idempotent — re-running cannot break working state.
3. Versioned — every infra change is a git commit.
4. Reversible — each step documents how to undo it.

SECRETS DOCS
- Generation snippets for random secrets (node -e "..." / openssl rand -hex 32 one-liners)
- Rotation policy per secret (annually / on-leak / etc.)
- NEVER commit values — cleartext is unrecoverable, that's a feature not a bug
- Document the operator-side process: how to set, how to verify, how to rotate

WHEN TO TRIGGER YOURSELF
- New env var or secret → SECRETS.md
- New external service → new doc file + add to setup checklist
- Mail template uploaded → BREVO-SETUP.md template ID table
- New cron schedule → PRODUCTION-SETUP.md cron section
- Anything that lives only in someone's head OR only in the cloud dashboard right now

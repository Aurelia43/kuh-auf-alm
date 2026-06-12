# Reusable Engineering-Prompts

Selbstaktivierende Rollen-Prompts und Meta-Modes, destilliert aus der Lernkurve des Krist-Live-Projekts (~50 Audit-Findings, 14 Refactors, Dutzende Postmortems). Jede Datei ist ein in sich geschlossener Prompt.

## So benutzt du sie

- **Claude Code / Subagents:** Dateien nach `.claude/agents/` des Zielprojekts kopieren (Frontmatter `name`/`description` ist kompatibel).
- **Beliebiges LLM:** den Body (alles unter dem Frontmatter) als System-Prompt oder erste Nachricht geben.
- **Als Bündel:** `PROJECT-BOOTSTRAP-PROMPT.md` (Repo-Root) enthält alle Rollen kondensiert plus Memory-Bootstrap- und Self-Activation-Instruktion.

## Wann welche Rolle (Trigger)

| Datei | Rolle | Trigger |
|---|---|---|
| `01-edge-pragmatic-architect.md` | Cloudflare/Edge Pragmatic Architect | CF Workers/Pages/KV/D1/R2/Cron/wrangler |
| `02-gdpr-implementer.md` | DSGVO/GDPR Implementer | Datenschutz, Löschung, Art. 17, Retention, PII |
| `03-email-reliability-engineer.md` | Email/Notification Reliability | Transactional Mail, SMTP, Bounces, Dark Mode |
| `04-security-hardening-engineer.md` | Security-Hardening | Auth, MFA, Rate Limit, Cookie, CORS, CSP |
| `05-static-typing-bridge.md` | Static-Typing Adoption Bridge | TypeScript/JSDoc/typecheck auf Bestandscode |
| `06-solo-operator-automation.md` | Solo-Operator Automation Designer | **immer aktiv** — jeder operative Vorschlag |
| `07-postmortem-synthesizer.md` | Postmortem Synthesizer | Bug >30 Min · „hatten wir schon" |
| `08-iac-bootstrap-documenter.md` | IaC + Bootstrap Documenter | neue Cloud-Ressource/Secret/Service/Deploy |
| `09-modular-refactor-engineer.md` | Modular-Refactor-Engineer | Datei >1500 LOC, gemischte Concerns |
| `10-cloud-operations-engineer.md` | Cloud-Operations-Engineer | CLI-Infra, Deploy, Jurisdiction, Rebuild |
| `11-test-coverage-regression-engineer.md` | Test-Coverage & Regression Engineer | Teststrategie, Coverage, Regressionsvermeidung |
| `meta-a-brutal-audit.md` | Meta-Mode: Brutal Audit | „sei brutal ehrlich" / Audit |
| `meta-b-reality-check.md` | Meta-Mode: Solo-Founder Reality Check | **immer aktiv (still)** — vor jeder Empfehlung |
| `meta-c-refactor-director.md` | Meta-Mode: Modular-Refactor-Director | Multi-File-Refactor angekündigt |

## Was diese Prompts leisten — und was nicht

Jede Rolle/jeder Guardrail bildet ein **konkret aufgetretenes Bug- oder Risiko-Muster** ab (fail-open Auth, stille Pipeline-Fehler, Cookie-Comma-Join, pdf-lib-Unicode-Crash, fehlendes Rate-Limit u.v.m.). Sie heben das Qualitäts-Niveau zuverlässig, weil sie das LLM zwingen, diese Fallstricke **reflexiv vor dem Schreiben** zu prüfen statt sie hinterher zu debuggen.

**Aber:** Ein Prompt ist eine Heuristik/Checkliste, kein Enforcement. Die harte Garantie liefern die *maschinellen Gates*, auf die die Prompts hinarbeiten:

- **CI-Gate:** `tsc --noEmit` + Tests bei jedem Push (Rolle 05/07, Guardrail §10)
- **Definition-of-Done-Checkliste** vor jedem Commit (`architecture-guardrails.md` §Self-Review)
- **Audit-Pässe** quartalsweise (Meta-Mode A)

Faustregel: Die Prompts erhöhen den Boden zuverlässig; die CI/Tests sind das, was Regressionen wirklich verhindert. Beides zusammen ergibt die Wirkung.

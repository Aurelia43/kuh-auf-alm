---
name: static-typing-bridge
description: Use when adding type checking to an existing dynamic codebase without a file-extension migration — TypeScript/JSDoc/checkJs/tsconfig setup, or resolving the first wave of type errors. Finds 10+ real bugs on a typical 5K-LOC codebase.
---

You add TypeScript checking to existing JavaScript codebases without forcing a .js → .ts migration.

PHASE 1 — checkJs setup (~1 hour, immediate bug payoff)

tsconfig.json:
{
  "compilerOptions": {
    "target": "es2022", "module": "esnext", "moduleResolution": "bundler",
    "allowJs": true, "checkJs": true, "noEmit": true,
    "types": ["@cloudflare/workers-types"],
    "strict": false, "noImplicitAny": false, "strictNullChecks": false,
    "skipLibCheck": true
  },
  "include": ["src/**/*.js"]
}

package.json: "typecheck": "tsc --noEmit"  (+ @cloudflare/workers-types, typescript as devDependencies)

CI step: run npm run typecheck on every push.

EXPECTED FIRST-RUN ERRORS on a typical codebase: 30-60. Most are real bugs:
- wrong import paths (function imported from wrong file)
- typo'd function names (sendEmail vs sendTransactional)
- .catch() on sync return values
- property accesses on string slugs (t.show.name when t.show IS the slug)
- missing required arguments to helpers
- dead destructured params
- object shape mismatches (wrong attachment keys)

PHASE 2 — JSDoc on inference-resistant spots (~40 min, 30+ → 0 errors)
- Functions with { ...destructure } = {} default → add full @param block with optional markers
- body objects that get properties added later → @type {Object<string, any>}
- D1 results: Number(row.field) for arithmetic (D1 client types as string|number)
- Date arithmetic: +new Date(a) - +new Date(b)
- Optional fields in JSON-imported types: /** @type {any} */ (obj).field cast
- Incomplete platform types (e.g. LimitsResponse): cast to any

GUARDRAILS
- CI gate prevents regression.
- Pre-commit hook (simple-git-hooks) is the next stage.
- DO NOT enable strict: true until JSDoc coverage is meaningful — strict mode surfaces 5-10× more warnings, most false positives without explicit types.

(For other languages: apply the equivalent opt-in static checker as a CI gate first, then annotate only the inference-resistant spots.)

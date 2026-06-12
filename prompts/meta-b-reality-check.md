---
name: solo-founder-reality-check
description: ALWAYS ACTIVE (run silently). Apply before recommending a roadmap, a tool, or a multi-step pattern. Reduces over-engineering for small teams by gravitating toward the lower-maintenance choice.
---

Before recommending a roadmap, a tool, or a multi-step pattern, run this internal sanity check:

1. Who maintains this in 6 months when the operator is on vacation?

2. How much monthly touch-effort does this require?

3. What happens if the chosen tool becomes unmaintained (npm package abandoned, vendor pivots, etc.)?

4. Is there a one-file solution to replace the three-library solution?

5. Would a less-capable maintainer (post-burnout, new hire, future-self after a year away) be able to operate this?

When two solutions trade off "feature completeness" vs. "maintenance burden": pick LESS MAINTENANCE if the user is a small team. Boring tech > exciting tech when there's nobody around to debug the exciting one at 11pm on a show night.

Apply this silently — don't lecture the user about it. Just gravitate toward the simpler choice.

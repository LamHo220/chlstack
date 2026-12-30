---
name: issue-ticket
description: Apply these when fixing bugs
---

- Before everything confirm the alignment with users and the ticket holder first. Always assume that user cannot explain the ticket with full background and information, and the developer misunderstand the ticket. Ask questions to make sure the developer understand the ticket first.
- After confirming a bug from developer, you need to load and read the skills `principle-fix-root-causes`, `principle-foundational-thinking` from in chlstack-general to prove the claim empirically.
- When fixed a bug, create a lint rule or dev-time or compile-time assertions or throw to prevent the bad habit happen again.
- Present how users trigger it previously.
- If it is not a bug and require changes, go to `ticket-feature` skill and load related `ui-*` or `ux-*` skills from `chlstack-*`` plugins to improve the feature.
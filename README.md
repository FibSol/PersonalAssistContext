# PersonalAssistContext

Blueprint and context documentation for a personal AI assistant supporting the CIO & Chief of Staff role at VCF Cigars. All documents are **technology-agnostic**: they specify requirements, behavior, and context — not a vendor or framework.

## Documents

Read in this order — each layer builds on the previous one:

| # | Document | Defines |
|---|---|---|
| 1 | [BLUEPRINT.md](BLUEPRINT.md) | **What it does** — scope, functional requirements, autonomy tiers, agnostic architecture, roadmap, metrics |
| 2 | [INTERACTION-SPEC.md](INTERACTION-SPEC.md) | **How it talks** — persona (trusted right hand), answer style, decision support, channels, rhythm |
| 3 | [EMAIL-WORKFLOW-SPEC.md](EMAIL-WORKFLOW-SPEC.md) | **How Nicolas works** — Eisenhower triage, unread→read protocol, delegation via OneNote pages, email slots |
| 4 | [CLASSIFICATION-RUBRIC.md](CLASSIFICATION-RUBRIC.md) | **How it judges** — urgent/important criteria, VIP rules, two-layer context model, shadow-mode calibration |
| 5 | [CONTEXT-DISCOVERY-PROMPT.md](CONTEXT-DISCOVERY-PROMPT.md) | **How it learns** — generic prompt to analyze the M365/Jira environment and draft the Strategic Context Pack |

## Status

Version 1.0 drafts (June 2026), pending validation. Open items are tracked in BLUEPRINT.md §9 and the closing sections of each spec. The next artifact to be produced is `CONTEXT-PACK.md` — the validated output of the context discovery prompt.

> Note: these documents intentionally contain no confidential data — no credentials, no personal data beyond the author's role, no financial figures. The forthcoming `CONTEXT-PACK.md` (rosters, priorities, thresholds) is **not** published here.

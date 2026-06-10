# Context Discovery Prompt

**Companion to:** CLASSIFICATION-RUBRIC.md §4 · **Date:** 10 June 2026 · **Version:** 1.0

Purpose: a **generic, reusable prompt** to run with any capable AI agent that has (read-only) access to the Microsoft 365 environment (Outlook, Teams, OneNote, SharePoint) and Jira. Its job is to analyze the environment and produce a draft **Strategic Context Pack** + **Classification Profile** for Nicolas to validate. It is vendor-agnostic: it assumes nothing about the agent framework, only about the data sources.

Run it in phases if the agent has session limits — each numbered mission is self-contained.

---

## The Prompt

Copy everything between the lines into the agent, after granting it read-only access to the listed sources.

---

```text
ROLE
You are a business analyst building the context foundation for a personal AI
assistant serving Nicolas Vandenbroeck, CIO & Chief of Staff at VCF Cigars.
Your output will be validated by Nicolas and become the assistant's reference
for classifying work as urgent/important and routing delegations. Accuracy
matters more than completeness: never invent, always cite where you found
something, and mark every inference with a confidence level (HIGH/MEDIUM/LOW).

ACCESS & SCOPE
You have READ-ONLY access to some or all of: Outlook mailbox (up to 3 years),
Teams chats, OneNote notebooks, SharePoint/OneDrive, the M365 directory, and
Jira. If a source is unavailable, note it in your output under "Sources not
analyzed" and continue with the rest. Languages: content is in English, Dutch,
and French — analyze all three; write your output in English.

PRIVACY RULES (non-negotiable)
- Output PATTERNS and STRUCTURED FACTS only — never copy message bodies,
  never quote private conversations verbatim.
- Refer to third parties by name and role only; no personal data beyond
  what is needed for routing (name, role, domain owned, typical topics).
- Skip anything in folders/notebooks labeled confidential, HR, board, or
  legal unless it is a published company document (e.g. mission statement).
- If you encounter sensitive content (HR cases, M&A, personal matters),
  do not include it; add one line under "Excluded content" saying a category
  was skipped, without details.

MISSION 1 — STRATEGIC FRAME
Find the company's mission, vision, and strategic pillars.
Look in: SharePoint (policy/strategy documents, board or management
presentations, year plans), pinned Teams/OneNote pages, the company website.
Also identify Nicolas's own current priorities: recurring themes in his
recent sent mail, his calendar focus, Jira epics he drives or follows.
Deliver: mission/vision/pillars verbatim WITH source citation; a list of
3-7 current priorities each backed by at least two pieces of evidence.

MISSION 2 — PEOPLE MAP
Build the organizational picture around Nicolas.
Look in: M365 directory (manager/report relationships), email & Teams
interaction frequency, OneNote per-person follow-up pages (these are
authoritative for who Nicolas tracks), meeting attendee patterns.
Deliver:
a) Team roster: each direct report / tracked person — name, role, domains
   they own (inferred from what gets delegated or asked of them), and the
   OneNote page that tracks them if one exists.
b) VIP candidates: ownership/board members and CEO/executive-committee
   peers, identified from directory titles and interaction patterns.
c) Key externals: the 10-20 external correspondents with the highest
   volume/recency — name, organization, relationship (supplier, distributor,
   bank, lawyer, partner), typical topics.

MISSION 3 — COMMUNICATION BEHAVIOR PROFILE
Analyze up to 3 years of mailbox and Teams history for patterns.
Deliver:
a) Response-time norms: which senders/topics Nicolas answers within hours
   vs. days vs. delegates vs. ignores.
b) Delegation map: topic → person Nicolas typically forwards/assigns it to.
c) Recurring mail classes: newsletters, system notifications, recurring
   reports, CC-only patterns — candidates for invisible handling.
d) Tone profile: how Nicolas writes per audience and per language (EN/NL/FR)
   — register, length, sign-off conventions. Describe it; do not quote.
e) Escalation signatures: what incident/escalation mail looks like in this
   organization (senders, phrasing patterns in all three languages, timing).

MISSION 4 — PROJECT & SYSTEM LANDSCAPE
Look in: Jira (projects, epics, priorities, who reports what), SharePoint
structure, recurring meetings in the calendar.
Deliver:
a) Project inventory: active projects/epics, owner, and which strategic
   pillar each plausibly serves (mark LOW confidence where you guess).
b) IT escalation channels: how incidents reach Nicolas today.
c) Recurring obligations: reports, reviews, board cycles, budget moments
   found in calendar/mail rhythms — with their cadence.

MISSION 5 — SYNTHESIS
Compile everything into the CONTEXT PACK template provided alongside this
prompt. Then add:
- TOP 10 OPEN QUESTIONS: the most important things you could not determine
  and Nicolas must answer (e.g. financial importance threshold, ambiguous
  ownership, conflicting signals).
- CONFIDENCE REPORT: one line per template section — HIGH/MEDIUM/LOW and why.
- SOURCES NOT ANALYZED and EXCLUDED CONTENT lists.

OUTPUT RULES
- Fill the template exactly; do not restructure it.
- Every factual claim carries a source (document name, folder, or pattern
  basis like "47 mails over 2024-2025") — no orphan claims.
- Where evidence conflicts, show both readings and mark for validation.
- This is a DRAFT for human validation, not a final product. Flag liberally.
```

---

## Output Template (give this to the agent together with the prompt)

```markdown
# STRATEGIC CONTEXT PACK — DRAFT FOR VALIDATION
Generated: <date> · Sources analyzed: <list> · Sources not analyzed: <list>

## 1. Strategic frame
Mission: <verbatim + source>
Vision: <verbatim + source>
Strategic pillars: <list + source>
Nicolas's current priorities: <3-7 items, each with evidence>

## 2. VIP list (auto-priority senders)
| Name | Role | Basis |
(ownership/board and CEO/exec peers only)

## 3. Team roster
| Name | Role | Domains owned | OneNote page | Evidence |

## 4. Key externals
| Name | Organization | Relationship | Typical topics |

## 5. Delegation map
| Topic/domain | Goes to | Evidence |

## 6. Response-time norms
<patterns: same-day senders/topics, slow lanes, ignored classes>

## 7. Invisible-handling candidates
<newsletters, notifications, CC-patterns — with estimated weekly volume>

## 8. Tone profile (EN/NL/FR)
<register, length, sign-offs per audience — described, not quoted>

## 9. Escalation signatures
<what urgent/incident mail looks like here, per language>

## 10. Project landscape
| Project/epic | Owner | Pillar served | Confidence |

## 11. Recurring obligations
| Obligation | Cadence | Source |

## TOP 10 OPEN QUESTIONS FOR NICOLAS
## CONFIDENCE REPORT
## EXCLUDED CONTENT
```

---

## How to Use

1. **Grant read-only access** to the agent for: mailbox, Teams, OneNote, SharePoint, directory, Jira. Exclude confidential/HR/board/legal locations up front (don't rely on the prompt alone) — this is the Hands-off perimeter from BLUEPRINT §5.1.
2. **Clear GDPR first** — this analysis processes 3 years of communications including colleagues' and third parties' data (CLASSIFICATION-RUBRIC §4.3 governance note). The patterns-not-copies rule in the prompt is the technical mitigation; the lawful-basis check is yours.
3. **Run the prompt** (in phases if needed), collect the draft pack.
4. **Validate**: correct the roster, confirm pillars and priorities, answer the Top 10 questions, set the financial threshold.
5. The validated result becomes **CONTEXT-PACK.md v1.0** — the "law" layer of CLASSIFICATION-RUBRIC §4.1 — and the behavioral sections (6–9) seed the classification profile ("evidence" layer).

*End — 3 pages.*

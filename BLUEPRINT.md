# Personal Assistant Blueprint — CIO & Chief of Staff, VCF Cigars

**Document type:** Business Analysis & Solution Blueprint (technology-agnostic)
**Prepared for:** Nicolas Vandenbroeck, CIO & Chief of Staff, VCF Cigars
**Date:** 10 June 2026 · **Version:** 1.0 (Draft for validation)

---

## 1. Executive Summary

Nicolas holds a dual role — CIO and Chief of Staff — which generates a high volume of administrative work across four domains: email & communications, calendar & meetings, cross-departmental projects & follow-ups, and documents & reporting. The core problem identified during discovery is not raw volume alone but **leakage**: commitments made in meetings and email threads are not systematically captured, tracked, or chased, and the administrative load crowds out strategic thinking, colleague support, and R&D work.

This blueprint defines a **personal AI assistant** that operates inside the existing Microsoft 365 + OneNote + Atlassian environment, acts **autonomously on routine tasks** while escalating sensitive ones, communicates with internal colleagues on Nicolas's behalf (never externally without approval), and reports through a **daily morning brief**. It is written in a technology-agnostic way: every capability is expressed as a functional requirement that can be implemented with any agent framework, orchestration platform, or model provider.

**Delivery approach:** Phase 1 targets **email + calendar** (highest volume), Phase 2 adds the **commitment tracker** (highest pain), Phase 3 extends to projects and reporting.

---

## 2. Context & Stakeholder Profile

| Dimension | Finding |
|---|---|
| Role | CIO & Chief of Staff — constant switching between IT operations and executive support |
| Organization | VCF Cigars (cigar manufacturing/trading; EU-based, international suppliers) |
| Tool ecosystem | Microsoft 365 (Outlook, Teams, SharePoint/OneDrive), OneNote, Jira/Atlassian; significant work also lives in plain files and email |
| Working languages | English, Dutch, French — the assistant must read, write, and switch between all three naturally |
| Primary pain | Commitments fall through the cracks — chiefly those originating in **meetings** and **email threads** |
| Desired posture | Autonomous for routine work; approval required for sensitive or external-facing actions |
| Reporting rhythm | Daily morning brief |
| Success definition | Measurable hours returned per week; growing trust to delegate more; capacity freed for strategic thinking, colleague support, and R&D |

### 2.1 A day-in-the-life problem statement

Action items are agreed verbally in meetings or buried in trilingual email threads. There is no single place where "who owes what, by when" lives. Delegated items are chased manually or not at all. Assembling the picture for any given week requires scanning Outlook, Teams, OneNote, and Jira by hand. The administrative overhead of the dual role consumes hours that should go to strategy and R&D.

---

## 3. Needs Analysis

### 3.1 Prioritized capability domains

| # | Domain | Need | Pain weight |
|---|---|---|---|
| 1 | Email & communications | Triage, draft replies (EN/NL/FR), summarize threads, surface what needs a decision | High volume |
| 2 | Calendar & meetings | Scheduling, conflict resolution, meeting prep briefs, minutes, action-item extraction | High volume |
| 3 | Commitments & follow-ups | Capture every commitment from meetings and email; track to closure; chase internal owners | **Highest pain** |
| 4 | Projects & reporting | Cross-department status tracking (incl. Jira), recurring reports, document drafting | Medium |

### 3.2 Guiding principles derived from discovery

1. **Nothing gets lost.** Every commitment detected in a meeting note or email thread enters a tracked register with an owner and a due date.
2. **Autonomy with a perimeter.** Routine, low-risk, internal actions run automatically; external communication and sensitive content always require approval.
3. **One heartbeat.** The daily morning brief is the single trusted summary; Nicolas should never need to ask "what's open?"
4. **Trust is earned incrementally.** The assistant's autonomy expands domain by domain as accuracy is demonstrated — this is an explicit roadmap mechanism, not an afterthought.
5. **Trilingual by default.** Language detection and response in kind (EN/NL/FR) is a baseline requirement, not a feature.

---

## 4. Functional Requirements

Requirements use MoSCoW priority (M = must, S = should, C = could) and are implementation-agnostic.

### 4.1 Email & Communications (Phase 1)

| ID | Requirement | Prio |
|---|---|---|
| EM-1 | Triage inbox per the Eisenhower workflow defined in EMAIL-WORKFLOW-SPEC.md (unread = action for Nicolas; plan / delegate / information for the rest) | M |
| EM-2 | Draft replies in the thread's language (EN/NL/FR), matching Nicolas's tone | M |
| EM-3 | Send routine **internal** replies and follow-ups autonomously; queue **external** drafts for approval | M |
| EM-4 | Summarize long threads on demand and in the daily brief | M |
| EM-5 | Detect commitments/requests in threads and hand them to the commitment register (see 4.3) | M |
| EM-6 | Flag emails that have waited on Nicolas (or on others) beyond a threshold | S |
| EM-7 | Handle Teams private messages through the same pipeline as email — ingest into context and register, same triage rules, answer routine internal DMs via a clearly identified assistant identity (EMAIL-WORKFLOW-SPEC §7) | M |

### 4.2 Calendar & Meetings (Phase 1)

| ID | Requirement | Prio |
|---|---|---|
| CA-1 | Schedule and reschedule internal meetings autonomously within defined working-hours rules | M |
| CA-2 | Prepare a meeting brief before each meeting: participants, history, open items, relevant documents | M |
| CA-3 | Produce minutes from meeting notes/transcripts and extract decisions + action items | M |
| CA-4 | Protect focus blocks for strategic/R&D work; negotiate conflicts | S |
| CA-5 | External meeting proposals are drafted but sent only after approval | M |

### 4.3 Commitment Register (Phase 2 — the anti-leak engine)

| ID | Requirement | Prio |
|---|---|---|
| CR-1 | Maintain a single register of commitments: description, owner, source (meeting/email), due date, status | M |
| CR-2 | Auto-capture candidates from meeting minutes (CA-3) and email threads (EM-5); Nicolas confirms or dismisses with one action | M |
| CR-3 | Chase internal owners automatically with polite, escalating reminders, identified as sent on Nicolas's behalf | M |
| CR-4 | Track Nicolas's own commitments to others and remind him before they slip | M |
| CR-5 | Sync IT-related items bidirectionally with Jira where a ticket exists | S |
| CR-6 | Weekly hygiene pass: stale items surfaced for close/renew/escalate decision | S |

### 4.4 Projects, Documents & Reporting (Phase 3)

| ID | Requirement | Prio |
|---|---|---|
| PR-1 | Aggregate status across departments and Jira into recurring status reports | M |
| PR-2 | Draft recurring documents (memos, board inputs, policies) from templates and source material | S |
| PR-3 | Search and retrieve across SharePoint, OneDrive, OneNote, and email as one knowledge surface | S |
| PR-4 | Support R&D and colleague-support tasks with research summaries and document prep | C |

### 4.5 Daily Morning Brief (cross-cutting, from Phase 1)

One message each working morning containing: today's agenda with prep links; commitments due/overdue (mine and others'); emails awaiting decision; actions the assistant took autonomously since the last brief (audit trail); items awaiting approval.

---

## 5. Operating Model: Autonomy, Trust & Governance

### 5.1 Autonomy tiers

| Tier | Scope | Examples |
|---|---|---|
| **Act** (autonomous) | Routine, internal, reversible | Internal scheduling, reminder emails to colleagues, triage, filing, brief generation |
| **Draft** (approval required) | External-facing or judgment-heavy | Emails to suppliers/partners, external meeting proposals, document publication |
| **Hands-off** (restricted) | Confidential executive content | Board, HR, M&A, sensitive financial material — excluded from the assistant's reach until a restricted tier is explicitly designed |

Every autonomous action is logged and surfaced in the morning brief — **transparency is the mechanism that grows trust**, which in turn unlocks tier promotions (e.g., moving external follow-ups from Draft to Act after 3 months of clean operation).

### 5.2 Governance & data constraints

- **Tenant boundary:** company data remains within the Microsoft 365 / approved-cloud perimeter; no AI service with data retention outside it.
- **GDPR:** the assistant touches employee and customer personal data — lawful basis, minimization, and the ability to purge must be designed in.
- **Confidentiality tiering:** a content classifier (or simple folder/label conventions) keeps Hands-off material out of the assistant's context.
- **Auditability:** every action (read, draft, send, chase) is logged with timestamp and rationale.
- Governance is applied **pragmatically**: these are design principles for the build, with formal policies hardened during the project rather than blocking it.

---

## 6. Agnostic Agent Architecture

The blueprint deliberately avoids naming model vendors or frameworks. Any implementation must provide these five layers:

```
┌────────────────────────────────────────────────────────┐
│ 5. GOVERNANCE     audit log · autonomy tiers · approvals│
├────────────────────────────────────────────────────────┤
│ 4. INTERACTION    daily brief · chat interface · alerts │
├────────────────────────────────────────────────────────┤
│ 3. REASONING      triage · drafting · extraction ·      │
│    (agent core)   planning · multilingual NLU/NLG       │
├────────────────────────────────────────────────────────┤
│ 2. MEMORY         commitment register · preferences ·   │
│                   tone profile · org/people context     │
├────────────────────────────────────────────────────────┤
│ 1. INTEGRATION    Outlook mail/calendar · Teams ·       │
│    (connectors)   OneNote · SharePoint/files · Jira     │
└────────────────────────────────────────────────────────┘
```

**Layer notes for any builder:**

1. **Integration** — use standard connector protocols (e.g., Graph-style APIs, MCP-style tool servers, or platform-native connectors). Each connector is independently replaceable.
2. **Memory** — the commitment register is the system of record and must be a durable, queryable store (a SharePoint list, database, or Jira project all qualify) — *not* the model's conversation context. Preferences and tone profile are versioned configuration.
3. **Reasoning** — one orchestrating agent with specialized skills (triage, drafting, extraction, scheduling) is preferred over many independent agents at this scale; the orchestrator decides tier (Act/Draft/Hands-off) before any tool call.
4. **Interaction** — the morning brief is push (email or Teams); ad-hoc requests are pull (chat). Approvals must be one-click.
5. **Governance** — tier rules are enforced **in the action layer** (the tool gateway), not by model instructions alone: a send-external tool simply does not exist in Act mode.

---

## 7. Roadmap

| Phase | Scope | Key requirements | Exit criterion |
|---|---|---|---|
| **1. Email + Calendar** (start) | Triage, drafting, internal autonomous send, scheduling, meeting briefs & minutes, morning brief v1 | EM-1…6, CA-1…5 | Nicolas trusts triage and internal sends; measurable time saved on inbox/agenda |
| **2. Commitment Register** | Capture from minutes & threads, internal chasing, brief v2 with commitments | CR-1…6 | Zero known lost commitments over a 4-week window |
| **3. Projects & Reporting** | Jira aggregation, recurring reports, document drafting, knowledge search | PR-1…4 | Recurring reports produced with light review only |
| **4. Autonomy expansion** | Tier promotions based on audit history; restricted-tier design for confidential content | — | Documented trust review every quarter |

---

## 8. Success Metrics & Risks

**Metrics (review at 3 and 6 months):**

- **Hours returned:** self-reported + measured admin time, target ≥ 5 h/week by month 3.
- **Leakage:** commitments lost per month → trending to zero after Phase 2.
- **Autonomy ratio:** % of actions executed in Act tier without correction (target > 95% accuracy before any tier promotion).
- **Strategic capacity:** qualitative — time available for strategy, colleague support, and R&D tasks.

**Top risks:**

| Risk | Mitigation |
|---|---|
| Over-chasing annoys colleagues | Tone guidelines, escalation ladder, per-person frequency caps |
| Wrong-language or off-tone drafts erode trust | Tone profile trained on Nicolas's sent mail; Draft tier until accuracy proven |
| Confidential content reaches the assistant | Hands-off tier enforced at connector level (labels/folders excluded) |
| Register becomes a second backlog nobody trusts | One register, auto-fed, weekly hygiene pass (CR-6), no manual double entry |
| Tool/vendor lock-in | Agnostic layering (§6); connectors and model are independently swappable |

---

## 9. Open Questions for Next Workshop

> Updated status of these questions is maintained in EMAIL-WORKFLOW-SPEC.md §9.

1. ~~Which meeting capture source is available?~~ **Resolved:** Teams transcription + OneNote notes + voice debrief.
2. Who else (PA, IT team) should be able to view or feed the commitment register? (Team members see their own OneNote follow-up pages.)
3. What labels/folders define the confidential Hands-off perimeter in practice?
4. ~~Approval channel preference?~~ Largely resolved by INTERACTION-SPEC §5; confirm one-click mechanics during build.
5. ~~Hosting envelope~~ **Deferred by decision:** IT/legal validates during the project; blueprint stays agnostic.
6. **New:** validate the Eisenhower mapping (urgent→plan / important→delegate) — see EMAIL-WORKFLOW-SPEC §2.
7. **New:** validate the directory-bootstrapped team roster (names, roles, owned domains).

*End of blueprint — 5 pages.*

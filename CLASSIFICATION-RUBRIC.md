# Classification Rubric & Context Model

**Companion to:** EMAIL-WORKFLOW-SPEC.md v1.0 · **Date:** 10 June 2026 · **Version:** 1.0 (Draft for validation)

Defines the criteria by which the assistant decides *urgent?* and *important?*, and the context model that makes those decisions possible. Applies to email first, but the same rubric classifies action items from meetings, Teams, and any future channel.

---

## 1. Urgency Criteria

A mail is **URGENT** when at least one holds:

| # | Criterion | Detection signals |
|---|---|---|
| U1 | **Incident / escalation** — something is broken or escalating now: IT outage, security event, customer/supplier escalation | Monitoring alerts, escalation keywords (EN/NL/FR), ticket-priority fields in Jira, sender tone shift, repeated follow-ups in short succession |
| U2 | **Hard deadline ≤ 48h** — an explicit date/time within ~2 working days | Dates extracted from body/subject, deadlines known from thread or project context, calendar proximity |
| U3 | **Same-day-expectation sender** — the sender implicitly expects a response within the day | Sender ∈ VIP list (§3) combined with a direct question or request addressed to Nicolas |

Not urgent by itself: someone merely waiting, a long thread heating up, or a "quick question." Urgency requires one of the three triggers above.

## 2. Importance Criteria

A mail is **IMPORTANT** when at least one holds:

| # | Criterion | Detection signals |
|---|---|---|
| I1 | **Strategic pillars** — touches the company mission, vision, or one of the defined strategic pillars / Nicolas's quarter goals | Match against the Context Pack (§4.1); project names; Jira epics linked to strategic initiatives |
| I2 | **Money / commitments** — financial impact, contracts, vendor commitments, budget decisions | Amounts in body/attachments, contract vocabulary, known vendor/legal senders, signature requests |
| I3 | **Risk / legal / compliance** — legal exposure, compliance, security, reputation | Legal/compliance senders and vocabulary, GDPR/audit/insurance topics, security advisories |
| I4 | **Only-Nicolas decisions** — people matters, organizational decisions, anything nobody else has the mandate for | HR/organizational vocabulary, confidential markers, requests explicitly asking for *his* decision rather than information |

Everything failing both tests is **information** (read, digested, filed).

## 3. VIP Senders

Senders that automatically raise priority — a direct ask from them is never "information":

- **Ownership / board** — always at least Important.
- **CEO / executive committee peers** — always at least Important; combined with a direct question → U3 applies (same-day expectation).

Direct reports and external partners get **no automatic boost** — their mail is classified on content alone. (The assistant may propose additions to the VIP list based on observed response behavior; Nicolas approves.)

## 4. Context Model — how the assistant knows enough to judge

Two layers, explicitly chosen during discovery:

### 4.1 Layer 1 — Strategic Context Pack (anchor)

A compact, Nicolas-validated document containing:

- Company **mission, vision, and strategic pillars** — the reference frame for I1
- Nicolas's current quarter/year priorities
- The VIP list (§3)
- The team roster with owned domains (EMAIL-WORKFLOW-SPEC §4)

This pack is versioned configuration: classification rules cite it, and it changes only with Nicolas's approval. It is the *constitution* — small, stable, authoritative.

### 4.2 Layer 2 — Historical Bootstrap (judgment)

Before going live, the assistant builds its judgment by mining **three years of history** across the sources Nicolas has access to:

| Source | What it learns |
|---|---|
| Mailbox (3 years) | Who Nicolas answers fast vs. slowly; what he delegates and to whom; recurring topics and their typical handling; his tone per audience and language |
| Teams chats | Informal escalation patterns; who asks what; what becomes urgent |
| Meeting history | Recurring meeting structures, decision patterns, who owns which topics |
| OneNote (accessible notebooks) | The per-person follow-up pages; how tasks are phrased and tracked |
| Jira projects | Which projects map to strategic pillars; ticket priorities; IT escalation patterns |

Output of the bootstrap: a **classification profile** — sender map, topic-to-quadrant priors, delegation routing map, response-time norms. The profile is *evidence*, the Context Pack is *law*: where they conflict, the pack wins.

### 4.3 Continuous learning

Every correction Nicolas makes (reclassifying a mail, redirecting a delegation, overriding a draft) is a training signal. The assistant proposes profile updates in batch — never silently drifts — surfaced in the weekly hygiene review.

> **Governance note:** the historical bootstrap processes 3 years of communications containing personal data of employees and third parties. Scope, lawful basis, and retention of the derived profile need a GDPR check before mining starts (links to BLUEPRINT §5.2). The derived profile must store *patterns*, not copies of historic content.

## 5. Decision Flow

For every incoming item:

```
1. Invisible class? (newsletter, CC-only, logistics)        → handle silently, stop
2. VIP sender with direct ask?                               → Important = yes
3. Test U1/U2/U3                                             → urgent? yes/no
4. Test I1/I2/I3/I4 (against Context Pack + profile)         → important? yes/no
5. Route per the Eisenhower matrix (EMAIL-WORKFLOW-SPEC §2)
6. Confidence below threshold on either axis?                → default to
   Urgent+Important (inbox, unread) and say why in one line
```

## 6. Calibration Phase (first 2–4 weeks)

The rubric goes live in **shadow mode** first:

- The assistant classifies everything but routes nothing autonomously — it *proposes* the quadrant, Nicolas confirms or corrects in one click during email slots.
- Target before autonomy: **≥ 95% classification agreement** over a rolling week (consistent with the tier-promotion bar in BLUEPRINT §8).
- Misclassification of an Urgent+Important item as anything else counts double — silent loss is the failure mode this whole system exists to prevent.

## 7. Acceptance Examples

| Incoming | Classification | Why |
|---|---|---|
| CEO: "Can you give me your view on X before tomorrow's meeting?" | **U+I → inbox unread** | VIP direct ask (U3 + I1) |
| Supplier contract renewal, deadline in 3 weeks, €40k/yr | **Important → delegate or inbox per mandate** | I2, no urgency trigger |
| Jira alert: ERP integration down | **U+I or Urgent→plan** | U1; importance depends on impact vs. pillars |
| Colleague CC's Nicolas on a status thread, no ask | **Invisible** | CC-only, no action |
| Newsletter on tobacco regulation changes | **Information — but flagged** | I3 vocabulary may upgrade it; rubric beats source type |

---

## 8. New Open Questions

1. Content of the Strategic Context Pack: mission/vision/pillars text + current priorities — Nicolas to supply or point to the source document.
2. Financial threshold for I2 (above which amount is money automatically "important"?).
3. GDPR validation of the 3-year historical bootstrap (scope, lawful basis, profile retention).
4. Shadow-mode duration and who reviews the weekly accuracy figures.

*End of rubric — 3 pages.*

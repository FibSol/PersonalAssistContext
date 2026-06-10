# Email Triage & Working-Mode Specification

**Companion to:** BLUEPRINT.md v1.0 and INTERACTION-SPEC.md v1.0 · **Date:** 10 June 2026 · **Version:** 1.1 (Draft for validation)

This document specifies *how Nicolas works with email* and therefore how the assistant must triage, route, and close mail. It supersedes the generic triage wording of BLUEPRINT EM-1. As of v1.1, **Teams private messages follow the same pipeline** (§7).

---

## 1. The Core Protocol: Unread → Read

One rule governs everything:

> **Unread = action still required from Nicolas. Read = nothing left for him to do.**
> The assistant's entire email mission is to move mail from unread to read — legitimately.

Consequences for any implementation:

- The assistant **never marks a mail as read** unless the action it carried is genuinely resolved (handled invisibly, delegated and logged, planned, or summarized).
- The assistant **never leaves a mail unread** that it has fully handled.
- The inbox must stay **phone-usable**: no reliance on folders for active mail — Nicolas processes from the unread inbox on mobile. Folders are for closed/filed material only.

## 2. Eisenhower Triage Matrix

Every incoming mail is classified on two axes — urgent? important? — and routed:

| Quadrant | Routing | What the assistant does |
|---|---|---|
| **Urgent + Important** | **Inbox, unread — Nicolas acts** | Stays untouched in the inbox. A ready draft reply is prepared in Outlook Drafts where possible. Surfaces in the morning brief top-3 if competing. |
| **Urgent, not important** | **Plan** | The assistant schedules the handling: books it into an email slot or agenda block, prepares what's needed, marks the mail read once planned. It shows up as a planned item, not as inbox pressure. |
| **Important, not urgent** | **Delegate to team** | Routed to the right team member (see §4). Marked read once delegated and logged. |
| **Neither** | **Information** | Summarized into the information digest, filed, marked read. Never surfaced individually. |

> **Validation note (please confirm):** this mapping follows Nicolas's stated rule — *urgent → plan, important → delegate* — which deliberately inverts the textbook Eisenhower matrix (where important/not-urgent is planned and urgent/not-important is delegated). Implementation will follow the rule as stated here unless corrected.

The criteria for *urgent?* and *important?* — and the context model behind them — are defined in **CLASSIFICATION-RUBRIC.md**. Classification confidence follows the risk-based uncertainty policy (INTERACTION-SPEC §4): when the assistant cannot confidently place a mail, it defaults the item to Urgent + Important (inbox, unread) — false alarms are cheaper than silent loss.

## 3. Processing Rhythm: Fixed Email Slots

- Nicolas processes email in **2–3 fixed slots per day**, placed in his agenda by the assistant (aligned with the check-in slots of INTERACTION-SPEC §6).
- Between slots, the inbox is out of sight: nothing pings except genuine urgency (an Urgent + Important item that cannot wait for the next slot).
- At each slot the assistant presents: unread count and top items, planned-quadrant items due now, delegation forwards awaiting his one-line context if any, and the drafts ready to send.

## 4. Delegation Flow (Important → team)

The assistant must know the team. **Source of truth:** the Microsoft 365 directory/org chart bootstraps the structure; a **roster validated by Nicolas** (name, role, owned domains, delegation notes) refines and overrides it. The roster is versioned configuration.

When a mail is classified *Important → delegate*:

1. **Forward with brief** — the assistant forwards the mail to the right team member with a one-line instruction written in Nicolas's name and tone.
2. **Log to the person's OneNote page** — every team member has a dedicated OneNote page for follow-ups & to-dos (existing practice). The assistant appends the delegated task there: date, task, source mail, expected outcome/due date.
3. **Register entry** — the item enters the commitment register (BLUEPRINT §4.3) with the team member as owner, enabling automatic chasing.
4. **Close the mail** — original marked read: nothing left for Nicolas.

The per-person OneNote pages and the commitment register must stay in sync — OneNote is the human-readable view Nicolas already uses in 1-1s; the register is the tracking engine behind it. One reality, two views; no double entry.

## 5. Invisible Handling (no surfacing, ever)

Authorized for fully silent, autonomous handling:

| Class | Treatment |
|---|---|
| Newsletters & system notifications | Filed; at most a one-line weekly digest |
| CC-only threads with no ask for Nicolas | Filed read, searchable on demand |
| Simple internal acknowledgments | Auto-reply "received, will revert" in Nicolas's name (internal only) |
| Internal meeting logistics | Accept/decline/propose per calendar rules without asking |

All invisible actions appear in the audit trail (morning brief "actions taken" line + on-demand log), per BLUEPRINT §5.

## 6. Drafts

Prepared replies live **in Outlook Drafts**, attached to their thread — native workflow: open, tweak, send. Drafts for external recipients are never sent autonomously (Draft tier); internal routine replies may be sent directly (Act tier) per BLUEPRINT §5.1.

## 7. Teams Private Messages — same rules as mail

Private/direct messages Nicolas receives on Teams enter the **same pipeline as email**:

- **Context, always.** Every incoming DM is ingested: commitments are captured into the register, and content feeds classification context — nothing said in a Teams chat is lost.
- **Same triage.** The Eisenhower rubric (§2, CLASSIFICATION-RUBRIC) applies unchanged: U+I surfaces to Nicolas; urgent-only gets planned; important-only gets delegated; the rest is information.
- **Answer if internal.** Routine internal DMs are answered autonomously under the same Act-tier rules as internal mail (BLUEPRINT §5.1). Anything external, judgment-laden, or personal is drafted/escalated to Nicolas, exactly as for email.
- **Clearly identified as assistant.** Unlike email (sent in Nicolas's name), Teams replies come from a **visible assistant identity** — e.g. "Nicolas's assistant: he's in the board meeting until 15:00; the licence renewal is done, confirmation follows by mail." Colleagues always know whether they got Nicolas or the assistant.
- **Read-state discipline.** The unread→read protocol (§1) applies analogously: a DM the assistant fully handled is marked read; one needing Nicolas stays unread/flagged and appears in the next email slot alongside mail.

> **Implementation note:** a distinct assistant identity in Teams requires a bot/app registration in the tenant (any framework can satisfy this). Replying *as* Nicolas from his own account is explicitly not wanted for chat.

## 8. Meeting Capture (resolves BLUEPRINT §9 Q1)

All three sources feed minutes and action-item extraction:

1. **Teams transcription** — primary for online meetings (transcription to be enabled in tenant).
2. **OneNote notes** — Nicolas's own notes, covering physical meetings.
3. **Voice debrief** — a ~60-second spoken debrief after important meetings via the voice channel; the assistant extracts decisions and actions.

Extracted action items follow the same routing as email: mine → inbox/plan; team's → OneNote page + register.

## 9. Acceptance Examples

**Teams DM, internal, routine:** *(colleague asks Nicolas for the WMS go-live date)*
> **Nicolas's assistant:** Go-live is confirmed for 7 September. Cut-over plan is on the project SharePoint. I've noted your team needs the test accounts a week earlier — added to the register.

**Slot presentation (Teams, 13:30 slot):**
> Inbox: 3 unread (all U+I, drafts ready on 2). Planned: supplier callback due this slot. Delegated since morning: 2 → Karl, 1 → An (OneNote updated). 1 draft to external distributor awaiting your approval.

**Delegation, autonomous:**
> Forwarded the packaging-spec question to An with brief, due Friday. Added to her OneNote page and the register. Original marked read.

**Low-confidence classification:**
> Left the Loyens mail unread in your inbox — couldn't tell if the deadline is real. Looks U+I to me.

---

## 10. Updated Open Questions

| From BLUEPRINT §9 | Status |
|---|---|
| Meeting capture source | **Resolved:** Teams transcription + OneNote + voice debrief (§7) |
| Hosting envelope | **Deferred by decision:** validated by IT/legal during the project; blueprint stays agnostic |
| Register visibility (who else sees it) | Open — partially shaped: team members see their own OneNote pages |
| Confidential Hands-off perimeter (labels/folders) | Open |
| Approval channel detail | Largely resolved by INTERACTION-SPEC §5 (Teams primary, email brief); confirm one-click mechanics during build |
| **New:** validate the Eisenhower mapping (urgent→plan / important→delegate, see §2) | Open — confirm at next review |
| **New:** initial team roster content (names, roles, owned domains) | Open — Nicolas to validate the directory-bootstrapped draft |

*End of specification — 3 pages.*

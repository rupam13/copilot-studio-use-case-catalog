# Architecture Patterns

All 60 catalog use cases reduce to six reusable patterns. Build these once, apply them repeatedly.

---

## Pattern 1: Grounded Q&A (read only)

**Use cases:** HR Policy, SOP Q&A, Contract Clause, Data Catalogue, Site Services, Battlecards

```
User question
  -> Intent recognition
  -> Retrieval over approved sources
  -> Confidence check --[low]--> Fallback + handoff offer
  -> Grounded answer with citation
  -> Feedback capture
```

**Key decisions**
- World knowledge disabled. Enterprise agents answer from your content or not at all.
- Citation is mandatory - it enables verification and identifies stale content.
- Scope retrieval by user attributes (country, entity, role) so the correct policy version is used. A UK employee receiving US leave policy is a support ticket and a trust problem.

**Why start here:** No write path, so the blast radius of an error is a wrong answer, not a wrong action.

---

## Pattern 2: Lookup and Report (authenticated read)

**Use cases:** Invoice Status, Order Status, Shipment Tracking, Payslip, Budget, Stock, PO Status

```
User question
  -> Authenticate (mandatory, never anonymous)
  -> Resolve identity server-side
  -> Query system of record, scoped to entitlement
  -> Format response
  -> Offer next action
```

**Key decisions**
- **Identity is resolved server-side from the validated session, never from user input.** If a user can supply their own identifier, they can read another user's data. This is the single most common security defect in deployed agents.
- Scope every query by entitlement. Row-level security in the source system, not filtering in the agent.
- Cache carefully. Financial and stock data goes stale in ways that cause real decisions to be made wrongly.

---

## Pattern 3: Guided Transaction (write, low consequence)

**Use cases:** Leave Booking, Room Booking, Expense Claim, Requisition, Maintenance Ticket, Incident Logging

```
Conversational capture
  -> Validate against business rules (deterministic)
  -> Show summary for explicit confirmation
  -> Execute write
  -> Confirm with reference number
  -> Write audit record
```

**Key decisions**
- Validation is deterministic. Business rules live in topics and flows, not in a prompt.
- Always confirm before writing. Show exactly what will happen, then execute.
- Always return a reference number. Users need proof, and support needs a handle.
- Make writes idempotent. Users double-tap, networks retry, and duplicate leave requests are embarrassing.

---

## Pattern 4: Approval Gate (write, high consequence)

**Use cases:** Discount Approval, Access Provisioning, High-Value Purchase, Refunds, Privileged Access

```
Request captured
  -> Deterministic risk classification
  -> Payload hash computed (binds approval to exact action)
  -> T1 timestamp written BEFORE dispatch
  -> Adaptive card to approver (async)
  -> T2 on decision
  -> Hash re-verified
  -> Execute -> T3
```

**Key decisions**
- **Asynchronous by necessity.** Agent flow synchronous timeout is around 100-120 seconds. Humans do not approve that fast.
- **Hash the payload** and re-verify before execution, so "approved A, executed B" is impossible.
- **Write T1 before dispatching the card.** If dispatch fails, you still have evidence the request existed.
- Risk classification is a deterministic topic, never a generative judgement. Thresholds must be diffable in Git and provable in audit.
- Handle expiry explicitly. Requests that are never actioned must expire loudly, not hang forever.

Reference implementation: [copilot-studio-hitl-approvals](https://github.com/rupam13/copilot-studio-hitl-approvals)

---

## Pattern 5: Deflect then Handoff

**Use cases:** Tier-0 Support, Complaint Intake, IT Triage, Lead Routing

```
Attempt resolution
  -> Track what was offered
  -> Detect failure OR frustration OR explicit request
  -> Package context (transcript, identity, attempts, articles offered)
  -> Route to correct queue
  -> Human receives fully briefed
```

**Key decisions**
- Record which knowledge articles were already offered and rejected, and pass them on. Without this the human re-sends the rejected article and converts irritation into complaint.
- Distinguish abandonment from deflection in reporting. Conflating them makes every agent look successful.
- Mark the contact channel (for example `contact_type = virtual_agent`) so deflection is measurable in the ITSM or CRM system rather than estimated.

Reference implementation: [copilot-studio-servicenow-handoff](https://github.com/rupam13/copilot-studio-servicenow-handoff)

---

## Pattern 6: Proactive Notification

**Use cases:** Contract Renewals, Onboarding Nudges, Attestation Chasing, Supplier Delays, Close Tasks

```
Scheduled or event trigger
  -> Evaluate condition against system of record
  -> Identify recipient and channel
  -> Send actionable message (with action buttons)
  -> Track response
  -> Escalate on non-response after defined interval
```

**Key decisions**
- Make notifications actionable. A message that says "go elsewhere and do something" is mostly ignored.
- Respect notification fatigue ruthlessly. Frequency caps and digest options, or your agent gets muted and never recovers.
- Escalate on silence. A notification nobody acts on is not a completed process.
- Time-zone awareness. A 03:00 notification trains people to disable your agent.

---

## Cross-cutting concerns

Apply to every pattern:

| Concern | Requirement |
|---|---|
| **Identity** | Resolved server-side from a validated session, never client-supplied |
| **Authorisation** | Enforced in the source system, not in the agent |
| **Audit** | Every consequential action recorded immutably with timestamps |
| **Telemetry** | Every turn observable, or you cannot find drop-off points |
| **Secrets** | Key Vault only, never in topic variables or source control |
| **Testing** | Automated regression suite over representative utterances |
| **Content ops** | Named owner, review cadence, unanswered-question feedback loop |
| **ALM** | Solution-based deployment across dev, test and production |

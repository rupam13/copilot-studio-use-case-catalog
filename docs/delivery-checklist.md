# Delivery Checklist: 30-60-90 days

A practical plan for your first agent. Timings assume a part-time team of two or three and a single scoped use case.

---

## Before day 1: prerequisites

Do not start until all of these are true:

- [ ] Named business owner who will be accountable for adoption
- [ ] Named executive sponsor with budget authority
- [ ] Use case scored 4.0+ on the [prioritisation model](how-to-prioritise.md)
- [ ] Baseline metrics captured - current volume, cost, handling time, satisfaction
- [ ] Success criteria agreed in writing, with numbers
- [ ] Environment strategy agreed - dev, test, production
- [ ] Data protection and security review initiated (not completed - initiated)

If you cannot tick the baseline metrics box, stop and capture them first. Without a baseline you cannot prove value, and unproven projects are not funded for a second year.

---

## Days 1-30: foundation

### Week 1-2: discovery
- [ ] Shadow the humans doing the work today. Actually watch them, do not just interview them.
- [ ] Collect 200+ real user utterances from tickets, chat logs and emails
- [ ] Inventory the content that will ground the agent
- [ ] Audit content quality - currency, contradictions, ownership, structure
- [ ] Map the escalation destinations and their working hours
- [ ] Confirm system access and connector availability

### Week 3-4: build the core
- [ ] Environment provisioned with solution-based ALM from the start
- [ ] Knowledge sources connected, world knowledge disabled
- [ ] Top 10 intents implemented as topics
- [ ] Fallback response written - offering a route forward, never a dead end
- [ ] Restricted topics implemented (see [escalation design](escalation-design.md))
- [ ] Handoff path working end to end with full context
- [ ] Telemetry wired up from day one, not retrofitted

**Day 30 milestone:** an agent that answers the top 10 questions correctly and hands off cleanly for everything else. That is a genuine success. Resist scope expansion.

---

## Days 31-60: harden

### Week 5-6: quality
- [ ] Regression test suite over the 200 collected utterances
- [ ] Confidence thresholds tuned against real queries
- [ ] Content gaps from testing remediated with owners
- [ ] Citation accuracy verified - do the cited documents actually contain the answer?
- [ ] Frustration and repetition detection implemented
- [ ] Out-of-hours path tested
- [ ] Accessibility check - screen reader, keyboard navigation, contrast

### Week 7-8: pilot
- [ ] Pilot group of 20-50 friendly users recruited
- [ ] Feedback mechanism inside the conversation, not a separate survey
- [ ] Daily review of unanswered questions during pilot
- [ ] Weekly content updates based on gaps found
- [ ] Security and data protection review completed and signed
- [ ] Runbook written for the support team who will own it

**Day 60 milestone:** pilot users choosing to use the agent unprompted. If they are not, the problem is value or trust, not technology - and launching wider will not fix it.

---

## Days 61-90: launch and prove

### Week 9-10: launch
- [ ] Phased rollout - by department or percentage, never everyone at once
- [ ] Launch communications from the business owner, not from IT
- [ ] Support team trained on the runbook
- [ ] Monitoring dashboard live and being watched daily
- [ ] Rollback plan tested, not merely documented
- [ ] Escalation destinations warned of expected volume change

### Week 11-12: measure and iterate
- [ ] Weekly metrics review against the agreed baseline
- [ ] Top 20 unanswered questions actioned into content
- [ ] Satisfaction tracked alongside containment - never containment alone
- [ ] Abandonment measured separately from containment
- [ ] Repeat-contact rate monitored as the true resolution signal
- [ ] Wave 2 candidates scored and sequenced
- [ ] Results presented to the sponsor with real numbers

**Day 90 milestone:** measured improvement against baseline, a funded wave 2, and a delivery process you can repeat.

---

## The most common ways this goes wrong

| Failure | Symptom | Prevention |
|---|---|---|
| Scope creep | "Can it also do..." in week 3 | Written scope, changes go to wave 2 |
| Content debt | Agent confidently wrong | Audit content in week 1, remediate before launch |
| No adoption | Technically working, unused | Business-owner-led comms, in-flow placement |
| Metric theatre | Containment great, complaints rising | Measure satisfaction and abandonment too |
| Orphaned agent | Accuracy decays after month 3 | Named content owner with a review cadence |
| Big-bang launch | Everything breaks visibly at once | Phased rollout with a tested rollback |
| Demo-driven design | Impressive pilot, no production | Build for the boring high-volume case first |

---

## Definition of done

An agent is production-ready when:

- It answers the top intents accurately with citations
- It says "I do not know" gracefully and always offers a route forward
- It hands off with full context, including articles already offered
- Restricted topics never reach the generative layer
- Consequential actions sit behind deterministic gates
- Every turn is observable in telemetry
- Unanswered questions flow into a content backlog with an owner
- A human team is trained and accountable for it
- Rollback has been tested
- Metrics are measured against a real baseline

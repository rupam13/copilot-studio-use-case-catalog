# Escalation Design: knowing when to stop

> The agent that says "I do not know, let me get someone who does" is trusted.
> The agent that guesses is abandoned after the first bad answer.

This is the most important document in the repository. Every use case in the catalog names an escalation trigger, because escalation is not an edge case you handle at the end - it is the core design.

---

## The four reasons an agent must stop

| # | Reason | Detection | Response |
|---|---|---|---|
| 1 | **I do not know** | No grounded source, or retrieval confidence below threshold | Say so plainly, offer handoff |
| 2 | **I am not allowed to know** | Topic is on the restricted list | Route immediately, do not attempt |
| 3 | **The consequence is too high** | Action crosses a value or risk threshold | Deterministic approval gate |
| 4 | **The human is unhappy** | Sentiment, repetition, explicit request | Handoff immediately, no retry |

Most teams build for reason 1 and forget 2, 3 and 4. All four will occur in week one of production.

---

## Reason 1: out of knowledge source

This is the case named in most catalog entries. Copilot Studio generative answers can return a low-confidence or empty result, and your job is to make that outcome graceful rather than invented.

### Design rules

**Ground strictly.** Disable general world knowledge for enterprise agents. If the answer is not in your approved sources, the correct output is "I do not have that", not a plausible paragraph from the model's pretraining.

**Always cite.** Every grounded answer should carry a document and, ideally, a clause or section reference. Citation does three things at once: it lets the user verify, it makes the content owner accountable, and it gives you a signal when the cited document is wrong.

**Never apologise into a dead end.** This is the most common failure in production agents:

```
Bad:  "I am sorry, I could not find information on that. Is there anything
       else I can help with?"

Good: "I do not have an approved answer for that one. Two options:
       1. I can raise this with the HR team - typical response is 4 hours.
       2. Here is the closest related policy I do have: Parental Leave
          Policy v4.2, section 3.
       Which would you prefer?"
```

The difference is that the second one always leaves a door open. A dead-end response teaches the user the agent is useless, and they will not come back.

**Log every miss.** An unanswered question is not a failure - it is your content roadmap. The top 20 unanswered questions each month should drive content creation. Teams that do this see containment climb steadily for six months. Teams that do not see it plateau immediately.

### Confidence thresholds

There is no universally correct threshold. Start conservative and loosen with evidence.

| Domain | Suggested posture | Reasoning |
|---|---|---|
| HR policy, IT how-to | Moderate | Wrong answers are recoverable and cheap |
| Finance, entitlements | Strict | Wrong answers have monetary consequence |
| Legal, medical, safety | Strictest - retrieval only, no generation | Wrong answers cause real harm |

When tuning, remember the asymmetry: an unnecessary escalation costs a few minutes of human time. A confidently wrong answer on a consequential topic can cost far more than the entire project budget.

---

## Reason 2: restricted topics

Some subjects must never reach the generative layer, regardless of confidence. These are handled by explicit trigger topics that fire before generative answers are attempted.

Typical restricted list for an enterprise agent:

- Grievance, harassment, discrimination, whistleblowing
- Termination, redundancy, disciplinary process
- Medical, disability and accommodation matters
- Pay disputes and garnishments
- Anything alleging harm, or indicating personal crisis
- Legal interpretation and advice
- Regulatory commitments and security assurances

Build these as **deterministic topics with high-priority trigger phrases**, not as instructions in a prompt. A prompt instruction is a strong suggestion. A topic is a guarantee, and only one of those survives an audit.

### Crisis and duty of care

If your agent faces employees or customers, it will eventually receive a message indicating personal crisis. Decide the response before launch, not during the incident. The pattern:

1. Recognise via a dedicated high-priority topic.
2. Respond with a short, warm, non-clinical acknowledgement.
3. Surface the relevant support resources - EAP, crisis lines - held in configuration, never generated.
4. Do not attempt counselling, assessment or continued conversation.
5. Follow your organisation's notification policy exactly.

Have HR, Legal and your EAP provider sign this specific flow off in writing.

---

## Reason 3: consequential actions

When the agent is about to *do* something rather than *say* something, the bar changes entirely.

**The rule: generative for reach, deterministic for consequence.**

Use the model to understand what the user wants. Use rules, topics and explicit gates to decide whether it is permitted and to execute it.

| Action | Gate |
|---|---|
| Answer a policy question | None needed |
| Book annual leave within balance | Confirmation only |
| Order goods below threshold | Confirmation plus budget check |
| Approve spend above threshold | Human approval, recorded |
| Change bank details | Never automate - out-of-band verification |
| Grant privileged access | Human approval plus segregation-of-duties check |

The implementation pattern for the approval gate - including binding the approval to the exact payload so you cannot get "approved A, executed B" - is in [copilot-studio-hitl-approvals](https://github.com/rupam13/copilot-studio-hitl-approvals).

One detail worth stating plainly: approvals must be **asynchronous**. Agent flows have a synchronous timeout in the region of 100-120 seconds. A human will not approve within that window, so any design that waits inline will fail in production.

---

## Reason 4: the user wants a human

### Honour the second request, always

If a user asks for a human twice, transfer. No retry, no "let me try once more", no deflection attempt. Organisations that add friction here generate complaints that cost far more than the deflection saved.

### Detect frustration before it is stated

Useful signals:

- Repeated rephrasing of the same question - usually three attempts is the limit of goodwill
- Negative sentiment or profanity
- All-caps, or escalating message length
- Explicit dissatisfaction with a prior answer
- Long pause followed by a restart

### Transfer with full context

The cardinal sin of chatbot handoff is making the user repeat themselves. The receiving human must get:

- Full conversation transcript
- Authenticated user identity and relevant record
- What the agent already attempted, including knowledge articles already offered
- Detected intent and confidence
- Sentiment trajectory

That last one about already-offered articles matters more than it sounds. Without it the human agent re-sends the article the customer just rejected, which reliably converts a mild irritation into a formal complaint. The ServiceNow implementation of this is in [copilot-studio-servicenow-handoff](https://github.com/rupam13/copilot-studio-servicenow-handoff).

### Handle the closed-hours case honestly

If no human is available, say so with specifics and offer a real alternative:

```
"The team is offline until 09:00 tomorrow. I can:
  - Raise a ticket now so you are first in the queue, or
  - Send you the self-service guide to try in the meantime."
```

Never transfer into a queue that nobody is watching. Silence is the worst possible outcome.

---

## Measuring escalation properly

Containment rate alone is a dangerous metric. It is trivially gamed by making escalation harder, which improves the number while worsening the actual service.

Track these together:

| Metric | Definition | Watch for |
|---|---|---|
| **Containment** | Resolved without human | Rising while satisfaction falls = gaming |
| **Resolution** | Containment where the user confirms it helped | The metric that actually matters |
| **Escalation** | Transferred to human | Healthy, not a failure |
| **Abandonment** | User left without resolution or transfer | Must be counted separately from containment |
| **Repeat contact** | Same user, same issue within 48h | The truest signal of a false resolution |
| **Unanswered questions** | No grounded source found | Your content backlog |

**Abandonment must never be counted as containment.** If it is, every agent looks excellent while users quietly give up. This single accounting decision separates honest programmes from theatrical ones.

---

## The escalation design checklist

Before any agent goes live:

- [ ] Generative answers grounded strictly on approved sources, world knowledge disabled
- [ ] Every answer carries a citation
- [ ] Fallback response offers a route forward, never a dead end
- [ ] Restricted topics implemented as deterministic topics, not prompt instructions
- [ ] Crisis and duty-of-care flow signed off by HR and Legal
- [ ] Second request for a human is always honoured
- [ ] Frustration detection active
- [ ] Handoff carries transcript, identity, attempts and articles already offered
- [ ] Out-of-hours path defined and tested
- [ ] Consequential actions behind deterministic approval gates
- [ ] Approvals asynchronous, not inline
- [ ] Unanswered questions logged and reviewed monthly
- [ ] Abandonment measured separately from containment

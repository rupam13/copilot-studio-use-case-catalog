# Platform Limits That Shape Design

Limits are not trivia. Several of these have killed otherwise sound designs late in delivery, when changing course is expensive. Check them at design time.

Always verify against current Microsoft documentation before committing - these move.

---

## Agent configuration

| Limit | Value | Design impact |
|---|---|---|
| Instructions length | 8,000 characters | Long instruction blocks degrade adherence well before the hard limit. Prefer topics for critical behaviour. |
| Topics per agent (web) | 1,000 | Rarely binding, but topic sprawl becomes unmaintainable long before this. |
| Topics per agent (Teams) | 250 | Genuinely binding on large consolidated agents. Plan for multiple agents. |
| Knowledge sources per agent | 500 | Aggregate large document sets rather than adding sources individually. |
| Single file size | 512 MB | Large PDFs should be split for retrieval quality anyway, well below this. |

**The topic limit on Teams is the one that surprises people.** A large agent designed for web may not deploy to Teams unchanged. Decide your channel strategy early.

---

## Execution and timeouts

| Limit | Value | Design impact |
|---|---|---|
| Agent flow synchronous timeout | 100-120 seconds | **Human approvals cannot be inline.** This forces the asynchronous approval pattern. |
| Connector payload (public cloud) | 5 MB | Large document processing needs chunking or a staged store. |
| Connector payload (GCC) | 450 KB | Substantially tighter - government deployments need different architecture. |
| API call rate | 300 calls per 60 seconds | Bulk operations need throttling and backoff. |

**The 100-120 second flow timeout is the single most consequential limit in the platform.** Any design where a human must respond before the flow continues will fail. Approvals must be event-driven and asynchronous. Discover this at design time, not in UAT.

---

## Adaptive Cards

| Limit | Value | Design impact |
|---|---|---|
| Card payload size | 40 KB | Large fact sets or long text must be truncated with a link to full detail. |
| Teams rendering | Subset of full schema | Test in Teams specifically - cards that render in the designer may not render in Teams. |

Keep cards focused. A card that needs 40 KB is a card that should have been a link.

---

## Copilot Credits

Consumption varies by operation type. Approximate rates per 100 actions:

| Operation | Credits per 100 actions |
|---|---|
| Classic answer | 1 |
| Generative answer | 2 |
| Tool call | 5 |
| Agent flow | 13 |

**Design implication:** a conversation that chains several tool calls and an agent flow costs materially more than one that answers from knowledge. At enterprise volume this is a real budget line, not a rounding error.

Model your expected volume against these rates before committing to a design. A pattern that is elegant at 100 conversations a day may be unaffordable at 100,000.

---

## SharePoint considerations

| Limit | Value | Design impact |
|---|---|---|
| List view threshold | 5,000 items | Audit and logging lists must be indexed on query columns from day one. |
| Retention | Policy dependent | Approval and audit records commonly need 7 years - plan the archive strategy. |

If you use a SharePoint list as an audit store - a common and reasonable choice - **index the query columns before you have 5,000 rows.** Retrofitting an index on a large list is painful and sometimes requires downtime.

---

## Practical design rules

1. **Never wait for a human inside a flow.** The timeout will beat them.
2. **Index audit lists on day one.** The 5,000-item threshold arrives faster than expected.
3. **Test cards in the actual target channel.** The designer is not the renderer.
4. **Model credit consumption before committing to a pattern.** Tool-call-heavy designs get expensive at volume.
5. **Check GCC limits separately** if any deployment is government cloud - the payload difference is an order of magnitude.
6. **Plan for multiple agents** rather than one large one, particularly for Teams.

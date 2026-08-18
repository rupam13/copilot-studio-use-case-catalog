# How to Prioritise: picking the right first project

A weighted scoring model to rank candidates from the catalog objectively. Roughly 20 minutes per candidate, and it settles arguments that otherwise run for weeks.

---

## The scoring model

Score each candidate 1-5 on seven dimensions, then apply the weights.

| # | Dimension | Weight | 1 = poor | 5 = excellent |
|---|---|---|---|---|
| 1 | **Volume** | 20% | Under 50 interactions/month | Over 2,000/month |
| 2 | **Content readiness** | 20% | Tribal knowledge, undocumented | Current, accurate, well-structured |
| 3 | **Consequence of error** | 15% | Financial, legal or safety harm | Mild inconvenience, easily corrected |
| 4 | **Systems access** | 15% | No API, or access blocked | Connector exists, access granted |
| 5 | **Sponsor commitment** | 15% | Nobody owns it | Named exec, budget committed |
| 6 | **Measurability** | 10% | No baseline exists | Clean baseline, agreed target |
| 7 | **User willingness** | 5% | Actively hostile to automation | Asking for it already |

**Weighted score = sum of (score x weight)**

| Score | Verdict |
|---|---|
| 4.0+ | Strong candidate, start here |
| 3.0-3.9 | Viable, address the weak dimensions first |
| 2.0-2.9 | Not yet - fix prerequisites |
| Under 2.0 | Wrong project, or wrong time |

---

## The two dimensions people get wrong

### Content readiness is underestimated, always

Teams consistently assume their documentation is better than it is. Before scoring 4 or 5, actually check:

- When was each document last reviewed? Anything over 18 months is suspect.
- Do any two documents contradict each other? They usually do.
- Is there a named owner who will maintain it after launch?
- Is it structured, or is it a 90-page PDF with no headings?

**Content remediation is usually the largest single task in the plan and the one nobody budgets for.** If content readiness scores 2 or below, your first project is a content project, not an AI project. That is a genuinely acceptable outcome and far better than discovering it in week ten.

### Consequence of error is scored backwards

Note the scale direction: **high consequence scores low.** This is deliberate and it is the point.

Ambitious teams want to start with the high-value, high-consequence use case, because that is where the money is. This is the most reliable way to fail. High-consequence projects need approval gates, audit trails, legal review and rigorous testing - all of which you have not built the muscle for yet.

Earn the right to build those by shipping something boring first.

---

## Worked example

Comparing two HR candidates:

| Dimension | Weight | Policy Q&A | Payroll Disputes |
|---|---|---|---|
| Volume | 20% | 5 | 3 |
| Content readiness | 20% | 4 | 2 |
| Consequence of error | 15% | 5 | 1 |
| Systems access | 15% | 5 | 2 |
| Sponsor commitment | 15% | 4 | 4 |
| Measurability | 10% | 4 | 3 |
| User willingness | 5% | 4 | 3 |
| **Weighted total** | | **4.50** | **2.40** |

Policy Q&A wins decisively. Payroll disputes are higher value per interaction, but they are low volume, poorly documented, high consequence and blocked on system access. That is a project three, not a project one.

---

## Sequencing across a portfolio

Once you have scored candidates, sequence them so each project builds capability for the next.

**Wave 1 - prove it works (months 1-3)**
One department, one high-volume, low-consequence, read-only use case. Success criterion is a working agent with measured deflection and no incidents.

**Wave 2 - prove it scales (months 4-8)**
Two or three more use cases, introducing your first write action behind a confirmation. Success criterion is reusable components and a repeatable delivery process.

**Wave 3 - prove it transforms (months 9+)**
Cross-department orchestration, multi-system actions, human-in-the-loop approvals. Success criterion is measurable business outcomes rather than IT metrics.

The common failure is attempting wave 3 in month one because the business case is more exciting. The organisations that do this are the ones with impressive demos and no production agents 18 months later.

---

## Red flags that should stop a project

Regardless of score, stop if any of these are true:

- **No named business owner.** IT-led agents with no business owner do not get adopted.
- **The process is broken.** Automating a bad process makes it fail faster and at scale. Fix the process first.
- **No baseline metric.** If you cannot state today's volume, cost or handling time, you cannot prove value later, and year two will not be funded.
- **The content has no maintainer.** Answers decay. Without an owner, accuracy degrades within months.
- **The goal is headcount reduction and it has been announced as such.** The people whose knowledge you need to build it have no reason to help you.
- **Success is undefined.** "Innovation" is not a success criterion.

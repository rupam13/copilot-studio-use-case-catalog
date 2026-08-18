# Copilot Studio Use Case Catalog

**60 real use cases. 12 departments. One consistent format.**

> Generative for reach. Deterministic for consequence.

Most "AI use case lists" are a wall of buzzwords that tell you *what* to build and nothing about *whether it will work*. This one is different. Every entry answers the five questions that actually decide whether a Copilot Studio project ships or dies in a proof-of-concept:

| # | The question | Why it kills projects |
|---|---|---|
| 1 | **Problem** - what hurts today? | No pain, no adoption. |
| 2 | **Agent does** - the actual flow | Vague scope = infinite scope. |
| 3 | **Escalates when** - the guardrail | An agent with no exit ramp destroys trust on day one. |
| 4 | **Systems** - what it must connect to | The connector you cannot get is the project you cannot build. |
| 5 | **Value** - the measurable outcome | If you cannot measure it, you cannot fund year two. |

---

## How to use this catalog

**Click any department below to expand it.** Each contains five scoped use cases you could realistically deliver in 4-10 weeks.

New to this? Read [docs/how-to-prioritise.md](docs/how-to-prioritise.md) first - it has a scoring model that picks your first project in about 20 minutes.

The single most important design decision in every one of these is the escalation path. That gets its own deep dive: [docs/escalation-design.md](docs/escalation-design.md).

---

## Quick index

| Department | Best first project | Typical payback |
|---|---|---|
| [Human Resources](#human-resources) | Policy and Benefits Q&A | 3-6 months |
| [IT Service Desk](#it-service-desk) | Password and MFA Reset | 2-4 months |
| [Finance and Accounting](#finance-and-accounting) | Invoice Status Lookup | 4-8 months |
| [Procurement](#procurement-and-vendor-management) | Catalogue and Preferred Supplier Search | 6-9 months |
| [Sales](#sales-and-revenue) | CPQ and Pricing Guidance | 3-6 months |
| [Customer Service](#customer-service-and-support) | Tier-0 Deflection | 2-5 months |
| [Legal and Compliance](#legal-risk-and-compliance) | NDA Self-Service | 6-12 months |
| [Marketing](#marketing) | Brand and Asset Finder | 6-9 months |
| [Operations and Supply Chain](#operations-and-supply-chain) | Shipment Track and Trace | 3-6 months |
| [Facilities and Workplace](#facilities-and-workplace) | Maintenance Ticket Intake | 4-8 months |
| [Field Service](#field-service-and-maintenance) | Technician Job Brief | 3-6 months |
| [Data and Engineering](#data-analytics-and-engineering) | Data Catalogue Q&A | 6-12 months |

---

## Human Resources

<details>
<summary><b>Expand 5 HR use cases</b> - the classic starting point, because policy is written down and answers are non-consequential</summary>

### 1. Policy and Benefits Q&A
- **Problem:** HR spends 30-40% of its time answering the same 50 questions about leave, parental cover, notice periods and benefits - and employees still cannot find answers at 9pm.
- **Agent does:** Answers from the approved HR policy library using generative answers grounded strictly on SharePoint, always citing the source document and clause.
- **Escalates when:** Confidence is low, no citable source exists, or the question touches grievance, discrimination, disability, termination or pay disputes - these route to a named HR partner, never answered generatively.
- **Systems:** SharePoint (policy library), Entra ID (to resolve country and entity so the right policy version is used), Teams, ServiceNow HRSD.
- **Value:** 50-70% deflection of Tier-1 HR tickets; answers available 24/7; every answer traceable to a clause, which is what makes HR sign off.

### 2. Leave and Absence Requests
- **Problem:** Leave booking is buried in an HRIS nobody remembers how to navigate, so requests arrive as emails that managers lose.
- **Agent does:** Checks live balance, validates the request against local statutory rules and team blackout dates, then submits it and confirms in Teams.
- **Escalates when:** The balance is insufficient, the request overlaps a blackout, it exceeds the manager-approval threshold, or it involves protected leave (medical, parental, bereavement) - which goes straight to a human.
- **Systems:** SAP SuccessFactors / Workday / Dayforce, Outlook calendar, Teams, Dataverse for audit.
- **Value:** Request-to-approval drops from days to minutes; near-elimination of the manual leave-balance email thread.

### 3. New Hire Onboarding Concierge
- **Problem:** A new joiner asks the same 40 questions in week one, and every unanswered one costs a day of productivity plus a chunk of first-impression goodwill.
- **Agent does:** Delivers a day-by-day 30-60-90 checklist, answers setup questions, chases outstanding IT and payroll tasks, and proactively nudges on day 3, 14 and 30.
- **Escalates when:** A blocking task is overdue (no laptop, no system access, no payroll record) - it opens a ticket and notifies the hiring manager rather than telling the new hire to wait.
- **Systems:** Viva Learning, SharePoint, ServiceNow, HRIS, Teams, Power Automate for scheduled nudges.
- **Value:** Time-to-productivity cut by 20-30%; measurable lift in 90-day retention and new-hire satisfaction.

### 4. Payroll and Payslip Queries
- **Problem:** Payday generates a spike of "why is my pay different?" tickets that are urgent, emotive and mostly explainable from data.
- **Agent does:** Authenticates the employee, retrieves their payslip, and explains variances - tax code change, overtime, pro-rata start, benefit deduction - in plain language.
- **Escalates when:** An actual underpayment is detected, or the query involves garnishment, court orders or a suspected error - these are financial consequences and route to payroll with the case pre-populated.
- **Systems:** Payroll provider API, HRIS, Entra ID with mandatory authentication (never anonymous).
- **Value:** 40-60% reduction in payday ticket spike; faster resolution of the genuine errors because the noise is filtered out.

### 5. Exit and Offboarding
- **Problem:** Offboarding is a compliance and security risk - forgotten access revocation, unreturned assets, missed final-pay steps.
- **Agent does:** Walks the leaver and their manager through the checklist, triggers access revocation, tracks asset return and books the exit interview.
- **Escalates when:** Assets are unreturned past the deadline, access revocation fails, or the exit is involuntary or disputed - HR and Security are notified directly.
- **Systems:** HRIS, Entra ID, Intune, ServiceNow, SharePoint.
- **Value:** Near-100% offboarding checklist completion; closes a genuine audit finding that most organisations carry.

</details>

---

## IT Service Desk

<details>
<summary><b>Expand 5 IT use cases</b> - the fastest measurable ROI in most organisations</summary>

### 1. Password and MFA Reset
- **Problem:** Password and MFA issues are commonly 20-30% of all service desk volume, they are pure cost, and they peak exactly when the desk is closed.
- **Agent does:** Verifies identity through a second factor, then performs a self-service reset or MFA re-registration end to end.
- **Escalates when:** Identity verification fails twice, the account is locked for security reasons, or the pattern looks like account takeover - which routes to Security, not the service desk.
- **Systems:** Entra ID, Microsoft Graph, ServiceNow, Teams.
- **Value:** The single highest-volume deflection available; typically 60-80% containment on this intent with immediate, defensible cost savings.

### 2. Software Access Requests
- **Problem:** Access requests bounce between forms, approvers and provisioning queues, taking days for what is often a licence assignment.
- **Agent does:** Identifies the entitlement, checks licence availability and cost centre, routes for approval, then provisions on approval.
- **Escalates when:** No licence is free, the app is restricted or high-cost, or the requester's role does not match the entitlement policy - segregation-of-duties conflicts always go to a human.
- **Systems:** Entra ID entitlement management, ServiceNow, SAP or Coupa for cost approval, Power Automate.
- **Value:** Provisioning drops from 3-5 days to under an hour for standard entitlements; licence spend becomes visible and controllable.

### 3. Device and Hardware Troubleshooting
- **Problem:** "My laptop is slow", VPN failures and printer issues consume senior technician time on repetitive diagnostics.
- **Agent does:** Runs a guided diagnostic tree, reads live device compliance and health telemetry, and applies known remediations such as cache clear, policy resync or driver push.
- **Escalates when:** Remediation fails, hardware fault is suspected, or the device is non-compliant in a way that implies a security risk.
- **Systems:** Intune, Microsoft Graph, ServiceNow, Windows Update for Business reporting.
- **Value:** 30-45% deflection on device tickets; technicians receive a pre-diagnosed ticket instead of a blank one.

### 4. Incident Triage and Routing
- **Problem:** Misrouted tickets are the largest hidden cost in IT support - each hop adds hours and every hop erodes SLA.
- **Agent does:** Interviews the user to capture symptoms, environment and impact, classifies against the CMDB, sets priority from a deterministic impact-urgency matrix, and routes to the right queue.
- **Escalates when:** Impact indicates a possible major incident, or classification confidence is low - ambiguous tickets go to a human triager rather than being guessed into the wrong queue.
- **Systems:** ServiceNow ITSM and CMDB, Teams, Azure Monitor.
- **Value:** Reassignment rate cut by half; mean time to resolution improves without adding a single technician.

### 5. Onboarding IT Provisioning
- **Problem:** New starters arrive without accounts, licences or hardware because provisioning depends on a chain of manual handoffs.
- **Agent does:** Takes the role and start date, derives the standard entitlement bundle, raises all provisioning tasks in parallel and reports live status to the hiring manager.
- **Escalates when:** Any task misses its pre-start-date deadline, or the role requires non-standard or privileged access.
- **Systems:** HRIS, Entra ID, Intune, ServiceNow, Teams.
- **Value:** Day-one readiness moves from roughly 60% to over 95%; eliminates the most visible and most complained-about IT failure.

</details>

---

## Finance and Accounting

<details>
<summary><b>Expand 5 Finance use cases</b> - high value, but every write action needs a deterministic approval gate</summary>

### 1. Invoice Status and AP Queries
- **Problem:** Accounts Payable teams field endless "where is my payment?" emails from suppliers and internal staff, each requiring an ERP lookup.
- **Agent does:** Authenticates the requester, looks up the invoice by number or PO, and reports status, expected payment date and any block reason.
- **Escalates when:** The invoice is blocked, disputed, missing, or the caller is an external supplier requesting bank-detail changes - the classic invoice-fraud vector, which must never be automated.
- **Systems:** SAP or Oracle or Dynamics 365 Finance, Coupa, Outlook.
- **Value:** 50-65% deflection of AP enquiries; AP staff move from lookup work to exception handling.

### 2. Expense Policy and Claim Submission
- **Problem:** People do not read the expense policy, so claims arrive non-compliant and get rejected, wasting two cycles of effort.
- **Agent does:** Answers policy questions with citation, pre-validates a claim against limits and receipt rules, then submits it.
- **Escalates when:** The claim exceeds the policy threshold, lacks required receipts, or is flagged as a possible duplicate or split claim.
- **Systems:** Concur or Expensify or Dynamics 365, SharePoint policy library, Power Automate.
- **Value:** First-pass claim approval rises sharply; reimbursement cycle time falls, which is a genuine employee-satisfaction win.

### 3. Purchase Order Status
- **Problem:** Requisitioners chase POs through procurement and finance because there is no single visible status.
- **Agent does:** Reports live PO status, approval stage, current approver and goods-receipt position.
- **Escalates when:** The PO is stuck beyond an SLA threshold, or a budget overrun is detected - it notifies the approver and the budget owner.
- **Systems:** SAP or Coupa or Dynamics 365, Teams.
- **Value:** Removes a large volume of chase emails; approval bottlenecks become visible and fixable for the first time.

### 4. Month-End Close Assistant
- **Problem:** Close is a high-pressure, checklist-driven process where a single missed dependency cascades into a delayed close.
- **Agent does:** Tracks the close checklist, reports live status by entity, chases owners of overdue tasks and surfaces blocking dependencies.
- **Escalates when:** A task is overdue and on the critical path, or a reconciliation variance exceeds the materiality threshold.
- **Systems:** ERP, SharePoint or Planner for the checklist, Power BI, Teams.
- **Value:** Close cycle typically shortened by 1-3 days; the controller gets live status instead of a status meeting.

### 5. Budget and Cost Centre Queries
- **Problem:** Budget holders cannot self-serve spend-versus-budget, so they ask Finance, who rebuild the same report repeatedly.
- **Agent does:** Answers spend, remaining budget, forecast and variance questions scoped to the cost centres the user is actually authorised to see.
- **Escalates when:** The user requests data outside their authorisation scope, or a material variance needs explanation rather than reporting.
- **Systems:** ERP, Power BI (row-level security is mandatory here), Entra ID.
- **Value:** Finance business partners stop being a reporting service and start doing analysis; budget visibility improves decision speed.

</details>

---

## Procurement and Vendor Management

<details>
<summary><b>Expand 5 Procurement use cases</b> - strong savings, because maverick spend is expensive and largely preventable</summary>

### 1. Catalogue and Preferred Supplier Search
- **Problem:** Buyers cannot find the approved supplier, so they buy off-contract - maverick spend that quietly destroys negotiated savings.
- **Agent does:** Takes a plain-language need, finds the matching catalogue item and preferred supplier, and shows contracted pricing.
- **Escalates when:** No preferred supplier exists, or the request exceeds the value threshold requiring a sourcing event.
- **Systems:** Coupa or Ariba or SAP, contract repository, SharePoint.
- **Value:** Contract compliance up 15-25%; directly recovers negotiated discounts that were being leaked.

### 2. Purchase Requisition Guidance
- **Problem:** Requisitions are rejected for avoidable reasons - wrong cost centre, missing justification, incorrect category.
- **Agent does:** Interviews the requester, derives the correct category and cost centre, assembles a complete requisition and submits it.
- **Escalates when:** The value crosses a delegated-authority threshold, or the category is restricted such as IT, legal or capital expenditure.
- **Systems:** Coupa or Ariba, ERP, Entra ID for authority lookup.
- **Value:** Requisition rejection rate falls sharply; procurement stops doing data-entry correction.

### 3. Vendor Onboarding
- **Problem:** Onboarding a supplier means chasing tax forms, bank details, insurance certificates and compliance attestations across weeks of email.
- **Agent does:** Guides the supplier through document submission, validates completeness and tracks the onboarding stage.
- **Escalates when:** Sanctions or adverse-media screening flags, insurance is insufficient, or bank details are supplied - which always require out-of-band human verification.
- **Systems:** Vendor master in ERP, Dun and Bradstreet or similar screening, SharePoint, Power Automate.
- **Value:** Onboarding cycle cut from weeks to days; screening becomes consistently applied rather than occasionally skipped.

### 4. Contract Renewal Alerts
- **Problem:** Contracts auto-renew unnoticed, locking in bad pricing and losing the negotiation window entirely.
- **Agent does:** Proactively notifies owners at 120, 90 and 30 days before renewal with spend history and benchmark context.
- **Escalates when:** A high-value contract approaches its notice deadline without an owner decision recorded.
- **Systems:** Contract lifecycle management system, ERP spend data, Outlook, Power Automate scheduled flows.
- **Value:** Recovers renegotiation leverage on contracts that were previously renewing by default - often the single largest hard saving in this list.

### 5. Supplier Risk and Compliance Checks
- **Problem:** Supplier risk is assessed at onboarding and then never revisited, so risk drifts invisibly.
- **Agent does:** Answers questions on supplier risk posture, certification validity and compliance status, and flags expiring certifications.
- **Escalates when:** A critical certification has lapsed, or a supplier appears on a sanctions or adverse-media list.
- **Systems:** Vendor master, risk data provider, SharePoint, Power BI.
- **Value:** Continuous rather than point-in-time risk visibility; materially reduces third-party audit findings.

</details>

---

## Sales and Revenue

<details>
<summary><b>Expand 5 Sales use cases</b> - sellers adopt tools that give them selling time back, and ignore everything else</summary>

### 1. CPQ and Pricing Guidance
- **Problem:** Sellers quote wrong prices or wait days for pricing approval, losing deal momentum at exactly the wrong moment.
- **Agent does:** Answers product, configuration and pricing questions, validates a proposed discount against the pricing matrix, and generates a compliant quote.
- **Escalates when:** The discount exceeds the seller's authority, the configuration is non-standard, or terms deviate from the standard contract.
- **Systems:** Dynamics 365 Sales or Salesforce, CPQ engine, SharePoint pricing library.
- **Value:** Quote turnaround from days to minutes; discount leakage falls because approval thresholds are enforced deterministically, not socially.

### 2. RFP and Bid Response Assistant
- **Problem:** RFPs demand hundreds of answers that already exist somewhere in past submissions, but finding them takes longer than rewriting them.
- **Agent does:** Searches the approved answer library and past bids, drafts responses with citations, and flags gaps needing subject-matter input.
- **Escalates when:** No approved answer exists, or the question touches legal terms, security commitments or regulatory claims - which must never be generated.
- **Systems:** SharePoint bid library, Dynamics 365 or Salesforce, Word.
- **Value:** Bid response effort cut 40-60%; more bids answered with the same team, and consistency improves.

### 3. CRM Data Capture
- **Problem:** Sellers hate CRM admin, so pipeline data is stale and forecasting is guesswork built on guesswork.
- **Agent does:** Captures call notes conversationally in Teams, extracts next steps and updates the opportunity record.
- **Escalates when:** A stage change implies a forecast change above a materiality threshold - that requires explicit seller confirmation, never silent inference.
- **Systems:** Dynamics 365 Sales or Salesforce, Teams, Outlook.
- **Value:** CRM hygiene improves dramatically; forecast accuracy follows, and sellers recover several hours a week.

### 4. Competitive Battlecards
- **Problem:** Competitive intelligence lives in a deck nobody opens, so sellers improvise against objections in live calls.
- **Agent does:** Answers "how do we compare against X on Y" with approved positioning, proof points and objection handling.
- **Escalates when:** The competitor or claim is not in the approved library - unapproved competitive claims carry genuine legal risk.
- **Systems:** SharePoint, Dynamics 365 or Salesforce, Teams.
- **Value:** Faster objection handling and consistent messaging; new sellers ramp noticeably quicker.

### 5. Lead Qualification and Routing
- **Problem:** Inbound leads sit unworked for hours or days, and conversion collapses with every hour of delay.
- **Agent does:** Engages the lead immediately, qualifies against the agreed framework, enriches the record and routes to the right seller or books a meeting directly.
- **Escalates when:** The lead is enterprise-tier, strategically named, or expresses urgency or dissatisfaction - a human takes over immediately.
- **Systems:** Dynamics 365 or Salesforce, Marketing automation, Outlook calendar.
- **Value:** Speed-to-lead measured in seconds rather than hours, which is one of the most reliably proven conversion levers there is.

</details>

---

## Customer Service and Support

<details>
<summary><b>Expand 5 Customer Service use cases</b> - the highest-volume domain, and the least forgiving of a bad escalation path</summary>

### 1. Tier-0 Self Service Deflection
- **Problem:** Contact centres absorb enormous volumes of repetitive, low-complexity contacts at full human cost.
- **Agent does:** Resolves common questions from the knowledge base with cited answers, on web and in-app, around the clock.
- **Escalates when:** Confidence is low, the customer expresses frustration, the issue is billing or complaint related, or the customer asks for a human twice - the second ask is always honoured immediately.
- **Systems:** Knowledge base, ServiceNow CSM or Dynamics 365 Customer Service, Direct Line for custom web canvas.
- **Value:** 30-50% containment on suitable intents; the crucial metric is containment with satisfaction, not containment alone.

### 2. Order Status and Returns
- **Problem:** "Where is my order?" is often the single highest-volume contact reason in any organisation that ships anything.
- **Agent does:** Authenticates, retrieves live order and carrier tracking, and initiates a return with a label where policy permits.
- **Escalates when:** The order is lost or damaged, the return falls outside policy, or a refund exceeds the auto-approval threshold.
- **Systems:** Order management system, carrier APIs, payment provider, CRM.
- **Value:** Very large deflection on the highest-volume intent, with genuinely better customer experience because the answer is instant.

### 3. Warranty and Entitlement Check
- **Problem:** Agents waste handling time determining whether a customer is even entitled to the support they are requesting.
- **Agent does:** Identifies the product and customer, confirms warranty or contract entitlement, and explains what is covered.
- **Escalates when:** Entitlement is ambiguous, expired but disputed, or a goodwill exception is being requested.
- **Systems:** CRM, asset or product registry, contract system.
- **Value:** Handling time reduced; entitlement disputes drop because the answer is consistent and evidenced.

### 4. Complaint Intake and Triage
- **Problem:** Complaints arrive through scattered channels, get logged inconsistently, and regulated sectors face real penalties for mishandling them.
- **Agent does:** Captures a structured complaint, acknowledges within the regulatory window, classifies severity and routes to the right team.
- **Escalates when:** Vulnerability indicators are present, regulatory thresholds are triggered, or harm is alleged - these go to a specialist immediately, and the agent never attempts resolution.
- **Systems:** CRM, complaints case management, Dataverse for audit trail.
- **Value:** Regulatory acknowledgement compliance approaching 100%, with a defensible audit trail - often the compliance-driven reason this gets funded.

### 5. Agent Assist (internal copilot)
- **Problem:** Human agents search multiple systems mid-call while the customer waits, and new agents take months to become productive.
- **Agent does:** Surfaces relevant knowledge, customer history and next-best-action to the agent in real time during the interaction.
- **Escalates when:** Not applicable in the usual sense - this one never talks to the customer, which is exactly why it is low risk and a great second project.
- **Systems:** Dynamics 365 Customer Service or ServiceNow, knowledge base, CRM.
- **Value:** Handling time down 15-25%, new-agent ramp time cut substantially, and adoption is easy because it helps rather than replaces.

</details>

---

## Legal, Risk and Compliance

<details>
<summary><b>Expand 5 Legal and Compliance use cases</b> - highest scrutiny, so lead with retrieval and citation, never generation</summary>

### 1. Contract Clause Q&A
- **Problem:** Business teams ask Legal basic contract questions - notice periods, liability caps, termination rights - that are answerable from the document itself.
- **Agent does:** Retrieves the relevant clause from the executed contract and quotes it verbatim with a document and clause citation.
- **Escalates when:** The question asks for interpretation, advice or risk opinion rather than retrieval - the agent quotes, it does not advise.
- **Systems:** Contract lifecycle management, SharePoint, Entra ID for strict access scoping.
- **Value:** Large reduction in low-value Legal enquiries while keeping the interpretation boundary absolutely clear, which is what gets Legal to say yes.

### 2. NDA Self-Service
- **Problem:** Standard NDAs consume disproportionate Legal time for a document that is almost always unmodified.
- **Agent does:** Collects counterparty details, generates the standard NDA from the approved template, and routes it for signature.
- **Escalates when:** The counterparty requests any redline, or the deal involves regulated data, IP transfer or a non-standard jurisdiction.
- **Systems:** Template library, DocuSign or Adobe Sign, contract lifecycle management.
- **Value:** NDA turnaround from days to under an hour; Legal reclaims meaningful capacity for genuinely complex work.

### 3. Regulatory Change Monitoring
- **Problem:** Regulatory updates are missed until an audit finds them, and by then remediation is expensive.
- **Agent does:** Answers questions on current obligations and notifies owners when monitored regulations change materially.
- **Escalates when:** A change affects a control with a compliance deadline - the control owner and compliance lead are notified directly.
- **Systems:** Regulatory feed provider, SharePoint policy register, Power Automate, Power BI.
- **Value:** Shifts compliance from reactive to proactive and reduces audit findings; the value is avoided penalties, which finance teams do recognise.

### 4. Policy Attestation and Training
- **Problem:** Chasing annual attestations and mandatory training is a manual, universally disliked administrative grind.
- **Agent does:** Notifies employees of outstanding attestations, answers questions about the policy, and records completion.
- **Escalates when:** An attestation remains outstanding past the deadline, or the employee raises a concern or conflict while attesting.
- **Systems:** Viva Learning or LMS, SharePoint, HRIS, Power Automate.
- **Value:** Attestation completion rates typically move above 95%; the compliance evidence pack is generated automatically.

### 5. Incident and Whistleblower Intake
- **Problem:** People do not report concerns because the process is unclear, intimidating or feels insufficiently confidential.
- **Agent does:** Provides a confidential, consistent, always-available intake channel that captures a structured report and explains what happens next.
- **Escalates when:** Always, immediately, to the designated case handler. This agent intakes and reassures - it never assesses, judges or resolves.
- **Systems:** Dedicated case management with restricted access, Dataverse with strict audit and encryption.
- **Value:** Higher reporting rates and earlier detection of issues; genuinely one of the highest-impact uses on this entire list.

</details>

---

## Marketing

<details>
<summary><b>Expand 5 Marketing use cases</b> - brand safety is the hard constraint, so approval gates matter more than speed</summary>

### 1. Brand and Asset Finder
- **Problem:** Teams cannot find the current logo, template or approved image, so they reuse outdated assets and dilute the brand.
- **Agent does:** Finds the correct current asset from the DAM by plain-language description and confirms usage rights and version.
- **Escalates when:** The asset is restricted, licence-limited, or the requested use falls outside the licence terms.
- **Systems:** Digital asset management system, SharePoint, Teams.
- **Value:** Eliminates a constant low-grade time drain and materially reduces off-brand and licence-breaching usage.

### 2. Campaign Brief Generator
- **Problem:** Briefs arrive incomplete, so agencies and internal teams begin work on ambiguous requirements and rework follows.
- **Agent does:** Interviews the requester to capture audience, objective, budget, channels and success measures, then produces a complete structured brief.
- **Escalates when:** Budget exceeds the approval threshold, or the campaign touches a regulated claim or sensitive audience.
- **Systems:** SharePoint, Planner or Asana or Workfront, Teams.
- **Value:** Brief completeness improves sharply, cutting rework cycles that typically consume 20-30% of campaign timelines.

### 3. Content Localisation
- **Problem:** Localising campaigns across markets is slow, and local regulatory and cultural nuances get missed.
- **Agent does:** Drafts localised variants from approved source copy and flags claims needing local legal review.
- **Escalates when:** Any regulated claim, pricing statement or legal disclaimer is involved - these always require local review before publication.
- **Systems:** Translation service, DAM, SharePoint, marketing automation.
- **Value:** Localisation lead time cut substantially while keeping the regulatory review gate firmly human.

### 4. Event and Webinar Assistant
- **Problem:** Event logistics generate repetitive attendee questions that consume the events team during their busiest window.
- **Agent does:** Answers agenda, venue, access and speaker questions, handles registration and sends reminders.
- **Escalates when:** Accessibility needs, dietary or medical requirements, or VIP and speaker requests are raised.
- **Systems:** Event platform, Outlook, Dynamics 365 Marketing, Teams.
- **Value:** Events team focuses on the event rather than the inbox; attendance improves through reliable proactive reminders.

### 5. Competitive Intelligence Digest
- **Problem:** Competitor monitoring is ad hoc, so market shifts are noticed late and inconsistently across teams.
- **Agent does:** Answers questions on competitor positioning, pricing and announcements from a curated internal intelligence base.
- **Escalates when:** The query needs primary research or the source is unverified - the agent must not synthesise unsourced competitive claims.
- **Systems:** SharePoint intelligence library, market data feeds, Power BI.
- **Value:** Shared, consistent market view across sales and product; faster reaction to competitive moves.

</details>

---

## Operations and Supply Chain

<details>
<summary><b>Expand 5 Operations use cases</b> - data is usually good here, which makes these unusually deliverable</summary>

### 1. Shipment Track and Trace
- **Problem:** Internal teams and customers chase shipment status across multiple carrier portals with different logins and formats.
- **Agent does:** Provides unified live tracking across carriers with predicted delivery and exception status from one conversation.
- **Escalates when:** A shipment is delayed beyond SLA, lost, or damaged, or the customer is high-priority.
- **Systems:** TMS, carrier APIs, ERP, Power BI.
- **Value:** Very high deflection of status enquiries; exceptions are surfaced proactively instead of being discovered by an angry customer.

### 2. Inventory and Stock Lookup
- **Problem:** Sales and operations cannot see real stock position, so they over-promise and then under-deliver.
- **Agent does:** Reports live stock by location, incoming replenishment and available-to-promise dates.
- **Escalates when:** Stock is insufficient for a committed order, or an allocation decision between competing orders is needed.
- **Systems:** ERP, WMS, Power BI.
- **Value:** Fewer broken delivery promises and less expedited-freight cost, which is usually a large and underestimated line item.

### 3. SOP and Work Instruction Q&A
- **Problem:** Frontline staff need procedural answers immediately, and paper manuals or PDFs are unusable on a factory floor.
- **Agent does:** Answers procedure questions from controlled documents, mobile-first, always citing the document and revision number.
- **Escalates when:** The question involves a safety-critical step, or the relevant SOP is not found - guessing a procedure is genuinely dangerous.
- **Systems:** Document control system, SharePoint, Teams mobile.
- **Value:** Fewer procedural errors and faster training; the revision citation is what makes quality and audit teams comfortable.

### 4. Supplier Delay Escalation
- **Problem:** Inbound supply delays are discovered too late to re-plan, turning a manageable issue into a production stoppage.
- **Agent does:** Monitors expected receipts, queries suppliers on at-risk deliveries and reports confirmed revised dates to planners.
- **Escalates when:** A delay threatens a production run or customer commitment - planning and procurement are notified with impact context.
- **Systems:** ERP, supplier portal, Power Automate, Teams.
- **Value:** Earlier warning converts stoppages into re-plans; the avoided-downtime value here is often very large.

### 5. Demand and Capacity Planning Support
- **Problem:** Planners spend more time assembling data than analysing it, and scenario questions take days to answer.
- **Agent does:** Answers demand, capacity and utilisation questions and runs simple what-if scenarios against the plan.
- **Escalates when:** A scenario implies a capital or headcount decision, or the variance exceeds the planning tolerance.
- **Systems:** ERP, planning system, Power BI, Azure data platform.
- **Value:** Planners shift from data assembly to decision-making; scenario turnaround drops from days to minutes.

</details>

---

## Facilities and Workplace

<details>
<summary><b>Expand 5 Facilities use cases</b> - modest individual value, but extremely high visibility and easy adoption</summary>

### 1. Room and Desk Booking
- **Problem:** Hybrid work made booking a daily friction point, and booking tools are rarely where people already work.
- **Agent does:** Finds and books a room or desk by requirement - capacity, equipment, floor, proximity to colleagues - directly in Teams.
- **Escalates when:** No space matches, or the request needs special setup, catering or executive space.
- **Systems:** Room booking system, Outlook, Teams, occupancy sensors.
- **Value:** Space utilisation improves and daily friction disappears; the visibility of this one builds organisational confidence for bigger projects.

### 2. Maintenance Ticket Intake
- **Problem:** Facilities issues get reported by shouting down a corridor or not at all, so problems persist and worsen.
- **Agent does:** Captures the issue with location and photo, classifies severity, and raises a work order to the right trade.
- **Escalates when:** The issue is a safety hazard, a security breach or business-critical - these bypass the queue entirely.
- **Systems:** CAFM or IWMS such as Planon or Archibus, ServiceNow, Teams mobile.
- **Value:** Reporting rates rise significantly and response times improve; preventable deterioration is caught earlier.

### 3. Access Badge and Visitor Management
- **Problem:** Visitor pre-registration and badge issues create reception queues and inconsistent security compliance.
- **Agent does:** Pre-registers visitors, issues instructions and passes, and handles temporary badge requests for employees.
- **Escalates when:** The visitor requires escorted or restricted-area access, or badge requests show an anomalous pattern.
- **Systems:** Access control system, visitor management, Outlook, Entra ID.
- **Value:** Faster arrival experience with better security compliance, because the compliant path becomes the easiest path.

### 4. Health and Safety Reporting
- **Problem:** Near-misses go unreported because the form is long and the reporter sees no benefit, so leading indicators are lost.
- **Agent does:** Provides fast conversational incident and near-miss capture with photo support, on mobile, in under a minute.
- **Escalates when:** Always for injury, and immediately for anything reportable to a regulator - with automatic notification to the safety lead.
- **Systems:** EHS system, Dataverse, Teams mobile, Power BI.
- **Value:** Near-miss reporting frequently doubles or more, which is the leading indicator that actually prevents serious incidents.

### 5. Site Services Q&A
- **Problem:** Endless small questions - parking, cafeteria hours, wifi, shuttle times, lockers - interrupt the facilities team all day.
- **Agent does:** Answers site-specific service questions, resolving the user's location automatically from their profile.
- **Escalates when:** The question concerns an unplanned disruption or an emergency arrangement.
- **Systems:** SharePoint site information, Teams, Entra ID for location context.
- **Value:** Low individual value but very high volume; an excellent low-risk pilot that builds adoption habits across the whole workforce.

</details>

---

## Field Service and Maintenance

<details>
<summary><b>Expand 5 Field Service use cases</b> - mobile-first and offline-aware, or technicians will not use it</summary>

### 1. Technician Job Brief
- **Problem:** Technicians arrive on site without full history, so they diagnose from scratch and first-time fix rates suffer.
- **Agent does:** Delivers a spoken or on-screen job brief with asset history, prior faults, parts fitted, warranty status and site access notes.
- **Escalates when:** The asset has an open safety notice, or history indicates a repeat failure needing engineering involvement.
- **Systems:** Dynamics 365 Field Service or ServiceMax, asset registry, Teams mobile.
- **Value:** First-time fix rate improves measurably, which is the metric that drives both cost and customer satisfaction in field service.

### 2. Parts Availability and Ordering
- **Problem:** Technicians discover the part they need is unavailable only after travelling to site, wasting an entire visit.
- **Agent does:** Checks van stock, depot and supplier availability, then orders and schedules delivery to the job.
- **Escalates when:** The part is unavailable within the SLA window, or the cost exceeds the technician's authority.
- **Systems:** ERP, inventory and van-stock system, supplier APIs, field service platform.
- **Value:** Repeat visits reduced substantially; each avoided second visit is a large, easily quantified saving.

### 3. Diagnostic Troubleshooting Tree
- **Problem:** Diagnostic expertise sits with a few senior engineers who are a bottleneck and are gradually retiring.
- **Agent does:** Guides the technician through a structured diagnostic path informed by symptoms, telemetry and historical fault patterns.
- **Escalates when:** The tree is exhausted without resolution, or the fault is safety-related - it connects to a senior engineer with full context attached.
- **Systems:** Asset telemetry or IoT, knowledge base, field service platform, Teams.
- **Value:** Captures retiring expertise into a reusable asset and lifts the diagnostic capability of the whole workforce.

### 4. Safety Permit and Isolation Checks
- **Problem:** Permit-to-work and lockout-tagout compliance depends on paper that is easy to skip when a job is running late.
- **Agent does:** Walks the technician through the required permit and isolation checks, capturing evidence including photos at each step.
- **Escalates when:** Any check fails or is skipped - work is blocked and the supervisor is notified. This is a hard deterministic stop, never a generative judgement.
- **Systems:** EHS and permit system, Dataverse, Teams mobile with offline capture.
- **Value:** Safety compliance evidence becomes complete and timestamped; this protects lives first and the organisation second.

### 5. Job Completion and Evidence Capture
- **Problem:** Paperwork is completed hours later from memory, so quality is poor, billing is delayed and disputes follow.
- **Agent does:** Captures completion details, photos, parts used and customer signature conversationally at the point of work.
- **Escalates when:** The job is incomplete, a follow-up is needed, or the customer disputes the work performed.
- **Systems:** Field service platform, ERP for billing, SharePoint for evidence, offline-capable mobile.
- **Value:** Billing cycle shortened by days and dispute rates fall because evidence is captured at the moment of truth.

</details>

---

## Data, Analytics and Engineering

<details>
<summary><b>Expand 5 Data and Engineering use cases</b> - your technical teams are the most demanding users, so accuracy beats coverage</summary>

### 1. Data Catalogue Q&A
- **Problem:** Analysts cannot find the right table or trust the one they find, so they rebuild datasets that already exist.
- **Agent does:** Answers questions on where data lives, what fields mean, lineage, freshness and ownership.
- **Escalates when:** The dataset is undocumented, or access requires a governance approval decision.
- **Systems:** Microsoft Purview, Fabric, Power BI, SharePoint.
- **Value:** Analyst time-to-insight cut significantly; duplicate dataset creation falls, which reduces both cost and reporting inconsistency.

### 2. Self-Service Report Requests
- **Problem:** The BI team is a bottleneck for report requests, many of which already exist somewhere in the estate.
- **Agent does:** Interprets the request, points to an existing report if one matches, and raises a properly specified ticket if not.
- **Escalates when:** The request needs new data engineering, or touches sensitive or regulated data domains.
- **Systems:** Power BI, Fabric, Azure DevOps or Jira, Purview.
- **Value:** A large share of report requests resolve instantly against existing assets; the BI backlog shrinks without adding headcount.

### 3. Pipeline Incident Triage
- **Problem:** Data pipeline failures are noticed by the business before the data team, which is exactly the wrong order.
- **Agent does:** Reports pipeline health, explains failure causes in plain language and identifies downstream impacted reports and owners.
- **Escalates when:** A failure affects a regulatory or executive report, or automated retry does not resolve it.
- **Systems:** Azure Data Factory or Fabric, Azure Monitor, Purview lineage, Teams.
- **Value:** Faster detection and clearer impact communication; downstream consumers are told before they notice.

### 4. Code and Runbook Assistant
- **Problem:** Engineers hunt through wikis and old pull requests for internal patterns, runbooks and conventions.
- **Agent does:** Answers questions on internal standards, deployment runbooks and architecture decisions from approved repositories.
- **Escalates when:** The answer would touch production credentials, or the runbook step is destructive - those require human execution, always.
- **Systems:** Azure DevOps or GitHub, SharePoint, Confluence, Teams.
- **Value:** Onboarding time for engineers cut sharply; institutional knowledge stops leaving with people.

### 5. Access and Governance Requests
- **Problem:** Data access requests are slow and inconsistently governed, so people either wait too long or get too much.
- **Agent does:** Identifies the required dataset and access level, explains the governance requirement and routes to the data owner.
- **Escalates when:** The data is classified as sensitive or regulated, or the request creates a segregation-of-duties conflict.
- **Systems:** Purview, Entra ID, ServiceNow, Fabric.
- **Value:** Access provisioning accelerates while governance actually improves, because the compliant route becomes the fastest route.

</details>

---

## Choosing your first project

If you take one thing from this catalog, take this: **your first agent should be boring.**

The goal of project one is not transformation. It is proving the platform works, earning trust, and building the delivery muscle. Pick something high-volume, low-consequence and well-documented.

**The strongest first projects in this catalog:**

| Rank | Use case | Why |
|---|---|---|
| 1 | IT - Password and MFA Reset | Highest volume, clearest ROI, unambiguous success measure. |
| 2 | HR - Policy and Benefits Q&A | Content already exists and answers are non-consequential. |
| 3 | Facilities - Site Services Q&A | Almost zero risk, very high visibility, builds the usage habit. |
| 4 | Customer Service - Agent Assist | Never faces a customer, so the risk ceiling is low. |
| 5 | Operations - Shipment Track and Trace | Clean structured data and an obvious, chaseable pain point. |

**Deliberately avoid as project one:** anything that moves money, changes entitlements, gives advice, or touches a regulator. Those are project three, once you have earned the right.

Full scoring model with weightings: [docs/how-to-prioritise.md](docs/how-to-prioritise.md)

---

## The uncomfortable truths

Worth knowing before you commit a budget:

1. **Your content is the product.** An agent grounded on a stale, contradictory document library will be confidently wrong. Content remediation is usually the largest and least anticipated task in the plan.
2. **Deflection is not the goal - resolution is.** A contained conversation where the user left angry is worse than a transfer. Measure both, always.
3. **The escalation path is the trust mechanism.** Users forgive an agent that says "I do not know, here is a human." They do not forgive one that invents an answer.
4. **Adoption is a change programme, not a launch email.** Budget for it explicitly or watch a technically excellent agent go unused.
5. **Consequential actions must be deterministic.** Use generative AI for understanding and reach. Use topics, rules and explicit approval gates for anything with a consequence.

---

## Repository contents

| Path | What it covers |
|---|---|
| [docs/how-to-prioritise.md](docs/how-to-prioritise.md) | A weighted scoring model to rank candidates objectively |
| [docs/escalation-design.md](docs/escalation-design.md) | Detecting "outside my knowledge" and handing off well |
| [docs/architecture-patterns.md](docs/architecture-patterns.md) | The six reusable patterns behind all 60 use cases |
| [docs/platform-limits.md](docs/platform-limits.md) | Real Copilot Studio limits that shape what you can build |
| [docs/delivery-checklist.md](docs/delivery-checklist.md) | A practical 30-60-90 day delivery plan |

---

## Related repositories

Reference implementations of patterns described here:

- [copilot-studio](https://github.com/rupam13/copilot-studio) - Practitioner playbook, 16 chapters
- [copilot-studio-hitl-approvals](https://github.com/rupam13/copilot-studio-hitl-approvals) - Human-in-the-loop approval gates
- [copilot-studio-servicenow-handoff](https://github.com/rupam13/copilot-studio-servicenow-handoff) - Live-agent handoff and ITSM automation
- [copilot-studio-custom-canvas](https://github.com/rupam13/copilot-studio-custom-canvas) - Branded web embed with SSO

---

## Contributing

Have a use case that worked - or one that failed and taught you something? Failures are more valuable than successes here. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Licence

MIT - see [LICENSE](LICENSE). Use it, adapt it, present it to your leadership team.

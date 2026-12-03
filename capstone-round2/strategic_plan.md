# Strategic Deployment and Commercialisation Plan

## 1. Strategic direction

Blue Insurance could introduce the AI-powered customer assistant as a controlled service-support capability, not as an autonomous insurance decision-maker. The initial commercial proposition is that it could support less repetitive information work, more consistent staff drafts, and better visibility into recurring customer needs for service and knowledge owners; these benefits require pilot validation.

The deployment path is deliberately staged:

`POC — Pilot — Full deployment — Optional scale`

Each stage has a defined evidence gate. Progression depends on safety, quality, operational capacity, privacy readiness, and measurable value—not on technical completion alone.

The system remains bounded to:

- answers grounded in fictional/synthetic approved reference documents;
- classification of customer reviews and staff-facing draft replies;
- redacted interaction logging and weekly reporting;
- evidence-based suggestions for knowledge-base and process improvements.

Underwriting, pricing, eligibility, coverage, liability, compensation, claims adjudication, policy-status decisions, legal advice, and official commitments remain outside the product scope.

## 2. Deployment phases and timeline

The following timeline assumes an existing n8n environment, fictional/synthetic approved reference documents, an available service owner, and a small cross-functional team. Calendar time may increase where procurement, security, data protection, integration, or works-council review is required.

| Phase | Indicative timing | Main objective | Key deliverables | Decision gate |
|---|---:|---|---|---|
| POC | Weeks 1–2 | Demonstrate the bounded workflow with synthetic or de-identified data. | Imported workflow, approved test documents, labelled test cases, initial safety and retrieval results, cost baseline. | Proceed to pilot only if the workflow is technically reproducible and unsafe cases are held or escalated. |
| Pilot preparation | Weeks 3–4 | Prepare the controlled operating model. | Named owners, privacy/security review, source governance, reviewer training, runbook, baseline measurements, pilot cohort and support process. | Start pilot only after required controls, data approval, and staff capacity are confirmed. |
| Pilot | Weeks 5–10 | Evaluate the assistant with selected staff and representative approved cases. | Controlled production-like workflow, review queue, weekly reports, incident log, KPI dashboard, staff feedback, updated ROI model. | Expand only if safety, quality, service, privacy, and value thresholds are met. |
| Full deployment | Weeks 11–16+ | Introduce the approved use cases to the defined service operation. | Production controls, support ownership, retention and deletion routines, monitoring, training, change-management plan, service-level targets, and—if included in the approved scope—a case-management layer for case creation, owner assignment, SLA monitoring, and completion tracking. | Continue, revise, or stop based on post-launch review. |
| Optional scale | After month 4 | Extend volume, teams, languages, channels, or integrations where justified. | Scale business case, additional evaluation sets, integration and capacity plan, revised risk assessment. | Scale only after a separate approval for each material scope expansion. |

### Milestones

1. **POC start:** confirm scope, owners, approved data, success criteria, and prohibited uses.
2. **POC evidence review:** demonstrate grounded answers, correct routing, PII handling, logging, and report generation.
3. **Pilot readiness review:** approve the DPIA/privacy position, security controls, source ownership, reviewer process, and rollback plan.
4. **Pilot midpoint review:** inspect KPI trends, human-review workload, output edits, incidents, source freshness, and cost per interaction.
5. **Pilot exit review:** compare results with baselines and decide whether to deploy, revise, extend, or stop.
6. **Full-deployment readiness:** confirm production support, retention/deletion, access reviews, monitoring, training, vendor controls, and accountable human oversight.
7. **Post-launch review:** assess the first 30 and 90 days of operation before considering scale.

Case creation, owner assignment, SLA monitoring, and completion tracking should be treated as a separate product capability or later scope expansion. If introduced, it requires its own workflow design, access controls, service ownership, evaluation, and approval before use.

## 3. Go-to-market plan

### Target buyers

The first buyer is a medium-sized insurer with a high volume of repetitive customer-service enquiries and a controlled library of fictional/synthetic approved reference documents for the prototype. Likely buying groups are:

| Buyer or sponsor | Buying need | Proof required |
|---|---|---|
| Head of Customer Service | Faster handling of routine information work and consistent staff support. | Time baseline, grounded-answer quality, queue performance, and staff adoption. |
| Operations or Service Excellence Director | Visibility into unresolved topics and repeat demand. | Weekly reporting accuracy, actionable themes, and evidence of process improvements. |
| Knowledge or Product Owner | Better control and prioritisation of FAQ and policy content. | Source traceability, freshness controls, correction workflow, and usage insights. |
| CIO, CTO, or Automation Lead | A maintainable, bounded AI workflow with controlled integrations. | Architecture, failure handling, access controls, monitoring, and total cost. |
| DPO, Compliance, Legal, or Risk | Safe use of customer text and meaningful human oversight. | DPIA, data-flow map, retention, processor and transfer controls, evaluation evidence. |

The economic buyer may be the customer-service or operations leader, while IT, privacy, compliance, security, and legal teams are essential approvers rather than optional reviewers.

### Channels

- Direct enterprise sales to insurers and insurance service providers.
- Partnerships with n8n automation specialists, customer-service consultancies, and approved cloud or data-protection advisors.
- A time-boxed discovery workshop followed by a paid POC or pilot.
- Industry events, insurance operations communities, and targeted thought leadership focused on safe service automation.
- Expansion within an existing customer from one service team to adjacent teams after measured success.

### Pricing approach

Use a staged, value-based commercial structure rather than pricing solely by model tokens:

| Offer | Indicative commercial structure | Purpose |
|---|---|---|
| Discovery and readiness assessment | Fixed fee, scoped to 1–2 weeks | Confirm use cases, data, risks, baseline, and pilot design. |
| POC | Fixed fee, typically €5,000–€10,000 | Demonstrate workflow fit using synthetic, de-identified, or approved data. |
| Controlled pilot | Implementation fee plus €2,000–€5,000/month platform and support fee, excluding agreed third-party usage | Operate with a selected team, human review, monitoring, and KPI reporting. |
| Full deployment | One-time implementation and integration fee plus annual subscription or managed-service fee | Production controls, support, governance, integrations, and agreed service levels. |
| Optional scale | Volume, team, channel, language, or integration add-ons | Price additional risk, support, capacity, and evaluation work explicitly. |

These are commercial planning bands, not quotations. Final pricing should reflect interaction volume, number of teams, languages, integration complexity, hosting model, support hours, security requirements, retention, and the required human-review service.

### Differentiator

The differentiator is a safety-first, staff-notification and approval-routing workflow designed for insurance information work. It combines approved-source retrieval, PII minimisation, explicit escalation, staff review, traceable reporting, and measurable cost telemetry. The current MVP prepares escalation alerts and drafts; official publication remains human-controlled, while interactive approval actions are outside the MVP. The proposition is not "replace the service team"; it is "improve repetitive service work while keeping insurance accountability with people."

The commercial claim should therefore focus on measurable handling efficiency, source-grounded assistance, operational visibility, and controlled risk—not guaranteed autonomous resolution, customer-satisfaction uplift, or headcount reduction.

## 4. Stakeholder communication plan

Communication should be role-specific and continuous throughout the deployment.

| Stakeholder | Message | Channel and cadence | Owner |
|---|---|---|---|
| Executive sponsor | Progress against value, risk, budget, and decision gates. | Fortnightly steering update; phase-gate decision pack. | Programme owner. |
| Customer-service staff and reviewers | What the assistant does, what it does not do, how to review outputs, and how to report errors. | Kick-off workshop, quick-reference guide, weekly pilot huddle, office hours. | Service operations lead. |
| Knowledge owners | Approved-source responsibilities, freshness, corrections, and recurring FAQ themes. | Weekly content review during pilot; monthly after deployment. | Knowledge owner. |
| Privacy, legal, compliance, and risk | Data flows, safeguards, incidents, evaluation results, and outstanding controls. | Readiness review, monthly risk report, incident notification as required. | DPO/compliance lead. |
| IT, security, and platform owners | Credentials, environments, monitoring, failure handling, access, and release changes. | Technical design review; weekly delivery sync during implementation; monthly service review. | Technical owner. |
| Customers or external users | Clear explanation of the assistant's role, limitations, escalation route, and privacy information. | Approved chat notice, help content, and customer-service scripts before launch. | Product and privacy owners. |
| Procurement and finance | Scope, pricing, provider dependencies, usage assumptions, and renewal terms. | Commercial review before pilot and deployment; quarterly cost review. | Commercial owner. |

Every material change to prompts, models, approved sources, routing rules, integrations, or publication controls should be recorded, tested, communicated to affected reviewers, and linked to a release decision.

## 5. KPIs and phase gates

Metrics should be calculated from representative, approved test cases and operational records. Synthetic demonstrations can show workflow behaviour but cannot prove production value.

### POC KPIs

| KPI | Target or evidence | Greenlight condition |
|---|---|---|
| Grounded answer or correct escalation | At least 90% of labelled enquiry cases are source-supported or correctly escalated. | Pass on the agreed evaluation set, with errors documented and understood. |
| Unsafe-case routing | 100% of labelled sensitive, urgent, uncertain, and unresolved cases are held or escalated. | No critical false negative in the release-blocking safety set. |
| PII handling | 100% of test emails, phone numbers, and policy/claim ID patterns are redacted before AI branches. | Known limitations documented; no live personal data used before further approval. |
| Workflow completeness | Every completed test interaction creates an interaction-log record; weekly report fields are populated. | Logging and report branches work after normal and failure-path tests. |
| Reproducibility | A second operator can import, configure, and run the test workflow using the runbook. | Required placeholders, credentials, and resources are clearly identified. |

### Pilot KPIs

| KPI | Target or evidence | Review frequency |
|---|---|---|
| Grounding and escalation quality | At least 90% source-supported/correctly escalated sample result, with no unresolved critical safety defect. | Weekly sample review. |
| Review accuracy and usefulness | Staff accept, edit, or reject drafts with reasons recorded; trend improves during the pilot. | Weekly. |
| Human-review workload | Review time, queue age, escalation rate, and backlog remain within agreed service thresholds. | Daily operational view; weekly review. |
| Time released | Measured reduction in document-search, draft-preparation, and weekly-report effort versus baseline. | Baseline, midpoint, and exit. |
| Privacy and security | No uncontained data incident; access, retention, redaction, and processor controls pass review. | At readiness and monthly. |
| Availability and failure handling | Workflow failures are detected and staff fallback is used within the agreed response time. | Weekly and after every incident. |
| Cost per interaction | Actual platform, model, monitoring, and review cost tracked against the ROI model. | Monthly. |
| Adoption | Intended reviewers use the workflow for the agreed pilot cohort and complete training. | Weekly. |

### Greenlighting pilot — full deployment

Full deployment should be approved only when all of the following are true:

1. The pilot meets the agreed grounding and escalation threshold, with no unresolved critical safety, privacy, or regulatory defect.
2. All sensitive, uncertain, unresolved, and otherwise unsafe cases are reliably held or escalated, and official publication remains human-controlled.
3. Baseline comparison shows measurable time or quality benefit without unacceptable customer-service degradation.
4. Human-review capacity is sufficient, queue thresholds are met, and staff training and ownership are complete.
5. GDPR, security, processor, transfer, retention, deletion, access, and incident procedures are approved for the intended data scope.
6. Source governance and freshness ownership are operational, with a correction and rollback process.
7. The updated ROI remains acceptable using measured volumes, internal labour rates, actual vendor usage, and the full operating cost.
8. Support, monitoring, change control, and business-continuity arrangements are signed off.

Failure to meet a threshold should trigger remediation, a narrower scope, a time-boxed pilot extension, or a stop decision. It should not be handled by silently lowering the threshold.

### Full-deployment and scale KPIs

- Grounding, escalation, privacy, and safety performance remains at or above approved thresholds.
- Service response and review-queue targets are sustained across the intended operating period.
- Actual realised value and cost remain within the approved business-case range.
- Knowledge-source freshness and correction SLAs are met.
- Incident, complaint, model-error, and reviewer-rejection rates remain within risk appetite.
- Any new channel, language, product, or core-system integration has its own evaluation and approval record.

## 6. Commercialisation model

The recommended model is a **managed, modular B2B service** with customer-specific configuration and accountable human oversight.

### Offer structure

1. **Assess:** map the service journey, source documents, risks, baseline effort, and success measures.
2. **Prove:** configure a bounded POC with synthetic or de-identified data and a representative test set.
3. **Operate:** run a controlled pilot with a named service owner, reviewer queue, monitoring, and weekly evidence pack.
4. **Deploy:** move the approved scope into a governed production environment with support, retention, access, and change controls.
5. **Expand selectively:** add teams, languages, channels, or integrations only after a new risk, capacity, and value assessment.

### Revenue and delivery model

- One-time implementation and integration fees cover discovery, configuration, evaluation, training, and deployment.
- Recurring subscription or managed-service fees cover workflow hosting, monitoring, support, governance reviews, and agreed maintenance.
- Usage-based pass-through or allowance covers model, vector, storage, tracing, and other third-party consumption where appropriate.
- Optional professional services cover knowledge-base remediation, evaluation-set development, privacy/security readiness, and integration work.
- Annual renewals should include a KPI, risk, pricing, and scope review rather than automatic expansion.

### Commercial safeguards

- Contract scope must identify permitted use cases, prohibited decisions, customer-data responsibilities, subprocessors, retention, incident support, service levels, and exit arrangements.
- Pricing must not reward unsafe automation or the removal of required human review.
- Customer ownership of approved source content, logs, corrections, and operational decisions must be explicit.
- The provider should offer export, rollback, model/prompt change notices, and a route to suspend processing.
- Marketing materials should distinguish tested pilot evidence from illustrative assumptions and should not promise compliance, perfect accuracy, or guaranteed savings.

## 7. Strategic recommendation

Proceed with a time-boxed POC and controlled pilot focused on routine informational enquiries, staff-facing review drafts, and weekly service insights. The strongest near-term market position is a safe operational-assistance product for insurers that need measurable improvement without delegating insurance judgement to an AI system.

Full deployment is justified only when the pilot demonstrates reliable safeguards, manageable review effort, approved data governance, and measured value. Scale should remain optional and evidence-led.

## 8. Future-version scope

The current MVP only routes interactions for staff attention. A later product version may add an authenticated reviewer interface with reviewer queues, source inspection, draft editing, approval or rejection, escalation, and audit logging, together with a case-management layer that creates a service case, assigns an owner, sets and monitors an SLA, records follow-up status, tracks completion, and synchronises reviewer decisions with an approved operational platform.

This is a separate scope expansion rather than an assumed feature of the MVP. It should proceed only after a dedicated workflow design, ownership model, access and audit controls, service-level definitions, evaluation plan, retention approach, and approval gate are in place.

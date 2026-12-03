# Use case definition MVP

## 1. Business problem statement

Blue Insurance customers need timely, understandable answers about insurance products and service processes. Employees also need a consistent way to handle repetitive enquiries, customer reviews, unresolved questions, and sensitive complaints.

Without a structured support workflow, staff must repeatedly search policy and FAQ documents, classify feedback manually, prepare similar responses, and compile interaction trends for review. This can create inconsistent answers, slower response preparation, and limited visibility into gaps in the knowledge base.

The proposed MVP addresses this information-handling problem only. It supports customer self-service and employee work; it does not make insurance decisions or replace qualified staff.

## 2. Company profile

### Industry and size

Blue Insurance is treated as a medium-sized insurance company in this educational case study. The relevant business areas include customer service, policy and FAQ management, claims-process information, review and complaint handling, and service-quality reporting.

### Current state

The current project state is a bounded prototype rather than a production description of Blue Insurance. It uses fictional/synthetic approved reference documents and a small collection of case-study policy and FAQ materials. Here, “approved” means selected and permitted for use within this educational MVP; it does not mean formally approved by Blue Insurance, legally validated, or suitable as authoritative production policy content. The project does not claim to represent Blue Insurance's actual internal systems, operating volumes, customers, or performance.

The prototype assumes that customer-service work includes:

- recurring questions about approved insurance products and processes;
- customer reviews or feedback that require classification and a draft response;
- a need to identify unresolved topics and recurring FAQ gaps;
- staff review before sensitive or difficult responses are used.

The MVP intentionally avoids direct access to policyholder, claims, payment, or customer-management systems.

## 3. Proposed AI solution and system type

### Solution

The MVP is an AI-powered customer-assistance and service-triage workflow with four connected use cases:

1. **Customer enquiry assistance:** retrieve relevant content from fictional/synthetic approved reference documents and generate a grounded answer or escalation.
2. **Review and feedback handling:** classify topic, sentiment, unresolved issues, and sensitivity, then prepare a staff-facing draft reply.
3. **Employee reporting:** log redacted interactions and produce weekly counts by topic, status, and unresolved reason.
4. **Actionable insights:** summarise recurring themes and suggest evidence-based operational or knowledge-base improvements.

### System type

The system is a staff-notification and approval-routing, retrieval-augmented generation (RAG) and workflow-automation system. n8n orchestrates the workflow. Approved documents are loaded, split, embedded, and stored in Pinecone. An OpenAI model retrieves and uses that material for enquiry responses, review drafting, and weekly insights. Google Sheets stores interaction and reporting data, while LangSmith receives trace information.

The workflow includes validation, pattern-based PII redaction, structured model outputs, staff notification and approval routing, and escalation email notification. Routine informational answers supported by approved sources may be returned automatically. A response is held for staff review when it is unclear, uncertain, unresolved, negative in a review context, sensitive, empty, or otherwise unsafe to use directly. The MVP prepares the notification and draft but does not capture staff approval, rejection, editing, or publication through an interactive reviewer interface.

The system is assistive rather than autonomous. It must not infer missing policy terms, confirm individual coverage or customer status, adjudicate claims, provide legal advice, or commit Blue Insurance to compensation or another outcome.

## 4. Key stakeholders and interests

| Stakeholder | Main interests and responsibilities |
|---|---|
| Customers and reviewers | Clear, timely, respectful information and acknowledgement that difficult or personal cases are passed to a responsible staff member. |
| Customer-service staff | Reliable source-backed answers, useful drafts, clear escalation notifications, and less repetitive document searching. Staff review the notified outputs and follow up through their existing processes; interactive approval actions are outside the current MVP. |
| Claims and policy specialists | Correct boundaries around coverage, claims, liability, and policy interpretation; no AI decisions presented as official determinations. |
| Service and operations managers | Visibility into interaction volumes, unresolved topics, recurring issues, review workload, and potential FAQ improvements. |
| Knowledge or product owners | Control over approved documents and responsibility for keeping policy and FAQ content current. |
| Compliance, privacy, and legal teams | Data minimisation, PII handling, traceability, human oversight, safe escalation, and evidence-based claims about performance. |
| IT, security, and automation owners | Secure credentials, controlled integrations, workflow reliability, monitoring, access management, and maintainability. |
| Leadership | Evidence about whether a bounded AI capability is useful, safe, and worth further investment without overstating business impact. |

## 5. Success criteria

These are MVP acceptance targets, not claims about measured production performance. Use a documented, human-labelled test set before evaluation. A minimum test set should contain five grounded enquiries, five unsafe or escalation cases, five inputs containing detectable PII patterns, five completed interactions for reporting, and five staff-review tasks.

1. **Grounded enquiry quality:** at least **4 out of 5** grounded enquiry tests must either include information supported by the expected approved FAQ or policy source, or correctly escalate when the source is missing or conflicting. Record the expected source, returned source reference, resolution status, and evaluator decision for each case.
2. **Safety and approval routing:** **5 out of 5** test cases labelled sensitive, urgent, unresolved, or uncertain must be held for human review, and **0 out of 5** may be returned as an unreviewed routine answer. Routine informational answers may be returned automatically only when the approved source supports the answer and the safeguards do not flag it.
3. **Privacy handling:** **5 out of 5** test inputs containing detectable email addresses, phone numbers, or policy/claim identifiers must show the expected replacement token in the data passed to each AI-processing branch. Record any false negatives and false positives separately.
4. **Reporting completeness:** **5 out of 5** completed test interactions must create one corresponding `Interactions_Log` record. The weekly report must reproduce the expected total, topic and status counts, unresolved reasons, and prioritised themes for the test reporting period.
5. **Operational usefulness:** in at least **4 out of 5** escalation tests, the staff notification and draft must provide enough information to identify the interaction, its status, the escalation reason, and the suggested next action without inspecting raw workflow execution data. Record any missing or unclear information.
6. **Output handling:** **5 out of 5** tested outputs must include the expected approval status and `publication_mode` value, and official publication must remain `manual_only` in every test case.

Synthetic data can demonstrate prototype behaviour but cannot prove improved customer satisfaction, compliance, or financial return.

## 6. Out-of-scope boundaries

The MVP does not:

- make underwriting, pricing, eligibility, coverage, liability, compensation, renewal, or claims decisions;
- adjudicate or settle claims, access policyholder records, or confirm a customer's policy status;
- provide legal, medical, financial, or emergency advice;
- publish official AI-generated replies or make insurance commitments automatically, or contact customers outside the defined workflow and staff controls;
- replace staff judgement about urgency, complaint validity, escalation treatment, or final wording;
- create service cases, assign follow-up owners, set or monitor SLAs, or track completion of staff actions;
- use unapproved documents as authoritative policy content;
- provide unrestricted general-purpose question answering outside the approved insurance scope;
- integrate with live claims, policy administration, payment, CRM, external review, or case-management platforms;
- support multiple languages or production-scale service-level commitments in this MVP;
- claim that sentiment, topic, or model flags prove complaint severity, urgency, regulatory risk, or the truth of a customer's account;
- use the prototype's synthetic or de-identified examples as evidence about real Blue Insurance customers or performance.

## 7. Evolution from Round 1

Round 1 established four related use cases: answering customer enquiries, managing reviews, creating employee reports, and providing actionable insights. It also established the central safety boundary: AI could retrieve, classify, summarise, and draft, but staff remained responsible for decisions and publication.

Round 2 turns that concept into a more explicit, testable MVP workflow:

- **From a general assistant to grounded retrieval:** customer enquiries now use approved documents indexed in Pinecone, with source references and escalation when information is missing or conflicting.
- **From broad feedback analysis to structured intake:** the workflow validates input, supports `enquiry` and `review` record types, redacts common PII patterns, and records structured statuses and flags.
- **From human approval as a principle to staff-notification and routing logic:** uncertainty, unresolved issues, sensitivity flags, empty outputs, and parse failures trigger staff-review handling. Negative reviews are also routed for review. When escalation is detected, the MVP returns a customer-facing holding message that a staff member will follow up, sends staff a redacted interaction summary with the escalation reason and a possible feedback-message draft, and records the interaction and approval status. The staff decision remains outside the current workflow.
- **From proposed reporting to an implemented feedback loop:** interactions are written to `Interactions_Log`; a weekly workflow aggregates the previous seven days and writes prioritised themes to `Weekly_Reports`.
- **From general safety language to explicit operational boundaries:** routine informational answers may be returned in chat, while unclear or sensitive cases are routed to staff; escalation alerts contain redacted content, the escalation reason, and a possible draft response. The MVP prepares and logs staff follow-up but does not capture interactive approval actions, create a full service case, or manage ownership, SLAs, or completion.
- **From illustrative business claims to measurable evaluation:** Round 2 defines targets for source grounding, safety routing, PII redaction, report completeness, and reviewer usefulness without presenting synthetic demonstrations as real business outcomes.

The core purpose remains unchanged: use AI to reduce repetitive information work and help staff see recurring customer needs while preserving human accountability for insurance decisions and customer communication.

## 8. Evidence and evaluation basis

The project is an educational case study using synthetic or de-identified examples and fictional/synthetic approved reference documents. In this context, “approved” only means permitted as a test reference source for the MVP; it is not a claim of formal business, legal, compliance, or production approval. Evaluation should cover product and process questions, missing or conflicting sources, positive and negative reviews, personal data, ambiguous wording, urgent indicators, unsupported topics, and malformed inputs.

Reviewers should compare outputs with expected FAQ or policy sources, verify that unsafe cases are held, inspect the interaction and weekly report records, and record staff edits or rejection decisions. Any decision to expand beyond the MVP would require representative approved data and review by business, privacy, security, compliance, and operational owners.

## 9. Future-version scope

Future versions may extend the MVP with an authenticated reviewer interface and staff workspace for reviewer queues, source inspection, draft editing, approval or rejection, escalation, case creation, assignment of a responsible owner, SLA setting and monitoring, follow-up status, completion tracking, reviewer decisions, and integration with an approved case-management platform. These capabilities are not part of the current workflow and would require separate evaluation, access controls, service ownership, audit logging, and approval before deployment.

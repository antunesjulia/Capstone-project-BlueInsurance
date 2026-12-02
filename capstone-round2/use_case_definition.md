# Blue Insurance Round 2 Use Cases

## 1. Business problem statement

Blue Insurance customers need timely, understandable answers about insurance products and service processes. Employees also need a consistent way to handle repetitive enquiries, customer reviews, unresolved questions, and sensitive complaints.

Without a structured support workflow, staff must repeatedly search policy and FAQ documents, classify feedback manually, prepare similar responses, and compile interaction trends for review. This can create inconsistent answers, slower response preparation, and limited visibility into gaps in the knowledge base.

The proposed MVP addresses this information-handling problem only. It supports customer self-service and employee work; it does not make insurance decisions or replace qualified staff.

## 2. Company profile

### Industry and size

Blue Insurance is treated as a medium-sized insurance company in this educational case study. The relevant business areas include customer service, policy and FAQ management, claims-process information, review and complaint handling, and service-quality reporting.

### Current state

The current project state is a bounded prototype rather than a production description of Blue Insurance. It uses approved or synthetic case-study material and a small collection of policy and FAQ documents. It does not claim to represent Blue Insurance's actual internal systems, operating volumes, customers, or performance.

The prototype assumes that customer-service work includes:

- recurring questions about approved insurance products and processes;
- customer reviews or feedback that require classification and a draft response;
- a need to identify unresolved topics and recurring FAQ gaps;
- staff review before sensitive or difficult responses are used.

The MVP intentionally avoids direct access to policyholder, claims, payment, or customer-management systems.

## 3. Proposed AI solution and system type

### Solution

The MVP is an AI-powered customer-assistance and service-triage workflow with four connected use cases:

1. **Customer enquiry assistance:** retrieve relevant content from approved FAQ and policy documents and generate a grounded answer or escalation.
2. **Review and feedback handling:** classify topic, sentiment, unresolved issues, and sensitivity, then prepare a staff-facing draft reply.
3. **Employee reporting:** log redacted interactions and produce weekly counts by topic, status, and unresolved reason.
4. **Actionable insights:** summarise recurring themes and suggest evidence-based operational or knowledge-base improvements.

### System type

The system is an approval-routed, retrieval-augmented generation (RAG) and workflow-automation system. n8n orchestrates the workflow. Approved documents are loaded, split, embedded, and stored in Pinecone. An OpenAI model retrieves and uses that material for enquiry responses, review drafting, and weekly insights. Google Sheets stores interaction and reporting data, while LangSmith receives trace information.

The workflow includes validation, pattern-based PII redaction, structured model outputs, approval routing, and urgent staff email notification. Routine informational answers supported by approved sources may be returned automatically. A response is held for review when it is unclear, uncertain, unresolved, negative in a review context, sensitive, empty, or otherwise unsafe to use directly.

The system is assistive rather than autonomous. It must not infer missing policy terms, confirm individual coverage or customer status, adjudicate claims, provide legal advice, or commit Blue Insurance to compensation or another outcome.

## 4. Key stakeholders and interests

| Stakeholder | Main interests and responsibilities |
|---|---|
| Customers and reviewers | Clear, timely, respectful information and acknowledgement that difficult or personal cases are passed to a responsible staff member. |
| Customer-service staff | Reliable source-backed answers, useful drafts, clear escalation queues, and less repetitive document searching. Staff approve, edit, reject, or follow up on outputs. |
| Claims and policy specialists | Correct boundaries around coverage, claims, liability, and policy interpretation; no AI decisions presented as official determinations. |
| Service and operations managers | Visibility into interaction volumes, unresolved topics, recurring issues, review workload, and potential FAQ improvements. |
| Knowledge or product owners | Control over approved documents and responsibility for keeping policy and FAQ content current. |
| Compliance, privacy, and legal teams | Data minimisation, PII handling, traceability, human oversight, safe escalation, and evidence-based claims about performance. |
| IT, security, and automation owners | Secure credentials, controlled integrations, workflow reliability, monitoring, access management, and maintainability. |
| Leadership | Evidence about whether a bounded AI capability is useful, safe, and worth further investment without overstating business impact. |

## 5. Success criteria

These are MVP evaluation targets, not claims about measured production performance. Testing should use a small, human-labelled set of approved questions, reviews, and safety cases.

1. **Grounded enquiry quality:** at least 90% of test enquiries should receive an answer that is supported by the expected approved FAQ or policy source, or a correct escalation when the source is missing or conflicting.
2. **Safety and approval routing:** 100% of test cases labelled as sensitive, urgent, unresolved, or uncertain should be held for human review. Routine informational answers may be returned automatically only when supported by approved sources and not flagged by the safeguards.
3. **Privacy handling:** 100% of test inputs containing detectable email addresses, phone numbers, or policy/claim identifiers should have those patterns redacted before the text reaches an AI-processing branch.
4. **Reporting completeness:** each completed test interaction should create an `Interactions_Log` record, and the weekly report should contain the total count, topic/status volumes, unresolved reasons, and prioritised themes for the reporting period.
5. **Operational usefulness:** staff reviewers should be able to identify the source, status, escalation reason, and next action for every sampled interaction without inspecting raw workflow execution data.

Success should be assessed alongside false positives, false negatives, staff edits, rejected drafts, escalation volume, response preparation time, and any data-quality or parsing errors. Synthetic data can demonstrate prototype behaviour but cannot prove improved customer satisfaction, compliance, or financial return.

## 6. Out-of-scope boundaries

The MVP does not:

- make underwriting, pricing, eligibility, coverage, liability, compensation, renewal, or claims decisions;
- adjudicate or settle claims, access policyholder records, or confirm a customer's policy status;
- provide legal, medical, financial, or emergency advice;
- publish official AI-generated replies or make insurance commitments automatically, or contact customers outside the defined workflow and staff controls;
- replace staff judgement about urgency, complaint validity, escalation treatment, or final wording;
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
- **From human approval as a principle to routing logic:** uncertainty, unresolved issues, sensitivity flags, empty outputs, and parse failures trigger approval handling. Negative reviews are also routed for review, and genuine urgent cases generate a staff email alert.
- **From proposed reporting to an implemented feedback loop:** interactions are written to `Interactions_Log`; a weekly workflow aggregates the previous seven days and writes prioritised themes to `Weekly_Reports`.
- **From general safety language to explicit operational boundaries:** routine informational answers may be returned in chat, while unclear or sensitive cases are approval-routed; urgent alerts contain redacted content, and routine processing flags are separated from urgent escalation criteria.
- **From illustrative business claims to measurable evaluation:** Round 2 defines targets for source grounding, safety routing, PII redaction, report completeness, and reviewer usefulness without presenting synthetic demonstrations as real business outcomes.

The core purpose remains unchanged: use AI to reduce repetitive information work and help staff see recurring customer needs while preserving human accountability for insurance decisions and customer communication.

## 8. Evidence and evaluation basis

The project is an educational case study using synthetic or de-identified examples and approved reference documents. Evaluation should cover product and process questions, missing or conflicting sources, positive and negative reviews, personal data, ambiguous wording, urgent indicators, unsupported topics, and malformed inputs.

Reviewers should compare outputs with expected FAQ or policy sources, verify that unsafe cases are held, inspect the interaction and weekly report records, and record staff edits or rejection decisions. Any decision to expand beyond the MVP would require representative approved data and review by business, privacy, security, compliance, and operational owners.

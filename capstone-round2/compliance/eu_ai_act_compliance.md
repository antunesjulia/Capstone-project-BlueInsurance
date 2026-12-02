# EU AI Act Compliance — Blue Insurance AI Assistant MVP

## Status and scope

This document assesses the AI system described in `capstone-round2/mvp/MVP_workflow.json` against the EU Artificial Intelligence Act (Regulation (EU) 2024/1689), as amended and applicable at the time of review. It is a project compliance record, not legal advice or a substitute for review by Blue Insurance's legal, compliance, privacy, and technical owners.

The assessment covers the current MVP only: customer enquiry assistance, review classification and drafting, PII-aware routing, weekly reporting, and operational insights. It does not cover a future system that accesses policyholder systems or makes insurance, employment, credit, claims, pricing, or eligibility decisions.

## 1. Risk classification and step-by-step reasoning

### Classification outcome

**Current classification: limited-risk AI system with transparency obligations, subject to confirmation by the responsible legal/compliance owner.**

The system is not currently classified as a high-risk AI system under Annex III because its intended purpose is information retrieval, drafting, classification, triage, and reporting. It does not make or recommend an insurance risk, pricing, coverage, claims, eligibility, or compensation decision about a natural person.

It is nevertheless an AI system that directly interacts with people through the n8n chat interface and generates text. The customer should therefore be told that they are interacting with AI. The Commission states that Article 50 transparency obligations apply from 2 August 2026, which is before this document's review date. See the [European Commission Article 50 guidance and FAQ](https://digital-strategy.ec.europa.eu/en/faqs/transparency-obligations-under-article-50-ai-act).

### Classification steps

1. **Is there an AI system?** Yes. The workflow uses OpenAI language models and embeddings to generate answers, classify reviews, draft replies, and produce insights.
2. **Is the use prohibited?** No prohibited purpose is intended. The workflow does not manipulate or exploit vulnerabilities, conduct social scoring, perform biometric identification, or make decisions based solely on protected profiling.
3. **Is it a safety component of a regulated product?** No. The MVP is a customer-service workflow and is not a safety component of a product covered by the Union harmonisation legislation listed in the AI Act.
4. **Does it fall within an Annex III high-risk area?** Not as currently designed. It does not recruit or evaluate workers, operate critical infrastructure, determine access to essential services, assist law enforcement or migration decisions, administer justice, or perform biometric categorisation.
5. **Insurance-specific check:** Annex III includes AI systems intended for risk assessment and pricing in relation to natural persons in life and health insurance. This MVP does not perform that activity; it answers approved FAQ/policy questions and routes feedback. If the system is later connected to underwriting, pricing, eligibility, or claims decisions, the classification must be reassessed before deployment.
6. **Does it interact directly with natural persons?** Yes. The chat trigger communicates with customers, so the AI interaction must be clearly disclosed unless it is obvious from the context.
7. **Does it generate or manipulate content?** Yes. It generates answers, review drafts, and weekly summaries. Outputs must remain subject to the applicable provider/deployer transparency and marking arrangements, with human review before any external publication.
8. **Does sentiment classification automatically become emotion recognition?** Not on the current intended purpose. Sentiment is a text-classification signal used for routing and reporting, not biometric emotion recognition. It must not be presented or extended into an emotion-recognition system without a new assessment.

### Role allocation

- Blue Insurance would normally be the **deployer** using the workflow under its authority.
- Blue Insurance may also become a **provider** if it places the complete customer-assistance system on the market or puts it into service under its own name or trademark. The contract and product model should be checked.
- OpenAI, Google, Pinecone, LangSmith, Gmail, and any hosted n8n service may act as providers or processors for different components. Their contractual role, geographic location, and AI Act responsibilities must be confirmed.

## 2. Mandatory requirements summary

### Requirements that apply to the current limited-risk MVP

| Requirement | MVP action |
|---|---|
| AI interaction disclosure | Tell the customer at the start of the chat that Blue is an AI assistant. The existing greeting should state this plainly, for example: “I’m Blue, an AI assistant for Blue Insurance.” Do not imply that the customer is speaking to a human. |
| AI-generated content transparency | Disclose the AI chat interaction and preserve the distinction between routine informational answers, AI drafts, and approved staff responses. Keep `publication_mode: manual_only` for official staff publication and label staff-facing drafts. Confirm which provider-side machine-readable marking obligations apply to the chosen model/API and downstream system. |
| Human accountability | Keep staff responsible for coverage, claims, legal, compensation, complaint, urgency, and final-publication decisions. Sentiment, topic, and sensitivity flags must remain decision-support signals. |
| AI literacy | Staff and administrators who operate, review, or rely on the system should receive role-appropriate training on capabilities, limitations, hallucination risk, PII handling, escalation, and the meaning of model classifications. Article 4 AI-literacy obligations apply to providers and deployers. |
| Instructions and user information | Provide clear internal instructions and customer-facing privacy/AI information covering purpose, limitations, escalation, and how to contact staff. |
| Monitoring and incident handling | Monitor failures, unsafe outputs, incorrect routing, privacy incidents, and provider changes. Maintain an incident and correction procedure even though the current MVP is not high-risk. |
| Records and evidence | Retain a current system description, intended purpose, model/provider versions, test cases, human-review evidence, changes, incidents, and classification decision. |

The exact allocation of Article 50 duties between Blue Insurance and the upstream model provider must be confirmed in contracts and deployment documentation. The Commission's [transparency guidelines](https://digital-strategy.ec.europa.eu/en/library/guidelines-transparency-obligations-providers-and-deployers-ai-systems) provide current guidance for providers and deployers.

### Requirements that are not currently triggered but would apply if scope changes to high risk

If the system is used for life or health insurance risk assessment/pricing, or another Annex III high-risk purpose, the relevant provider/deployer must address the high-risk requirements, including:

- a documented risk-management system;
- appropriate data governance and data-management practices;
- technical documentation and automatic logging;
- clear instructions for use and transparency to deployers;
- effective human oversight;
- appropriate accuracy, robustness, and cybersecurity;
- quality-management, monitoring, corrective-action, and incident-reporting processes;
- the applicable conformity assessment, EU declaration of conformity, registration, and post-market obligations.

The Commission's current enforcement information indicates that Annex III high-risk rules apply from 2 December 2027 under the current amended timetable; the compliance owner should verify the applicable date and any later amendments before deployment. See the [European Commission enforcement framework](https://digital-strategy.ec.europa.eu/en/policies/enforcement-ai-act) and [AI Act text](https://eur-lex.europa.eu/eli/reg/2024/1689/oj/eng/).

## 3. Conformity Assessment Summary

### Current MVP assessment — limited risk

**Assessment result:** the current workflow does not require the formal high-risk conformity-assessment procedure because its documented intended purpose is limited to customer assistance, review drafting, routing, and aggregate reporting. It should not be represented as CE-marked or as having completed an EU high-risk conformity assessment.

The project should nevertheless complete an internal compliance assessment before a controlled pilot:

1. Freeze and describe the intended purpose and prohibited uses.
2. Confirm that the workflow does not access live policy, claims, pricing, underwriting, or eligibility systems.
3. Confirm the role of Blue Insurance as deployer and, if applicable, provider of the branded complete system.
4. Verify the AI disclosure in the chat greeting and label internal AI drafts.
5. Verify that routine informational answers remain within the approved scope and that unclear, uncertain, unresolved, sensitive, or otherwise unsafe cases remain approval-routed; official insurance decisions and commitments must not be automated.
6. Test grounded answers, out-of-scope questions, uncertain answers, negative reviews, sensitive messages, malformed input, PII redaction, and urgent escalation.
7. Record model, prompt, workflow, knowledge-base, and integration versions used for testing.
8. Review privacy, security, retention, third-party, and cross-border-transfer controls alongside the GDPR documentation.
9. Record unresolved risks, owners, acceptance decisions, and the conditions for a controlled pilot.
10. Reassess classification before adding any decision capability or new data source.

### Evidence expected for the controlled pilot

The compliance file should contain the workflow export, architecture and data-flow description, model/provider inventory, intended-use statement, prohibited-use statement, evaluation set and results, safety-routing results, sample human-review records, AI disclosure wording, change log, incident procedure, staff training record, and approval sign-off.

### Conditional high-risk assessment

If a future version becomes high risk, the provider must select the applicable conformity-assessment route under Article 43. Depending on the high-risk category and the use of harmonised standards or common specifications, this may involve internal control or assessment of the quality-management system and technical documentation with a notified body. The high-risk system may not be placed on the market or put into service until the applicable conformity requirements are satisfied and the required declaration/registration steps are completed. See [Article 43 of the AI Act](https://eur-lex.europa.eu/eli/reg/2024/1689/oj/eng/pdf#page=78).

This conditional assessment is not evidence that the current MVP is high risk; it is a change-control requirement if its intended purpose expands.

## 4. Technical Documentation Outline

The following skeleton is maintained as a proportionate internal technical file for the current MVP. If the system becomes high risk, expand it to meet Article 11 and Annex IV requirements of the AI Act.

### A. System identity and governance

1. Document owner, approvers, version, and review date
2. System name, workflow version, component versions, and change history
3. Provider/deployer/controller/processor role allocation
4. Contact points and escalation owners
5. Applicable jurisdictions and intended deployment environments

### B. Intended purpose and boundaries

1. Intended users and affected persons
2. Customer enquiry, review, reporting, and insight use cases
3. Intended inputs and outputs
4. Approved knowledge sources and content-governance process
5. Prohibited uses and non-goals
6. Human-review and manual-publication policy

### C. Architecture and operation

1. End-to-end architecture and data-flow diagram
2. n8n nodes, triggers, branches, error handling, and dependencies
3. OpenAI model and embedding components
4. Pinecone retrieval index and namespace design
5. Google Drive, Google Sheets, Gmail, and LangSmith integrations
6. Authentication, secrets management, network, and hosting assumptions
7. Availability, failure, retry, and fallback behaviour

### D. Data and knowledge management

1. Input-data categories and data-minimisation rules
2. PII redaction logic, known gaps, and test results
3. Approved-document ingestion, versioning, and removal process
4. Chunking, embeddings, retrieval, source references, and prompt context
5. Data quality, representativeness, and synthetic/de-identified data statement
6. Retention, deletion, access, backup, and rights-support procedures

### E. Model, prompts, and outputs

1. Model/provider identifiers and version records
2. System prompts, output schemas, temperature/settings, and safety instructions
3. Classification labels and their definitions
4. Uncertainty, sensitivity, and urgent-escalation rules
5. Output constraints: no coverage decisions, legal advice, or unsupported policy terms
6. Known limitations, hallucination risks, bias risks, and out-of-scope behaviour

### F. Evaluation and validation

1. Evaluation objectives and acceptance thresholds
2. Grounded-answer and source-reference tests
3. Review-topic, sentiment, unresolved-issue, and sensitivity-label tests
4. PII-redaction and prompt-leakage tests
5. Out-of-scope, adversarial, malformed, and failure-mode tests
6. Human-review agreement, edit, rejection, and escalation measures
7. Results, failures, corrective actions, and residual-risk decision

### G. Human oversight and operations

1. Staff roles, training, and permitted actions
2. Approval queue and urgent-alert procedures
3. Monitoring metrics, trace access, and audit records
4. Incident, complaint, correction, and model-failure procedures
5. Customer AI disclosure and escalation wording
6. Business continuity and safe shutdown procedure

### H. Compliance evidence and change control

1. AI Act classification rationale and reassessment triggers
2. Article 50 transparency evidence
3. GDPR DPIA, processing register, transfer assessment, and rights process
4. Processor/sub-processor and model-provider documentation
5. Security assessment and access review
6. Release approvals, material-change assessment, and rollback record

### I. Conditional high-risk annexes

If the intended purpose changes to high risk, add:

1. Article 9 risk-management file
2. Article 10 data-governance evidence
3. Article 11/Annex IV completed technical documentation
4. Article 12 logging specification and retention
5. Article 13 instructions for use and deployer information
6. Article 14 human-oversight design
7. Article 15 accuracy, robustness, and cybersecurity evidence
8. Quality-management-system evidence
9. Conformity-assessment route, EU declaration of conformity, and registration records
10. Post-market monitoring, serious-incident, and corrective-action records

## References

- [Regulation (EU) 2024/1689 — EU Artificial Intelligence Act, EUR-Lex](https://eur-lex.europa.eu/eli/reg/2024/1689/oj/eng/)
- [European Commission: AI Act regulatory framework](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai)
- [European Commission: Article 50 transparency FAQ](https://digital-strategy.ec.europa.eu/en/faqs/transparency-obligations-under-article-50-ai-act)
- [European Commission: Guidelines on transparency obligations](https://digital-strategy.ec.europa.eu/en/library/guidelines-transparency-obligations-providers-and-deployers-ai-systems)
- [European Commission: Enforcement framework](https://digital-strategy.ec.europa.eu/en/policies/enforcement-ai-act)

# Use Cases

## Scenario and framing

The project uses Blue Insurance as an educational case study. The retrieval reference documents were generated or synthesized from the public Blue Insurance website, while synthetic or appropriately de-identified review examples support sentiment and theme analysis. The generated reference documents are not official policy wording, and the review examples do not establish Blue Insurance's internal operations or needs.

The central problem is that customers need timely answers, while employees need a consistent way to understand repeated enquiries and feedback. AI assists employees and supports customer self-service; it does not make insurance decisions, resolve claims, publish replies autonomously, or replace qualified staff.



## Proposed use cases

### 1. Customer enquiry assistant: Answer customer enquiries
- **Need:** Customers need clear answers about insurance products, payments, and claims.
- **Proposal:** Use retrieval over fictional/synthetic approved reference documents. The assistant answers in plain language and provides traceability to the relevant source.
- **AI role:** Understand the question, retrieve relevant material, and generate a grounded answer. The model must not infer missing policy terms or make case-specific coverage or claims decisions.
- **Value and fit:** This reduces repetitive document searches and gives customers consistent first-line support while preserving human escalation for ambiguous or personal cases.

### 2. Manage customer reviews
- **Need:** Staff need to understand review sentiment and recurring themes and produce consistent responses.
- **Proposal:** Analyse review text, identify sentiment, category, and unresolved or sensitive issues, and generate a draft response. Cases with negative sentiment, difficult or ambiguous wording, or sensitive personal or policy data must receive human approval before publication.
- **AI role:** Classify content and draft natural-language replies based on approved guidance. The model must not confirm customer status or make coverage, liability, compensation, or outcome commitments.
- **Value and fit:** A bounded review-analysis workflow can improve response preparation and help staff identify common complaints.

### 3. Create employee reports
- **Need:** Employees need a single view of chatbot interactions and customer feedback.
- **Proposal:** Automatically collect, anonymize or minimize, and categorize interactions and feedback. Produce reports that show query volumes, categories, resolution status, and unresolved reasons.
- **AI role:** Extract categories and patterns, summarize examples, and assign agreed statuses. Staff remain responsible for correcting labels and validating reports.
- **Value and fit:** Structured reporting reduces manual compilation and makes operational issues easier to review.

### 4. Provide actionable insights
- **Need:** Leadership and service teams need to see priorities rather than isolated interactions.
- **Proposal:** Aggregate FAQs, complaints, unresolved issues, repeated topics, and evidence-based improvement opportunities in a dashboard or recurring report.
- **AI role:** Identify repeated themes and draft prioritized summaries. Findings must show counts and source examples and remain separate from unsupported causality or satisfaction claims.
- **Value and fit:** Actionable trends can inform FAQ updates, training, process improvements, and escalation changes.

## POC scope

The POC includes enquiry grounding, review sentiment and draft generation, categorized employee reporting, and an insights dashboard or recurring summary. Use fictional/synthetic approved reference documents and synthetic or de-identified feedback, one language, and human-review routing for difficult or ambiguous cases, negative-sentiment reviews, and sensitive or personal-data cases. The POC produces approval-gated outputs; it does not provide a complete reviewer interface or public publishing workflow. The dashboard is a separate reporting demonstration, not a decision engine.

Out of scope: automated policy decisions, claims adjudication, legal advice, compensation decisions, direct access to policyholder systems, automated publication of review replies, and production integrations with external review or customer-management platforms.

## Example input and output

**Input:** fictional/synthetic approved reference documents, a customer query, a small approved topic taxonomy, synthetic or de-identified feedback, and approved tone or escalation guidance.

**Output:** a sourced enquiry response or escalation, review category and sentiment, unresolved issue or sensitivity flags, an employee report, and a prioritized insights summary. Human reviewers approve, edit, or reject difficult or ambiguous responses, negative-sentiment reviews, and responses involving sensitive or personal data before publication.

## Evaluation

Test product, payment, and claims questions; missing or conflicting documents; positive and negative reviews; unresolved interactions; claim-specific content; personal data; ambiguous wording; and urgent or legal indicators. Review:

- Answer accuracy and grounding against approved source documents.
- Whether unsupported or case-specific answers are avoided.
- Whether every public draft is supported and safely worded.
- Topic, sentiment, and unresolved-issue classification against human-labelled examples.
- Whether sensitive cases are flagged and held for human review.
- Report completeness and whether recurring themes are reflected correctly.
- Staff edit/rejection rate and preparation time.

With synthetic data, these tests evaluate prototype behavior only. They do not prove improved customer satisfaction, compliance, or business performance.

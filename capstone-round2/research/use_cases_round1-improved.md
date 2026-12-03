# Refined Use Cases Carried Forward from the Round 1 POC

This document records the refined use-case baseline carried from the Round 1 POC into the Round 2 MVP. It is supporting research, not a separate implementation specification.

## Scenario and research basis

Blue Insurance is used as an educational case study of a medium-sized insurer. The Kaggle review dataset is synthetic and generated for the Blue Insurance case study; it is used as a reference for developing the synthetic policy and FAQ material and the prototype product taxonomy. The current working FAQ and policy documents describe Auto/Car, Homeowners/Home, Renters, Small-Business/Business-Liability, and Flood Insurance as a Homeowners add-on. These products define the current prototype scope. The project does not claim to describe Blue Insurance's internal operations, customer needs, or performance.

External sector research supports the direction of the Round 2 MVP. EIOPA reports that insurers are exploring generative AI across the value chain, with customer service, claims management, and sales and distribution among the most active areas. Its digitalisation work also identifies customer service and FAQ support as relevant applications. This supports testing a bounded information and triage assistant, while the regulatory and operational limits below remain essential. See [EIOPA's report on generative AI in insurance](https://www.eiopa.europa.eu/document/download/bec886e2-dea0-4bbe-9624-d5f23f85700a_en?filename=EIOPA-BoS-25-679-GenAI-Report.pdf) and its [report on digitalisation in the European insurance sector](https://www.eiopa.europa.eu/publications/eiopas-report-digitalisation-european-insurance-sector_en).

The prototype also follows data-minimisation, purpose-limitation, transparency, and accountability principles described by the [European Data Protection Board](https://www.edpb.europa.eu/topics/key-gdpr-concepts/basic-principles_en). The review dataset used for demonstrations is synthetic or generated and therefore does not provide evidence about real Blue Insurance customers.

## Why these use cases fit a medium-sized insurer

A medium-sized insurer may have meaningful volumes of repetitive customer questions and feedback but fewer specialist resources than a large insurer to monitor every interaction, maintain extensive service operations, or build several separate automation systems. These use cases are therefore deliberately narrow and connected:

- They address recurring language and information-handling work across the approved Auto/Car, Homeowners/Home, Renters, Small-Business/Business-Liability, and Flood Insurance materials.
- The Round 1 POC used a Google Sheets knowledge base and simple keyword retrieval; the Round 2 MVP advances this to approved-document ingestion from Google Drive, embeddings, and Pinecone retrieval, without direct access to core policy or claims systems.
- They support staff by retrieving, classifying, summarising, and drafting; they do not automate coverage, claims, liability, compensation, or legal decisions.
- They create measurable outputs such as grounded-answer quality, unresolved-question counts, draft-review time, escalation rates, and recurring FAQ gaps.
- Human approval and a controlled scope reduce the operational and compliance exposure of an initial MVP while allowing the organisation to assess whether a larger deployment is justified.

The central problem is that customers need timely, understandable information, while employees need a consistent way to handle repeated enquiries and feedback. AI supports customer self-service and employee work; it does not replace qualified staff or make insurance decisions.

## Proposed use cases

### 1. Customer enquiry assistant: Answer product and process questions

- **Need:** Customers may need quick answers about Auto/Car, Homeowners/Home, Renters, Small-Business/Business-Liability, or Flood Insurance, as well as payments, renewals, documentation, and claims processes.
- **Proposal:** Use retrieval over fictional/synthetic approved Blue Insurance reference documents. The assistant answers general questions in plain language and provides traceability to the relevant source document or FAQ ID.
- **AI role:** Understand the question, retrieve relevant material, and generate a grounded answer. The model must not infer missing policy terms, confirm case-specific coverage, or decide a claim.
- **Value and fit:** This could support more consistent first-line information and help reduce repetitive document searches for a medium-sized service team, without assuming a large 24/7 support operation. Questions involving a person's policy, claim, urgency, or uncertainty are routed to staff.

### 2. Manage customer reviews and feedback

- **Need:** Staff need to understand feedback about claims, billing, policy clarity, sales conduct, and digital service across the approved product scope, and prepare consistent responses.
- **Proposal:** Analyse review text, identify sentiment, topic, unresolved or sensitive issues, and generate a draft response. Negative, ambiguous, urgent, or personal-data cases must receive human approval before publication.
- **AI role:** Classify content and draft natural-language replies using prompt-defined tone guidance. The model must not confirm customer status or make coverage, liability, compensation, or outcome commitments.
- **Value and fit:** A bounded workflow could support less repetitive preparation work for a medium-sized team and make recurring product or service issues easier to identify, while keeping publication under staff control.

### 3. Create employee reports

- **Need:** Employees need a single view of chatbot interactions and customer feedback across the approved product scope.
- **Proposal:** Collect, minimise or redact, and categorise interactions and feedback. Produce reports showing query volumes, product or topic categories, resolution status, unresolved reasons, and cases requiring review.
- **AI role:** Extract categories and patterns, summarise examples, and assign agreed statuses. Staff remain responsible for correcting labels and validating reports.
- **Value and fit:** Structured reporting could support less manual compilation and give a medium-sized insurer a repeatable way to monitor service friction without introducing a large data platform at MVP stage.

### 4. Provide actionable insights and knowledge-base improvements

- **Need:** Leadership and service teams need priorities rather than isolated interactions, including visibility into questions the current FAQ cannot answer.
- **Proposal:** Aggregate enquiries, reviews, unresolved issues, repeated topics, and evidence-backed improvement opportunities in a dashboard or recurring report. Count unanswered or low-confidence questions by product and topic to identify which FAQ or policy explanation should be reviewed next.
- **AI role:** Identify repeated themes and draft prioritised summaries. Each finding must include counts and anonymised source examples and remain separate from unsupported causality or customer-satisfaction claims.
- **Value and fit:** This gives a medium-sized insurer a practical feedback loop for improving FAQs, staff guidance, training, and escalation procedures without allowing the AI to change policy wording or make business decisions.

## MVP scope

The MVP includes grounded answers for the Auto/Car, Homeowners/Home, Renters, Small-Business/Business-Liability, and Flood Insurance information represented in the fictional/synthetic approved reference documents; review sentiment, topic, unresolved-issue, and sensitivity classification; approval-routed draft responses; employee reporting through `Interactions_Log` and `Weekly_Reports`; and workflow-generated insights. The separate Tableau dashboard is inherited pre-POC analysis, not an MVP workflow output. The MVP uses those reference documents, synthetic or de-identified feedback, one language, and staff handling for difficult or ambiguous cases, negative-sentiment reviews, and sensitive or personal-data cases.

Out of scope are automated underwriting or policy decisions, claims adjudication, legal advice, compensation decisions, direct access to policyholder systems, automated publication of review replies, and production integrations with external review or customer-management platforms.

## Example input and output

**Input:** fictional/synthetic approved Blue Insurance reference documents, a customer question about one of the represented products or related processes, a small approved topic taxonomy, synthetic or de-identified feedback, and prompt-defined tone and escalation guidance.

**Output:** a sourced enquiry response or escalation, review category and sentiment, unresolved-issue or sensitivity flags, an employee report, and a prioritised insights summary. The current workflow prepares staff notifications and drafts; reviewers approve, edit, or reject difficult or ambiguous responses, negative-sentiment reviews, and responses involving sensitive or personal data through their existing processes before publication. Interactive reviewer actions and write-back are outside the current MVP.

## Evaluation

Test Auto/Car, Homeowners/Home, Renters, Small-Business/Business-Liability, and Flood Insurance questions; payment and claims-process questions; missing or conflicting documents; positive and negative reviews; unresolved interactions; personal data; ambiguous wording; urgent indicators; and questions outside the approved product scope. Where possible, use FAQ IDs as expected source labels for a small test set.

Review:

- Answer accuracy and grounding against approved source documents.
- Whether the correct FAQ or policy source is retrieved.
- Whether unsupported or case-specific answers are avoided.
- Whether every public draft is supported and safely worded.
- Topic, sentiment, and unresolved-issue classification against human-labelled examples.
- Whether sensitive cases are flagged and held for human review.
- Report completeness and whether recurring themes and FAQ gaps are reflected correctly.
- Staff edit or rejection rate, approval time, and escalation rate.

With synthetic data, these tests evaluate prototype behaviour only. They do not prove improved customer satisfaction, compliance, or business performance. A production decision would require representative, approved data and review by the relevant business, privacy, security, and compliance owners.

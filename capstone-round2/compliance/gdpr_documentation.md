# GDPR Documentation ? Blue Insurance AI Assistant MVP

## Status and scope

This document describes the privacy design of the current Blue Insurance MVP workflow in `capstone-round2/mvp/MVP_workflow.json`. It is a project design record and short DPIA-style assessment for an educational prototype, not legal advice or a completed production GDPR assessment.

The project uses synthetic, de-identified, or appropriately controlled demonstration data. It must not be connected to real policyholder data until the controller, purposes, legal bases, notices, processor agreements, retention schedule, transfer safeguards, security controls, and rights procedures have been approved.

The workflow applies data minimisation and purpose limitation as design goals. GDPR requires personal data to be processed lawfully, fairly, transparently, for specified purposes, and no longer than necessary; the controller remains responsible for demonstrating compliance. See [GDPR Articles 5 and 6](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng/).

## 1. Data flow map

```text
Customer chat message
        |
        v
n8n Chat Trigger
        |
        v
Validate input + generate record ID + redact detected email/phone/POL/CLM identifiers
        |
        +------------------------------+
        |                              |
        v                              v
Enquiry branch                    Review branch
        |                              |
        v                              v
Pinecone retrieval of          OpenAI review classifier
approved FAQ/policy content    and draft generator
        |                              |
        +--------------+---------------+
                       v
        Safeguard evaluation and status classification
                       |
        +--------------+----------------+
        |                               |
        v                               v
Human approval / staff view       Urgent escalation check
        |                               |
        +---------------+---------------+
                        v
              Google Sheets interaction log
                        |
          +-------------+--------------+
          |                            |
          v                            v
  LangSmith intake trace       Weekly aggregation and insights
                                       |
                                       v
                              Google Sheets weekly report

Approved documents in Google Drive
        |
        v
File-type validation -> download -> split -> OpenAI embeddings -> Pinecone

Urgent case -> Gmail staff alert containing redacted case details
```

### Data categories in the flow

- Customer-submitted free text, which may contain contact details, policy or claim identifiers, complaint details, or other personal information volunteered by the customer.
- Derived metadata: record ID, record type, timestamp, topic, sentiment, resolution status, unresolved reason, sensitivity flags, approval status, queue, and reviewer fields.
- Redacted text used for AI processing and logging.
- Fictional/synthetic approved reference documents, which should not contain unnecessary personal data.
- Operational report data: counts, topics, statuses, unresolved reasons, and sample record IDs.
- Technical and audit data held by n8n or connected services, including execution records and trace metadata, subject to their configuration.

Pattern-based redaction is not anonymisation and is not guaranteed to detect every personal-data category. Original input may still exist temporarily in the n8n trigger or execution context; production configuration must address execution-data retention and access separately.

## 2. Processing activities register

The following is a provisional register. The Blue Insurance controller must confirm the final legal basis and retention period for its jurisdiction, customer notices, contracts, and operational requirements.

| Activity | Purpose and data | Provisional legal basis | Retention requirement | Recipients / processors |
|---|---|---|---|---|
| Receive and validate an enquiry or review | Handle a customer request; validate record type and message length; generate a record ID and timestamp. | Usually Art. 6(1)(b) where necessary to respond to a customer request, or Art. 6(1)(f) for a documented customer-service and safety interest. The controller must decide case by case. | Only for the time needed to route and record the interaction; exact period is not configured in the MVP. | Blue Insurance service staff; n8n host. |
| Redact and minimise customer text | Remove detected email addresses, phone numbers, and policy/claim ID patterns before AI processing. | Same primary basis as the underlying customer-service activity; not a replacement for a lawful basis. | Temporary processing data should be deleted as soon as the next workflow step succeeds; configure n8n execution-data deletion. | n8n; authorised workflow administrators. |
| Answer an insurance enquiry | Retrieve fictional/synthetic approved reference content and produce a sourced answer or escalation. | Usually Art. 6(1)(b) for a requested service response or Art. 6(1)(f) for first-line service support, subject to the controller's assessment and transparency notice. | Redacted input, answer, source references, and review status only for the approved service-record period. | OpenAI, Pinecone, n8n, authorised Blue Insurance staff. |
| Classify reviews and draft replies | Identify topic, sentiment, unresolved issues, sensitivity flags, and prepare a staff draft. | Usually Art. 6(1)(f) for feedback handling and service improvement, unless another documented basis applies. Do not rely on sentiment as a decision about a person. | Retain only as long as needed for review, response, complaint handling, and defensible service reporting. Set an approved limit. | OpenAI, n8n, Google Sheets, authorised staff. |
| Hold and escalate sensitive cases | Route uncertain, negative, unresolved, or sensitive outputs for human review; send an urgent staff alert where configured. | Underlying service/complaint-handling basis; any special-category data requires an additional Art. 9 condition and safeguards. | Urgent alerts and copied message content should have a short, explicit retention and deletion rule. | Authorised Blue Insurance staff, Gmail, n8n, Google Sheets. |
| Store the interaction log | Maintain a controlled operational record of redacted interaction text, classifications, approvals, and review decisions. | Art. 6(1)(f) may be appropriate for service governance and audit, or Art. 6(1)(c) where a specific legal obligation applies; controller must document the choice. | The MVP has no deletion workflow. Define separate periods for active review, complaint/legal hold, and aggregated reporting, then enforce them. | Google Sheets, n8n, authorised staff and administrators. |
| Generate weekly reports and insights | Count recent interactions, identify unresolved reasons and recurring themes, and support FAQ or process improvements. | Art. 6(1)(f) may support proportionate service improvement; use aggregated or de-identified data wherever possible. | Prefer short-lived source rows and longer retention only for genuinely aggregated reports. Do not retain raw free text in reports unless necessary. | Google Sheets, OpenAI, LangSmith if enabled, authorised managers. |
| Monitor and troubleshoot workflow runs | Detect failures, investigate safety routing, and maintain reliability. | Art. 6(1)(f) for security, accountability, and service reliability, limited to what is necessary. | Configure the shortest useful n8n and LangSmith execution/trace retention; access must be restricted and reviewed. | n8n administrators, LangSmith, relevant support staff. |

### Register decisions still required before production

- Name the controller, any joint controllers, and each processor/sub-processor.
- Confirm the legal basis, legitimate-interest assessment where applicable, and privacy notice wording.
- Set retention periods and implement deletion or anonymisation jobs across n8n, Google Sheets, OpenAI, Pinecone, LangSmith, Gmail, and backups.
- Decide whether any customer message may contain special-category data and document the Art. 9 condition and handling rule if so.
- Confirm access roles, audit logging, incident handling, and processor contract terms.

## 3. Short DPIA for the highest-risk processing

### Processing assessed

The highest-risk activity is sending customer-submitted free text, which may contain complaint details, policy or claim information, contact details, or sensitive personal circumstances, to external AI and monitoring services for classification, drafting, retrieval support, and escalation. The workflow also creates derived sentiment and sensitivity flags and sends selected redacted content to staff by email.

A full DPIA may be required if the production deployment is likely to result in a high risk to individuals' rights and freedoms. The EDPB describes a DPIA as a written assessment for processing likely to result in high risk; see its [DPIA guidance](https://www.edpb.europa.eu/documents/guideline/data-protection-impact-assessments-high-risk-processing_en).

### Necessity and proportionality

- The purpose is limited to first-line information support, feedback triage, staff drafting, and aggregate service improvement.
- The system does not access policyholder systems or make coverage, claims, pricing, legal, or compensation decisions.
- The workflow validates message length and record type and redacts common identifiers before AI processing.
- Fictional/synthetic approved reference documents are separated from customer interaction data and are used as the knowledge source.
- Approval routing for unsafe cases and the prohibition on automated insurance decisions reduce the effect of incorrect or unsafe outputs. Routine informational answers may be returned automatically when they are supported by approved sources and pass the safeguards.
- The design does not yet establish sufficient retention, rights, transfer, access, or deletion controls for production.

### Main risks and controls

| Risk to individuals | Existing MVP control | Further control required before production |
|---|---|---|
| Personal data or sensitive details are sent to an AI provider. | Redaction of common email, phone, and policy/claim ID patterns; redacted text is intended for AI branches. | Use a documented data-classification rule, test redaction against representative cases, minimise prompts, confirm provider data-use terms, and block or route high-risk content where appropriate. |
| Redaction misses names, addresses, health details, free-text identifiers, or contextual clues. | Pattern-based redaction and sensitivity flags. | Add robust detection and human review, prohibit unnecessary sensitive data, test false negatives, and never describe the result as anonymous without assessment. |
| A model produces an inaccurate or unfair answer or categorisation. | Approved-source retrieval, structured output, uncertainty handling, approval routing for flagged cases, and no automated insurance decisions. | Maintain a labelled evaluation set, monitor error and disparate-impact signals, record reviewer decisions, and provide correction and escalation routes. |
| Sentiment or sensitivity flags are treated as a decision about a person. | Flags are intended as descriptive routing signals; the workflow does not make insurance decisions. | Document this limitation in staff guidance, prohibit automated adverse action, and require staff to assess the underlying message. |
| Sensitive or urgent content is distributed too broadly by email, sheets, traces, or logs. | Urgent alert uses redacted text and sends to a configured staff address. | Use least-privilege groups, encryption, access reviews, short retention, no sensitive content in subject lines, and a documented incident process. |
| A data subject cannot exercise rights across connected systems. | Record IDs and structured log fields support tracing. | Create a manual rights procedure, system inventory, search/delete capability, identity verification, and processor-assistance commitments. |
| International transfer or government-access risk is not assessed. | Services are named and credentials are externalised. | Confirm hosting and support locations, subprocessors, transfer tools, supplementary measures, and transfer impact assessments before live data use. |

### Residual risk and decision

Residual risk is not acceptable for real customer data until the missing retention, rights, processor, transfer, security, and testing controls are completed. For the educational MVP, use synthetic or de-identified data, keep the workflow inactive or controlled, and treat all outputs as drafts for human review.

## 4. Data subject rights support

The MVP does not currently provide a customer-facing rights portal or automated rights workflow. A production service should support the rights below through the controller's existing privacy or customer-service process.

| Right | MVP support and required procedure |
|---|---|
| Information and transparency | Provide a clear notice before or at collection describing purposes, legal bases, categories, recipients, retention, transfers, rights, and automated-processing safeguards. The chat greeting alone is not a full privacy notice. |
| Access | Verify identity, search by record ID and authorised identifiers across n8n execution data, Google Sheets, Pinecone metadata, LangSmith traces, Gmail alerts, and relevant backups, then provide a copy or explain lawful limits. |
| Rectification | Correct inaccurate log metadata or staff-entered review fields. If a source document is wrong, correct the approved source and record the correction; do not silently alter audit evidence. |
| Erasure | Delete or anonymise personal data from operational stores and instruct processors where applicable, unless a documented legal, complaint, security, or legal-claims exception applies. |
| Restriction | Mark processing as restricted while accuracy, lawfulness, objection, or erasure is assessed; prevent the record from being used for new insight generation. |
| Objection | Provide an objection route for processing based on legitimate interests. Pause the relevant service-improvement processing while the controller assesses overriding grounds. |
| Data portability | Where processing is based on consent or contract and carried out by automated means, provide relevant data in a structured, commonly used, machine-readable format where the right applies. |
| Withdraw consent | If consent is used for any processing, make withdrawal as easy as giving consent and do not treat withdrawal as affecting earlier lawful processing. The MVP should not assume consent without a designed consent flow. |
| Automated decision safeguards | The MVP is not intended to make solely automated decisions with legal or similarly significant effects. Staff must make the final decision and publication choice; document a human-review route and meaningful explanation if this changes. |

### Proposed rights-request workflow

1. Receive the request through the controller's established privacy or customer-service channel.
2. Verify the requester without collecting unnecessary additional information.
3. Identify affected `record_id` values and search every configured store and processor.
4. Apply the request to raw text, derived flags, drafts, traces, email alerts, and backups according to the approved retention and exception rules.
5. Obtain processor assistance and record what was searched, deleted, restricted, corrected, or withheld.
6. Respond within the applicable GDPR timeframe, normally one month, subject to permitted extensions and identity or exemption checks.
7. Record the decision and provide the complaint route to the relevant supervisory authority.

## 5. Third-party processors and cross-border transfers

The workflow uses or may use the following third-party services:

| Service | MVP role | Privacy questions to confirm |
|---|---|---|
| n8n | Orchestration, trigger handling, execution context, and credentials. | Is it self-hosted or cloud-hosted? Where are data and logs stored? What are the access and retention settings? |
| OpenAI | Chat completion, review classification, drafting, weekly insights, and embeddings. | Processor terms, data-use/no-training settings, hosting/support locations, sub-processors, deletion, and international-transfer mechanism. |
| Google Drive and Google Sheets | Approved documents, interaction log, and weekly reports. | Workspace region, access controls, audit logs, retention, sharing settings, processor terms, and transfer mechanism. |
| Pinecone | Vector storage and retrieval for approved knowledge. | Whether any personal data enters metadata or embeddings, region, deletion behaviour, sub-processors, and transfer safeguards. |
| LangSmith | Optional intake and weekly-insight traces. | Whether traces include redacted text or identifiers, region, retention, access, deletion, and whether the feature should be disabled for personal data. |
| Gmail | Unsupported-file alerts and urgent escalation notifications. | Recipient group, message retention, mailbox access, subject-line minimisation, Workspace region, and deletion controls. |

The exported workflow does not establish the actual hosting locations or legal transfer mechanisms for these services. A transfer assessment is therefore required before production use. Under EDPB guidance, a Chapter V transfer generally involves a GDPR-subject exporter making personal data available to an importer in a third country; see the [EDPB international-transfer guidance](https://www.edpb.europa.eu/system/files/documents/2023-02/edpb_guidelines_05-2021_interplay_between_the_application_of_art3-chapter_v_of_the_gdpr_v2_en_0.pdf).

For every non-EEA transfer, the controller should confirm an applicable adequacy decision or an Article 46 safeguard such as the European Commission's Standard Contractual Clauses, complete a transfer-impact assessment where required, and apply supplementary technical and organisational measures. The EDPB notes that Standard Contractual Clauses can provide appropriate safeguards for transfers; see its [SCC information](https://www.edpb.europa.eu/registers/registers-consistency-and-accountability-tools/standard-contractual-clauses-and_en).

Processor agreements should define documented instructions, confidentiality, security, sub-processor approval, assistance with rights and breaches, deletion or return, audits, and transfer controls. The controller should maintain a current processor/sub-processor register and make the relevant information available through its privacy documentation where required.

## 6. Production readiness actions

Before processing real customer data:

1. Confirm the controller, DPO/privacy owner, purposes, legal bases, legitimate-interest assessment, and privacy notice.
2. Complete and approve the full DPIA if the risk assessment requires one.
3. Inventory all data stores, logs, backups, processors, sub-processors, locations, and transfers.
4. Implement retention and deletion schedules, including n8n execution data, traces, emails, vectors, and spreadsheets.
5. Test redaction, access control, prompt data minimisation, incident response, rights fulfilment, and transfer safeguards.
6. Validate the model and routing behaviour with representative approved test data and human reviewers.
7. Allow only safeguarded routine informational answers to be returned automatically; keep unclear, uncertain, unresolved, sensitive, and otherwise unsafe cases approval-routed, and prohibit automated insurance decisions.

## Sources

- [Regulation (EU) 2016/679 ? GDPR, EUR-Lex](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng/)
- [EDPB guidance on DPIAs and high-risk processing](https://www.edpb.europa.eu/documents/guideline/data-protection-impact-assessments-high-risk-processing_en)
- [EDPB guidance on international transfers](https://www.edpb.europa.eu/system/files/documents/2023-02/edpb_guidelines_05-2021_interplay_between_the_application_of_art3-chapter_v_of_the_gdpr_v2_en_0.pdf)
- [EDPB information on Standard Contractual Clauses](https://www.edpb.europa.eu/registers/registers-consistency-and-accountability-tools/standard-contractual-clauses-and_en)

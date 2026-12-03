# Blue Insurance AI-Powered Customer Assistant MVP

## 1. Purpose

This MVP uses an n8n workflow to support Blue Insurance customer service through four connected use cases:

1. Answer customer enquiries using fictional/synthetic approved reference documents.
2. Classify customer reviews and prepare staff-facing reply drafts.
3. Produce a weekly interaction summary with counts by topic, status, and unresolved reason.
4. Generate prioritised operational and knowledge-base insights from the weekly summary.

In this educational MVP, “approved reference documents” means fictional or synthetic documents selected and marked as permitted for retrieval by the workflow. This does not mean that they are formally approved production policy documents, legally validated materials, or a basis for making real insurance decisions.

The workflow is designed as a staff-notification and approval-routing assistance and triage tool. Routine informational enquiries supported by approved sources may receive an automatic chat answer. Unclear, uncertain, unresolved, sensitive, or otherwise unsafe cases are flagged, recorded, and routed to staff through the escalation notification process. The workflow does not make coverage, claims, liability, compensation, legal, or customer-status decisions.

The workflow definition is stored in `MVP_workflow.json` in this folder.

## 2. High-level architecture

```text
Approved documents in Google Drive
        |
        v
Validate file type -> Download -> Load and split -> OpenAI embeddings -> Pinecone
                                                                  |
Customer chat -> Validate and redact PII -> Enquiry or review ----------------+
                                  |                         |                   |
                                  v                         v                   |
                         Pinecone-backed AI agent   OpenAI review classifier   |
                                  |                         |                   |
                                  +-----------+-------------+                   |
                                              v                                 |
                              Safeguard and escalation evaluation               |
                                              v                                 |
                              Staff notification and approval routing             |
                                              v                                 |
                                  Google Sheets interaction log                |
                                              |
                              Weekly schedule -> aggregation -> insights        |
                                              v                                 |
                                  Google Sheets weekly report                  |
```

## 3. Main components

| Component | Role |
|---|---|
| n8n | Orchestrates triggers, branching, AI calls, storage, and logging. |
| Google Drive | Source for fictional/synthetic approved reference documents used by the prototype. |
| OpenAI embeddings | Converts approved documents and queries into vectors. |
| Pinecone | Stores and retrieves approved knowledge in the configured `approved-docs` namespace and index. |
| OpenAI `gpt-4o-mini` | Answers enquiries, drafts review replies, and generates weekly insights. |
| Google Sheets | Stores interaction records and weekly reports. |
| LangSmith | Receives trace records for intake and weekly insight runs. |
| Gmail | Alerts staff when an unsupported document is uploaded or human review is required for an interaction; urgent cases use the priority-review wording. |
| n8n Execution API | Retrieves agent execution data for token and model-cost telemetry; the workflow falls back to estimated tokens when execution data is unavailable. |

Credentials are configured in n8n and are intentionally not documented here. The current working JSON export is instance-specific: it has `active: true` and contains configured credential references, resource IDs, webhook IDs, an n8n host, and alert-recipient details. Treat this copy as private and do not distribute it as a shareable export. Before sharing or committing an export, replace those values with `REPLACE_WITH_...` placeholders, set the workflow inactive, and verify access controls and test cases.

## 4. Workflow A: approved-document ingestion

The ingestion branch keeps the retrieval knowledge base aligned with the approved document folder.

1. `Google Drive: Watch Approved Docs Folder` checks the configured folder hourly for newly created files.
2. `IF: Supported File Type?` accepts PDF, plain text, Markdown, Google Docs, and Word documents.
3. Unsupported files are not indexed. `Gmail: Alert Staff - Invalid Document` sends staff the file name, type, ID, and link.
4. `Google Drive: Download Document` downloads supported files. `Code: Normalize Markdown MIME` ensures Markdown files are handled as Markdown.
5. The document loader extracts the text.
6. `Text Splitter` creates chunks of 800 characters with 120 characters of overlap.
7. OpenAI embeddings are generated and the chunks are stored in Pinecone.

Only fictional/synthetic approved reference documents placed in the approved document folder should be treated as authoritative prototype knowledge. In the current workflow, folder placement is the approval boundary and the document loader adds `approved=true` metadata to every accepted file; there is no separate per-document approval-marker check. This convention does not represent formal Blue Insurance, legal, compliance, or production approval.

## 5. Workflow B: customer intake

### 5.1 Input

The `When chat message received` trigger is exported as public and accepts a customer message. A deployment must apply the intended n8n access controls, rate limits, and privacy notice before it is exposed to real users. The workflow also supports a `record_type` field:

- `enquiry` (default): a question about an insurance product, policy, billing, claims, exclusions, or a related topic.
- `review`: customer feedback or a review requiring classification and a draft response.

For chat messages, prefixing the message with `review:` switches the record type to `review`.

Text must contain between 5 and 4,000 characters. Invalid input is stopped and a validation message is returned.

### 5.2 Privacy and validation

`Code: PII Redaction & Validation`:

- validates the record type and text length;
- generates a record ID and receipt timestamp;
- redacts email addresses, phone numbers, and identifiers matching policy or claim ID patterns before AI processing;
- records whether PII was detected.

The redacted text, rather than the original text, is passed to the AI processing branches.

For enquiry processing, the workflow attempts to retrieve exact token usage from the n8n Execution API. If that call is unavailable or unauthenticated, it estimates token usage from text length and marks `tokens_estimated` as true. This telemetry is for planning and monitoring and is not a billing statement.

### 5.3 Enquiries

Enquiries are sent to the Pinecone-backed AI agent. The agent must:

- search fictional/synthetic approved reference documents before answering;
- answer only from retrieved approved content;
- provide source references when available;
- classify the result as `resolved`, `out_of_scope`, or `escalated`;
- flag uncertainty, complaints, hostility, legal threats, or urgent distress;
- avoid inventing policy terms or making coverage or claims decisions.

If approved sources do not answer the question, conflict, or the message is a complaint or sensitive case, the workflow creates a reassuring customer-facing holding response stating that a staff member will follow up. For interactions requiring human approval, it also sends staff an email containing the redacted interaction context, the reason for review, and a possible feedback-message draft, while recording the interaction and approval status. The email is sent for every human-approval case; urgent cases receive priority wording but are not the only cases notified.

### 5.4 Reviews

Reviews are sent to the OpenAI review-classification branch. The model returns a structured result containing:

- topic;
- sentiment: `positive`, `neutral`, or `negative`;
- whether an unresolved issue exists and why;
- sensitivity flags;
- an empathetic draft reply.

The draft must not confirm customer status or promise coverage, liability, compensation, or an outcome.

The review tone is currently defined by instructions in the model prompt: warm, clear, courteous, and empathetic, with a reassuring escalation message where appropriate. The MVP does not retrieve or enforce a separate approved tone-guidance document; a governed tone resource can be added in a future version.

## 6. Safeguards and staff notification

`Code: Evaluate Safeguards & Escalation` normalises the AI output and applies escalation rules. Staff review is required when any of the following is true:

- sentiment is negative;
- the model reports uncertainty;
- the issue is unresolved or escalated;
- sensitivity flags are present;
- the response is empty or cannot be parsed reliably.

Responses are assigned to one of two queues:

- `human_approval_required`: staff must review the notification and draft before official use. The current workflow does not provide an interactive approval, rejection, editing, or write-back interface.
- `standard_staff_view`: the result is available to staff; routine informational enquiry answers may also be returned in chat, while official staff responses and insurance commitments remain controlled.

All intake results are logged before the final chat output is returned. Routine informational answers can be returned in chat, while flagged cases are routed to staff. The workflow sets `publication_mode` to `manual_only` for official staff publication and does not automatically make insurance decisions or commitments. The escalation email prepares staff follow-up; it is not a full service-case hand-off.

Operational usefulness is evaluated through the information provided in the staff escalation email and draft response, not through an interactive reviewer interface.

The current MVP does not create a service case, assign an owner, set or monitor a service-level agreement (SLA), or track completion of staff follow-up. These capabilities should be added in a future product version before the workflow is presented as a complete case-management or follow-up solution.

## 7. Interaction log

The `Interactions_Log` Google Sheets tab receives one row per processed interaction. Important fields include:

- `record_id`, `record_type`, and `received_at`;
- redacted input text;
- topic, sentiment, resolution status, and unresolved reason;
- source references;
- the generated answer or draft;
- sensitivity and approval fields;
- queue, publication mode, reviewer edit, reviewer decision, and review timestamp.

The interaction log is the source for the weekly reporting branch.

## 8. Workflow C: weekly reporting and insights

The `Schedule: Weekly Report & Insights` trigger runs weekly.

1. `Google Sheets: Read Interactions Log` reads the interaction history.
2. `Code: Build Employee Report (UC3)` retains records from the last seven days and aggregates:
   - total interactions;
   - volume by topic;
   - volume by resolution status;
   - unresolved reasons;
   - a sample of up to the latest 20 records using non-content identifiers and classifications.
3. `HTTP: LLM Actionable Insights (UC4)` generates an executive summary and prioritised themes with exact counts, example record IDs, and suggested actions.
4. `Code: Format Weekly Report Row` prepares the result for storage.
5. `Google Sheets: Append to Weekly Reports` stores the report.
6. The result is traced to LangSmith.

The insight prompt prohibits unsupported causal claims and customer-satisfaction claims. Counts and anonymised record ID examples should therefore be checked by staff before operational decisions are made.

## 9. Output and status conventions

Typical resolution statuses are:

- `resolved`: approved sources answered the enquiry;
- `out_of_scope`: the request is outside Blue Insurance's supported offering or insurance scope;
- `unresolved` or `escalated`: staff follow-up is needed;
- `drafted`: a review draft was created without an explicit unresolved status.

The final output is approval-gated and includes the generated answer or draft together with its status and review metadata.

## 10. Configuration and operation checklist

Before activating the workflow:

1. Import the JSON workflow into the target n8n instance.
2. If starting from a sanitized export, replace every `REPLACE_WITH_...` value with an approved environment-specific credential, resource ID, host, webhook, index, or alert recipient. Do not commit live credential references, resource IDs, personal email addresses, or instance identifiers to the repository. The current working JSON is already configured and active, so treat it as a private instance export and deactivate it before making or sharing a sanitized copy.
3. Configure the OpenAI, Pinecone, Google Drive, Google Sheets, Gmail, LangSmith, and n8n API credentials in n8n.
4. Confirm the approved-document folder contains only authoritative documents.
5. Confirm the Pinecone index and `approved-docs` namespace are available.
6. Confirm the Google Sheets document contains `Interactions_Log` and `Weekly_Reports` tabs with the expected columns.
7. Configure access controls before enabling the public chat trigger.
8. Upload a supported document and verify it is indexed.
9. Test a resolved enquiry, an unanswered enquiry, a review, invalid input, PII redaction, an unsupported document upload, an urgent escalation, and unavailable Execution API telemetry.
10. Review the interaction log and weekly report before using the workflow with real customer data.

## 11. MVP limitations

- Responses are drafts or staff-facing outputs; the workflow does not replace an insurance professional.
- PII masking is pattern-based and should not be treated as complete data-loss prevention.
- Retrieval quality depends on the accuracy, completeness, and freshness of the fictional/synthetic approved reference documents.
- The weekly report is generated from the interaction log and should be reviewed for parsing or data-quality issues.
- The exported chat trigger is public and does not by itself document authentication, rate limiting, abuse prevention, or a customer-facing privacy notice.
- Token and cost telemetry may be estimated when the n8n Execution API cannot be queried; estimated values should not be treated as exact provider billing data.
- There is no automated claims-system lookup, policy-status lookup, authenticated customer area, or automatic case-management hand-off in this MVP.
- There is no case creation, owner assignment, SLA management, follow-up status, or completion tracking. These are future-version capabilities; the current workflow only records the interaction and routes flagged items for staff attention.
- Changes to credentials, document sources, prompts, model settings, or approval rules should be tested before production use.

## 12. Future-version scope

The following capabilities are intentionally excluded from the current MVP and should be considered for a future product version:

- dedicated authenticated reviewer interface with reviewer queues, source inspection, draft editing, approval or rejection, and escalation actions;
- service-case creation and case history;
- assignment of a responsible staff owner;
- SLA definition, monitoring, and breach alerts;
- follow-up status and completion tracking;
- reviewer approval, rejection, editing, and escalation write-back;
- integration with an approved case-management or customer-service platform.

Before introduction, these capabilities require their own workflow design, access controls, service ownership, audit trail, evaluation, retention rules, and operational approval.

## 13. Source of truth

This documentation describes the workflow currently defined in:

`capstone-round2/mvp/MVP_workflow.json`

When the workflow changes, update this document alongside the exported n8n JSON.

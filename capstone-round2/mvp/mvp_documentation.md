# Blue Insurance AI-Powered Customer Assistant MVP

## 1. Purpose

This MVP uses an n8n workflow to support Blue Insurance customer service through three capabilities:

1. Answer customer enquiries using approved FAQ and policy content.
2. Classify customer reviews and prepare staff-facing reply drafts.
3. Produce a weekly interaction summary with prioritised operational insights.

The workflow is designed as an assistance and triage tool. It does not make coverage, claims, liability, compensation, legal, or customer-status decisions, and it does not publish customer-facing responses automatically.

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
                              Human approval or staff presentation              |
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
| Google Drive | Source for approved FAQ and policy documents. |
| OpenAI embeddings | Converts approved documents and queries into vectors. |
| Pinecone | Stores and retrieves approved knowledge in the `approved-docs` namespace of the Blue Insurance index. |
| OpenAI `gpt-4o-mini` | Answers enquiries, drafts review replies, and generates weekly insights. |
| Google Sheets | Stores interaction records and weekly reports. |
| LangSmith | Receives trace records for intake and weekly insight runs. |
| Gmail | Alerts staff when an unsupported document is uploaded. |

Credentials are configured in n8n and are intentionally not documented here.

## 4. Workflow A: approved-document ingestion

The ingestion branch keeps the retrieval knowledge base aligned with the approved document folder.

1. `Google Drive: Watch Approved Docs Folder` checks the configured folder hourly for newly created files.
2. `IF: Supported File Type?` accepts PDF, plain text, Markdown, Google Docs, and Word documents.
3. Unsupported files are not indexed. `Gmail: Alert Staff - Invalid Document` sends staff the file name, type, ID, and link.
4. `Google Drive: Download Document` downloads supported files. `Code: Normalize Markdown MIME` ensures Markdown files are handled as Markdown.
5. The document loader extracts the text.
6. `Text Splitter` creates chunks of 800 characters with 120 characters of overlap.
7. OpenAI embeddings are generated and the chunks are stored in Pinecone.

Only content placed in the approved document folder should be treated as authoritative chatbot knowledge.

## 5. Workflow B: customer intake

### 5.1 Input

The chat trigger accepts a customer message. The workflow also supports a `record_type` field:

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

### 5.3 Enquiries

Enquiries are sent to the Pinecone-backed AI Agent. The agent must:

- search approved FAQ and policy content before answering;
- answer only from retrieved approved content;
- provide source references when available;
- classify the result as `resolved`, `out_of_scope`, or `escalated`;
- flag uncertainty, complaints, hostility, legal threats, or urgent distress;
- avoid inventing policy terms or making coverage or claims decisions.

If approved sources do not answer the question, conflict, or the message is a complaint or sensitive case, the workflow creates a reassuring escalation response for staff follow-up.

### 5.4 Reviews

Reviews are sent to the OpenAI review-classification branch. The model returns a structured result containing:

- topic;
- sentiment: `positive`, `neutral`, or `negative`;
- whether an unresolved issue exists and why;
- sensitivity flags;
- an empathetic draft reply.

The draft must not confirm customer status or promise coverage, liability, compensation, or an outcome.

## 6. Safeguards and approval routing

`Code: Evaluate Safeguards & Escalation` normalises the AI output and applies approval rules. Human approval is required when any of the following is true:

- sentiment is negative;
- the model reports uncertainty;
- the issue is unresolved or escalated;
- sensitivity flags are present;
- the response is empty or cannot be parsed reliably.

The node also calculates `is_urgent_escalation`. A case is urgent when it contains a genuine sensitivity flag, or when negative sentiment is combined with an unresolved or escalated outcome. Routine processing flags such as `pii_redacted`, `empty_ai_response`, `parse_error`, and `unstructured_agent_output` do not by themselves make a case urgent.

Responses are assigned to one of two queues:

- `human_approval_required`: staff must review before use.
- `standard_staff_view`: the result is available to staff, but remains subject to the MVP's manual-publication policy.

All intake results are logged before the final chat output is returned. The workflow sets `publication_mode` to `manual_only`; no AI response is automatically published as an official customer-service decision.

For urgent escalations, the `If` branch sends a staff email with the record ID, classification, sensitivity flags, unresolved reason, redacted customer message, draft holding response, and a link to the `Interactions_Log` sheet. The customer receives a priority-escalation holding message. Non-urgent cases requiring approval receive a standard review holding message; cases that do not require approval return the generated answer or draft.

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
2. Configure the OpenAI, Pinecone, Google Drive, Google Sheets, Gmail, and LangSmith credentials in n8n.
3. Confirm the approved-document folder contains only authoritative documents.
4. Confirm the Pinecone index and `approved-docs` namespace are available.
5. Confirm the Google Sheets document contains `Interactions_Log` and `Weekly_Reports` tabs with the expected columns.
6. Upload a supported document and verify it is indexed.
7. Test a resolved enquiry, an unanswered enquiry, a review, invalid input, PII redaction, and an unsupported document upload.
8. Review the interaction log and weekly report before using the workflow with real customer data.
9. Test an urgent or sensitive case and verify that the staff alert email is sent and that the customer receives only the priority holding message.

## 11. MVP limitations

- Responses are drafts or staff-facing outputs; the workflow does not replace an insurance professional.
- PII masking is pattern-based and should not be treated as complete data-loss prevention.
- Retrieval quality depends on the accuracy, completeness, and freshness of approved documents.
- The weekly report is generated from the interaction log and should be reviewed for parsing or data-quality issues.
- The urgent escalation notification is an email hand-off to staff, not an integrated case-management or claims-system hand-off.
- There is no automated claims-system lookup, policy-status lookup, or authenticated customer area in this MVP.
- Changes to credentials, document sources, prompts, model settings, or approval rules should be tested before production use.

## 12. Source of truth

This documentation describes the workflow currently defined in:

`capstone-round2/mvp/MVP_workflow.json`

When the workflow changes, update this document alongside the exported n8n JSON.

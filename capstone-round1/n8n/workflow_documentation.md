# Workflow Documentation

Round 1 POC Specification (Google Sheets + n8n + OpenAI GPT-4o mini)

## Status and configuration

`workflow.json` is an inactive 23-node n8n POC. It uses the n8n chat trigger for demonstration intake, Google Sheets for the generated reference material derived from the public Blue Insurance website and the prototype reporting store, OpenAI GPT-4o mini for generation and classification, and optional LangSmith tracing. The separate synthetic review dataset is used for review-analysis and dashboard testing.

Before testing, configure the required n8n credentials, replace `YOUR_GOOGLE_SHEET_ID` with the approved Google Sheets document ID, and confirm the sheet names and columns. The exported workflow contains credential references/placeholders, not API keys. Select the real credentials in n8n after import and do not commit populated environment files or exported credentials.

The workflow is inactive by default. Test it with synthetic or appropriately de-identified data before enabling it.

## Architecture overview

The workflow contains two connected flows:

1. **Chat intake flow (UC1 and UC2):** Receives a chat message, validates and redacts it, classifies it as an enquiry or review, generates a grounded answer or draft, evaluates safeguards, logs the result, and returns an approval-gated chat output.
2. **Scheduled reporting flow (UC3 and UC4):** Runs on a weekly schedule, reads the interaction log, aggregates the rolling seven-day period, generates employee insights, stores the report, and optionally sends a trace to LangSmith.

The Tableau dashboard in `dashboard/` is separate from these flows. It is a pre-POC discovery study that informed the justification and initial scope for the POC; it is not populated by this workflow.

There is currently no webhook trigger in this export. External API/webhook intake would require an additional trigger and response configuration.

## Chat intake flow

1. The `When chat message received` node accepts a chat message. The workflow reads the n8n `chatInput` field.
2. The `Code: PII Redaction & Validation` node trims the message, defaults the record type to `enquiry`, and treats a message beginning with `review:` as a review. It masks detected email addresses, phone numbers, and `POL`/`CLM` identifiers before model calls and logging.
3. The workflow validates the record type and requires text between 5 and 4,000 characters. Invalid input is routed to `Set: Invalid Input Error`.
4. Enquiries are sent to the `Knowledge_Base` Google Sheet. Only rows with `approved = TRUE` are considered. The matching node uses simple keyword scoring and returns up to three matching documents.
5. The enquiry model uses only the retrieved approved documents and returns a structured answer, source references, topic, resolution status, uncertainty flag, and sensitivity flags. No-match or conflicting-source cases should be escalated.
6. Reviews are sent to the review-classification model, which returns a topic, sentiment, unresolved-issue flag, unresolved reason, sensitivity flags, uncertainty flag, and draft reply.
7. `Code: Evaluate Safeguards & Escalation` combines the model output with the redaction result. Human approval is required when sentiment is negative, the model reports uncertainty, an issue is unresolved or escalated, PII was detected, or sensitivity flags are present.
8. Flagged items are routed to `human_approval_required` with `pending_human_review`. Other items are routed to `standard_staff_view` with `ready_for_staff`.
9. The result is appended to `Interactions_Log`, and the redacted intake trace may be sent to LangSmith.
10. `Set: Chat Output (Approval Gated)` returns either the generated answer/draft or a safe message stating that the item has been passed to a responsible colleague for review.

## Input and output schema

### Chat input

- **Primary input:** n8n `chatInput` text.
- **Optional record type:** The workflow defaults to `enquiry`; prefix the message with `review:` to route it to the review branch.
- **Length:** 5–4,000 characters after trimming.

The current chat trigger does not require a separate `record_id`, `record_type`, or `text` field. A future webhook/API trigger would need an explicit input contract for those fields.

### Logged output

The workflow records:

`record_id`, `record_type`, `received_at`, `redacted_text`, `topic`, `sentiment`, `resolution_status`, `unresolved_reason`, `source_refs`, `draft_or_answer`, `sensitivity_flags`, `requires_human_approval`, `approval_status`, `queue`, `publication_mode`, `reviewer_edited_draft`, `reviewer_decision`, and `reviewed_at`.

The log is minimized and redacted, not guaranteed to be fully anonymous. The current redaction rules do not detect every type of personal or sensitive information.

## Scheduled reporting and insights flow

1. `Schedule: Weekly Report & Insights` starts the reporting flow.
2. The workflow reads `Interactions_Log` from Google Sheets.
3. `Code: Build Employee Report (UC3)` filters records from approximately the previous seven days and aggregates volumes by topic, resolution status, and unresolved reason.
4. The insights model receives the aggregate report and sample record IDs and generates an executive summary and prioritized themes with counts and suggested actions.
5. `Code: Format Weekly Report Row` formats the result and appends it to `Weekly_Reports`.
6. The report may be traced to LangSmith using the configured header credential.

Reports are intended for employee review and prioritization. They are not decision engines and must not be interpreted as proof of customer satisfaction, urgency, causality, retention risk, or business impact.

## AI instructions and safeguards

- **Enquiries:** Use only retrieved approved source rows. Do not infer missing policy terms, confirm customer status, provide legal advice, or make coverage, liability, or claims decisions.
- **Reviews:** Treat sentiment and unresolved labels as descriptive signals. Do not confirm customer status or make coverage, liability, compensation, or outcome commitments.
- **Insights:** Include exact counts and anonymized record IDs where available. Separate observed patterns from suggested actions and unsupported causal claims.
- **Publication:** `publication_mode` is `manual_only`. The workflow does not publish public review responses.
- **Human approval:** The POC creates routing fields and an approval-gated response for a human process outside the workflow. It does not provide a complete staff approval interface or write-back process for reviewer decisions.

## Error handling and limitations

- Invalid input is routed to an error-output node.
- Malformed model JSON is treated as uncertain and should be routed for human review.
- The safeguard code relies partly on model-produced flags. It does not independently detect every ambiguous, urgent, legal, medical, claims, or compensation-related case.
- API and Google Sheets failures require testing of the configured n8n error behavior; they should not be treated as successful processing.
- The review prompt uses prompt-defined tone guidance; the POC does not retrieve a separate tone-guidance document. Treat the tone as demonstration guidance rather than a governed operational policy.
- Simple keyword matching is a prototype retrieval method. It is not equivalent to semantic/vector retrieval and may produce weak or incomplete matches.
- The weekly schedule and reporting window should be verified in the target n8n environment, including timezone behavior and duplicate-report handling.

## Security and production dependencies

- Keep API keys in n8n's credential store or an approved secret manager, never in `workflow.json`, `.env.example`, or source control.
- Use approved services and review their retention and tracing settings before sending even redacted content externally.
- Minimize and redact personal data before model calls and spreadsheet logging.
- Before production deployment, add access controls, source versioning, stronger PII detection, deterministic sensitive-case rules, formal staff approval UI, audit and retention controls, monitoring, idempotent reporting, and jurisdiction-specific privacy/compliance review.

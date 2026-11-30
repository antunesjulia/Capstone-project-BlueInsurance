# Workflow Documentation
MVP Prototype Specification (Google Sheets + n8n)

## Status

`workflow.json` is an inactive n8n MVP prototype using Google Sheets as the knowledge base, anonymized interaction log, human-approval queue, and reporting store. Before running it, connect an approved LLM API credential and a Google Sheets OAuth2 credential in n8n's credential store, and replace `YOUR_GOOGLE_SHEET_ID` with the target spreadsheet ID.

## Architecture Overview

The workflow is split into two sub-flows connected through a shared, anonymized `Interactions_Log` sheet:

1. **Real-Time Intake Flow (UC1 & UC2):** Processes individual synthetic or de-identified enquiries and reviews, enforces safeguards, and logs every item for staff review and auditability.
2. **Scheduled Reporting & Insights Flow (UC3 & UC4):** Runs weekly to aggregate logged interactions into structured employee reports and evidence-backed operational insights.

## Real-Time Intake Flow (UC1 & UC2)

1. Receive a synthetic/manual customer enquiry or de-identified review via webhook (`record_type`: `enquiry` or `review`, plus `text`).
2. Mask personal identifiers (emails, phone numbers, policy/claim IDs) before AI processing and record whether PII was detected.
3. Validate that `record_type` is supported and `text` is within length bounds; stop and return an explicit error object if invalid.
4. **Enquiry branch (UC1):** Read approved entries from the `Knowledge_Base` sheet (`approved = TRUE`), match relevant policy/FAQ snippets, and generate a grounded plain-language answer with source references. If no approved sources match or sources conflict, flag uncertainty and escalate to staff.
5. **Review branch (UC2):** Classify topic and sentiment, detect unresolved or sensitive issues, and draft a reply using approved tone guidance.
6. **Safeguard evaluation:** Deterministically set `requires_human_approval = true` if sentiment is negative, uncertainty or parse errors occur, an issue is unresolved or escalated, PII was detected, or any sensitivity flag is present.
7. Route flagged items to `queue = human_approval_required` (`approval_status = pending_human_review`) and standard items to `queue = standard_staff_view` (`approval_status = ready_for_staff`).
8. Append the anonymized record, source references, classifications, flags, and draft to `Interactions_Log`.
9. Keep public review publication strictly manual (`publication_mode = manual_only`). Staff record edits and approval decisions in `reviewer_edited_draft`, `reviewer_decision`, and `reviewed_at` to maintain an audit trail and measure edit/rejection rates.

## Scheduled Reporting & Insights Flow (UC3 & UC4)

1. Trigger weekly on a schedule.
2. Read anonymized records from `Interactions_Log`.
3. Aggregate volumes by topic, resolution status, and unresolved reasons (UC3).
4. Generate a prioritized insights summary (UC4) containing exact counts and anonymized `record_id` examples, without unsupported causality or customer-satisfaction claims.
5. Append the report and insights payload to `Weekly_Reports` for leadership and service-team review.

## Input and Output Schema

- **Intake input:** `record_id` (optional), `record_type` (`enquiry` | `review`), `text`.
- **Reference inputs:** Approved `Knowledge_Base` rows, approved topic taxonomy, and approved tone/escalation guidance. Do not connect policyholder records, claim systems, or unnecessary personal data.
- **Logged output:** `record_id`, `record_type`, `received_at`, `redacted_text`, `topic`, `sentiment`, `resolution_status`, `unresolved_reason`, `source_refs`, `draft_or_answer`, `sensitivity_flags`, `requires_human_approval`, `approval_status`, `queue`, `publication_mode`.

## AI Instructions and Safeguards

- **Enquiries (UC1):** Use only retrieved approved sources. Never infer missing policy terms, confirm customer status, give legal advice, or make coverage or claims decisions.
- **Reviews (UC2):** Sentiment and unresolved labels are descriptive signals only, not measures of truth, severity, or urgency. Never confirm customer status or make coverage, liability, compensation, or outcome commitments.
- **Insights (UC4):** Every theme must cite exact counts and anonymized source example IDs, separated from unsupported causality or satisfaction claims. The report is an insights surface, not a decision engine.

## Error Handling and Security

- Stop and report invalid or missing inputs rather than returning a success-shaped response.
- Hold uncertain, negative, ambiguous, or sensitive cases for human review; never silently downgrade risk.
- Surface API or JSON-parsing errors by forcing `uncertainty_flag = true` and routing to human review; never publish an automatic fallback.
- Store LLM and Google Sheets credentials exclusively in n8n's credential store, never in `workflow.json` or the repository.
- Minimize and redact personal data before LLM calls and spreadsheet logging.

## Future Production Dependencies

An approved AI provider, dedicated vector/knowledge-base store, formal staff approval UI, jurisdictional privacy/compliance review, retention and redaction controls, monitoring, and a manually controlled publication process are required before production deployment.



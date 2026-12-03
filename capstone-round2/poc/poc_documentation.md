# Proof of Concept Documentation

## Purpose

This proof of concept (POC) demonstrates an AI-powered customer-assistance workflow for Blue Insurance. It is an educational prototype using synthetic data and is not connected to real customer operations.

## What the POC does

The POC accepts a customer message through the n8n chat trigger and identifies whether it is a policy/FAQ enquiry or a customer review. It then:

- validates and redacts common personal or policy identifiers from the incoming message;
- retrieves fictional/synthetic approved reference entries from Google Sheets for enquiry responses;
- uses OpenAI GPT-4o mini to produce a grounded answer for enquiries or classify a review and draft a response;
- applies safeguards for uncertainty, negative sentiment, unresolved issues, sensitive content, and possible personal data;
- routes potentially risky responses for staff approval instead of presenting them as ready for publication;
- records the interaction and its status in an `Interactions_Log` Google Sheet; and
- creates a weekly report from logged interactions, including themes, unresolved reasons, counts, source IDs, and suggested actions, then stores it in `Weekly_Reports`.

Optional LangSmith HTTP nodes can record traces for the intake and weekly-insights flows. The workflow is inactive until n8n credentials, the Google Sheet ID, and the required connections are configured.

## How to reproduce

The POC is intended to be reproduced with synthetic or de-identified data only. It is not configured for live customer operations.

### Required tools and resources

- An n8n instance that supports the exported workflow and its node versions.
- An OpenAI credential for the GPT-4o mini requests.
- A Google Sheets credential and one Google Sheets document containing these tabs:
  - `Knowledge_Base`
  - `Interactions_Log`
  - `Weekly_Reports`
- A LangSmith credential if trace logging is enabled.
- The exported `poc_workflow.json` file.

The workflow contains placeholders such as `YOUR_GOOGLE_SHEET_ID`, `YOUR_OPENAI_CREDENTIAL_ID`, `YOUR_GOOGLE_SHEETS_CREDENTIAL_ID`, and `YOUR_CHAT_WEBHOOK_ID`. Replace these in n8n through the relevant node and credential settings; do not commit real credentials or private resource IDs to the repository.

### Setup steps

1. Create the three Google Sheets tabs and add columns matching the fields configured in the Google Sheets nodes. Populate `Knowledge_Base` with fictional/synthetic approved reference rows containing at least `doc_id`, `topic`, `title`, `content`, and `approved` fields.
2. Import `poc_workflow.json` into n8n.
3. Configure the OpenAI and Google Sheets credentials. Configure LangSmith as well if trace logging is required.
4. Set the Google Sheets document ID in the knowledge-base reader, interaction-log writer/reader, and weekly-report writer nodes.
5. Check the workflow connections and leave the workflow inactive while testing the configuration.
6. Open the chat-trigger test interface and submit a normal enquiry of at least five characters. The workflow validates and redacts the input, matches approved knowledge-base rows using keyword overlap, and sends the matched content to the language model.
7. Submit a review by prefixing the message with `review:`. The review branch classifies sentiment and unresolved or sensitive issues, then creates a draft reply.
8. Inspect the `Interactions_Log` tab. Confirm that the interaction contains a record ID, record type, redacted text, classification, resolution status, draft or answer, approval status, and manual-publication status.
9. Test an unanswered or ambiguous insurance question, a negative review, and a message containing a sample email address, phone number, or policy/claim identifier. Confirm that the relevant case is flagged and routed for human approval.
10. Trigger the weekly schedule manually or wait for its weekly interval. Confirm that the workflow reads the interaction log, creates seven-day counts and unresolved reasons, generates prioritised themes, and appends a row to `Weekly_Reports`.
11. If LangSmith is configured, verify that intake and weekly-insights traces contain redacted inputs and the corresponding outputs.

### Expected demonstration outputs

- A source-grounded enquiry answer, or an escalation when no approved knowledge-base row matches.
- A classified review with sentiment, topic, unresolved or sensitivity information, and a staff-facing draft.
- Human approval routing for negative, uncertain, unresolved, or sensitive cases.
- An interaction row in `Interactions_Log` for each processed message.
- A weekly summary row in `Weekly_Reports` containing counts, unresolved reasons, an executive summary, and prioritised themes.

If a test fails, first check the n8n execution data, credential configuration, Google Sheets tab names, placeholder IDs, and whether the relevant workflow branch is connected. Do not troubleshoot with real personal or policyholder data.

## Workflow boundaries

The POC uses simple keyword matching against approved knowledge-base rows rather than semantic or vector search. Staff approval is represented by a gated workflow branch; a complete staff-facing approval interface and publication write-back are outside the current export. The safeguards and PII redaction therefore require further testing before any production use.

## How the MVP grows from the POC

The MVP grows from this POC by replacing its prototype configuration and manual approval steps with governed, versioned knowledge sources, stronger retrieval and evaluation, production-grade privacy and monitoring controls, approved business integrations, and a staff approval interface.

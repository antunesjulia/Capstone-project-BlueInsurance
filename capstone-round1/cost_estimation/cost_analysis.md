# Cost Analysis

## Estimate status

This is a planning estimate for the educational MVP prototype. It is intended to support scope and resourcing decisions, not to serve as a vendor quote or production implementation budget.

## Estimate basis

The estimate assumes one person working with approved public or synthetic policy and FAQ documents, synthetic or de-identified feedback, one language, OpenAI GPT-4o mini as the selected model, an n8n workflow, Google Sheets for prototype storage, a manual approval step, and a dashboard or recurring report. It covers the current MVP capabilities: grounded enquiry answering, review classification and draft generation, PII redaction, human-review routing, weekly reporting, and actionable-insight generation.

It excludes production connections to policy, claims, customer-management, or review-platform systems. It also excludes production-grade security architecture, formal compliance assessment, procurement, change management, and ongoing operational support.

## One-time effort estimate

| Work area | Estimated effort |
|---|---:|
| Confirm scope, source governance, taxonomy, resolution statuses, and escalation rules | 6–9 hours |
| Prepare and approve synthetic source documents, test records, and human-labelled cases | 6–9 hours |
| Configure n8n intake, validation, PII redaction, Google Sheets, and credentials | 8–12 hours |
| Configure grounded enquiry answering, review classification, and draft generation | 10–14 hours |
| Build weekly reports, actionable insights, dashboard views, and approval handling | 10–14 hours |
| Test grounding, privacy handling, safeguards, reporting, and documentation | 10–14 hours |
| **Total** | **50–72 hours** |

The ranges are indicative and overlap with the one-week prototype plan only if the person can work approximately 7–10 focused hours per day and the required services and source material are available at the start.

## Ongoing and variable costs

- **OpenAI GPT-4o mini usage:** Expected model usage for the prototype. Costs depend on input/output token volume, retrieved context, number of enquiry and review records, and retry rate. A basic estimate is `monthly enquiries and feedback records × average cost per record`; current OpenAI pricing should be checked before budgeting.
- **Workflow hosting:** May have no incremental cost if an approved n8n instance is available, or may require hosted n8n, infrastructure, monitoring, and backup costs.
- **Google Sheets and storage:** The prototype uses Google Sheets, but production use may require a governed database or knowledge-base service, access controls, retention rules, and backup arrangements.
- **Tracing and monitoring:** LangSmith or an equivalent service may add usage or subscription costs and requires review of the data sent for tracing.
- **Human review:** Staff time for approval, correction, escalation, and reporting validation is an ongoing operational cost and should be included in any business case.
- **Privacy and compliance:** A real deployment requires jurisdiction-specific privacy, security, regulatory, retention, and vendor reviews.
- **Integrations:** Policy, claims, feedback, customer-management, or review-platform integrations are out of scope for this prototype and may add substantial API, permissions, testing, and source-governance effort.

## Cost controls and assumptions to revisit

Use only necessary enquiry and feedback text, redact personal details before external model calls, keep prompts and retrieved context concise, and avoid unnecessary retention of customer content. Re-estimate if the project adds multiple languages, higher processing volume, live platform integrations, automated publication, production-grade monitoring, or access to policyholder and claims systems.

No monetary total is stated because the deployment region, provider, hosting model, usage volume, labor rates, and operational review model have not been selected.

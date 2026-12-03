# Cost Analysis

## Estimate status

This is a planning estimate for the educational Round 1 POC. It is intended to support scope and resourcing decisions, not to serve as a vendor quote or production implementation budget.

## Estimate basis

The estimate assumes one person working with fictional/synthetic approved reference documents, synthetic or de-identified feedback, one language, OpenAI GPT-4o mini as the selected model, an n8n workflow, Google Sheets for prototype storage, human-review routing, and a separate dashboard or recurring report. It covers the current POC capabilities: grounded enquiry answering, review classification and draft generation, PII redaction, weekly reporting, and actionable-insight generation.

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

## One-time labour cost assumption

**Rate benchmark note:** The illustrative EUR 400 per 8-hour day assumption uses the lower end of the junior LLM-engineer contract day-rate range shown in the [Promptly Recruitment 2026 salary guide](https://promptlyrecruitment.com/salary-guide). This benchmark is directional, reflects a particular market and role, and is not a quoted contractor rate. Procurement should obtain a current quote based on the required skills, location, seniority, and engagement length.

For planning purposes, use an illustrative day rate of **€400 per 8-hour day**, equivalent to **€50 per hour**. This is an assumption for the prototype business case, not a quoted contractor rate.

| Estimated effort | Calculation | Illustrative labour cost |
|---:|---|---:|
| 50 hours | 6.25 days × €400 | **€2,500** |
| 72 hours | 9 days × €400 | **€3,600** |

The estimated one-time labour range is therefore **€2,500–€3,600**, before tax, expenses, or production-readiness work.

## Prototype versus company rollout

The estimate above covers a **seven-day educational prototype** built by one person with synthetic or de-identified data, fictional/synthetic approved reference documents, no core-system integration, and a manual approval process. It should not be presented as the time or cost required to introduce the assistant into a company.

A company pilot would require additional work across business ownership, information security, privacy, compliance, service operations, knowledge-base governance, integration, testing, training, and change management. An indicative planning range is **30-50 implementation days (240-400 hours)**, equivalent to **EUR 12,000-20,000** at the same illustrative day rate. This is a pilot-planning range, not a production quote, and excludes internal staff time, procurement, tax, vendor subscriptions, and major policy or claims-system integration.

| Company-pilot phase | Indicative duration | Main activities |
|---|---:|---|
| Discovery and governance | 1-2 weeks | Confirm owner, target service journeys, data flows, legal basis, risk classification, success measures, and escalation ownership. |
| Knowledge and data preparation | 1-2 weeks | Approve source documents, establish version control, prepare representative test cases, define retention and access rules, and validate redaction. |
| Technical hardening and integration | 2-4 weeks | Configure environments, secrets, access controls, monitoring, backups, failure handling, and any approved service or system integrations. |
| Controlled pilot and evaluation | 2-3 weeks | Run with selected staff, measure grounding and escalation performance, collect corrections, test incident handling, and refine the knowledge base. |
| Training and go-live decision | 1 week | Train reviewers, document operating procedures, approve publication controls, review pilot evidence, and decide whether to scale, revise, or stop. |

These phases may overlap, but company dependencies can extend the calendar beyond the effort range. A production deployment would need a separate estimate after the pilot confirms volumes, integrations, service levels, compliance requirements, and the human-review operating model.

## Vendor pricing assumptions

- **OpenAI GPT-4o mini:** The current listed price is **$0.15 per 1 million input tokens** and **$0.60 per 1 million output tokens**. See the [official GPT-4o mini pricing](https://developers.openai.com/api/docs/models/gpt-4o-mini). As an illustration, 1,000 records averaging 2,000 input tokens and 500 output tokens would cost approximately **$0.60**, before retries, additional calls, or tool usage. Actual usage should be measured from n8n execution data.
- **n8n Cloud:** The [official n8n pricing page](https://n8n.io/pricing/) lists Starter at **€20/month billed annually** for 2,500 workflow executions and Pro at **€50/month billed annually** for 10,000 executions. The prototype may cost €0 if an approved existing n8n instance is available. Self-hosting may avoid a hosted subscription but still creates infrastructure, maintenance, monitoring, and licensing considerations.
- **Google Sheets API:** The [official Google Sheets API pricing information](https://developers.google.com/workspace/sheets/api/limits#pricing) states that API use is available at **no additional charge**, subject to quotas. If a dedicated Google Workspace account is required, the [Ireland Google Workspace pricing page](https://workspace.google.com/pricing?hl=en_ie&region=IE) lists Business Starter at **€6.80 per user/month** on the annual plan, excluding tax. An existing Google account or Workspace subscription may mean no incremental cost for this prototype.
- **LangSmith:** The [official LangSmith pricing page](https://www.langchain.com/pricing) lists the Developer plan at **$0 per seat/month** for one seat with up to 5,000 base traces per month. The Plus plan is listed at **$39 per seat/month** with 10,000 included base traces, plus usage-based charges. The prototype can assume the free Developer plan unless trace volume or collaboration needs require an upgrade.

### Illustrative recurring-cost view

If new subscriptions are required and the lowest listed paid options are selected, the fixed recurring estimate is:

| Component | Illustrative monthly cost |
|---|---:|
| n8n Starter | €20 |
| Google Workspace Business Starter, one user | €6.80 |
| LangSmith Developer | $0 |
| Google Sheets API | €0 additional API charge |
| OpenAI GPT-4o mini | Usage-based; see token rates above |
| **Fixed subtotal, excluding OpenAI usage and tax** | **€26.80/month** |

This is an illustrative subscription view. If existing n8n and Google Workspace accounts are available and LangSmith remains on the Developer plan, the incremental fixed cost may be close to zero apart from OpenAI usage.

Prices were checked on **30 November 2026** and can change by provider, region, tax treatment, billing commitment, usage tier, and currency conversion. Reconfirm them before procurement or production budgeting.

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

The figures above are planning assumptions rather than a final quote. The total business case should be recalculated once the provider plans, usage volume, tax treatment, labour rate, and operational review model are confirmed.

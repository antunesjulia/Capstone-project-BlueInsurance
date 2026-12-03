# Blue Insurance — AI-Powered Insurance Customer Assistant MVP

Round 2 develops a safety-first AI customer-assistance MVP for Blue Insurance, an educational case study of a medium-sized insurer. The project demonstrates how AI can support repetitive customer-service work while keeping insurance decisions, escalation, and publication under human control.

The project uses fictional/synthetic approved reference documents and synthetic or de-identified demonstration data. It does not describe Blue Insurance's real internal operations, customers, performance, or production systems.

## Project objective

The MVP supports four connected use cases:

1. Answer customer enquiries using fictional/synthetic approved reference documents.
2. Classify customer reviews and prepare staff-facing draft replies.
3. Log interactions and create weekly employee reports.
4. Generate evidence-based operational insights and potential knowledge-base improvements.

The system is a staff-notification and approval-routing retrieval-augmented generation workflow. Routine informational enquiries supported by approved sources may receive an automatic chat answer. Unclear, uncertain, unresolved, sensitive, or otherwise unsafe cases are routed to staff through an escalation alert, and the workflow does not make insurance decisions or publish official commitments automatically.

## Main deliverables

### Use cases and strategy

- [Use case definition](use_case_definition.md) — business problem, company profile, solution type, stakeholders, success criteria, boundaries, and Round 1 evolution.
- [Strategic plan](strategic_plan.md) — strategic direction and implementation priorities.
- [ROI and risk assessment](roi_risk_assessment.md) — expected value, costs, risks, and mitigation.
- [Round 1 decision](feedback/round1_decision.md) — decisions and adaptations carried into Round 2.

### Research

- [Sector research](research/sector_research.md)
- [Opportunities and risks](research/opportunities_risks.md)
- [Round 1 use cases](research/use_cases_round1-improved.md)

### Proof of concept and MVP

- [POC documentation](poc/poc_documentation.md)
- [POC workflow](poc/poc_workflow.json)
- [MVP documentation](mvp/mvp_documentation.md)
- [MVP workflow](mvp/MVP_workflow.json)

The Round 1 POC uses a simple keyword match against selected reference rows in Google Sheets. The Round 2 MVP advances to approved-document ingestion, OpenAI embeddings, Pinecone retrieval, structured safeguards, escalation alerts, and weekly insights. In both workflows, “approved” means permitted for prototype or MVP retrieval; it does not mean formally approved production policy content.

### Compliance

- [GDPR documentation](compliance/gdpr_documentation.md) — data flows, processing activities, DPIA summary, data-subject rights, and transfers.
- [EU AI Act compliance](compliance/eu_ai_act_compliance.md) — risk classification, transparency obligations, conformity assessment approach, and technical documentation outline.

### Dashboard

- [Dashboard documentation](dashboard/dashboard_documentation.md)
- The Tableau workbook and supporting screenshots are inherited pre-POC discovery materials. They informed the MVP justification but are not populated by the MVP workflow; MVP reporting is stored in `Interactions_Log` and `Weekly_Reports`.

## MVP architecture

```text
Approved documents in Google Drive
        |
        v
Validate -> download -> split -> embed -> Pinecone approved-docs namespace
                                                |
Customer chat -> validate/redact -> enquiry or review processing
                                                |
                              safeguards -> staff notification or staff view
                                                |
                                      Google Sheets interaction log
                                                |
                              weekly aggregation -> insights report
```

The main services are n8n, OpenAI, Pinecone, Google Drive, Google Sheets, Gmail, and optional LangSmith tracing. Credentials and private resource IDs are configured outside the repository and must not be committed.

## How to reproduce

Use synthetic or de-identified data only.

1. Import the POC or MVP workflow into an n8n instance.
2. Configure the required credentials in n8n rather than editing secrets into the JSON export.
3. For the POC, configure the `Knowledge_Base`, `Interactions_Log`, and `Weekly_Reports` Google Sheets tabs.
4. For the MVP, configure the approved Google Drive folder, Pinecone index and namespace, and the `Interactions_Log` and `Weekly_Reports` tabs.
5. Test a resolved enquiry, an unanswered enquiry, a review, invalid input, PII redaction, and an urgent or sensitive case.
6. Confirm that outputs are logged, routine informational enquiries can receive an answer, and unclear, uncertain, unresolved, sensitive, or otherwise unsafe cases are held or escalated rather than treated as official insurance decisions.

Detailed POC instructions are in [poc_documentation.md](poc/poc_documentation.md). The MVP workflow and safeguards are described in [mvp_documentation.md](mvp/mvp_documentation.md).

## Scope and safety boundaries

The project does not automate underwriting, pricing, eligibility, coverage, liability, compensation, renewals, claims adjudication, legal advice, or policy-status decisions. Routine informational chat answers are permitted, but sensitive, unclear, uncertain, unresolved, or otherwise unsafe interactions are routed to staff for review. Official insurance decisions or commitments are never automated.

Sentiment, topic, uncertainty, and sensitivity labels are descriptive routing signals. They do not establish complaint severity, urgency, regulatory risk, or the truth of a customer's account. Staff remain responsible for reviewing the escalation alert, deciding what follow-up is needed, and controlling any official response; interactive editing, approval, rejection, and write-back are outside the current MVP.

## Current status

The Round 2 POC and MVP workflow exports and core documentation are present. The workflows contain configuration placeholders and require credentials, approved data sources, and controlled testing before activation. The compliance documents identify additional production requirements for retention, rights handling, processor agreements, transfers, security, monitoring, and formal approvals.

## Repository structure

```text
capstone-round2/
+-- compliance/    GDPR and EU AI Act documentation
+-- dashboard/     Dashboard documentation, workbook, and screenshots
+-- feedback/      Round 1 decisions and adaptations
+-- mvp/           MVP workflow export and documentation
+-- poc/           POC workflow export and reproduction documentation
+-- research/      Sector, opportunity, and use-case research
+-- use_case_definition.md
+-- strategic_plan.md
+-- roi_risk_assessment.md
```

When the workflow changes, update the relevant documentation and compliance assessment alongside the exported workflow.

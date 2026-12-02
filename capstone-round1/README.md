# README: AI-Powered Insurance Customer Assistant POC

## Project overview

This capstone proposes an AI-powered assistant for an educational case study about a medium-sized insurer named Blue Insurance. Public material and a synthetic review dataset inform the prototype; they do not establish Blue Insurance's internal operations or endorsement. The MVP combines four related capabilities:

1. **Customer enquiry assistant:** answer questions about insurance products, payments, and claims using approved company policy documents and FAQs.
2. **Customer review management:** analyse customer reviews, identify sentiment and recurring issues, and generate draft responses.
3. **Employee reporting:** automatically collect and categorize chatbot interactions and customer feedback.
4. **Actionable insights:** highlight frequently asked questions, customer complaints, unresolved issues, and service-improvement opportunities.

Public Blue Insurance material is used only as an educational case-study basis; it does not establish the company's internal operations or endorsement of this project. The prototype is an information and reporting assistant, not an insurance-servicing, claims-adjudication, coverage, or legal-advice system.

## Data source

The customer-review dataset was found on Kaggle: [Insurance Customer Reviews by Emre Kaan Yilmaz](https://www.kaggle.com/datasets/emrekaany/insurance-customer-reviews-crm-action-plans). It contains 400 records and every record is marked `AIGenerated = True`. The dashboard uses this synthetic dataset to illustrate the types of customer-service patterns, workload, and recurring issues that an AI-assisted MVP could help analyse and manage. It is not verified feedback from real Blue Insurance customers or evidence of the company's actual performance; real customer data would be required to validate the findings and business impact.

## Independence and educational-use notice

This is an independent student project, prepared and presented solely as the final assignment for the Ironhack Bootcamp in AI Consulting and Integration. It is not commissioned by, affiliated with, sponsored by, or endorsed by Blue Insurance, and has no commercial relationship with the company. References to the company or its public reviews do not imply its participation or approval.

The project is for educational purposes only as part of the final assignment for the Ironhack Bootcamp in AI Consulting and Integration. It is not legal, insurance, or professional advice, and it does not offer services to the company or its customers. Publicly available material should be used and cited responsibly, in accordance with applicable platform terms and privacy and intellectual-property requirements. This notice clarifies the project's intent but does not itself guarantee legal compliance.

## Problem and proposed value

Customers need quick, consistent answers across products, payments, and claims. Employees also need to understand recurring enquiries and feedback so they can identify operational issues. At present, these needs may require manual searches through documents and disconnected review or interaction channels. The synthetic dashboard dataset provides an illustrative basis for testing whether an AI MVP could support these activities; it does not establish that these problems currently occur at Blue Insurance at the reported scale.

The MVP uses approved knowledge sources and AI-assisted analysis to support staff and customers. Answers and reports must remain traceable to their sources. Generated review responses receive human approval when the case is difficult or ambiguous, the sentiment is negative, or the review contains sensitive information or requires careful handling of personal data. The system should not resolve complaints, determine coverage, adjudicate claims, promise outcomes, or claim improved satisfaction without real-world evaluation.

## MVP workflow

1. Authorized employees upload or select approved policy documents and FAQs.
2. The assistant retrieves relevant material and answers a customer enquiry in plain language, citing or naming the source material.
3. When information is missing or case-specific, the assistant says it cannot provide a verified answer and directs the customer to the appropriate employee or service channel.
4. The system records an anonymized or appropriately minimized interaction, including the query category, resolution status, and unresolved reason.
5. Review text and customer feedback are categorized by topic and sentiment, and recurring issues are grouped for reporting.
6. AI drafts a response for customer reviews when suitable. An authorized employee edits, approves, escalates, or rejects difficult, ambiguous, negatively phrased, or sensitive reviews before any public response is published.
7. Employees use the report and dashboard to review FAQs, complaints, unresolved issues, and improvement opportunities.

The AI capability is grounded language generation, classification, and aggregation. Final customer handling, escalation, and publication remain human decisions or explicit workflow rules.

## Safety and scope

- Human approval is required before publishing responses involving difficult or ambiguous cases, negative sentiment, sensitive subjects, or personal or policy data.
- Use synthetic or appropriately anonymized data for demonstrations.
- Answer enquiries only from approved, current policy documents and FAQs.
- Do not include policy numbers, claim identifiers, contact details, health information, or unnecessary personal data in prompts or reports.
- Never reveal private policy or claim information or confirm a customer's status in a public response.
- Do not make coverage, liability, claim-outcome, compensation, or legal commitments.
- Route ambiguous, urgent, regulatory, privacy-sensitive, or case-specific enquiries to trained staff.
- Sentiment and unresolved-issue labels are signals for review, not measures of truth or operational urgency.

## Project files

- `research/sector_research.md`: insurance customer-service context, project fit, proposed workflow, evidence needs, and validation plan.
- `research/use_cases.md`: the four proposed MVP use cases and scope.
- `research/opportunities_risks.md`: expected value and key risks.
- `feedback/round1_decision.md`: round-one scope decision and rationale.
- `data/Blue Insurance Unified FAQ Document.md`: consolidated FAQ reference for the four Blue Insurance product lines used by the prototype.
- `data/Blue Insurance Unified Policy Reference Document.md`: consolidated policy reference for grounding and comparison purposes.
- `data/insurance_customer_reviews_gemini_enhanced.csv`: synthetic/AI-generated customer-review dataset used for review analysis and dashboard illustration.
- `n8n/workflow_documentation.md`: design and operating notes for the assistant, feedback, reporting, approval, and insights flows.
- `n8n/workflow.json`: inactive 22-node n8n workflow implementing the webhook intake, PII redaction, enquiry/review branches, human-review routing, Google Sheets logging, weekly reporting, and LangSmith tracing. It requires configured credentials and a Google Sheets ID before use.
- `dashboard/dashboard_documentation.md`: customer-service and review-insight dashboard documentation, including dataset limitations and interpretation guidance.
- `dashboard/Blue Insurance — AI Assistant MVP Business Case.twbx`: Tableau workbook containing the dashboard prototype.
- `dashboard/dashboard-screenshot 2026-11-27.png`: static preview of the dashboard.
- `requirements.txt`: reserved dependency file; the current prototype is primarily configured through n8n and external services.
- `cost_estimation/`: planning assumptions for effort, schedule, and prototype costs.

## Prototype evaluation

Test policy and FAQ questions, missing or conflicting documents, customer enquiries with personal details, positive and negative reviews, claim-related feedback, ambiguous text, and unresolved interactions. Evaluate answer grounding and accuracy, citation quality, topic and sentiment classification, recurring-issue aggregation, privacy leakage, escalation behavior, staff edit/rejection rate, and reporting completeness. Synthetic-data results demonstrate prototype behavior only, not real customer or regulatory outcomes.

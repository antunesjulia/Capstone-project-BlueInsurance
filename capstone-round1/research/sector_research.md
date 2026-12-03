# Sector Research

## Sector context

Insurance is a regulated, information-intensive service sector. The customer journey typically includes product discovery and quotation, policy purchase and documentation, premium payments and renewals, policy changes, claims notification and handling, and complaints or service recovery. Customers need understandable explanations of coverage, exclusions, deductibles, prices, payment schedules, and next steps. Employees must communicate consistently while avoiding commitments that only an authorized underwriter, claims professional, or other specialist can make.

This makes insurance different from a general customer-service use case. A helpful answer is not enough: it must be grounded in current reference material generated or synthesized from the public Blue Insurance website, distinguish general information from case-specific advice, protect personal and financial data, and escalate decisions that affect coverage, liability, claims, compensation, or legal rights.

## Case-study and data limitations

The POC uses two separate source types for different purposes. Public Blue Insurance website information was used to generate or synthesize the FAQ and product-reference documents used for retrieval testing. Those generated documents are prototype reference material, not official policy wording or evidence of Blue Insurance's internal operations or endorsement. A separate synthetic review dataset is used for sentiment, theme, reporting, and dashboard testing.

The review dataset, [Insurance Customer Reviews by Emre Kaan Yilmaz](https://www.kaggle.com/datasets/emrekaany/insurance-customer-reviews-crm-action-plans), contains 400 reviews dated January 2022 to April 2025. Its description and records identify the content as generated for Blue Insurance, and every record has `AIGenerated = True`; therefore, the figures below describe a separate synthetic prototype sample only. They should not be treated as product-specific evidence about the website-derived FAQ content. The keyword counts are simple text mentions, are not mutually exclusive, and are not a validated insurance taxonomy.

## Insurance-sector signals in the sample

The sample reflects several stages of the insurance customer journey:

| Insurance theme | Evidence in the sample | Sector relevance |
|---|---:|---|
| Claims | 124 reviews mention "claim" | Claims communication is high-impact and often requires specialist handling and status verification. |
| Coverage and policy understanding | 154 mention "coverage"; 258 mention "policy" | Customers need plain-language explanations, but the assistant must not infer or confirm case-specific coverage. |
| Premiums and renewals | 86 mention "premium"; 64 mention "renewal" | Pricing and renewal questions can affect retention and fairness perceptions, so explanations must use approved information and avoid unauthorized offers. |
| Payments and billing | 52 mention "payment"; 25 mention "billing" | Payment support is a suitable information and triage area, but account-specific balances and changes require secure systems or human escalation. |
| Digital servicing | 47 mention "website" | Customers may need help accessing policy information, documents, or self-service functions; the assistant should not claim that a system action was completed. |
| Customer sentiment | 215 positive, 47 neutral, and 138 negative reviews | Sentiment can prioritize review handling, but it is not a measure of claim severity, urgency, truth, or regulatory risk. |

The sample contains insurance-product references including auto, home, homeowner, and renters insurance. These references form the starting point for the synthetic Blue Insurance policy and FAQ documents and the prototype taxonomy. They do not by themselves provide complete policy wording or establish the company's real product catalogue; the reference documents may be refined as the project scope develops.

## Sector opportunity

The strongest opportunity is an employee-supported information and triage layer across the insurance journey:

1. **Enquiry support:** retrieve fictional/synthetic approved product, payment, and claims reference material and answer routine questions in plain language with source traceability.
2. **Claims and sensitive-case routing:** identify claim-related, personal-data, urgent, or ambiguous content and route it to an authorized employee without deciding coverage, liability, settlement, or eligibility.
3. **Review and complaint analysis:** classify sentiment and themes such as claim delays, billing or premium concerns, policy clarity, sales conduct, and digital access, then prepare a draft response for human approval.
4. **Operational reporting:** aggregate volumes, categories, unresolved reasons, and recurring friction points so service, claims, product, and compliance teams can investigate them.
5. **Knowledge improvement:** use recurring questions and complaints to identify where FAQs, policy explanations, renewal communications, or self-service journeys may need improvement.

These uses are appropriate for a Round 1 POC because they test retrieval, classification, drafting, and reporting while leaving insurance decisions and customer commitments to qualified staff.

## Why AI is suitable—and where it is not

Retrieval-grounded generative AI can search fictional/synthetic approved policy and FAQ reference material, summarize a customer's question, classify feedback, identify recurring themes, and draft a response using prompt-defined tone guidance. These capabilities address repetitive language and information-handling work visible in the sample.

The system must not infer missing policy terms, provide legal or coverage advice, confirm a customer's status, adjudicate claims, determine liability, approve compensation, change a policy, or publish a response autonomously. Responses involving negative sentiment, claims, sensitive or personal information, ambiguous wording, or possible urgency require human review and escalation. Any production system would also need access controls, redaction, auditability, retention rules, source versioning, and jurisdiction-specific compliance review.

## POC fit

The POC should focus on four connected capabilities:

- grounded answers to routine enquiries;
- review sentiment, topic, unresolved-issue, and sensitivity classification;
- human-reviewed draft responses for suitable reviews; and
- employee reports and dashboards showing volumes, recurring insurance themes, and evidence-backed improvement opportunities.

Out of scope are automated underwriting, policy changes, claims adjudication, coverage or liability decisions, compensation decisions, legal advice, direct access to policyholder systems, autonomous publication, and production integration with review or customer-management platforms.


## Independence and educational-use disclaimer

This is an independent student project prepared solely as the final assignment for the Ironhack Bootcamp in AI Consulting and Integration. It is not commissioned by, affiliated with, sponsored by, or endorsed by Blue Insurance. It does not provide legal, insurance, or professional advice and does not offer services to Blue Insurance or its customers. Public information and dataset content must be used responsibly and in accordance with applicable platform terms, privacy requirements, and intellectual-property obligations.

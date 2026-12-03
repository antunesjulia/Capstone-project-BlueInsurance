# Dashboard Documentation

## Purpose

The dashboard is an inherited pre-POC discovery and business-justification study. It helped define the Round 2 MVP opportunity and scope by exploring synthetic customer feedback, recurring insurance-service themes, and potential investigation priorities.

It is not connected to the Round 2 n8n MVP workflow and does not display Pinecone retrieval results, `Interactions_Log` data, `Weekly_Reports`, or live operational data. The MVP workflow's Google Sheets reports are separate from this Tableau demonstration. The dashboard does not make coverage, claims, compensation, retention, or compliance decisions.

## Data and limitations

The dataset is synthetic reference data generated for the Blue Insurance educational case study. It is used to inform the prototype's policy, FAQ, and review-analysis context, but it is not real customer feedback.

The dashboard uses [Insurance Customer Reviews by Emre Kaan Yilmaz](https://www.kaggle.com/datasets/emrekaany/insurance-customer-reviews-crm-action-plans), packaged in the Tableau workbook as a CSV and extract. It contains 400 reviews dated January 2022–April 2025. Every record has `AIGenerated = True`, so the data is synthetic/AI-generated and is not verified Blue Insurance customer data.

The dashboard measures describe this sample only. Estimated handling time is based on assumed minutes per generated task, and sentiment, rating changes, and keyword mentions are signals for review—not measured automation, urgency, customer-retention risk, satisfaction, or business performance.

## Metrics

- **Total reviews (400):** size of the sample being analysed.
- **After-hours share (77%):** reviews submitted on weekends or before 08:00/at or after 16:00 under the dashboard definition; useful for examining when feedback arrives, not proof of a staffing gap.
- **Task-category share:** generated task categories provide a rough view of the types of follow-up suggested by the dataset; they are not measured automation rates.
- **Estimated handling hours (69.5):** workload estimate based on assumed minutes per task category; it is not measured staff time or a cost saving.
- **Repeat reviewers with lower latest ratings (43):** a descriptive rating pattern that may indicate worsening experiences in the sample; it is not proven churn or retention risk.
- **Negative share by theme:** highlights categories for review prioritization, while negative sentiment does not establish severity or truth.
- **Quarterly review count and average rating:** shows changes in sample volume and ratings over time.
- **Reviews by weekday and four-hour time block:** shows when feedback was submitted.

## Key insights 

- 77% of reviews arrive outside standard business hours (including weekends): Reviews arrive across business and non-business hours, with weekends seeing the highest volume.

    MVP Justification: The sample could support testing whether an AI-assisted service workflow could help staff prepare or route feedback received outside standard business hours. It does not establish a 24/7 coverage gap, service availability, or staffing-cost saving.

- 54% of total volume (217 of 400 reviews) appears suitable for routine draft handling in this synthetic sample: More than half of the reviews are positive interactions associated with a standardized thank-you draft. This is not a measured automation rate, and any customer-facing response remains subject to the workflow's safeguards and operating policy.

    MVP Justification: Preparing routine drafts could support a reduction in repetitive staff preparation time (estimated at ~18+ hours out of 69.5 estimated handling hours), subject to measurement of the actual workflow, review effort, and staff time.

- 29% of reviews (117 cases) were flagged for escalation review: 78 mentioned claims delays, 24 mentioned billing or premium disputes, and 15 mentioned aggressive sales. These themes had 94%–100% negative sentiment in this synthetic sample; the labels do not prove severity, urgency, regulatory risk, or the truth of any complaint.

    MVP Justification: Sentiment and topic triage could support flagging potentially sensitive or unresolved themes for trained staff review and creating structured employee-report fields. Staff, not the dashboard or model, determine urgency and escalation handling.

- 43 repeat customers saw their ratings drop over time: Returning customers account for 67% of all reviews, and a significant share are having worse experiences on follow-up interactions, keeping the overall average rating stuck at 2.98 / 5.0.

    MVP Justification: Proactive tracking could support earlier identification of recurring friction; this sample does not measure or prove faster handling or churn reduction.

Together, these numbers illustrate how an MVP AI assistant could support review prioritisation, draft preparation, and visibility into recurring customer-service themes. They do not prove a 24/7 coverage gap, automation savings, urgency, or business impact.

Interpretation note: These insights are based on an AI-generated synthetic dataset and do not represent verified feedback from real Blue Insurance customers. They are used to illustrate the types of patterns, workload, and service challenges that an AI-assisted customer-service MVP could help analyse and manage. The findings support the case for testing the MVP, but real customer data would be required to validate the business impact.

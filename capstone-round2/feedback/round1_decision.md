# Round 1 Decision

## Decision summary

The Round 1 feedback is being incorporated while keeping the core MVP: a safety-first AI assistant that retrieves approved information, classifies customer feedback, drafts responses, produces employee reports, and keeps human staff responsible for escalation and publication.

## Adaptations made

### Research and use cases

- Added external insurance-sector references from EIOPA and data-protection principles from the European Data Protection Board.
- Explained why the proposed use cases fit a medium-sized insurer: they address repetitive information work with a bounded workflow, limited initial integration, measurable outputs, and human oversight.
- Clarified that the Kaggle review dataset is synthetic and generated for the Blue Insurance educational case study.
- Explained that the dataset is used as a reference for developing the synthetic Blue Insurance policy and FAQ documents and the prototype product taxonomy.
- Kept the distinction between synthetic case-study material and real Blue Insurance operations, customers, or performance.

### Dashboard communication

- Changed "high-risk escalations" to "reviews flagged for escalation review."
- Clarified that negative sentiment and topic labels do not prove severity, urgency, regulatory risk, or the truth of a complaint.
- Clarified that staff determine urgency and escalation handling; the dashboard and model only support prioritisation and reporting.
- Reframed the dashboard findings as illustrative evidence for testing the MVP rather than proof of automation savings, a 24/7 coverage gap, or business impact.

### Product scope and source documents

- Kept the Kaggle dataset connected to Blue Insurance instead of presenting it as unrelated generic insurance data.
- Documented that its product references are the starting point for the synthetic policy and FAQ material.
- Deferred changes to the policy and FAQ documents themselves so their product scope can be updated consistently in a later step.

## Historical items noted for follow-up at the time of the Round 1 decision

- Update the dashboard visual labels and remove any leftover citation text from the dashboard documentation.
- Align the dashboard's automation language with the workflow's approval-routed design: routine informational chat answers may be automatic, while sensitive, unclear, uncertain, unresolved, or negative review cases require staff handling.
- Create a small FAQ-ID-based evaluation set.
- Add token and cost-per-run information to LangSmith traces where supported.
- Remove or protect any live webhook URL before publication.
- Complete the POC, compliance, GDPR, ROI, strategic-plan, and presentation documents.

## Rationale

These changes preserve the original MVP purpose while making the evidence and claims more precise. The project demonstrates how AI could support Blue Insurance using synthetic reference data; it does not claim to measure real customer outcomes or automate insurance decisions.

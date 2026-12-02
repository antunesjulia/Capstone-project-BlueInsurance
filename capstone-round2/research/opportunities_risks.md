# Opportunities and Risks

This document evaluates the potential value and risks of the bounded insurance-assistance MVP. The opportunities are hypotheses to validate, not promised business outcomes.

## Opportunities

- **Answer routine enquiries:** Retrieval-grounded AI can help customers find approved answers to repetitive product, payment, premium, renewal, and claims-process questions.
- **Reduce repetitive drafting:** AI can produce response drafts or employee summaries.
- **Improve consistency:** Approved sources and tone guidance can support clear, consistent answers and communications.
- **Understand common themes:** Categorization can identify frequently asked questions and recurring feedback.
- **Create employee reports:** Automated collection and categorization can reduce manual reporting.
- **Surface improvement opportunities:** Aggregated unresolved issues and complaints can inform FAQ, training, and process changes.

These are potential benefits to test, not guaranteed outcomes. The prototype does not resolve underlying cases or prove increased customer satisfaction.

## Risks and mitigations

| Risk | Mitigation |
|---|---|
| An answer or public response reveals policy, claim, or customer details | Minimize and redact input; provide only general approved information; escalate case-specific questions. |
| AI invents facts, misstates policy terms, or promises an outcome | Ground answers in retrieved approved sources; cite sources; prohibit unsupported commitments; require escalation when evidence is missing. |
| A sensitive or urgent issue receives a routine answer | Define escalation criteria with qualified staff; flag and hold potentially sensitive cases; do not rely solely on sentiment. |
| Personal or sensitive review text is exposed to an AI provider | Minimize and redact data; use approved services and retention settings; use synthetic data for demos. |
| An answer or draft is dismissive, defensive, or inappropriate | Use approved tone guidance; test diverse examples; let staff edit or reject outputs. |
| Topic or sentiment labels are inaccurate or biased | Keep labels advisory; measure errors on representative, human-reviewed examples; allow correction. |
| AI-generated response is published without appropriate review | Require manual human approval for difficult, ambiguous, negative-sentiment, and sensitive or personal-data cases; keep publication controlled and auditable. |
| Regulatory or platform requirements are missed | Review relevant jurisdictional rules and platform policies with qualified compliance staff before deployment. |
| Provider or workflow failure hides an enquiry or feedback record | Surface errors clearly; retain the record in a manual queue; do not present failed processing as successful. |

## Responsible-use boundary

The MVP retrieves, categorizes, summarizes, and drafts; routine informational answers may be returned automatically when supported by approved sources. It does not determine coverage, adjudicate or resolve claims, provide legal advice, admit liability, promise an outcome, or automate handling of unclear, uncertain, unresolved, or sensitive cases. An authorized person remains accountable for flagged cases and official responses.

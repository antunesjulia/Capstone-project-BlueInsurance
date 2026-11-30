# Timeline Estimate

## Planning assumption

Indicative one-week schedule for one person working approximately 7–10 focused hours per day on a bootcamp prototype. The schedule assumes approved synthetic policy and FAQ documents, synthetic or de-identified feedback, access to an approved AI service and n8n environment, one language, and no live policy, claims, customer-management, or review-platform integration.

The schedule is feasible only when credentials, source material, and the demonstration scope are available at the start. Delays in access, approvals, source preparation, or compliance review will extend it.

| Phase | Indicative timing | Deliverable |
|---|---|---|
| Scope, source governance, and safety rules | Day 1 | Confirm the MVP scenario, approved source set, topic taxonomy, resolution statuses, escalation rules, redaction assumptions, and human-review criteria. |
| Prepare data and test cases | Day 2 | Prepare or verify synthetic policy/FAQ examples, select feedback records, define expected answers and labels, and create positive, negative, ambiguous, claims, privacy, and parse-error tests. |
| Configure and build the intake workflow | Days 3–4 | Configure credentials and Google Sheets, implement webhook validation, PII redaction, grounded enquiry answering, review classification, draft generation, and human-review routing. |
| Add reporting and dashboard outputs | Day 5 | Implement weekly aggregation, actionable-insight generation, report storage, and the minimum dashboard or report view needed for the demonstration. |
| Test and refine | Day 6 | Test grounding, unsupported-answer avoidance, escalation, privacy handling, classification, draft quality, workflow errors, and report completeness; fix the highest-impact issues. |
| Finalize and demonstrate | Day 7 | Complete documentation, limitations, cost assumptions, screenshots, configuration notes, and an end-to-end demonstration using synthetic data. |

## Dependencies and scope risks

- Agree which policy topics and customer cases can be answered directly and which require escalation.
- Obtain approved source documents, topic and escalation guidance, and a defined human-review process.
- Choose an approved AI provider and workflow environment; configure credentials without committing secrets to the repository.
- Confirm the Google Sheets structure for the knowledge base, interaction log, and weekly reports.
- Keep policy, claims, customer-management, feedback-platform, and review-platform integrations out of the prototype.
- Obtain appropriate compliance and privacy input before using any real customer or review data.
- If only synthetic data is available, demonstrate workflow behavior and safeguards rather than customer or business impact.
- Reserve additional time for multilingual support, platform API approval, source versioning, production monitoring, or jurisdiction-specific review.

## One-week prioritization

If time becomes constrained, deliver the grounded enquiry path, validation and redaction, and human-review routing first. Then add review classification and draft generation, followed by a minimal weekly report. Treat expanded theme aggregation, polished dashboard design, advanced redaction coverage, LangSmith tracing, and production-style integrations as secondary enhancements rather than dependencies for the core MVP demonstration.

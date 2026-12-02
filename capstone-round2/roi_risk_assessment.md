# ROI and Risk Assessment

This assessment provides an illustrative business case for a controlled pilot of the Blue Insurance AI-powered customer assistant MVP. It covers the bounded MVP use cases: grounded answers from approved documents, review classification and draft replies, interaction logging, weekly reporting, and evidence-based operational insights.

The figures are planning assumptions, not measured production outcomes, a vendor quote, or a claim about Blue Insurance's actual volumes. The MVP uses synthetic, de-identified, or approved reference material and does not make coverage, claims, pricing, liability, compensation, or customer-status decisions.

## 1. Business value hypothesis

The MVP could create value by reducing repetitive information work and improving visibility into recurring customer needs:

- customer-service staff spend less time searching approved FAQ and policy documents;
- staff receive structured review classifications and editable draft replies;
- weekly interaction counts and unresolved reasons are prepared consistently;
- knowledge owners can use recurring themes to prioritise FAQ and process improvements;
- approval routing and source references reduce the risk of unsupported customer-facing information.

The financial model counts staff time released for other service work. It does not assume headcount reductions, automatic insurance decisions, guaranteed customer-satisfaction improvements, or revenue growth.

## 2. Upfront costs

The earlier prototype estimate gives a company-pilot range of 30–50 implementation days, or **€12,000–€20,000** at the illustrative €400 day rate. The ROI calculation uses the midpoint of **€16,000** as the base case.

| Upfront work | Base-case estimate | Notes |
|---|---:|---|
| Discovery, governance, and success measures | €2,400 | Confirm owner, scope, escalation rules, data flows, and evaluation criteria. |
| Knowledge preparation and test cases | €2,400 | Approve source documents and prepare representative labelled cases. |
| Workflow configuration and technical hardening | €5,600 | Configure n8n, retrieval, redaction, logging, access, monitoring, and failure handling. |
| Controlled pilot, training, and documentation | €5,600 | Staff testing, reviewer guidance, operational procedures, and go/no-go evidence. |
| **Base-case upfront total** | **€16,000** | Midpoint planning assumption; expected range €12,000–€20,000. |

This excludes major claims, policy, CRM, payment, or review-platform integrations; production security and compliance work beyond the pilot; taxes; procurement overhead; and internal staff time not represented in the day-rate estimate.

## 3. Ongoing costs

The base case assumes a small controlled pilot with existing approved accounts where possible.

| Ongoing cost | Monthly estimate | 12-month estimate | Basis |
|---|---:|---:|---|
| n8n, Google Workspace, and similar fixed services | €26.80 | €321.60 | Illustrative paid minimums from the prototype cost analysis; existing subscriptions may reduce this. |
| Model and embedding usage | €25 | €300 | Placeholder usage allowance; actual cost depends on tokens, retrieval context, retries, and volume. |
| Human review and reporting validation | €700 | €8,400 | 20 hours/month at an illustrative loaded cost of €35/hour. |
| **Total ongoing cost** | **€751.80** | **€9,021.60** | Excludes unexpected integration, incident, or compliance work. |

The human-review line is important: approval routing is a safety control and is not treated as free. Routine informational answers may be returned in chat when they are supported by approved sources and pass safeguards, while unclear, uncertain, unresolved, sensitive, or otherwise unsafe cases remain staff-controlled.

## 4. Quantified business value

The base-case value model uses the following illustrative operating assumptions:

- 1,500 assisted interactions per month;
- 60% are suitable routine information tasks after safeguards;
- 5 minutes of staff time is released per suitable routine interaction;
- released time is valued at €35 per hour;
- weekly reporting and initial trend preparation release a further 10 staff hours per month at the same rate.

This produces:

| Value source | Calculation | Monthly value |
|---|---|---:|
| Routine information work | 1,500 × 60% × 5 minutes ÷ 60 × €35 | €2,625 |
| Reporting and recurring-theme preparation | 10 hours × €35 | €350 |
| **Total quantified gross value** |  | **€2,975** |

The model therefore estimates **€35,700 gross value over 12 months** and **€107,100 over 36 months**, assuming the same volume and value remain stable. These are scenario outputs, not evidence that the MVP has already achieved them. The pilot should replace them with measured interaction counts, staff time studies, reviewer edits, and rejected or escalated outputs.

## 5. ROI calculation

The calculation used is:

`ROI = (Net Benefit / Total Cost) × 100`

where `Net Benefit = Gross Value − Total Cost`.

| Period | Gross value | Total cost | Net benefit | ROI |
|---|---:|---:|---:|---:|
| 12 months | €35,700.00 | €25,021.60 | €10,678.40 | **42.7%** |
| 36 months | €107,100.00 | €43,064.80 | €64,035.20 | **148.7%** |

Total cost includes the €16,000 upfront pilot cost plus ongoing costs of €751.80 per month. The 36-month view assumes no major new integration, subscription increase, model-price change, or additional compliance programme. Those assumptions make the long-term scenario particularly sensitive to scope expansion.

## 6. Assumptions table

| Assumption | Base case | How to validate or revisit |
|---|---|---|
| Implementation cost | €16,000 midpoint | Obtain a scoped supplier or internal delivery estimate after pilot requirements are confirmed. |
| Interaction volume | 1,500/month | Measure production-like pilot volume; do not infer it from synthetic examples. |
| Routine-task share | 60% | Sample records and verify which outputs pass grounding and safeguard checks. |
| Time released | 5 minutes per suitable interaction | Compare a baseline time study with reviewed MVP-assisted handling. |
| Reporting time released | 10 hours/month | Record baseline and assisted weekly-report preparation time. |
| Staff value rate | €35/hour | Replace with Blue Insurance's approved fully loaded cost. |
| Human review effort | 20 hours/month | Measure queue volume, review duration, edits, rejection, and escalation rates. |
| Model and platform costs | €51.80/month before review labour | Confirm provider plans, token usage, taxes, currency, retention, and monitoring requirements. |
| Value realisation | Released capacity is redeployed to useful service work | Confirm operational capacity and avoid counting unredeployed theoretical time as savings. |
| Safety boundary | No automated insurance decisions or official commitments | Maintain approved-source retrieval, redaction, monitoring, and human approval controls. |

## 7. Break-even note

Under the base case, monthly net value after ongoing cost is **€2,223.20** (`€2,975 − €751.80`). The €16,000 upfront cost is therefore recovered after approximately **7.2 months**. This is a simple cash-value break-even estimate and excludes financing, tax, depreciation, opportunity cost, and the value of avoided incidents.

Break-even will be later if interaction volume, routine-task share, or time released is lower; if human review takes longer; or if integrations and compliance controls expand the scope. The pilot should use measured data before approving a wider rollout.

## 8. Key risks and mitigations

| Risk | Potential effect | MVP or pilot mitigation | Residual decision |
|---|---|---|---|
| Unsupported or incorrect answer | Customer receives misleading information or staff rely on a faulty draft. | Retrieve only from approved sources, include source references, detect uncertainty, and escalate missing or conflicting information. | Do not scale until grounded-answer and escalation tests meet agreed thresholds. |
| Automated insurance decision or commitment | Regulatory, legal, conduct, and customer-harm exposure. | Exclude coverage, claims, pricing, liability, compensation, and status decisions; keep official publication and difficult cases under staff control. | Treat any boundary breach as a release-blocking defect. |
| Missed or over-broad PII redaction | Personal or sensitive data may reach models, traces, email, or logs. | Redact common emails, phones, and policy/claim identifiers; minimise prompts and use synthetic or de-identified data during the MVP. | Complete privacy, retention, access, processor, and transfer controls before live data. |
| Bias or misleading sentiment labels | Staff may over-prioritise or dismiss a customer based on a model label. | Use labels as routing signals only; require staff to inspect the underlying message and prohibit adverse automated action. | Monitor false positives and false negatives with human-labelled cases. |
| Review workload exceeds capacity | Queues grow and response times worsen, reducing or reversing the expected value. | Measure review duration and escalation rates; set queue ownership and service thresholds; keep a stop or rollback procedure. | Recalculate ROI using actual reviewer effort. |
| Knowledge source becomes outdated | Answers remain plausible but no longer reflect approved information. | Restrict ingestion to the approved folder, validate file types, version sources, and assign knowledge ownership. | Do not continue automated routine answers if source freshness cannot be demonstrated. |
| Vendor, integration, or service failure | Workflow interruption, missing logs, or unreviewed outputs. | Test failure paths, maintain staff fallback procedures, monitor executions, and avoid dependencies on live core systems in the MVP. | Establish support, backup, access, and incident arrangements before production. |
| Business case overstates savings | Investment is approved on theoretical rather than realised benefits. | Label all figures as assumptions, run a baseline, track time and quality measures, and review the model at pilot gates. | Use measured evidence for scale/no-scale decisions. |

## 9. Recommendation and decision gates

Proceed only as a controlled pilot with synthetic, de-identified, or otherwise approved data. Before expanding beyond the MVP, require:

1. a labelled evaluation set demonstrating grounded answers and correct escalation;
2. evidence that sensitive, uncertain, unresolved, and unsafe cases are held for staff review;
3. measured baseline and assisted handling times, review effort, quality, and failure rates;
4. approved GDPR, security, retention, processor, transfer, and access controls;
5. a refreshed ROI model based on measured volumes and internal cost rates.

The pilot is financially attractive in the base scenario, but the decision should depend on demonstrated safety, operational capacity, and realised value rather than the illustrative ROI alone.

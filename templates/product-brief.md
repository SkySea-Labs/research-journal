# PRODUCT_NAME — Product and research brief

**Owner / brand:** SkySea  
**Status:** idea / local prototype / deployed prototype / pilot / maintained product  
**Last updated:** YYYY-MM-DD

Use a status that matches reality. The initial **SkySea Decision Lab** is a local prototype. It is not yet a deployed service, validated business, or evidence of customer demand.

## 1. User and problem

- **Specific user:** ONE_ROLE_IN_ONE_SETTING.
- **Task they need to complete:** OBSERVABLE_TASK.
- **Current difficulty:** WHERE_TIME_ERRORS_OR_UNCERTAINTY_APPEAR.
- **Evidence so far:** ACTUAL_OBSERVATIONS_OR_NONE_YET.
- **Current alternative:** EXISTING_TOOL_MANUAL_PROCESS_OR_DOING_NOTHING.

Example hypothesis for Decision Lab: a developer evaluating a binary classifier may need to see how an abstention threshold changes answered volume, error rate, and group differences. This is an assumed need until checked with actual developers. A future version could explore review costs, but the current prototype does not implement a cost model or route cases to reviewers.

## 2. Product hypothesis

If we help USER perform TASK through SIMPLE_WORKFLOW, they will obtain MEASURABLE_BENEFIT compared with CURRENT_ALTERNATIVE.

Define the smallest useful flow in three to five steps. Decision Lab's current flow is: inspect example results or paste predictions, choose a confidence threshold, compare coverage and errors across groups, and export a clearly scoped summary.

## 3. Research hypothesis

**Guiding question:** When should AI answer, abstain, or ask for help?

State the technical claim this product relies on and the experiment that can support or challenge it. For example: calibration improves probability quality on a held-out distribution, but may not improve fixed-coverage decisions or transfer under shift.

Identify the baseline, data/model provenance, locked evaluation protocol, primary metric, and relevant failure cases. Explain which findings are properties of synthetic data and which have been reproduced with real models.

## 4. Two separate validation plans

| Track | Experiment | Success criterion chosen before testing | What it cannot establish |
| --- | --- | --- | --- |
| Technical | BASELINE_VS_INTERVENTION_ON_HELD_OUT_DATA | METRIC_AND_THRESHOLD_WITH_RATIONALE | Demand, willingness to pay, or transfer beyond the test. |
| Usability | Observe a prospective user completing ONE_TASK | TASK_SUCCESS_OR_TIME_TO_INSIGHT | Long-term adoption or a viable business. |
| Customer | Test a concrete offer with a specific prospective customer | AN_OBSERVABLE_NEXT_STEP_SUCH_AS_A_PILOT_COMMITMENT | Broad market demand from one conversation. |

Record how participants were selected and the number of people observed. Treat compliments, stars, followers, and stated enthusiasm as limited evidence. Report what someone actually did separately from what they said they would do.

## 5. Metrics

Choose a small set that fits the current stage:

- **Research:** task performance, calibration, error at coverage, and performance under shift.
- **Product:** task completion, time to a correct interpretation, repeat use, or successful integrations.
- **Operational:** latency, cost per completed task, failures, and maintenance effort.
- **Human fallback:** review workload, reviewer accuracy, turnaround time, and unresolved cases.

Define every metric and denominator. If a future version adds a cost model, make its assumptions explicit; synthetic costs do not estimate real business costs without relevant data. A human review step is not automatically correct or free.

## 6. Scope and limitations

**Works today:** VERIFIED_CAPABILITIES.  
**Not implemented:** EXPLICIT_GAPS.  
**Validated with users:** ACTUAL_EVIDENCE_OR_NONE_YET.  
**Failure conditions:** KNOWN_OR_TESTABLE_FAILURES.

## 7. Next seven days

Choose one technical experiment, one useful product change, and one learning conversation. Record the evidence that would make you continue, change direction, or stop. Keep the original criteria visible after the results arrive.

## 8. Collaboration request

Name one bounded task another person could help with, why it matters, where to start, and what completion looks like. Link to the relevant issue.

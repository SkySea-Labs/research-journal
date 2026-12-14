# PROJECT_NAME

> STATUS: idea / in progress / replication / extension / completed experiment. Replace this line with the truthful current status.

## Intended user and useful outcome

If this project includes a tool or product, identify one intended user, a specific problem in their workflow, and what they currently do instead. Describe the smallest useful outcome. Label assumptions until you have evidence from actual users.

Keep two validation tracks separate:

| Track | Question | Evidence |
| --- | --- | --- |
| Research / technical validation | Does the method achieve the claimed behavior under a defined protocol? | Baselines, held-out tests, ablations, uncertainty, and failure cases. |
| User / customer validation | Does the workflow help someone enough that they choose to use it? | Observed task completion, interviews, repeat use, or appropriately scoped purchase commitments. |

A runnable prototype is not a deployed service. A benchmark improvement is not customer validation. Use `product-brief.md` for a more detailed product hypothesis.

## Research question

State one question that an experiment can answer. Specify the model or system, task, condition, and outcome.

**Example:** On this held-out dataset, does temperature scaling fitted on a separate calibration split improve Brier score without changing classification accuracy?

## Why this matters

Explain the concrete failure mode and who would use the result. Define the scope of the safety claim. A narrow benchmark result is evidence about that test, not proof that a deployed system is safe.

## Hypothesis and decision rule

- **Hypothesis:** WHAT_YOU_EXPECT_AND_WHY.
- **Primary metric:** METRIC_WITH_DEFINITION_AND_DIRECTION.
- **Comparison:** BASELINE_VS_INTERVENTION_UNDER_FIXED_CONDITIONS.
- **Decision rule:** WHAT_RESULT_WOULD_SUPPORT_OR_WEAKEN_THE_HYPOTHESIS.
- **Exploratory analyses:** LIST_SEPARATELY_FROM_PREDECLARED_TESTS.

Write these before the main evaluation and keep the original commit.

## Quickstart

Replace these placeholders with commands you have run on a clean checkout. Include the required Python version and actual package versions, if any.

```bash
git clone https://github.com/SkySea-Labs/PROJECT_NAME.git
cd PROJECT_NAME
python -m venv .venv
```

Activate the environment using the command appropriate to your operating system. Then document the exact dependency installation, experiment, and test commands. Do not leave example commands that do not exist in this repository.

**Expected runtime and resources:** MEASURED_RUNTIME, CPU_OR_GPU, MEMORY, MODEL_OR_API_COST_IF_ANY.

**Expected outputs:** OUTPUT_PATHS_AND_WHAT_EACH_CONTAINS.

## Data and model provenance

| Item | Source and version | License or terms | How used |
| --- | --- | --- | --- |
| Dataset | EXACT_URL_OR_GENERATION_SCRIPT | VERIFIED_LICENSE | Training / calibration / validation / held-out evaluation |
| Model | EXACT_IDENTIFIER_AND_REVISION | VERIFIED_LICENSE_OR_API_TERMS | Baseline / intervention / scorer |
| Code adapted from others | SOURCE_AND_COMMIT | ORIGINAL_LICENSE | FILES_AND_CHANGES |

Document synthetic generation, exclusions, label quality, privacy constraints, and known contamination risks where relevant. If data cannot be redistributed, supply a legal acquisition or regeneration procedure. Choose a code license deliberately; code, datasets, and model weights may have different terms.

## Experimental protocol

1. Define the unit of analysis and how related examples are grouped.
2. Split development, calibration, and evaluation data before fitting or selecting anything. Record the split sizes, method, and seeds.
3. Specify a simple baseline and any stronger comparison needed to answer the question.
4. Choose hyperparameters and decision thresholds using development data only.
5. Freeze the protocol; run the held-out evaluation. If you change the method after seeing results, label it exploratory and use a new holdout for a confirmatory claim.
6. Record repeat runs and uncertainty appropriate to the independent sampling unit. Repeated paraphrases of one example are not independent evidence.
7. Include a relevant ablation, negative control, or counterexample.

For API models, record the model identifier, access date, generation settings, prompts, scorer version, sample count, failures, and cost. For local models, also record the checkpoint revision and environment. Treat third-party model judges as measurements to validate, not ground truth.

## Results

No results yet. Replace this section only after running the experiment.

| Method | Dataset / condition | Primary metric | Uncertainty | Cost / runtime |
| --- | --- | --- | --- | --- |
| Baseline | TO_RUN | TO_RUN | TO_RUN | TO_RUN |
| Intervention | TO_RUN | TO_RUN | TO_RUN | TO_RUN |

Link to the raw results, configuration, figure-generation command, and exact code commit. Explain whether uncertainty represents variation across seeds, sampling uncertainty, or something else. Report the denominator and failure count alongside rates.

## Interpretation

Describe what the evidence supports, an alternative explanation, and the outcome that would change your interpretation. Separate observed behavior from speculation about an internal mechanism.

## Limitations and failure cases

State the most consequential limitations: dataset size, simulated setting, missing comparison, dependence among samples, evaluator errors, compute restrictions, and uncertain transfer to other models or deployments. Include at least one concrete failure example when available.

## Next experiment

Describe one change that would discriminate between competing explanations. Link to its issue or research note.

## Reproducibility checklist

- [ ] Commands run from a clean checkout.
- [ ] Dependencies or standard-library-only status documented.
- [ ] Data/model provenance and redistribution terms recorded.
- [ ] Split and fitting protocol documented.
- [ ] Configuration, seeds, and exact code version recorded.
- [ ] Baselines and negative results included.
- [ ] Output files regenerated from the documented commands.
- [ ] Scope and limits of the claim stated clearly.

## AI assistance and authorship

Record which tools materially helped with coding, analysis, or writing, and which parts you independently checked. Explain the core method in your own words. Acknowledge people and source repositories accurately.

## References

Link the original papers, dataset documentation, and software documentation that informed the work. For a replication, identify the exact claim, figure, or table being reproduced.

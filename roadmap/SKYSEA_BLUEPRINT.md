# SkySea: a research, product, and community blueprint

**Working question: When should an AI system answer, abstain, or ask for help?**

Prepared for someone who has trained models with PyTorch and can spend **1–2 hours most days**. The starting assumption is a normal laptop, no dedicated GPU, and no paid tools. Hardware and budget can change later when a specific experiment justifies them.

SkySea is the public brand. The GitHub account is [`SkySea-Labs`](https://github.com/SkySea-Labs), with display name **SkySea** and the **Dark default** viewing theme selected. The profile and three project repositories are public; the projects are pinned, and the [Decision Lab demo](https://skysea-labs.github.io/decision-lab/) is live. The profile includes the SkySea banner and avatar. These publication steps are complete; the learning and research tasks below remain a plan for your own work.

## 1. The direction

Build a body of work around **reliable AI decisions under uncertainty and limited authority**. This connects model training, evaluation, product engineering, and AI safety through a concrete problem. A useful system must decide what it can answer, when its evidence is weak, and which actions it has permission to take.

The initial product is **Decision Lab**: a small tool for people who already have model predictions and want to understand confidence, error, abstention, and differences across groups or releases. The initial research repository is **Uncertainty Lab**: reproducible studies that test whether the product's measurements support defensible conclusions. A research journal connects decisions, failures, and feedback.

The business hypothesis is that some ML builders and researchers find it difficult to turn prediction files into a clear release or escalation decision. That hypothesis is unvalidated. The first month should discover whether a small tool helps them make a real decision; a polished interface alone does not answer that question.

Daily work should produce a new artifact: an experiment, a result, a feature, an error analysis, a replication note, or a useful contribution. Keep these within a few coherent repositories. A repository should represent a question or tool worth maintaining, rather than a calendar date.

## 2. What your career should accumulate

No plan can guarantee that you will never be replaced, and nobody can become the sole foundation of all AI research. A more durable ambition is to become someone who understands a problem deeply, measures it honestly, builds something useful, and earns other people's trust.

Your portfolio should show five abilities together:

1. **Research judgment:** choosing a question that could be wrong, understanding relevant work, and identifying what evidence would change your mind.
2. **Technical execution:** training a baseline, handling data correctly, writing maintainable code, and debugging a failed experiment.
3. **Evaluation judgment:** spotting leakage, weak baselines, misleading averages, and unsupported safety claims.
4. **Product judgment:** finding a real user, understanding their current workflow, and deciding which feature actually helps.
5. **Collaboration:** making results reproducible, receiving criticism well, and contributing work other people can build on.

You already have a starting point in PyTorch. Use the synthetic starter to inspect the experimental protocol quickly, then move to a small trained model. Keep an unfamiliar concept on a learning list and study it when it blocks a concrete experiment. This makes probability, statistics, optimization, software engineering, and safety reasoning part of the same work.

## 3. The GitHub structure

The profile should answer three questions in its first screen: what you study, what someone can try, and what you have actually demonstrated. GitHub supports a profile README and pinned work for this purpose. [GitHub profile documentation](https://docs.github.com/en/account-and-profile/concepts/personal-profile).

Suggested public description:

> Building tools and reproducible experiments for reliable AI. Current focus: uncertainty, evaluation, and when AI should ask for help.

For the public visual identity, use dark navy, sea-cyan and electric-blue accents, restrained sky or ocean linework, and a simple SkySea wordmark. Keep the profile artwork readable in both GitHub themes and carry the dark palette into the product. The research results should stay easy to read: legible labels, clear contrast, and a small number of meaningful charts.

Your three published project repositories have complementary roles:

| Repository | Role | What makes it credible |
|---|---|---|
| [decision-lab](https://github.com/SkySea-Labs/decision-lab) | A usable evaluation product | A working demo, input format, examples, limitations, and evidence of user feedback |
| [uncertainty-lab](https://github.com/SkySea-Labs/uncertainty-lab) | Research code and results | Questions, baselines, reproducible commands, held-out measurements, and a clear report |
| [research-journal](https://github.com/SkySea-Labs/research-journal) | Learning and collaboration record | Dated decisions, paper notes, failed predictions, and specific next questions |

The three repositories are pinned. Keep planned work visibly marked as planned. Avoid claiming a benchmark, model, or startup is established before it exists. After completing your own reproduction and extensions, a strong portfolio sentence might be: “I reproduced a calibration effect, measured how it broke under shift, and built a tool that made the tradeoff inspectable.” Support that sentence with the actual measured result and a link.

## 4. A cycle that connects research to products

Each cycle begins with a question and ends with a decision:

**Observe a problem → write a hypothesis → establish a baseline → run a comparison → build a usable view → ask a relevant person to try it → revise the question.**

For example, a builder says their model returns confident mistakes. You test whether temperature scaling improves probability quality. You discover that improved calibration does not automatically improve which examples the system ranks as difficult. The product then shows both calibration and selective error, so the user can see the distinction. Feedback may reveal that comparing two releases on the same examples matters more than another chart.

Research gives the product a reason to exist; product use exposes the weaknesses of the research assumptions. Peers can contribute new failure cases, reproducibility checks, and alternative methods. That relationship is the foundation for a community. A startup becomes plausible only when the problem recurs and people choose to keep using the tool.

Keep one active research question and one product extension at a time. They should address the same decision. Put attractive unrelated ideas in a backlog and review that backlog once a month.

## 5. What is ready, and what is still an assignment

The supplied Uncertainty Lab is a working, dependency-free synthetic baseline. It creates independent calibration and test samples, fits a positive temperature on calibration data, and reports accuracy, Brier score, log loss, expected calibration error, and error versus answer coverage across five seeds. It includes tests, results, a chart, and run metadata.

Its measured results show that temperature scaling improves probability quality relative to a deliberately overconfident baseline while leaving accuracy unchanged. A changed label-generating process still produces substantial error and miscalibration. These are results from the supplied synthetic generator, not claims about a real language model or a deployed safety system. Read the exact values in its generated report.

Decision Lab is the accompanying local product prototype; its own README defines the functionality shipped in this package. Future features in this blueprint, such as paired release comparison or learned threshold selection, remain assignments unless they appear in that README and work in the delivered version.

The starter material was drafted with ChatGPT assistance. Rerun it, inspect the calculations, and record your own changes and conclusions. Describe the supplied baseline as an assisted starting point. Your growing contribution is the reasoning, extensions, debugging, and evidence you add.

## 6. The research standard

Write a small protocol before running a comparison. State the question, expected direction, dataset, baseline, comparison, metric, split policy, compute limit, and the result that would weaken your hypothesis. You are defining a fair test, not predicting a successful outcome.

For a trained model, use disjoint **training, validation, calibration, and final-test** sets. Training updates model weights; validation chooses architecture and training settings; calibration fits the probability correction or a separately specified threshold; final-test data evaluates the locked choice. Fit preprocessing on training data. Keep corrupted variants of an original example in the same split so near duplicates cannot cross boundaries. If you use a validation set repeatedly, do not describe it as untouched evidence.

For the first real-data study, a small binary task derived from scikit-learn's digits dataset makes the transition manageable. The official dataset contains 1,797 examples of 8×8 handwritten digits; choose a clearly defined binary label and document how that choice changes the task. The dataset documentation also identifies its original source. Record provenance and licensing before redistributing data. [Digits documentation](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_digits.html).

Compare a simple linear model with a small PyTorch network only if that comparison serves the question. Accuracy measures decisions; Brier score and log loss assess probabilities. ECE is a bin-dependent estimate, so publish the bin definition and counts. Coverage measures how many examples receive an answer; selective risk measures errors among those answers. A system that answers nothing has undefined conditional error, not perfect performance.

Temperature scaling is an established method, not a new SkySea invention. Guo and colleagues studied calibration and post-processing methods in neural networks. Use their paper to understand the method and compare the scope of your reproduction with the original experiments. [Guo et al., 2017](https://proceedings.mlr.press/v70/guo17a.html).

For the **binary** starter, a positive temperature preserves class predictions and confidence ordering, apart from numerical ties. It therefore cannot improve risk at a fixed coverage. Do not extend the confidence-ordering statement automatically to multiclass predictions. A numerical threshold such as 0.9 can change coverage after scaling and does not promise a 90% correctness rate under shift.

Use several seeds when feasible and retain every run. Report mean and standard deviation clearly; across-seed variability is not a confidence interval and does not establish performance across real deployment domains. When comparing releases, use matching examples and report how pairing was verified. Give sample sizes for group results. Do not label a tiny subgroup difference a discovery.

Save a small manifest with dataset version, split IDs, seeds, package versions, code revision, parameters, and relevant runtime. Keep large or sensitive raw data out of a public repository. Use consented, licensed, synthetic, or appropriately de-identified examples for demonstrations. If a result fails, preserve the failed hypothesis and explain what the experiment can still teach.

## 7. The 90-day scope

At 1–2 hours a day, 90 days provides roughly **90–180 hours**, before interruptions. Aim for **one usable product, two small rigorous reports, one explicit replication, and several external feedback conversations**. These are working targets, not promises about publication, revenue, or community response.

| Period | Research outcome | Product and community outcome | Exit condition |
|---|---|---|---|
| Days 1–10 | Reproduce the supplied synthetic baseline; extend the protocol to one small trained binary model | Use the prototype and list the decisions its output can and cannot support | Someone can rerun a locked comparison; limitations are explicit |
| Days 11–20 | Inspect failure cases and develop a fair comparison between two fixed prediction sets | Aim for 3–5 conversations with likely users; improve the most repeated workflow difficulty | At least one concrete user problem is recorded, or the demand hypothesis is revised |
| Days 21–30 | Finish a concise calibration/shift report, including negative results | Prepare a small release, examples, feedback notes, and a clear invitation to reproduce | A peer can understand and try the work without a private tutorial |
| Days 31–60 | Study one local agent permission boundary in a controlled sandbox | Add one related evaluator or trace view only if feedback supports it | Report task completion and boundary failures together; publish a reproducible case |
| Days 61–90 | Choose one extension: memory boundaries or evaluation-judge disagreement | Integrate the useful part into the same product; improve onboarding based on observed use | A second report and one bounded release demonstrate what changed and why |

The later agent work can begin with deterministic local agents and fake tools, keeping spend at zero. Model APIs are optional later experiments with an explicitly chosen budget. A local simulation tests the harness and policy logic; it is not evidence about the behavior of an untested frontier model.

If the first month slips, carry the unfinished question forward. A completed report with a useful tool is a stronger outcome than three rushed themes. Reserve one session each week for documentation, review, or catching up.

## 8. Your first 30 daily mini-projects

The accompanying `first_30_days.csv` contains one concrete artifact and acceptance check for every day. Dates are intentionally blank: begin when ready and move unfinished tasks forward. Each task is scoped for 60–120 minutes, with a smaller fallback when access or installation blocks progress.

The sequence is deliberate. Days 1–3 establish understanding and a dataset protocol. Days 4–7 train and calibrate one small model. Days 8–10 lock the evaluation, inspect results, and use the product to explain them. Days 11–15 investigate whether other builders have the same problem. Days 16–20 implement and test the most defensible small improvement. Days 21–25 produce a report and a usable release. Days 26–30 collect criticism, share one reproducible artifact, and select the next research question.

On a difficult day, a careful 150-word failure note counts. Fabricating activity or generating unused repositories does not strengthen the work. A commit should capture a meaningful change; a research note should say what you learned. If a task exceeds two hours, publish the bounded result and carry the remaining work forward rather than hiding the overrun.

## 9. Ten research-to-product directions

These are project hypotheses. The underlying fields already contain substantial work. Before claiming novelty, search the literature, inspect existing tools, and describe the narrow contribution that remains. Build the first direction now; the rest are options for later selection.

| Direction | Research question and test | Possible user and useful product | Success evidence and tradeoff |
|---|---|---|---|
| **1. Decision Lab** | Can calibration and abstention help a builder choose an operating point under shift? Compare raw, distorted, and calibrated scores on fixed examples. | ML builders inspecting prediction CSVs; a local confidence and error workbench. | Correct metrics, a reproducible comparison, and a user completing their own analysis. CPU friendly; statistical clarity matters more than model size. |
| **2. Release Regression Map** | Does a higher average score conceal regressions on the same important examples? Compare two model versions with stable example IDs. | Small ML teams choosing between releases; a paired difference report. | Every claimed change traceable to paired rows, plus one real release decision informed. Cheap once predictions exist; mismatched data can invalidate the conclusion. |
| **3. Permission Boundary Lab** | Which tool policies reduce unauthorized actions while retaining useful task completion? Compare unrestricted, allowlisted, and confirmation-based policies in fake local tasks. | Agent builders testing tool integrations; a boundary-test harness and trace viewer. | Violation rate and task success reported together; an independently reproduced failure. CPU simulation first; simulated agents do not establish LLM behavior. |
| **4. Evidence-to-Claim Checker** | Which generated claims remain supported after relevant evidence is removed or changed? Use a small annotated document set and counterfactual evidence edits. | Researchers or knowledge-tool builders; claim-to-source inspection. | Agreement with manually checked labels and reduced review time on a real task. Retrieval and annotation can dominate effort; citations alone do not prove support. |
| **5. Judge Disagreement Audit** | Does an evaluator change judgments under answer order, paraphrase, or superficial formatting? Freeze tasks, labels, prompts, and transformations. | Evaluation maintainers choosing scoring methods; a disagreement dashboard. | Measured consistency, agreement with a labeled subset, and one scorer change justified. Start with deterministic fixtures; later model costs must be bounded. |
| **6. Memory Boundary Tester** | Can one simulated user's data affect another user's answer or outlive a deletion request? Compare isolated and deliberately flawed stores with planted fake facts. | Builders of assistants with memory; a local boundary test suite. | Recovery and isolation failures found on held-out cases, with legitimate recall preserved. Cheap synthetic tests; not a guarantee about all privacy threats. |
| **7. Dataset Leakage Detective** | How much does duplicate or near-duplicate leakage inflate a result? Compare naive splits with grouped splits and controlled injected duplicates. | Students and small research teams; a split audit report. | Known injected leaks detected, false alarms measured, and a corrected evaluation. CPU friendly; similarity is evidence to inspect, not automatic proof of leakage. |
| **8. Human Handoff Simulator** | When does asking for help improve total task value after accounting for delay, cost, and imperfect human review? Compare always-answer, always-escalate, and uncertainty policies. | Teams planning human review; an operating-cost explorer. | Sensitivity analysis showing where the policy stops helping and a user finding a plausible operating point. Cheap simulation; assumed human performance must stay visible. |
| **9. Counterfactual Robustness Gallery** | Which small task-preserving input changes expose inconsistent decisions? Define valid transformations before testing and compare error patterns. | Domain specialists reviewing model weaknesses; a browsable failure gallery. | Human confirmation that changes preserve the target, paired errors, and a reproduced regression. Low compute for small models; transformations can silently change the answer. |
| **10. Mechanism-to-Behavior Notebook** | Does an identified internal feature causally affect one narrow behavior? Replicate a small intervention and include matched controls. | Interpretability learners and researchers; an interactive experiment explanation. | Reproduced intervention effect and a clear account of alternative explanations. Highest prerequisite and compute burden here; begin with available small examples. |

Interpretability tools can support the tenth direction, but an attractive graph is not an explanation by itself. Anthropic's circuit-tracing release is an example of existing tooling to study before designing an extension. [Circuit-tracing tools](https://www.anthropic.com/research/open-source-circuit-tracing).

## 10. Product validation without pretending demand exists

Start with a narrow workflow: “I have a file of labeled model predictions and need to understand which outputs I can trust.” Ask people how they solve it now, what decision they made last time, and where the process failed. Avoid asking whether your idea sounds interesting; compliments are weak evidence.

Aim for three to five short conversations during the first month. These are targets subject to people's availability. The journal includes an interview guide and invitation drafts. Send invitations yourself to people or communities where the question is relevant, and follow their posting rules. Record quotes only with permission; summarize privately when the details are sensitive.

A useful first test is whether a person can import an allowed example, interpret the resulting tradeoff, and explain a decision without your coaching. Record completion, confusion, time, and requested changes. A second voluntary use on a different task is stronger evidence than a first demo. A potential paid problem needs additional evidence about frequency, consequence, who owns the budget, and what alternative the user would otherwise choose.

Keep the product local initially. It does not need accounts, billing, a backend, a company registration, or a paid deployment to test the central workflow. If people need a feature, ask for the example that demonstrates the need. Implement the smallest change that resolves it and write down how you will know it helped.

If the conversations reveal little pain, change the audience or workflow before adding features. A research tool that helps a small group can still be an excellent portfolio project even if it never becomes a business.

## 11. Build relationships through useful work

The most natural first contact is a specific artifact: a reproducible issue, a careful replication, an annotated failure case, or a small improvement that respects the project's contribution process. Ask for one bounded form of feedback, such as whether your split design is defensible or whether a failure can be reproduced.

Inspect is an open-source evaluation framework with composable datasets, agents, tools, and scorers. Study its documented abstractions before proposing an integration; use its current contribution instructions before filing a pull request. A local report adapter or documentation correction can be a better first contribution than a new evaluation suite. [Inspect documentation](https://inspect.aisi.org.uk/).

ARENA provides a public curriculum for technical AI safety learning. Use an exercise that addresses a gap in your current project, then write down what you understood and what remains unclear. Check the relevant repository's contribution guidelines before submitting changes. Course completion and a contribution are different claims. [ARENA](https://www.arena.education/).

Each week, allocate one session to reading and responding thoughtfully to a relevant project. The goal is a useful exchange, not a contact count. Credit sources, respect maintainers' time, and make it easy to decline. The included templates are drafts; none of them has been sent.

## 12. A rhythm you can sustain

For a 90-minute session, spend about 10 minutes reviewing the question, 15 reading or planning, 45 implementing or running one experiment, 15 inspecting the result, and 5 recording the next action. With 60 minutes, narrow the implementation; with two hours, use the extra time to inspect errors or improve the explanation.

Keep one weekly checkpoint. Ask what you believed, what changed, what still cannot be inferred, and which task now has the highest value. Stop an experiment when the planned comparison is complete or the resource limit is reached. Do not keep tuning because the first result looks disappointing.

Your monthly scorecard should track: reproducible results, useful failure cases, unresolved methodological problems, product tasks completed by someone else, repeat use, and contributions reviewed. Stars and contribution streaks may be visible, but they do not substitute for those outcomes.

After 90 days, your portfolio should let another person follow a chain from question to evidence to tool to feedback. Your next direction should emerge from that chain: the limitation that matters most, the user who keeps returning, or the research question that survives careful criticism.

## Primary reading list

- [GitHub profile documentation](https://docs.github.com/en/account-and-profile/concepts/personal-profile): profile README and public presentation.
- [Guo et al., On Calibration of Modern Neural Networks](https://proceedings.mlr.press/v70/guo17a.html): calibration and temperature-scaling reference.
- [scikit-learn digits documentation](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_digits.html): a small dataset and its provenance.
- [Inspect](https://inspect.aisi.org.uk/): evaluation framework documentation.
- [ARENA](https://www.arena.education/): public technical safety curriculum and program information.
- [Anthropic circuit-tracing tools](https://www.anthropic.com/research/open-source-circuit-tracing): an optional later interpretability direction.

The schedule and product choices in this document are recommendations for your situation. They are not claims made by these sources, and the sources do not establish demand for SkySea.

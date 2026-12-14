# Supplied baseline — calibration and shift

**Status:** Example from an assistant-run experiment; not a record of the user's completed work.
**Authorship:** Initial note drafted with ChatGPT assistance. The measurements below were verified by running the supplied experiment; its eleven checks passed. The user has not yet recorded a personal rerun in this note.
**Source:** `../../uncertainty-lab/results/report.md` and its run metadata.

## Question

Can a temperature fitted on an independent synthetic calibration sample repair deliberate overconfidence, and does it repair a changed label-generating process?

## Observed in the supplied run

Across five seeds, in-distribution ECE fell from 0.1106 for deliberately overconfident scores to 0.0165 after temperature scaling. Accuracy stayed at 0.7836. On shifted test data, temperature-scaled accuracy was 0.6128 and ECE was 0.1636. Read the source report for standard deviations, definitions, and other metrics.

## Interpretation

The probability correction helped on the original generator. It did not change binary prediction classes or confidence ordering, and it did not remove the shift's effect. At a fixed answer coverage, all three methods retained the same ranked examples.

## Limit

The raw score is calibrated in the original population by construction. The task, overconfidence, and shift are synthetic. This does not establish real-model safety or prove that the same intervention helps a particular product.

## Your next step

Rerun the experiment, inspect a metric implementation, and create a dated note containing your own interpretation. Then predeclare a small PyTorch extension with separate training, validation, calibration, and test sets.

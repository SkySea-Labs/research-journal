# Start here: SkySea

**Your focus:** when should AI answer, abstain, or ask for help?

Your [SkySea profile](https://github.com/SkySea-Labs) is live. The three connected repositories are public and pinned: [Uncertainty Lab](https://github.com/SkySea-Labs/uncertainty-lab), [Decision Lab](https://github.com/SkySea-Labs/decision-lab), and [Research Journal](https://github.com/SkySea-Labs/research-journal). Start with one question and improve these pieces together.

## Today: 60–90 minutes

### 1. Try the product

Open the [live Decision Lab demo](https://skysea-labs.github.io/decision-lab/). Start with its synthetic example and inspect how changing the confidence threshold changes the fraction answered and the error rate among those answers. Read the product's [README](https://github.com/SkySea-Labs/decision-lab#readme) for its supported inputs and limitations.

### 2. Reproduce the research baseline

With Git and Python 3.10 or newer installed, run:

```bash
git clone https://github.com/SkySea-Labs/uncertainty-lab.git
cd uncertainty-lab
python3 run_experiment.py
python3 -m unittest discover -s tests -v
```

On Windows, use `python` if that is your installed command. The experiment uses only the Python standard library, no API key, and no GPU. Open `results/report.md` in your cloned repository and inspect the CSV measurements alongside it.

Answer three questions: what did calibration improve, what stayed unchanged, and what failed under distribution shift? Read the implementation of one metric so you can explain how the reported number was calculated.

### 3. Write your first journal note

From the `uncertainty-lab` directory, move back to its parent and clone your journal:

```bash
cd ..
git clone https://github.com/SkySea-Labs/research-journal.git
cd research-journal
```

Copy `templates/daily-note.md` to `notes/day-01-calibration.md`. Add the actual date, the command you ran, your observations, a limitation, and one next experiment. Aim for a clear 150-word interpretation. The supplied baseline note is explicitly labeled as an assistant-run example; your new note records your own work.

After reviewing your note, commit and upload it:

```bash
git add notes/day-01-calibration.md
git commit -m "docs: record calibration findings and next experiment"
git push
```

Use your normal GitHub authentication if Git asks you to sign in.

## Follow the learning plan

- Read the [complete SkySea blueprint](https://github.com/SkySea-Labs/research-journal/blob/main/roadmap/SKYSEA_BLUEPRINT.md) for the 90-day direction.
- Use the [first 30 daily mini-projects](https://github.com/SkySea-Labs/research-journal/blob/main/roadmap/first_30_days.csv) as a movable task list. Each row has one artifact and an acceptance check; it does not require a separate repository.
- Keep one active question. Your next research step is a small trained PyTorch model with separate training, validation, calibration, and final-test data.

## Work on the product locally

Clone the product into a separate directory when you are ready to change it:

```bash
git clone https://github.com/SkySea-Labs/decision-lab.git
cd decision-lab
```

Open `index.html` in your browser. Keep its CSS and JavaScript files together; no installation or server is needed for the local interface. If Node.js is installed, run its unit checks with:

```bash
node --test test.js
```

## What your daily update should contain

A meaningful code or documentation change, a reproducible result when relevant, a clear limitation, and your own interpretation are enough. Keep the journal connected to the product and study, and give each commit a descriptive message.

The starter was drafted with ChatGPT assistance. Rerun and inspect it before describing the work as evidence of your skills. The measured results concern the supplied experiment; real-system safety and product demand remain questions to investigate.

Hardware and budget are still open questions. Keep the initial work on CPU with no paid tools; choose spending only when a specific later experiment requires it.

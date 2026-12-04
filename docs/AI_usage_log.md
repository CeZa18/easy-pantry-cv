# AI Usage Log — Easy Pantry

**Project:** Easy Pantry  
**Course:** ITAI 1378 — Computer Vision and Artificial Intelligence  
**Student:** Cesar Zaldivar

## Purpose

This log documents how generative AI tools were used during the
development of Easy Pantry.

AI assistance was used primarily for troubleshooting, code review,
experimental organization, interpretation of results, documentation,
and presentation preparation.

All model training, dataset review, experiment execution, evaluation,
visual inspection, and final implementation decisions were performed
or verified by the project author. Experimental results reported in
the project came from actual notebook executions and saved artifacts.

---

## Entry 1 — Dataset Annotation Troubleshooting

**Tool:** Microsoft Copilot

**Purpose:** Investigate warnings and unexpected behavior during the
first custom YOLO11 fine-tuning experiment.

**AI assistance:** Helped interpret YOLO training messages and identify
mixed or malformed annotation rows as a likely source of rejected
training samples.

**What I kept or changed:** I used the diagnosis as a starting point,
then manually reviewed the dataset and corrected problematic
annotations before creating the revised Easy Pantry V1.05 dataset.

**What I learned:** Dataset quality directly affects which samples can
be used during training. Model performance cannot be evaluated fairly
when the input annotations are structurally inconsistent.

---

## Entry 2 — Dataset Audit Development

**Tool:** Microsoft Copilot

**Purpose:** Create a repeatable way to verify the corrected Easy
Pantry annotations before continuing model experiments.

**AI assistance:** Helped develop Python checks for YOLO annotation
structure, including class IDs, annotation row length, normalized
coordinates, and invalid values.

**What I kept or changed:** I incorporated the checks into the notebook
and ran the audit against Easy Pantry V1.05. I reviewed the reported
results before continuing experimentation.

**What I learned:** Dataset validation should be treated as part of the
experimental workflow rather than as a one-time preprocessing step.

---

## Entry 3 — Experiment Configuration and Reproducibility

**Tool:** Microsoft Copilot

**Purpose:** Make the YOLO11 experiments easier to reproduce and
compare.

**AI assistance:** Helped organize experiment settings into structured
configuration dictionaries such as `EXP01_CONFIG`, `EXP02_CONFIG`,
`EXP03_CONFIG`, and `EXP04_CONFIG`.

**What I kept or changed:** I used the configuration approach but
selected and executed the actual experiment settings in Google Colab.
I preserved model, dataset, input resolution, batch size, patience,
random seed, device, and run-name information for each experiment.

**What I learned:** Explicit experiment configuration makes it easier
to identify which variable changed between runs and reduces accidental
configuration drift.

---

## Entry 4 — Reusable Experiment Function

**Tool:** Microsoft Copilot

**Purpose:** Reduce repeated training code and make controlled
experiments easier to execute.

**AI assistance:** Helped develop a reusable `run_experiment()`
function that accepted an experiment configuration and launched the
corresponding YOLO training run.

**What I kept or changed:** I tested the function in the notebook and
used the configuration-driven approach for later experiments. I
reviewed the generated settings before each training run.

**What I learned:** Reusable functions improve reproducibility, but
the experiment design still depends on intentionally controlling which
variables change between runs.

---

## Entry 5 — Model and Resolution Experiment Analysis

**Tool:** Microsoft Copilot

**Purpose:** Compare the results of the main Easy Pantry experiments
without assuming that a larger input size or larger model would perform
better.

**AI assistance:** Helped organize comparisons among the corrected
YOLO11n baseline, the higher-resolution experiment, and the larger
YOLO11s experiment.

**What I kept or changed:** I used the comparisons to support my own
model-selection decision. EXP-002 was retained as the final development
model based on the observed validation results and compute trade-offs.

**What I learned:** Increasing resolution or model capacity does not
automatically improve generalization. Model selection should be based
on measured performance rather than model size alone.

---

## Entry 6 — Held-Out Test Evaluation Planning

**Tool:** Microsoft Copilot

**Purpose:** Preserve a clear separation between development decisions
and final model evaluation.

**AI assistance:** Helped organize the workflow so validation results
were used for experiment comparison and the held-out test split was
reserved for final evaluation.

**What I kept or changed:** After selecting EXP-002, I froze the model
configuration and weights before running the held-out test evaluation.
I did not use the test results for additional model tuning.

**What I learned:** Validation and test data have different roles.
Using the test set to continue model selection would weaken the
credibility of the reported final performance.

---

## Entry 7 — Inventory Counting Application

**Tool:** Microsoft Copilot

**Purpose:** Extend raw object detections into a simple Easy Pantry
application output.

**AI assistance:** Helped design reusable Python functions such as
`build_inventory()` and `print_inventory_summary()` to convert accepted
YOLO detections into counts for the supported pantry classes.

**What I kept or changed:** I ran the functions against the frozen
detector output and verified that the inventory layer reported the
detections produced by YOLO rather than performing a second
classification step.

**What I learned:** Application logic and model inference are separate
components. A correct counting layer can still report an incorrect
inventory if the upstream detector produces false positives or misses
objects.

---

## Entry 8 — Gemini Multimodal Integration

**Tool:** Microsoft Copilot and Google Gemini API

**Purpose:** Add a vision-language interpretation layer to Easy Pantry
Version 2.

**AI assistance:** Microsoft Copilot helped structure the detector
context, grounded prompt, expected JSON response, and validation logic.
Google Gemini was used as the actual vision-language model receiving
the pantry image and detector-generated context.

**What I kept or changed:** I explicitly constrained Gemini to preserve
YOLO-generated quantities rather than independently replacing the
detector counts. I also added programmatic validation comparing the
returned class counts and total with the detector-generated inventory.

**What I learned:** A vision-language model can add useful
interpretation to structured computer-vision output, but grounding the
response does not repair an upstream detector error. Component
responsibilities must remain clear.

---

## Entry 9 — Technical Troubleshooting

**Tool:** Microsoft Copilot

**Purpose:** Diagnose implementation problems encountered while
integrating the Gemini API and preparing the final proof of concept.

**AI assistance:** Helped troubleshoot Google Cloud API-key
permissions, Gemini SDK dependency conflicts, runtime restoration, and
missing notebook-state variables and functions.

**What I kept or changed:** I executed the diagnostic steps myself,
reviewed the outputs, and applied only the changes that resolved the
observed problem. Temporary troubleshooting cells were later removed
from the cleaned final notebook when they no longer supported the
project narrative.

**What I learned:** Debugging is more effective when problems are
isolated by component. API authentication, package dependencies,
notebook state, detector inference, and application logic can fail
independently and should not be treated as the same problem.

---

## Entry 10 — Final Documentation and Presentation

**Tool:** Microsoft Copilot

**Purpose:** Review and organize the final project deliverables.

**AI assistance:** Helped review notebook structure, identify redundant
or stale cells, revise the README from Blueprint language to final
Build documentation, organize the GitHub repository, draft presentation
speaker notes, and prepare the proof-of-concept demonstration script.

**What I kept or changed:** I reviewed the recommendations, selected
the changes that accurately represented my project, edited the final
materials, recorded the presentation, and organized the final
repository artifacts.

**What I learned:** Technical work is not complete until the evidence
is organized clearly enough for another person to understand the
problem, method, results, limitations, and decisions.

---

## Summary

Generative AI was used as a development and learning assistant
throughout Easy Pantry, not as a substitute for executing or evaluating
the computer-vision experiments.

The most useful AI contributions were:

- systematic troubleshooting,
- code organization,
- experiment documentation,
- comparison of observed results,
- review of experimental methodology,
- and final technical communication.

The final project decisions remained grounded in actual notebook
executions, dataset audits, model outputs, quantitative metrics, and
manual review of prediction behavior.
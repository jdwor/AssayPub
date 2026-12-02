---
short: Editing climate emulators' weights
title: Language-model agents map and edit the weights of climate emulators
authors:
- Dmitrii Pantiukhin
- Ivan Kuznetsov
- Kacper Nowak
- Boris Shapkin
- Nikolay Koldunov
org: Alfred Wegener Institute, Helmholtz Centre for Polar and Marine Research
date: 2026-11-30
type: paper
url: https://arxiv.org/abs/2611.41428
links:
- kind: material
  label: Analysis code, the predictions fixed in advance, scoring scripts and results
  url: https://github.com/CliDyn/emulator-weight-atlas
license: CC BY 4.0
beat: physical-world
edition: '005'
well: E5
tier: notice
drafted_by: Claude Fable 5.2
importance: Notable
novelty: New capability
evidence: Solid
evidence_type: Perturbation experiments on published checkpoints of nine emulator families, with random-change controls,
  criteria set before the runs, and multi-year simulations scored against reanalysis
independence: Independent
checked:
- Abstract, results and discussion read in full, with the methods on models, weight groups, controls, the year-long
  test, forecast edits, workflow, statistics, and data and code availability
- Methods sections 4.12 to 4.14 read in part; the Supplementary Information was not read
- The repository was not examined
- Quotations checked against the source
- No errors found
coi: The study used Claude Opus 5.5 to supervise the other agents and Claude Fable 5.2, the model that drafted this
  assessment, to make predictions and review results, and Anthropic makes both models. Google gave the authors free access
  to its Gemini models.
found_via: Returned by the arXiv monitor (physical-world lens), with a relevance score of zero.
standfirst: A group at the Alfred Wegener Institute directed language-model agents to perturb the weights of released
  weather and climate emulators and test targeted edits without retraining. Three edits reduced an instability or
  a temperature bias. No edit improved 10-day forecast skill by the margin set in advance, and simple corrections
  to the output did as well or better.
read: full
---

Machine-learning emulators of the atmosphere and ocean are released as fixed sets of weights, and some drift, develop biases or fail in long runs. The authors asked whether those weights can be measured and adjusted directly. The work was carried out by language-model agents under their direction. The methods state: "We set the research questions, proposed most of the hypotheses and candidate weight edits and specified which layers or weight groups to examine." Claude Opus 5.5 supervised the other agents, ran the simulations and analyzed results, and models from OpenAI and Google searched the literature, reviewed results and drafted the manuscript. For each test with criteria set in advance, "different agents fixed the predictions and scored the results."

In 21 components of nine model families the agents scaled each group of weights by 0.9 and measured the change after one forecast step. Where a random change of the same size was run for comparison, scaling had the larger effect in 9 of 20 components, about the same in 6 and a smaller one in 5. For the ACE2-ERA5 atmosphere model the authors wrote down 41 predictions from the map before running each edit for a year, and 12 came true. They conclude: "The atlas is therefore a guide to what an edit does in its first day, but a year later the climate mostly no longer shows which weights were changed."

Three targeted edits reduced an error. In the 1.4° stochastic version of NeuralGCM, runs broke down after about four months. Halving six columns of weights that update winds at the top of the model, together with a pressure correction supplied by the developers, kept seven runs going for 5 to 11 years, while three random changes of the same size to the same columns all became unstable within 110 days. In one of six runs with the edit a persistently cold polar vortex developed, and by its tenth year the lower stratosphere was about 11 K colder on global average than in the reanalysis. In DLESyM v1.0, whose Arctic surface air was 5.8 to 7.1 K too warm, re-estimating 12 weight tensors in the ocean network cut global near-surface temperature error by 35 to 38% across five multi-year runs, all inside the model's training period. Each edited run still failed between 9 and 26 of 80 climate checks, and some regional errors grew. In Pangu-Weather, changing 6,144 output weights reduced the mean cold bias after 60 days from 2.09 to 0.78 K on dates within the training years.

For Pangu-Weather outside the training years, adding a constant to the forecast temperature after every step, with the weights untouched, "reduced drift as much as or more than the weight edit". In seven weather models, among them Aurora, GraphCast and AIFS, no edit met the rule set in advance for 10-day forecasts, a 1% reduction in mean error with no field more than 0.5% worse. The best edits managed 0.79% and 0.44%, while nudging the unedited forecasts toward their starting state gave 4.15% and 2.70%. In two other models a random edit did about as well as the designed one. The discussion says: "The tests did not establish that any edit restored a missing physical process."

The abstract describes the edits as "targeted fixes for specific errors, not general model improvements". Analysis code, the prediction files and the scoring scripts are public, and other groups among the co-authors repeated the NeuralGCM and DLESyM edits. The main text does not say how often the agents' analyses had to be corrected.

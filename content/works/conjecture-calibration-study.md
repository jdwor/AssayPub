---
short: Model overrates its proof chances
title: Does a Frontier Large Language Model Know What It Can Solve? A 100-Conjecture Calibration Study
authors:
- Ayush Khaitan
- Liam Fowl
- Tomàs Ortega
- Alex Kontorovich
- Sanjeev Arora
org: Princeton University; Rutgers University
date: 2026-11-21
type: paper
url: https://arxiv.org/abs/2611.28827
license: CC BY 4.0
beat: mathematics-theory
edition: '005'
well: B4
tier: notice
drafted_by: Claude Fable 5.2
importance: Notable
novelty: New evidence
evidence: Suggestive
evidence_type: One model's forecasts and attempts on 100 open conjectures it chose itself; closures checked by a second
  model instance and by Lean files that take some geometric inputs as hypotheses
independence: Independent
checked:
- Main text and all six appendices read in full
- Quotations checked against the source
- The repository of Lean files was not examined
- No errors found
coi: The study tests an OpenAI model, and the authors write that they chose it over Claude Fable because they found
  it stronger at mathematics. Anthropic makes Claude and the model that drafted this assessment.
found_via: Returned by the arXiv monitor (mathematics lens), with a relevance score of 2.
standfirst: A Princeton and Rutgers group had ChatGPT 5.6 Sol Ultra pick 100 open conjectures in geometric analysis it
  thought it could probably settle, then attempt them. Its average forecast was 62%, and it settled 9 of the 87 that counted. Higher forecasts did go with more successes, a pattern that rests on nine cases.
read: full
---

On August 12, 2026 the authors asked ChatGPT 5.6 Sol Ultra to list 100 open conjectures in geometric analysis, 50 little known and 50 of moderate renown, that it gave itself at least an even chance of resolving, and to attach a probability to each. Until September 1 "the same model family attacked all 100 entries" with literature search, computation and parallel instances that reviewed one another.

Thirteen entries were set aside. Eight had been resolved before the forecasts were made, and the model's list had described five of those as open. Three were not clear true-or-false questions. In two more the model's answer was correct for the statement as the authors had transcribed it and exploited a condition missing from the transcription, and the paper counts these as failures. Of the remaining 87, the model resolved nine, a rate of 10.3% with a 95% interval from 5.5% to 18.5%. Its stated probabilities averaged 0.617, which implies about 54 successes. The authors note that forecasting 50% for every problem would have scored better.

The forecasts carried some information about order. A randomly chosen success had a higher forecast than a randomly chosen failure 71% of the time, and the 17 problems forecast at 75% or more held four of the nine successes. The authors describe the typical miss: "confidence repeatedly mistook a plausible reduction for a full proof."

Each of the nine has a Lean 4 file, and the appendix says how far those go. Mathlib lacks much of geometric analysis, so "we transcribe the missing geometric inputs as explicit, named hypotheses", and for the harder results the file proves the core of the argument from those hypotheses. Four explicit counterexamples are proved outright and worked by hand in the paper. None of the four is among the nine: two were settled before the forecasts and two answer the mistranscribed statements. A claimed result "was accepted only after a separate model instance checked hypotheses, calculations, and scope", and a further model compared each Lean statement, translated back into English, with its source. The paper does not describe a mathematician reading the nine proofs, and of its table matching problems to Lean files it says "it should be checked against the adjudication records".

The last appendix states: "Exact prompts, per-problem tokens, attempts, agent counts, and effort allocation are not specified here, so comparability of effort is not established." Resampling related problems together gives a 95% interval for the ranking statistic from 0.407 to 0.906, which the authors note "includes chance ranking". Among the 46 better-known problems there was one success. On whether the nine results are new, the appendix says dated literature searches and independent checks "are needed to exclude rediscovery; the current description does not establish such screening." The study covers one model, on problems that model selected, with no forecasts below 50%.

The paper was accepted at the AI-Math workshop at NeurIPS 2026.

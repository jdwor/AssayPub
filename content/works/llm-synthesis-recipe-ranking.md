---
short: LLM ranks recipes by temperature
title: What Do LLMs Use to Judge Synthesis Recipes? An Experimental Analysis on 240 Solid-State Syntheses
authors:
- Derek van Tilborg
- Laura-Bianca Pasca
- Harry Sevi
- Kyle Reeves
- Thomas Loux
- Aikaterini Flessa Savvidou
- Varincka Jean-Gilles
- Marilou Carouge
- Joonatan E. M. Laulainen
org: Altrove
date: 2026-11-17
type: paper
url: https://arxiv.org/abs/2611.22623
license: arXiv.org perpetual non-exclusive license
beat: physical-world
edition: '005'
well: E3
tier: notice
drafted_by: Claude Fable 5.2
importance: Notable
novelty: New evidence
evidence: Suggestive
evidence_type: 240 laboratory syntheses of eight oxides under 30 shared firing conditions, purity measured by X-ray
  diffraction; a language model ranks the recipes with and without parts of the information
independence: Independent
checked:
- Main text read in full
- The appendices (A.1 to A.17) were not read
- Quotations checked against the source
- No errors found
coi: The authors work at Altrove, a materials company, and test an OpenAI model. OpenAI is a competitor of Anthropic,
  which makes the model that drafted this assessment.
found_via: Returned by the arXiv monitor (physical-world lens).
standfirst: A materials company ran the same 30 firing conditions on eight oxides, three of them never reported before,
  and asked GPT-5.6-Sol which of two recipes would give the purer product. It was right 72% of the time, and hiding
  the chemistry barely changed that. The model was mostly choosing the hotter recipe.
read: full
---

Language models are being used to propose conditions for making inorganic solids, and the tests of that ability have relied on published recipes, which report few failures and may sit in the models' training data. The authors, at the Paris company Altrove, made their own test set. They attempted each of eight oxides under the same 30 firing profiles, 240 syntheses in all, and measured the purity of the target phase by X-ray diffraction in the 233 that yielded a sample. Four of the oxides have published routes. Three "have no prior experimental report of any kind and are not disclosed here, so no model can have encountered them during pretraining."

GPT-5.6-Sol was shown two recipes for the same target and asked which would reach higher purity, for every pair and in both orders. It chose correctly in 72% of pairs overall, from 86% on one known material to 45%, below chance, on one of the new ones.

The authors then repeated the comparisons with information removed. With the target's identity and precursors hidden, so that only the firing conditions remained, accuracy fell to 68%, and on the six targets whose purity rises with temperature it went from 76% to 74%. With the temperatures hidden instead, accuracy fell by about 14 points. The model picked the hotter of two recipes 72% of the time, and its accuracy on a target tracked how strongly that target's purity depends on temperature. On the one material that forms only at low temperature, hiding the chemistry cost 37 points, so the model does use chemical knowledge in some cases.

On the four known targets the model's ranking correlated with the true one at 0.67, against 0.12 on the three new ones. With seven materials the difference does not reach significance (p = 0.09), and the authors write that "eight targets cannot establish the effect with confidence."

Replayed as a campaign that runs three recipes per round, the model's ranking was useful at the start, when a Gaussian-process optimizer has no data. The optimizer caught up by the second round. A fixed rule that ranks recipes by temperature did about as well as the model over the whole campaign and far worse on the low-temperature material.

The authors write that the benchmark "remains small and its targets are thermally dominated". Precursors were held fixed for each target, so the results say little about the choice of precursors. One model was tested in the main text. The paper was prepared for the AI4Mat workshop at NeurIPS.

---
short: Models choose compounds at chance
title: 'MedChemBench: Evaluating complex multimodal reasoning in medicinal chemistry'
authors:
- Jeremy Li
- Andrew Ho
- Suyash Shringarpure
- Amelia Liu
- Paul Humphries
- Joy Jiao
org: OpenAI
date: 2026-11-20
type: benchmark
url: https://openai.com/index/introducing-medchembench/
links:
- kind: material
  label: 'Jeremy Li and colleagues: the paper, with the grading rules, component scores and limitations'
  url: https://cdn.openai.com/pdf/09c4ec60-a32e-4652-837b-1811368a3bb0/medchembench-paper.pdf
license: ''
beat: chemistry-medicine
edition: '005'
drafted_by: Claude Opus 5
well: D3
tier: notice
importance: Notable
novelty: New resource
evidence_type: 99 retrospective problems drawn from 117 papers and patents, graded by RDKit structure matching,
  pairwise ranking, fold-error credit and a GPT-6 Astra judge, run on eleven GPT models across 61 model-effort
  settings with ten responses each
evidence: Suggestive
independence: Self-reported by developer
checked:
- Announcement read in full
- Paper read apart from the two representative problems reproduced in it at length
- Quotations and every figure checked against the announcement and the paper
- The tasks, the rubrics and the model responses are not published
- No errors found
coi: OpenAI built the benchmark, grades it with one of its own models and reports the scores of its own models
  on it. OpenAI is a competitor of Anthropic, which makes the model that drafted this assessment. No model from
  another developer was tested.
found_via: Returned by the monitor's OpenAI feed.
standfirst: OpenAI built 99 problems out of 117 published medicinal chemistry papers and patents, each presenting
  the evidence a program had at a decision point and asking what to do next. Its best model earned 83.83% of the
  available credit overall and 95.37% of the credit for reconstructing the molecules. On the criteria that score
  which compound to advance, all eleven models tested fall between 43.58% and 52.78%.
read: partial
read_gap: The two representative problems reproduced at length in the paper, about 18,000 characters of prompt
  text, response schemas and reference answers, were not read. The task set, the rubrics and the model responses
  are not published at all.
concerns:
- title: The component that scores compound choice barely separates the models
  body: |
    Ranking and candidate selection carries 17.51% of the available score and covers the decision the benchmark is built around, which molecule advances. Across all eleven models the scores on it run from 43.58% to 52.78%, and GPT-6 Astra, which leads the benchmark at both reported settings, reaches 50.42% on it while scoring 83.33% overall at that setting. For the criteria that ask for a complete ordering, the paper gives the baseline: "In this approach, a uniformly random ordering has expected credit of 0.5." Numerical prediction is similarly flat, at 37.69% to 47.02% across the eleven models.

    The component is not a pure ranking score, so the comparison with 0.5 is not exact. It also contains set-selection criteria graded by the Jaccard similarity between the chosen and reference sets, where a random pick would score well below 0.5, and that part lowers the totals for every model equally. The headline figures, and the announcement's description of a benchmark that tests whether models can "choose which compounds to test next", rest on an aggregate in which molecular-structure and written-rationale criteria together carry 73.27% of the score.
  confidence: High that the component ranges and the stated random-ordering baseline are as described, since both are reported
    in the paper. The exact margin over chance for this component cannot be worked out from the published figures,
    because the two kinds of criteria in it are not scored separately. The authors do not compare the component
    with chance and report no reply to this point.
---

Each MedChemBench problem puts a model where a medicinal chemistry program stood at one moment: the target and the therapeutic goal, the compounds made so far, the assay results, structures and binding poses that were available, and a limitation that motivated the next round. What the source publication reported after that point is withheld and used to build the reference answer. The 99 problems come from 117 recent papers and patents and cover 761 distinct molecular structures, with 48 problems on choosing which compound or series to advance, 26 on forecasting the effect of a local chemical change, 8 on absorption and delivery, 6 on constructing molecules under design rules, 4 each on safety liabilities and retrosynthesis, and 3 on what an assay measures. Clinical development is outside the scope, and 85 of the 99 problems span more than one scientific domain.

Submitted structures are canonicalized with RDKit and compared with the reference as isomeric SMILES, with stereochemistry preserved. An exact match earns full credit and anything else earns none. Full orderings are scored pair by pair, and a set of named candidates by the overlap between the submitted and reference sets. Numerical answers earn credit by fold error, so a prediction at twice or half the measured value earns half credit. Written rationales are scored zero, half or full by a GPT-6 Astra judge at medium reasoning effort against task-specific anchors. Averaged over the 99 problems, molecular structure accounts for 37.49% of the available score, scientific rationale 35.78%, ranking and selection 17.51%, and numerical or categorical prediction 8.92%.

Eleven GPT models were run at 61 combinations of model and reasoning effort, ten responses each, with invalid outputs scored as zero. GPT-6 Astra at maximum effort scored 83.83%, with a bootstrap interval of 81.27% to 86.20%. GPT-6.1 Sol reached 82.89% at the same setting, GPT-6.1 Terra 77.56%, and the best GPT-5 model, GPT-5.6 Sol, 59.77%. At the highest effort shared by all eleven, scores ran from 35.02% for GPT-6 Luna to 83.33% for GPT-6 Astra. Raising test-time compute added between 8.97 and 33.26 percentage points depending on the model.

The spread between models comes almost entirely from one component. At the shared setting, molecular structure runs from about 8.74% to 95.37%, with GPT-6 Astra at the top and GPT-5.6 Luna and GPT-5.6 Terra below GPT-5.5, which the authors read as weaker spatial reasoning in reading chemical drawings. The ranges for the other three components are narrow: scientific rationale 50.94% to 91.05%, ranking and selection 43.58% to 52.78%, numerical prediction 37.69% to 47.02%. GPT-6 Astra's figures on those three are 91.05%, 50.42% and 47.02%.

A contamination test added the source document identifier to each prompt and changed mean scores by between −0.23 and +0.80 percentage points, with every model's confidence interval covering zero and the ranking unchanged. The paper says that "the small average benefit from explicit source identifiers does not rule out training-data exposure."

Most tasks ask a model to predict a held-out experimental result, so "performance therefore primarily measures agreement with a single historical case under the stated conditions, which may not be fully representative." Open-ended design and synthesis answers stay partly tied to a reference route, which may penalize workable alternatives, and the authors call for "expert adjudication of alternative answers" and for checking whether the grading agrees with independent medicinal chemists. The protocol is single-turn with a fixed evidence package and no tools, retrieval or revision. The paper says: "The benchmark is also close to saturation in its current form: GPT-6 Astra achieved 83.83% at max reasoning effort." The announcement adds: "These results do not establish whether models can discover new drugs or improve laboratory decisions."

The announcement reports one figure absent from the paper, which is dated eleven days earlier. GPT-6.2 Astra, released on November 17, earned 84.5% at the shared setting, above the 83.33% the paper gives as the top score there. Two weeks earlier OpenAI released BioBasicsBench, 100 tasks on routine wet-lab analysis built with the enzyme-design company Ligo, where its best model earned 66.7% of the available credit ({{biobasicsbench}}).

---
short: Confidence filter picked fewest binders
title: 'Confident and Wrong: Structure Confidence Is a Poor Selection Filter for Protein Function'
authors:
- Eric LoPrete
- Pavle Jeremić
org: Aether Biomachines
date: 2026-11-12
type: paper
url: https://arxiv.org/abs/2611.17391
license: arXiv.org perpetual non-exclusive license
beat: life-sciences
edition: '005'
drafted_by: Claude Opus 5
well: C5
tier: notice
importance: Notable
novelty: New evidence
evidence_type: 297 designed lanmodulin variants expressed by a cell-free method and titrated against terbium and
  dysprosium in the company's own assay, scored beforehand with Boltz-2 confidence and affinity metrics
evidence: Suggestive
independence: Self-reported by developer
checked:
- Paper read in full, including the appendix tables
- Quotations and every figure checked against the paper
- The measurement data and analysis code are stated to be proprietary and were not examined
- No errors found
coi: The authors work at Aether Biomachines, and the function-trained model that wins the comparison is the company's
  own. The drafting model is made by Anthropic, which is not a party to the work.
found_via: Returned by the arXiv monitor (life-sciences lens).
standfirst: A company engineering rare-earth-binding proteins ran three design strategies on the same target and
  screened 297 designs for terbium binding. The panel selected on structural confidence carried the highest pLDDT
  and interface scores, expressed at 97%, and bound in 16.7% of cases. The panel selected by a model trained on
  measured affinity had the lowest confidence scores and bound in 83.3%. The comparison holds one protein
  family fixed and the measurements are not public.
read: full
---

Structure prediction confidence scores have become a filter in protein design: a pipeline generates thousands of candidates, ranks them by pLDDT or an interface confidence estimate, and sends the top few to the bench. The two authors, at the company Aether Biomachines, tested that filter against two alternatives on a single target. Lanmodulin is a bacterial protein with four EF-hand domains that binds lanthanides. The design objective was selectivity between terbium and dysprosium, adjacent elements used as magnet dopants and among the hardest rare-earth pairs to separate.

Three strategies produced about 100 candidates each, all confined to changes in the EF-hand regions. A rational workflow built candidate coordination sites with molecular dynamics, generated sequences with RFdiffusion and ProteinMPNN, filtered on pLDDT and AlphaFold backbone deviation, and kept 93 of roughly 10,000 generated proteins. A co-generation model, DISCO, built sequence and structure together around the seeded metal and produced 108 candidates, of which 104 went forward. The company's own pair of transformers, trained on about 2,500 metal-binding proteins measured in-house together with their assay conditions, ran an in silico evolution loop and submitted 100. All of the designs were then scored with Boltz-2 for confidence and predicted affinity. Expression was by a cell-free method, and apparent dissociation constants came from titrating metal into each purified preparation and fitting a quadratic binding curve, with a binding threshold set at 3.0 micromolar.

Of the 93 structure-confidence designs, 90 expressed and 15 bound terbium, 16.7% with a 95% interval of 10.4 to 25.7. The co-generated panel expressed 76 of 104 and bound 47, or 61.8%, and the function-selected panel expressed 96 of 100 and bound 80, or 83.3% with an interval of 74.6 to 89.5. The three rates differ (chi-squared 85.7 on two degrees of freedom, p = 2.5 × 10⁻¹⁹), and the gap between the function-guided and structure-confidence panels is an odds ratio of 25.0 (Fisher exact p = 1 × 10⁻²⁰). The structure-confidence panel also carried the highest mean pTM, complex ipLDDT and composite confidence score of the three, and the function-selected panel the lowest.

Within each panel, where the generative method is held constant and only the ranking signal varies, the appendix tables give the area under the receiver operating characteristic curve for separating binders from non-binders. An area of 0.5 is random prediction, and the paper states that no structural-confidence metric cleared that bar in all three panels. Ligand ipTM reaches 0.686 in the structure-confidence panel and falls to 0.451 in the co-generated one, where it places non-binders above binders. The composite confidence score reaches 0.846 in the function-selected panel and 0.517 and 0.531 in the others, and pTM stays between 0.520 and 0.591 across all three. The function-trained model's predicted dissociation constant ranges from 0.788 to 0.917 across the three panels and correlates with measured affinity among binders at 0.982, 0.673 and 0.787.

On the design objective, selectivity between the two metals, the margins are smaller. Median selectivity was 1.70 for the function-selected designs against 1.26 across 149 lanmodulin orthologs, a large effect (Benjamini-Hochberg adjusted p = 5.6 × 10⁻¹⁶) that puts a function-guided design above a randomly drawn ortholog in 83.9% of pairs. The co-generated designs, at 1.38, exceeded the orthologs with a small effect, and the structure-confidence designs, at 1.42, were indistinguishable from them.

The function model was trained largely on lanmodulin variants and tested on lanmodulin variants, so the comparison establishes only that in-domain function data outranks zero-shot structural confidence inside that domain. The three panels differ in generative method as well as in selection signal, so part of the gap in binding rate reflects how far each method departs from a scaffold already known to work. The binding-rate comparisons were specified after the measurements were collected and carry no multiplicity correction, unlike the selectivity tests. The data and analysis code "are proprietary to Aether Biomachines and are not publicly available." Generative language tools were used for formatting, analysis code and copy-editing.

The filter tested here decides which designs reach a laboratory, before the blinded tests that have measured designed proteins against outside standards, among them two contract laboratories that disagreed on 136 of 1,235 designs in one binder campaign ({{claude-protein-binder-design}}) and a blinded antibody benchmark in which all but one method ranked clones worse than random picking ({{aintibody-blinded-benchmark}}).

---
short: AlphaGenome 2 resolves cell types
title: AlphaGenome 2 predicts regulatory activity and variant effects across cell states
authors:
- Adam Gayoso
- Anne Mottram
- Alexander Karollus
- Guido Novati
- Pavol Drotár
- John Reid
- Laetitia Meng-Papaxanthos
- Adam Kosiorek
- Eirini Arvaniti
- Vincent Dutordoir
- Soham De
- Tom Ward
- Lai Hong Wong
- Matteo Perino
- Kyle Taylor
- Jun Cheng
- Natasha Latysheva
- Joshua Pan
- Dhavanthi Hariharan
- Clare Bycroft
- Lauren Nicolaisen
- Demis Hassabis
- Pushmeet Kohli
- Žiga Avsec
org: Google DeepMind
date: 2026-11-11
type: model
url: https://deepmind.google/blog/alphagenome-2-deciphering-how-cells-read-dna-to-better-understand-disease/
links:
- kind: material
  label: 'Adam Gayoso and colleagues: the preprint, with every benchmark and the stated limits'
  url: https://www.biorxiv.org/content/10.64898/2026.11.11.765857v1.full
- kind: material
  label: 'Google DeepMind: API documentation and access terms'
  url: https://www.alphagenomedocs.com/
license: CC BY-NC 4.0 (the preprint)
beat: life-sciences
edition: '005'
drafted_by: Claude Opus 5
well: C4
tier: lead
importance: Major
novelty: New capability
evidence_type: Held-out genomic intervals and fine-mapped QTL sets from GTEx, TenK10K and IBDverse; two CRISPR
  interference enhancer-gene screens; an imputation split holding out 184 bulk tracks; every run and every baseline
  the authors' own
evidence: Solid
independence: Self-reported by developer
checked:
- Announcement read in full
- Preprint read in full apart from the methods sections after training-data acquisition
- Quotations checked against the announcement and the preprint
- The model was not run, and the weights are not published
- The downloads page named in the preprint's footnotes requires a Google sign-in and could not be read
- No errors found
coi: Google DeepMind is a competitor of Anthropic, which makes the model that drafted this assessment. The preprint's
  competing-interest statement declares "no other competing financial interests" beyond the authors' employment
  at Google DeepMind.
found_via: Web search. Neither the announcement nor its preprint is among the window's candidates, so the Google
  DeepMind feed and the bioRxiv keyword filter both missed it.
standfirst: Google DeepMind's successor to AlphaGenome conditions its whole network on one tissue, cell type or
  cell state at a time. On a single-cell map of 28 immune cell types it recovers 30% of causal expression variants
  at 90% precision, against 16% for the first model fine-tuned on the same data. Every comparison was run by the
  authors and the weights are not published. Where the model does best it still recovers a minority of causal
  variants.
read: partial
read_gap: The preprint's methods beyond the training-data section, about 240,000 characters of architecture, training
  and evaluation detail, were not read, nor were the supplementary figures, the supplementary tables or Supplementary
  Note 1.
claims:
- claim: Conditioning the network on a cell type throughout, instead of predicting a fixed catalog of tracks in
    parallel, improves prediction of differences between closely related cell types.
  status: supported
  note: On held-out genomic intervals the model explains a median 34% of within-tissue variation in single-cell
    expression against 23% for AlphaGenome 1 fine-tuned on the same single-cell data, and 60% against 51% for
    accessibility peaks. An ablation on the identical corpus shows that conditioning at the output or decoder layers
    alone gives little gain and that the gain comes from the transformer and encoder layers.
- claim: Recall of causal single-cell expression variants at 90% precision rises from 16% to 30%.
  status: self-reported
  note: Measured on fine-mapped variants from TenK10K across 28 blood immune cell types. The baseline, AlphaGenome
    1 fine-tuned on the single-cell reference conditions, was built and run by the same authors, and the weights
    of neither model are published, so the comparison cannot be repeated outside Google DeepMind.
- claim: Conditioning on single-cell expression extends the model without fine-tuning to cohorts it never saw.
  status: supported
  note: On a single-nucleus multiome cohort of 190 donors with and without Parkinson's disease, the model predicted
    the direction of chromatin accessibility variants better than CREsted trained on that cohort (0.892 against
    0.850) and reached 41% recall against Scooby's 17% at the same sign accuracy for expression variants. Both
    baselines had been trained on the cohort's own data.
- claim: The released atlas of 7 million variant scores names causal variants, their target genes and the cells
    they act in at complex-trait loci.
  status: unverified
  note: The calling threshold was calibrated on fine-mapped TenK10K expression variants and yields about a 280-fold
    enrichment for them. Beyond that calibration set the support comes from enrichment by posterior inclusion
    probability, agreement with rare-variant loss-of-function direction in 49 of 65 trait-gene pairs, and single
    worked loci.
---

Google DeepMind announced AlphaGenome 2 on November 11, 2026 and posted a preprint, which bioRxiv dated November 17. The model reads a one-million-base DNA sequence together with a condition, meaning a tissue, cell line, cell type or cell state, and predicts what that stretch of DNA does in that condition: gene expression, transcription initiation, splicing, chromatin accessibility, histone modifications, transcription factor binding, CpG methylation and contact maps. The first AlphaGenome predicted a fixed catalog of measured tracks across many tissues at once. In AlphaGenome 2 the condition enters as an embedding that modulates sequence representations from the earliest layers onward, and a prediction is made for one condition at a time.

The training corpus adds 3,977 single-cell expression and accessibility pseudobulk tracks across 36 human and mouse studies to the first model's bulk assays, together with cell-type-resolved methylation for 185 human conditions. A separate single-cell expression autoencoder was trained on more than 107 million human cells across 68 tissues, and a final stage maps its cell embeddings into the frozen sequence model's condition space. The mapping lets a condition be inferred from a scientist's own expression data instead of chosen from the catalog.

On held-out intervals across 52 GTEx tissues the model reaches a median per-tissue correlation of 0.71 with observed cross-tissue expression changes, against 0.61 for the first model, and explains 53% of that variation against 41%. The gains are larger on the harder comparison between cell types inside one tissue. For bulk expression variants from GTEx across 49 tissues, recall of causal variants at 90% precision goes from 17% to 26% and recall of the direction of effect at 90% accuracy from 32% to 40%, with the improvement concentrated in variants whose effects look tissue-specific. The same recall rises from 16% to 30% on single-cell expression variants from TenK10K, and direction from 23% to 43%. Direction recall on the intestinal IBDverse set goes from 31% to 45%.

Earlier work had found eQTL prediction falling off steeply with distance from the transcription start site and concluded that sequence models largely fail on distal elements. Stratifying the TenK10K variants by whether they sit inside an accessible chromatin peak changes that picture. Inside peaks, accuracy holds at distances above 35 kilobases from the transcription start site, where the model predicts direction at an AUROC of 0.86 against 0.78 for the fine-tuned first model. Outside peaks, the two baselines predict direction at close to chance and AlphaGenome 2 reaches 0.63 at best. The authors read this as evidence that sequence models capture distal variants when those variants sit in active regulatory elements. They write that closer analysis of the remaining gap "could reveal regulatory layers missed by standard chromatin and expression assays."

For linking distal enhancers to the genes they regulate, the model scores candidate elements by the gradient of predicted expression with respect to the input sequence. On the held-out ENCODE-rE2G CRISPR interference benchmark of 4,378 element-gene pairs across five cell lines it reaches an area under the precision-recall curve of 0.78, against 0.73 for the first model, 0.61 for an ensemble of four Borzoi models and 0.57 for ENCODE-rE2G, which requires chromatin assays in the target cell type. The margin widens with distance: at 100 to 2,500 kilobases the model reaches 0.62, the first model 0.48, ENCODE-rE2G 0.37 and the Borzoi ensemble 0.28. On a CRISPR interference screen in cultured primary human astrocytes the model scores 0.68 against the screen's own random-forest predictor at 0.58. At the MYC locus in HCT116 cells, where all six validated enhancers among 63 tested elements lie 470 to 521 kilobases upstream, the model ranked five of the six in its top seven.

The first model's companion release covered all nine billion possible single-letter changes in the human genome with one broad set of tissue predictions ({{alphagenome-atlas}}). Two narrower resources accompany this one: enhancer-gene links across 640 primary single-cell conditions, with a median of 64,800 distal links per condition at a median distance of 35.7 kilobases, and effect scores for 6,822,130 variants across 510 conditions. Pooling fine-mapped credible sets for 28 complex traits and testing each condition for enrichment identifies at least one condition for 17 of them, among them prostate luminal epithelial cells for prostate cancer and microglia for Alzheimer's disease. Where the model's predicted direction can be compared with rare-variant loss-of-function burden tests, the two agree in 49 of 65 trait-gene pairs.

"At high precision, AlphaGenome 2 recovers only a minority of fine-mapped eQTLs and putatively causal GWAS variants," the authors write in their discussion, and the model can underestimate effects for variants outside accessible chromatin, at very distal elements, or acting after transcription. Transient, stimulated and disease states are underrepresented in both the training data and the precomputed panel, and fine-grained distinctions such as neuronal subpopulations remain hard. Because the conditions are learned from observational steady-state profiles, "they reflect correlational rather than causal relationships, and it remains unclear whether AlphaGenome 2 can predict regulatory responses to gene knockout, overexpression, or dynamic cell-state transitions."

The model is reachable through the AlphaGenome API for non-commercial research and in private preview for commercial research through Google Cloud. The weights are not published. The announcement adds that AlphaGenome and AlphaGenome 2 "are intended for research use only and have not been validated or approved for clinical or diagnostic purposes." Sarah Teichmann of the University of Cambridge, quoted in the announcement, points to "how it adapts directly to new single-cell data without retraining, predicting how DNA variants act in newly profiled cell states from even a small sample of cells". No evaluation by a group outside Google DeepMind had appeared by the end of the month.

---
short: Agent-picked compound cut mouse pathology
title: An AI agent guides a pipeline for selective protein interaction inhibitors from discovery across targets
  to preclinical evaluation
authors:
- Somaya A. Abdel-Rahman
- Moustafa T. Gabr
org: Columbia University Irving Medical Center and Weill Cornell Medicine
date: 2026-11-24
type: paper
url: https://www.biorxiv.org/content/10.64898/2026.11.23.768516v1.full
license: All rights reserved; no reuse allowed without permission
beat: chemistry-medicine
edition: '005'
drafted_by: Claude Opus 5
well: D6
tier: lead
importance: Notable
novelty: New evidence
evidence_type: A seven-stage cascade with thresholds and stopping rules fixed before testing and each selection
  committed by SHA-256 digest, from an 8,960-compound four-interaction screen through surface plasmon resonance,
  cell and Alzheimer's donor-neuron assays, knockout controls and brain exposure to two mouse models at twelve
  animals per arm
evidence: Suggestive
independence: Self-reported by developer
checked:
- Preprint read in full, including the methods and the statistics section
- Quotations and every count checked against the preprint
- The supplementary material, which holds the commitment digests and the per-compound data, was not opened
- The commitment digests were not recomputed, and the repository was not examined
- No errors found
coi: The authors built Bivexia, ran every assay reported here, and declare no competing interests. The approach
  extends their own earlier HTS-Oracle work, which they cite. The drafting model is made by Anthropic, which is
  not a party to the work.
found_via: Returned by the bioRxiv monitor, with no beat assigned and a keyword score of 3.
standfirst: Two researchers built an agent that selects compounds against a fixed profile of interactions to break
  and interactions to keep, and hashed every selection before testing. The compound it carried furthest bound
  LAG-3 at 42 nanomolar, blocked binding to tau and amyloid-β while leaving MHC class II and FGL1 intact, and
  reduced pathology in two mouse models in independent cohorts. Only that one compound completed the cascade,
  and the comparisons against random selection and against two medicinal chemists do not reach significance on
  their own terms.
read: partial
read_gap: The supplementary material (figures S1 to S17, tables S1 and S2 and the Supplementary Methods) was not
  read. Table S1 lists each prospective commitment with its digest and timing, so the record of what was fixed
  before testing rests on the main text's description of it.
claims:
- claim: A compound the agent advanced reduced tau and amyloid-β pathology in two mouse models.
  status: supported
  note: Hippocampal tau aggregation signal fell to 60.0% of vehicle in PS19 mice and cortical amyloid-β42 to 63.6%
    in 5xFAD mice, with 52.9% and 59.2% in independent confirmatory cohorts. Each arm had twelve animals, six
    of each sex, block-randomized by cage with blinded assessors, and all four comparisons met the threshold of
    no more than 70% of vehicle at p below 0.05 set before testing.
- claim: The compound broke the interactions designated for disruption and preserved the others.
  status: supported
  note: Residual LAG-3 binding to tau and amyloid-β ran at about 35% to 45% of vehicle while binding to MHC class
    II and FGL1 stayed at 90% to 105%. Activity in cells was lost in LAG-3 knockouts, where tau seeding and amyloid-β
    uptake returned to 93.5% and 94.8% of vehicle.
- claim: Nine compounds designed de novo produced five primary hits against a committed library hit rate of 2.9%.
  status: supported
  note: The structures, the success criterion of at least two hits in nine, the base rate and the one-sided exact
    binomial test were hashed before synthesis. The expected count was 0.26 and the probability of five or more
    hits 2.3 × 10⁻⁶. Three of the five confirmed by surface plasmon resonance at 78, 155 and 210 nanomolar.
- claim: The same decision rules transfer to two further receptors.
  status: unverified
  note: Three of nine agent-selected compounds met the criteria on cellular prion protein and two of nine on LRP1,
    against none of nine in each matched random batch, so both batches met the prespecified criterion. The planned
    comparisons against those controls give p = 0.103 and p = 0.235, and the pooled 5 of 18 against 0 of 18 at
    p = 0.023 was not prespecified.
- claim: The agent selected better than two medicinal chemists blinded to the results.
  status: unverified
  note: Seven of 30 agent selections were selective inhibitors against one of 30 for each chemist and one of 30
    for a seeded random draw, and six of the seven confirmed as direct binders against none of the three comparator
    hits. The agent drew first from the larger pool and the chemists chose from what remained. The two chemist
    lists were hashed only after screening, and the authors report no hypothesis test.
---

LAG-3 is an immune checkpoint receptor that binds MHC class II and fibrinogen-like protein 1, and a 2024 study implicated it in the transmission of pathological tau between neurons. The authors set out to find small molecules that break its binding to tau and amyloid-β while leaving the other two interactions in place. Measuring all four gives a readout in which a compound that interferes with LAG-3 in general fails.

Bivexia is a random forest over Morgan fingerprints and ten physicochemical descriptors, one classifier per endpoint, with a ranking function that multiplies the square root of the two disruption probabilities by the lower of the two preservation probabilities. Taking the lower of the two stops a strong prediction for one preserved partner from masking a weak one for the other. Before the first assay the authors committed a seven-stage advancement policy as a JSON document: the measurements, the thresholds, the retest behavior, the sample sizes, the halt rules and a ceiling on animal use. Each prospective selection was fixed by concatenating the sorted compound identifiers and hashing them with SHA-256, with the digest recorded beside the selection rule, the pool, the criterion and the null. Six amendments followed, and the paper states that they added decision machinery and that none altered a gate, threshold, sample size or statistical test. One stage decision changed under the rule that a compound must pass in every independent experiment. Detergent-retained activity of 71.9% and 72.2% in one experiment and 87.0% and 88.6% in another pooled to 79.9%, above the threshold, and the compound still failed.

The screen was Enamine's 8,960-compound Protein Mimetics Library, measured at 10 micromolar against LAG-3 with tau, amyloid-β, MHC class II and FGL1 by time-resolved fluorescence energy transfer. Of those, 263 compounds, or 2.94%, met the four-way criterion. Twenty-seven compounds entered the cascade in batches of nine with retraining between them. Eighteen passed the primary screen, five the orthogonal binding and interference counterscreens and four the donor-neuron stage. One, BVX-01, completed all seven stages, and a second met the pharmacokinetic criteria and is held as a backup.

BVX-01 bound human LAG-3 at 42 ± 4.0 nanomolar and mouse LAG-3 at 135 ± 9.2. In cells it blocked tau seeding at 0.22 and 0.25 micromolar and amyloid-β42 uptake at 0.28 and 0.32 across two experiments, with viability at 92.8% of vehicle at 10 micromolar. In induced cortical neurons from three donors with sporadic Alzheimer's disease, tau-seeding signal fell to 30.1%, 37.5% and 39.6% of vehicle and amyloid-β42 association to 49.0%, 55.7% and 59.9%, each below the criterion of 75%. After oral dosing, peak unbound brain concentration exceeded the cellular tau-seeding half-maximal concentration by factors of 2.41 and 2.82. Daily oral treatment of PS19 mice for 56 days and of 5xFAD mice for 21 days produced the pathology reductions above, with body weight at or above 90.3% of baseline and a thermal-shift measurement in brain tissue consistent with LAG-3 engagement.

Products of a single amide coupling between catalog building blocks were then enumerated, filtered for structural alerts and novelty, and ranked by the same function. Nine were committed by digest before synthesis, along with the criterion, the base rate of 0.029 and the probability table. Five met the primary criteria, against an expected 0.26, and three confirmed by surface plasmon resonance at 78, 155 and 210 nanomolar. Two members of the series lacking the triazole element, included in the commitment as controls, bound at 15 and 23 micromolar. Deletion mapping then placed the catalog lead and the strongest de novo compound in the same region: dissociation constants rose 12.3-fold and 22.9-fold for BVX-01 on two deletions spanning LAG-3 residues 52 to 109 and 12.0-fold and 19.5-fold for DN-05, against 1.2 to 1.6-fold across the adjacent deletion and seven point mutants at the preserved-partner interfaces. Those two deletions also lowered melting temperature by about 3 degrees and retained 86% to 89% monomer against 96% for the wild type, which leaves a local conformational contribution open.

The rules were then ported unchanged to two other receptors, with only the endpoint names and the batch criterion recalculated. Scaffold-grouped cross-validation gave top-50 enrichment of about onefold on cellular prion protein and LRP1, against 17.7-fold on LAG-3, and retrospective sequential campaigns across 990 compounds showed no separation from random selection on either. The authors recorded the negative result in each batch commitment and specified that a null outcome would be reported. Prospectively, three of nine agent selections hit on the prion protein and two of nine on LRP1, where the measured library rates were 0.279% and 0.134%, and neither random batch of nine produced a hit. "Retrospective enrichment did not predict prospective performance: both ported targets returned selective inhibitors well above their library base rates despite showing no cross-validation enrichment," the paper reports, and states that the difference remains unresolved. Maximum similarity between prospective hits and training-set actives ran from 0.20 to 0.53, hits were no closer to training actives than misses, and none shared a scaffold with one.

Four arms of 30 compounds were drawn in sequence from a pool of 805 to compare the agent with two medicinal chemists blinded to the outcomes: the agent first, then a seeded random draw, then two chemists from the 745 that remained. Forty-four compounds scoring at or above the agent's lowest-ranked pick were still available to the chemists, including the highest-scoring compound in the pool, and the chemists' median utilities were close to the pool median. Bivexia returned seven selective inhibitors to one each for the chemists and the random draw, and six of its seven confirmed as direct binders where none of the other three did. The paper reports this descriptively and runs no test, because no comparison statistic or threshold was fixed before the data were seen. It adds: "The two chemist arms were hashed after screening; the investigators report that selection preceded screening, but no contemporaneous record substantiates that timing, so those digests fix which compounds were chosen and not when."

The paper says: "The full cascade rests on one compound, and the PrPᶜ and LRP1 campaigns stopped at primary screening." The biological role of the LAG-3 interaction with amyloid-β is less established than the one with tau, and "the mouse results do not establish how much each disrupted interaction contributed to the reductions in pathology." The authors take their precedent from the preregistration of clinical trials and apply it to which compound advances.

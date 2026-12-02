---
short: GPT-6 designs proteins that bind
title: 'GPT-6 as a Universal Foundation Model for Protein Biology: Beyond Specialized Models'
authors:
- Masatoshi Uehara
- Edward Zhou
- Joshua Park
- Morgan Griffiths
- Austin Clyde
- Suyash Shringarpure
- Yuan Yuan
- Kevin Rao
- Anton Bushuiev
- Michael Yu
- Kathryn M. Collins
- Jesse Hendricks
- Puwanat Sangkhapreecha
- Lee-Shin Chu
- Sharrol Bachas
- Joy Jiao
org: OpenAI, with Onava AI
date: 2026-11-24
type: lab-report
url: https://openai.com/index/gpt-6-models-demonstrate-intrinsic-protein-design-capabilities/
links:
- kind: material
  label: 'Masatoshi Uehara and colleagues: the preprint, with every benchmark, wet-lab count and selection rule'
  url: https://cdn.openai.com/pdf/gpt-6-a-universal-foundation-model-for-protein-biology.pdf
license: ''
beat: life-sciences
edition: '005'
drafted_by: Claude Opus 5
well: C7
tier: lead
importance: Major
novelty: New capability
evidence_type: Biolayer interferometry screens by Onava of 322 designed minibinders, 233 inverse-folded minibinder
  sequences, 184 nanobody designs and 272 therapeutic antibody fragments, with in silico comparisons against
  RFdiffusion, RFdiffusion3, Proteina, ProteinMPNN, AbMPNN, DiffDock-L, FlowPacker, ESMFold2 and ESM2
evidence: Suggestive
independence: Self-reported by developer
checked:
- Announcement read in full
- Preprint read in full apart from its appendices
- Quotations checked against the announcement and the preprint
- The designs, the assay data and the reasoning traces are not published
- No errors found
coi: OpenAI is a competitor of Anthropic, which makes the model that drafted this assessment. The preprint carries
  no competing-interest statement. Its authors are OpenAI's life science team, two contractors to OpenAI, and
  five people at Onava AI, which ran the laboratory work. The preprint cites Anthropic's own binder-design report.
found_via: Web search, from a link at the foot of OpenAI's MedChemBench post ({{medchembench}}). The monitor's
  OpenAI feed did not return it.
standfirst: OpenAI reports that its GPT-6 models can generate protein backbones and sequences using reasoning
  and code alone, without calling RFdiffusion or ProteinMPNN. Its partner Onava made and screened the designs.
  Of 322 minibinders, 35 bound their intended targets, and 128 of 182 redesigned nanobody loops kept binding.
  Specialized models still supplied the sequences for those backbones and filtered every candidate before testing,
  and the strongest figures come from unreleased internal models.
read: partial
read_gap: The preprint's appendices A to E, about 55,000 characters covering the experimental methods, the parental
  nanobody campaign, additional analyses of the screens and worked reasoning traces, were not read.
claims:
- claim: Backbones designed by a pre-release GPT-6.2 yielded minibinders against all five protein targets tested.
  status: supported
  note: Of 322 designs screened at 1 micromolar, 35 bound, from 1 of 46 for TrkA to 18 of 45 for IL-17A. One IL-17A
    binder measured 1.21 nanomolar on follow-up. SolubleMPNN supplied the sequences for every backbone, and a
    candidate reached the laboratory only if two of ESMFold2, Boltz-2 and OpenDDE met all the structural criteria
    for that campaign.
- claim: GPT-6 models match or exceed specialized models on backbone generation, inverse folding, docking, side-chain
    packing and variant ranking.
  status: self-reported
  note: Every comparison was run by OpenAI. On MotifBench an internal model scaffolds 43.7% of motifs against
    RFdiffusion's 27.8%. On blind docking it reaches a median ligand error of 0.34 angstroms on PoseBusters against
    DiffDock-L's 1.89. The leading figures throughout come from internal models that have not been released,
    and the baselines were configured by the authors.
- claim: The results are not explained by the models having memorized public structures.
  status: unverified
  note: The paper argues that sequence recovery barely changes under rotation and translation of the
    input coordinates (75.9% against 74.7%), that nonpublic backbones from Onava also yielded binders, and that
    redesigns at a prescribed 75% to 85% substitution rate refolded to a median 1.89 angstroms against 19.97 for
    matched random variants. Recovery on AlphaFold-database backbones runs at 95% to 100%, which
    the authors attribute to the models recognizing relaxation artifacts.
- claim: A prompt alone can fix the binding interface, the secondary-structure class and the number of helices
    or strands.
  status: supported
  note: Among designs that met the computational success criteria, 100% matched the requested constraint. The figure
    is conditioned on passing those criteria and says nothing about designs that failed them.
- claim: Predicting a whole protein structure from its sequence remains far behind specialized models.
  status: supported
  note: At its highest budget the internal model averages a TM-score of 0.38 on experimental monomers and 0.25
    on AlphaFold-database monomers, against 0.928 and 0.796 for ESMFold2.
---

On November 24, 2026 OpenAI's life science team published a report and a preprint claiming that its general models can design proteins without calling a specialized protein model. The setting the paper calls intrinsic gives the model a target structure, a task described in words, and a Python interpreter with RDKit, and no access to RFdiffusion, ProteinMPNN, AlphaFold or the internet. The model writes code to build backbone coordinates or to choose amino acids, checks its own candidates with geometry it implements itself, and submits a structure or a sequence.

Across the in silico benchmarks the GPT-6 generation reaches or passes the specialized baselines on most tasks. An internal model scaffolds 43.7% of the MotifBench motifs against RFdiffusion's 27.8%, and scores higher on 19 of the 30 motifs, lower on 8 and level on 3. On backbones conditioned on a CATH topology code it reaches 18.9% against Proteina's 17.1%. In blind protein-ligand docking with side chains supplied, median ligand error is 0.34 angstroms on PoseBusters and 0.43 on Scarpino, against 1.89 and 1.27 for DiffDock-L. With all side chains hidden, mean antibody-antigen DockQ climbs across generations from about 0.05 for GPT-5.6 to 0.28 for GPT-6, 0.57 for GPT-6.2 and 0.81 for an internal model. The internal model's median side-chain packing error of 0.55 angstroms is level with FlowPacker-4's 0.56, and the remaining gap is in torsion angles. On ranking 50 variants of a protein by measured stability, correlation with the laboratory order rises from 0.41 for GPT-5.6 to 0.66 for an internal model, above a zero-shot ESM2 baseline. Folding a protein from its sequence is the exception, with the internal model's mean TM-score of 0.38 far below ESMFold2's 0.928.

Onava AI, a research partner, made and screened the designs. In the first campaign a pre-release GPT-6.2 was given five target structures with hotspot residues marked and designed backbones for minibinders of 80 to 120 residues. SolubleMPNN then produced eight sequences per backbone, and candidates passed to the bench only if two of ESMFold2, Boltz-2 and OpenDDE met the campaign's interface and geometry thresholds. Of 322 designs screened by biolayer interferometry at 1 micromolar, 35 bound: 5 of 92 for PD-L1, 3 of 93 for IL-7Rα, 1 of 46 for TrkA, 8 of 46 for VEGF-A and 18 of 45 for IL-17A. The IL-17A binder measured 1.21 nanomolar on a multi-concentration follow-up. On the comparison with the published RFdiffusion hit rates, the announcement says that "rates depend heavily on how strictly researchers filter designs before lab validation and their definition of binding."

In the second campaign the model was given backbones of confirmed binders with the parental sequences withheld and asked for new ones. Of 233 designs sent for testing, 123 bound, with rates from 8 of 59 for PD-1 to 75 of 88 for MDM2. One VEGF-A design measured 0.21 nanomolar against 3.13 for its parent in the same replicate. Thirty-eight of the 123 hits shared only 30% to 50% of their residues with the parent. For two PD-L1 and one IL-7Rα backbone the model had generated the structures itself and the complexes were unpublished, so neither the structure nor the sequence could have been recalled.

Given six nanobodies against IL-4Rα with their three heavy-chain complementarity-determining loops removed, the model designed replacement loops. Of the 182 designs with a reported result, 128 bound, at a median 46.0% identity to the parent loops across the three regions. Two variants of one parent differed at 17 of 25 loop positions and bound at 10.3 to 21.8 nanomolar. Asked instead to change about half the residues in each loop of five marketed antibodies against PD-1 or PD-L1, the model produced 272 fragments, of which 179 bound, from 17 of 54 for serplulimab to 83 of 92 for avelumab.

"Our protein design campaigns still rely on specialized structure prediction models, particularly for filtering candidates," the preprint says, and the announcement adds that the results "do not yet establish that our models can generate de novo minibinders end-to-end in a zero-shot setting without help from specialized models." On the benchmarks that infer sequences from structures, the announcement says "unusually high accuracy may partly reflect memorization or patterns left by the process used to generate those structures." The preprint names the test still to be done: "evaluating them on unseen, non-public structures" with low structural similarity to anything known. Every screen measured binding at a single dose, and the announcement grants that "binding is only one step toward a useful research tool or medicine," with specificity, stability, activity and manufacturability still to establish.

Eighteen days earlier OpenAI released BioBasicsBench, on which its best model earned 66.7% of the available credit for routine wet-lab analysis ({{biobasicsbench}}). The paper argues against orchestration, in which a language model drives the specialized tools. Among the examples it cites is Anthropic's binder-design release ({{claude-protein-binder-design}}), which the preprint describes as using "an approximately 16,000-word prompt to coordinate a suite of protein-design and structure-prediction tools".

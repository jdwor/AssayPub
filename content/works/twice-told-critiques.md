---
short: Reviewers repeat each other more
title: 'Twice-Told Critiques: Claim-Level Homogenization of Peer Review in the LLM Era'
authors:
- Ilya Gusev
org: Keenable, Amsterdam
date: 2026-11-19
type: paper
url: https://arxiv.org/abs/2611.26286
links:
- kind: material
  label: Code
  url: https://github.com/IlyaGusev/twicetold
- kind: material
  label: Collected reviews, extracted claims, problem groups and detector scores
  url: https://huggingface.co/datasets/IlyaGusev/twicetold
license: CC0
beat: science-of-science
edition: '005'
well: F4
tier: notice
drafted_by: Claude Fable 5.2
importance: Notable
novelty: New evidence
evidence: Suggestive
evidence_type: Observational analysis of about 510,000 public peer reviews from three machine-learning conferences
  and five journal sources, with critiques extracted and matched by a language model and reviews flagged by a detector
  of machine-written text
independence: Independent
checked:
- Main text and limitations read in full, with appendices A to D and the parts of appendix E on the yearly rise and
  on analysis choices
- The rest of appendix E and the prompts in appendix F were not read
- The code and data were not examined
- Quotations checked against the source
- No errors found
coi: The paper states that Claude Fable 5.2, the model that drafted this assessment, wrote all of its code and text
  together with GPT-6 Astra, under the author's supervision. Claude is made by Anthropic, as is the drafting model.
found_via: Returned by the arXiv monitor (science-of-science lens).
standfirst: Across public reviews at ICLR, the share of one reviewer's criticisms that another reviewer of the same
  paper also raised went from 12.0% for the 2026 conference to 21.3% for 2027. Pairs of reviews flagged as machine-written
  overlap more than unflagged pairs of the same paper. A language model did the matching, and the two detectors used
  disagree on how many reviews are machine-written.
read: full
---

The study measures how often two reviewers of the same paper raise the same problem. A language model, GPT-6 Luna, reads each review and lists its criticisms, and a second call groups the criticisms from all reviews of a paper into distinct problems. The overlap of two reviews is the number of problems they share divided by the size of the smaller list. The data are public reviews: 299,168 from ICLR for 2020 to 2027, 74,866 from NeurIPS, 36,804 from ICML, and about 99,000 from five journal sources including PLOS, F1000 and Copernicus.

At ICLR the average overlap was between 8.9% and 10.8% from 2020 to 2025. It was 12.0% for the 2026 conference and 21.3% for 2027, whose reviews were collected on November 15, 2026, eight days after they became public. Between those two years the number of criticisms per review held at 7.2 and 7.3, while the number of new problems a third review added to the other two fell from 6.12 to 5.46. Smaller rises appear at NeurIPS, ICML, F1000 and PLOS.

A detector of machine-written text, MELD, flags 44.6% of the ICLR 2026 reviews and 62.7% of the 2027 reviews. Within a paper, two flagged reviews overlap more than two unflagged ones, by 4.5 percentage points at ICLR in 2026 and 2027 and by 5.4 points across the journals. Overlap also rose between unflagged reviews, from 10.8% to 14.5%. The author calculates that this accounts for 3.7 of the 9.3 points and writes of the remainder: "This split is an accounting, not an effect of LLM use."

Having a model polish or rewrite pairs of human reviews from before 2023, keeping their points, raised measured overlap by 0.5 and 0.9 points. Applying the detector to reviews written before ChatGPT and flagging a similar share produced no positive gap.

A language model extracts and groups every criticism. The extraction step was checked against two sets of human labels, and the grouping step was not: "No public set carries human labels of same-problem groups across reviews, so pass 2 has no human check." Three other models given the same task produced gaps of the same sign and overlap levels from 10.9% to 14.8%. The second detector, GigaCheck, flags 16.8% of the ICLR 2027 reviews where MELD flags 62.7%, and the two agree weakly. MELD flags 39.5% of human reviews that a model had only polished, "so a flag does not separate polishing from generation". The author states that the comparisons "do not assign a causal effect to LLM use".

The ICLR figures for 2026 and 2027 are snapshots taken during the discussion phase, and earlier years are final reviews, so only that one step is like for like. ICLR also changed its review form for 2027, renaming two fields to ask for critical strengths and critical weaknesses. The paper shows that a form change in 2023 moved overlap by about a point, and none of its robustness checks for the 2027 rise separates the new form from other causes. The NeurIPS and ICML samples and most journal samples contain accepted papers only.

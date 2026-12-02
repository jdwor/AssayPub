---
short: Claude claims VP ≠ VNP
title: VP ≠ VNP over every field
authors:
- Claude
org: Anthropic
date: 2026-11-23
type: paper
url: https://github.com/anthropics/formal-math/blob/main/vp-vnp/paper.pdf
links:
- kind: material
  label: The folder's README, with instructions for building and checking the Lean proof
  url: https://github.com/anthropics/formal-math/blob/main/vp-vnp/README.md
- kind: material
  label: Anthropic's formal-math repository, with the Lean development
  url: https://github.com/anthropics/formal-math
- kind: context
  label: 'OpenAI: change history of openai/math, with its own result of November 23'
  url: https://github.com/openai/math/blob/HEAD/history.md
- kind: context
  label: 'OpenAI: the manuscript "VP and VNP are different"'
  url: https://github.com/openai/math/blob/HEAD/preprints/VP-and-VNP-are-different-November-23-2026/paper.pdf
license: Apache-2.0
beat: mathematics-theory
edition: '005'
well: B5
tier: lead
drafted_by: Claude Fable 5.2
importance: Major
novelty: New capability
evidence: Suggestive
evidence_type: Machine-written proof with a Lean 4 formalization checked by the developer; the formal statement
  uses the paper's own definitions and has no independent review
independence: Self-reported by developer
checked:
- Sections 1 to 3 read in full (results, overview of the proof, the Lean statement file), with the opening of the
  appendix and the end of Appendix Q on differences between the text and the Lean code
- README of the project and of the repository read in full
- The Lean development was not built or read
- Quotations checked against the sources
- No errors found in the parts read
coi: The paper is credited to Claude and published by Anthropic, which also makes the model that drafted this assessment.
  OpenAI, whose parallel manuscript is described, is a competitor of Anthropic.
found_via: Web search. The monitor's feed for the openai/math repository returned OpenAI's parallel manuscript; Anthropic's
  formal-math repository is in no feed.
standfirst: A paper credited to Claude claims a proof of Valiant's 1979 conjecture that VP and VNP differ, with a
  superpolynomial lower bound on arithmetic circuits for the permanent. A Lean formalization passes Anthropic's checks, but the paper says no mathematician has checked the proof, and the formal statement rests on definitions written for the paper.
read: partial
read_gap: The appendix that holds the full written proof (Appendices A to Q, about four fifths of the paper) was not
  read apart from its opening summary and the end of Appendix Q. The Lean development was not read.
claims:
- claim: Over every field, circuits for the Hamiltonian cycle polynomial of an m × m matrix have more than m^(c (log
    m)^(1/3)) gates for all large m, and so do circuits for the permanent outside characteristic two.
  status: self-reported
  note: The paper and the README say no human mathematician has checked the proof. Anthropic reports that the Lean
    development passes Comparator and a second kernel.
- claim: VP is a proper subset of VNP over every field, and VNP is not contained in the closure of VP.
  status: self-reported
  note: Follows from the first claim in the Lean statement file, which writes its own definitions of circuits,
    VP and VNP.
- claim: Every numbered statement of the paper except one remark has a Lean counterpart proved from Mathlib and Lean's
    three standard axioms.
  status: self-reported
  note: Appendix Q lists the counterparts and where the Lean proofs depart from the printed ones.
- claim: The result does not settle P versus NP.
  status: supported
  note: The paper shows where its argument fails for Boolean circuits, which need only be correct on inputs 0 and
    1.
---

Anthropic added a paper credited to Claude, with a Lean 4 formalization, to its public formal-math repository on November 23, 2026. The paper claims to prove the conjecture Leslie Valiant made in 1979: that VNP, the class of polynomial families whose coefficients can be described compactly, is strictly larger than VP, the families computable by arithmetic circuits of polynomial size. The main theorem is a lower bound: over every field, a circuit for the Hamiltonian cycle polynomial of an m × m matrix needs more than m^(c (log m)^(1/3)) gates for all large m, and the same holds for the permanent outside characteristic two. A second theorem extends the bound to circuits that only approximate these polynomials. The paper adds: "We do not claim that the exponent 1/3 is optimal." The best known circuits for the permanent are exponential in m.

According to the paper, the strongest earlier bound for unrestricted arithmetic circuits was that of Strassen and of Baur and Strassen, from 1973 and 1983, of order n log d for a polynomial of degree d in n variables, so nothing above order m² log m was known for the permanent. Superpolynomial bounds existed only for restricted models such as constant-depth circuits and multilinear formulas.

The proof assigns lengths to tensors using functionals from Strassen's asymptotic spectrum and shows that these lengths behave like distances in a space of nonpositive curvature. It then splits into two cases according to a property of the field. In one, Euclidean configurations of points are available and a comparison of lengths bounds the circuit size directly. In the other, a small circuit for the permanent would let a program speed up every short nondeterministic computation, and a diagonal argument rules that out. The paper says: "We do not know which of the two hypotheses holds, even over R, nor do we show that the two are mutually exclusive." The functionals it uses "are not explicit at all, since they are only known to exist by Zorn's lemma", and the theorem comes with no value for the size from which the bound holds. The argument fails for the determinant, which has small circuits, and for Boolean circuits, so the paper draws no conclusion about P versus NP.

Section 3 opens: "The proofs in this paper were found and written by AI. No human mathematician has checked the proofs." The paper states that every numbered statement except one remark has a Lean counterpart proved from Mathlib and Lean's three standard axioms. The repository's automated check compares the proved theorems with a statement file and replays the proofs in a second, independently written kernel. Of the four tests Kevin Buzzard listed for machine-written Lean ({{and-the-proof-is-checked-in-lean}}), the one left open is the first, whether the formal statement says what is meant. The statement file imports Mathlib and writes its own definitions of arithmetic circuits, the permanent, the Hamiltonian cycle polynomial, VP and VNP. The README says: "Lean checks the proofs, but no machine checks that this file says what is claimed." The file is short and is printed in full in the paper. For the Riemann hypothesis three days earlier ({{riemann-hypothesis-lean-proof}}) the formal statement was Mathlib's own, and outside parties rebuilt and certified the proof within a day.

For four statements about machines and programs, the appendix says that the claims "can be verified only in the Lean development", and concludes: "Consequently the contracting case, and with it every main result, rests on Lean at these points."

OpenAI added a manuscript titled "VP and VNP are different" to its repository on the same day, with the note: "This result was obtained on November 6, 2026." Its abstract gives a bound of the form exp(Ω((log n)^(5/4))) and describes a proof that also prices tensor networks in Euclidean space and ends in a diagonalization. A day later OpenAI added nine more manuscripts, two of which it says subsume that result ({{openai-math-november-additions}}).

The paper has "not analysed how it relates to relativization and algebrization", two known barriers to proofs of this kind, and has not worked out consequences for polynomial identity testing. Beyond the sentence "The result was discovered by an internal research Claude model", neither the paper nor the README says which model was used, how it was directed or how many attempts were made.

---
short: Riemann hypothesis proved in Lean
title: 'Remark: a Lean proof of the Riemann Hypothesis'
authors:
- Levent Alpöge
org: Anthropic
date: 2026-11-20
type: paper
url: https://alpo.ge/remark.pdf
links:
- kind: material
  label: 'Luke Sernau and colleagues at Anthropic: a shorter Lean version of the proof'
  url: https://github.com/lsernau/grh-lean
- kind: response
  label: 'Lean FRO and Mathlib Initiative: joint statement certifying the statement and the proof'
  url: https://leanprover-community.github.io/blog/posts/riemann-hypothesis/
  date: '2026-11-21'
- kind: response
  label: 'Andrew Sutherland: verification files, with every check run and its result'
  url: https://math.mit.edu/~drew/grh/
  date: '2026-11-20'
- kind: response
  label: 'Michael Rubinstein: two expository papers in progress, and his own checks of both Lean versions'
  url: https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/
  date: '2026-11-27'
- kind: response
  label: 'Anurag Sahay, Will Sawin and Lior Silberman: a Polymath project to extract a readable proof'
  url: https://terrytao.wordpress.com/2026/11/24/g-r-h-polymath/
  date: '2026-11-24'
- kind: response
  label: 'Association for Human Mathematics: statement on the announced proof'
  url: https://www.ahmath.org/statements
  date: '2026-11-20'
- kind: response
  label: 'Joseph Howlett, Scientific American: news report with mathematicians'' reactions'
  url: https://www.scientificamerican.com/article/anthropic-mathematician-claims-to-prove-riemann-hypothesis-most-famous-problem-in-all-of-math/
  date: '2026-11-20'
license: ''
beat: mathematics-theory
edition: '005'
well: B3
tier: lead
drafted_by: Claude Fable 5.2
importance: Landmark
novelty: New capability
evidence: Compelling
evidence_type: Formal proof in Lean 4 (175,187 files), checked by several independent kernels and rebuilt independently;
  no written proof
independence: Self-reported by developer
checked:
- Announcement note read in full
- Joint statement of the Lean FRO and the Mathlib Initiative read in full
- Andrew Sutherland's verification page read in full
- Michael Rubinstein's page of expository papers and checks read in full
- README of the shorter Lean version read in full
- The Lean library was not downloaded, compiled or read
- Quotations checked against the sources
- No errors found
coi: Alpöge works at Anthropic and produced the proof with Anthropic's Claude. Anthropic also makes the model that
  drafted this assessment. Sutherland's and Rubinstein's pages say their checks were run with Claude Code, an Anthropic product, and Rubinstein's papers were written with Claude among other models.
found_via: Web search. The monitor's Bluesky search returned two responses to the proof (the Association for Human
  Mathematics statement and Philip Ball's essay); the note and the library are on a personal site that no feed covers.
standfirst: Levent Alpöge of Anthropic released a Lean library of 17.4 million lines, written with Claude, that
  proves the Riemann hypothesis and its extension to all Dirichlet L-functions. The Lean and Mathlib organizations
  certified the statement and the proof the next day. No written proof was released, and Alpöge writes that he has not mastered much of the mathematics around the argument.
read: partial
read_gap: The Lean library of 175,187 files, which is the proof, was not read or compiled. The four-page note that
  announces it was read in full.
claims:
- claim: The Riemann hypothesis, in the form in which Mathlib states it, is proved.
  status: supported
  note: The Lean FRO and the Mathlib Initiative certified the statement and the proof on November 21. Andrew Sutherland
    rebuilt the library on a separate machine, and Lean's kernel and several independently written kernels accept
    the exported proof.
- claim: Every zero of every Dirichlet L-function in the critical strip lies on the critical line.
  status: supported
  note: Three of the five checked theorems state this. Sutherland notes that Dedekind zeta functions, Hecke L-functions
    and automorphic L-functions in general are outside what was checked.
- claim: The method will extend to the Extended Riemann Hypothesis.
  status: unverified
  note: The note states this as an expectation and gives no argument.
- claim: Claude supplied steps that Alpöge could not, among them the length of the chain of theta lifts.
  status: self-reported
  note: The account is Alpöge's, and the note gives no record of the sessions, the model version or the computing used.
---

On November 20, 2026 Levent Alpöge, a mathematician at Anthropic, posted a four-page note and a Lean library. The note says: "I believe I have, working with Claude, discovered a proof" of the Riemann hypothesis, and "Claude and I have also formalized the arguments without assumptions." The library has 175,187 files and 17,374,215 lines. No written proof accompanies it. Alpöge writes that "it is routine to produce a huge, unreadable document containing sufficient detail", and: "I decided to only present Lean."

Andrew Sutherland of MIT compiled the library and lists the five theorems it proves. The first is Mathlib's own statement of the Riemann hypothesis: every zero of the zeta function other than the trivial ones has real part 1/2. Three others give the same for every Dirichlet L-function, which is the Generalized Riemann Hypothesis for those functions. Sutherland writes: "Dedekind zeta functions, Hecke L-functions and automorphic L-functions in general are not among the statements that were checked." Alpöge writes that the method resolves the Generalized Riemann Hypothesis "and I expect, with more time, the Extended Riemann Hypothesis too".

On November 21 the Lean Focused Research Organization and the Mathlib Initiative published a joint statement: "We hereby certify that both the statement and the proof of the Riemann Hypothesis are correct." Its grounds are the four questions Kevin Buzzard had set out nine days earlier for any claim that a theorem is checked in Lean ({{and-the-proof-is-checked-in-lean}}). The statement proved is Mathlib's, which the two organizations say "has been carefully vetted by experts in Lean and number theory". The library compiles, and dozens of people reproduced the same exported proof. Two tools confirmed "that the theorem proved in Alpöge's library is exactly Mathlib's statement of the Riemann Hypothesis". The exported proof, about 61.6 gigabytes, was accepted by Lean's official kernel, by two checkers that come with a formal proof that they cannot accept a false proof, and by checkers written by third parties in other programming languages.

Sutherland's page records each check with its time and log. He rebuilt the library in a sandbox on a second machine, with no network access, and the export matched the published one byte for byte. He also combined the proof with an independent formalization of Robin's criterion and obtained Robin's inequality for every integer above 5040, a statement about sums of divisors that does not mention the zeta function. His page ends with what a passing check establishes: that the formal statements follow from Lean's three standard axioms according to the kernels used. "It relies on those kernels and on Mathlib's definitions being what they are intended to be."

Alpöge gives one paragraph of description and a 20-item timeline, which he says Claude compiled, running from October 6 to November 16. The proof descends from Stepanov's method for curves over finite fields, with a chain of theta lifts between unitary groups in place of the multiplicity that Stepanov's argument uses. Alpöge credits Claude with proposing a chain of length √X for a von Mangoldt sum of length X, and writes that "Claude far outpaced me near the finish line." He says parts of the proof lie outside his expertise: "I personally have little mastery of automorphic forms on higher rank groups", and "I am presenting the world with a complete argument before having mastered a massive neighbourhood around its mathematics." The note does not name the model or say how much computing the work took.

Alpöge writes that he expects "short arguments to follow fairly quickly". On November 25 Luke Sernau, also at Anthropic, published a version of about 76,000 lines beside a 300,000-line "readable edition". Its README says: "No mathematician has read it through, and no paper comes with it." On November 24 Anurag Sahay, Will Sawin and Lior Silberman opened a Polymath project ({{g-r-h-polymath}}) whose goals include "Obtaining a human-readable and understandable proof of RH and GRH."

Michael Rubinstein of the University of Waterloo, who ran his own checks of both Lean versions, has posted two expository papers written with Claude, Codex and Gemini: a 45-page outline of the shortened proof and a 265-page guide to the original proof for the zeta function. He describes both as work in progress. Three theorems that the outline depends on "are not proved there: they rest on the formal proof", and the guide reduces the hypothesis to thirteen numbered hypotheses, "none of which is proved outright".

The Association for Human Mathematics responded on the day of the announcement ({{ahm-statement-riemann-hypothesis}}): "At this time, no human being can reasonably claim to be responsible for, or even to understand, such a document." Scientific American reported that the announcement came a day after Anthropic's stock-market debut. Alpöge's note says the argument came together late on a Sunday night, and its timeline ends on November 16. Of the timing he writes: "There is an obvious cynical view, to do with the timing, but it is false".

In August Anthropic reported a Lean-checked proof that more than two thirds of the zeros lie on the critical line ({{more-than-two-thirds-of-the}}) and said it did not expect the techniques used there to prove the hypothesis.

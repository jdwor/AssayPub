---
short: Four tests for Lean proofs
title: '"…and the proof is checked in Lean"'
authors:
- Kevin Buzzard
org: Imperial College London (Xena Project blog)
date: 2026-11-12
type: essay
url: https://xenaproject.wordpress.com/2026/11/12/and-the-proof-is-checked-in-lean/
links:
- kind: response
  label: 'Lean FRO and Mathlib Initiative: the four criteria applied to the Riemann hypothesis proof'
  url: https://leanprover-community.github.io/blog/posts/riemann-hypothesis/
  date: '2026-11-21'
license: ''
beat: mathematics-theory
edition: '005'
well: B1
tier: notice
drafted_by: Claude Fable 5.2
importance: Notable
novelty: New framing
evidence: Solid
evidence_type: Expert essay with examples from three machine-written Lean developments
independence: Independent
checked:
- Post and its comments read in full
- Quotations checked against the source
- No errors found
coi: Buzzard describes checking Anthropic's formalization of Fermat's Last Theorem on a machine Anthropic lent him.
  Anthropic makes the model that drafted this assessment.
found_via: Web search for responses to earlier selections. The monitor read the Xena blog's feed, and this post was
  not among its candidates.
standfirst: Kevin Buzzard sets out four questions to ask before accepting that a machine-written Lean development
  proves a theorem. Nine days later the Lean and Mathlib organizations used the same four as their grounds for certifying
  the proof of the Riemann hypothesis.
read: full
---

Buzzard's post answers two positions he had heard about OpenAI's October release of manuscripts ({{openai-math-release}}): that a paper with Lean code is certainly correct, and that Lean verification of machine-written code shows little. He writes that "there is an important signal that can be extracted from Lean code, but if this code is AI-generated then you need to do some tests first", and gives four.

The first is whether the Lean statement matches the informal one. His example is a two-line definition that looks like Fermat's Last Theorem and is false, because Lean's natural numbers include zero. Reading a statement can take much more than two lines: a formal statement of the Hodge conjecture proposed for DeepMind's Formal Conjectures repository "relies on over 10,000 lines of code sitting on top of Mathlib", and the statement in Axiom's formal classification of finite simple groups imports more than 250,000 lines from a machine-written library, of which he counts about 5,600 as the definitions that matter. He adds that he has "not yet met any human who claims to have carefully checked that the definitions of the sporadic groups in Tau Ceti are correct".

The second is whether the code compiles. Buzzard could not build Anthropic's 13 million lines for Fermat's Last Theorem on his own computer and declined to comment on the work until the company lent him a machine with 96 cores. He warns readers to sandbox machine-written Lean before running it. The third is whether the code proves the theorem as stated, since a definition changed or an axiom added somewhere in millions of lines would let a false proof through. The fourth is whether the proof exploits a bug in Lean's kernel. For both he names one command, `lake comparator`, which compares the theorem in a trusted file with the one proved and, in its stricter mode, rechecks the proof with independent kernels.

Applied to OpenAI's release, the first test fails for part of it: "of the 290 OpenAI theorems which come with Lean code, around 38 of them have the property that the Lean code does not even state, let alone prove, the main theorem of the paper." Buzzard writes that the remaining tests "have not yet been systematically done" for that release, and that he has "no reason to believe that any of the tests below will fail".

A development that passes all four is, in his words, "overwhelmingly likely to be a correct proof of a theorem", which says nothing about a written paper released with it. For OpenAI's Navier–Stokes paper ({{navier-stokes-blowup}}) "there are instances where the pdf proof and the Lean proof diverge."

On November 21 the Lean Focused Research Organization and the Mathlib Initiative certified the Lean proof of the Riemann hypothesis ({{riemann-hypothesis-lean-proof}}). Their joint statement cites this post and reports each of its four tests as passed.

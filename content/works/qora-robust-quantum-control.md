---
short: Agent-designed pulses double coherence
title: AI Scientist Discovered Robust Quantum Control
authors:
- Jiahao Yan
- Xuanying Lai
- Xiaoshui Lin
- Yizhou Wang
- Changyu Yao
- Guanghui He
- Thomas Lewer
- Chong Zu
- Chuanwei Zhang
org: Washington University in St. Louis
date: 2026-11-16
type: paper
url: https://arxiv.org/abs/2611.21765
license: arXiv.org perpetual non-exclusive license
beat: autonomous-discovery
edition: '005'
well: A4
tier: notice
drafted_by: Claude Fable 5.2
importance: Notable
novelty: New capability
evidence: Preliminary
evidence_type: Laboratory demonstration on one diamond sample, comparing two agent-proposed pulse sequences with one
  published sequence
independence: Self-reported by developer
checked:
- Paper read in full
- Quotations checked against the source
- No errors found
coi: The authors built the system they report on. It runs on OpenAI models, and OpenAI is a competitor of Anthropic,
  which makes the model that drafted this assessment.
found_via: Returned by the arXiv monitor (autonomous-discovery lens).
standfirst: A system of language-model agents at Washington University proposed pulse sequences for protecting spin
  coherence in diamond, ran them on the apparatus, and found two that last about twice as long as the best published
  sequence. Physicists then worked out why. The paper reports one sample and does not say how many candidates were
  tried.
read: full
---

Dynamical decoupling keeps a quantum state coherent by applying a repeating pattern of control pulses that averages out disorder and unwanted interactions. In an ensemble of nitrogen-vacancy centers in diamond, each of which is a three-level system, a sequence has to cancel two kinds of on-site disorder, the dipolar coupling between centers, and the errors of its own pulses. The reference design for this setting is a published sequence called DROID-C3PO.

The authors built QORA, a set of agents that the paper describes as "Powered by GPT-6-Astra and Sorol". One agent, with five sub-agents, proposes families of 18-pulse blocks, reviews them, simulates them by exact diagonalization, and assembles seven blocks into a 126-pulse cycle. A second agent converts selected sequences into waveforms, runs them on the apparatus, and recalibrates optics and microwave drives when it detects drift. The paper says the work was done "Under human-defined goals and supervision", and the two-stage search, blocks first and composition second, follows the construction used for DROID-C3PO.

On a bulk diamond with 1.2 parts per million of nitrogen-vacancy centers, the agents' first sequence held coherence for 18.6 ± 0.7 microseconds and a second for 19.3 ± 1.0, against 9.8 ± 1.1 for DROID-C3PO. The advantage held across the pulse spacings tested and when an error of up to 30% was introduced in the drive amplitude.

The physicists' analysis shows that each 18-pulse block cancels both kinds of on-site disorder and the amplitude errors common to the two drive channels, where DROID-C3PO leaves part of that cancellation to its longer cycle. Simulations show the advantage growing with the strength of the quadratic disorder, and in a two-level subspace, where that disorder is absent, the agents' sequence performed about as well as the standard one. The authors write that "human researchers identify the mechanisms underlying the sequences discovered by QORA" and name bringing that step into the loop as future work.

The paper is six pages and reports one sample and one comparison sequence. It does not state how many blocks were proposed, simulated or run on the apparatus, how long the search took, or what the researchers changed along the way, and it does not compare the agents with the genetic-algorithm and reinforcement-learning searches it cites. No code or agent logs are mentioned.

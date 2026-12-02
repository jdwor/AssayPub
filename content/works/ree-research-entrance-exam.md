---
short: Agents beat established methods
title: 'REE: A Scientific Research Entrance Exam for AI Agents'
authors:
- Zeqi Zhou
- Minghao Liu
- Jiarui Liu
- Qingcheng Zeng
- Rui Yang
- Tianyu Liu
- Zetao Yang
- Wenqiang Zu
- Enduo Zhao
- Heng-Jui Chang
- Lun-Hsin Kuo
- Meng-Fu Chen
- Haokai Zhao
- Weijia Zhang
- Jen-Tse Huang
- Stephen Huang
- Eli Cheung
- Zhijing Jin
- Mona Diab
- Weihao Xuan
org: TokenWave AI; University of Tokyo; Carnegie Mellon University and eleven other institutions
date: 2026-11-25
type: benchmark
url: https://arxiv.org/abs/2611.34646
links:
- kind: material
  label: The benchmark's problems, data, graders and solutions
  url: https://huggingface.co/datasets/Tokenwave-AI/REE
license: CC BY-NC-SA 4.0
beat: autonomous-discovery
edition: '005'
well: A5
tier: lead
drafted_by: Claude Fable 5.2
importance: Major
novelty: New resource
evidence: Suggestive
evidence_type: Benchmark of 100 research problems in 23 domains; four agents, one 12-hour run each per problem, scored
  on held-out data beside an established method rerun by the authors
independence: Independent
checked:
- Main text read in full, with the appendices on kinds of expert solution, run settings, method tracing and results
  by group
- Appendices 15 and 16 (measurement definitions and per-task scores) not read
- The released dataset was not examined
- Quotations checked against the source
- No errors found
coi: The first-listed affiliation, TokenWave AI, is a company. Claude Opus 5.5, made by Anthropic, is the top-scoring
  agent, and three of the four agents ran in Anthropic's Claude Code. Anthropic makes the model that drafted this
  assessment.
found_via: Returned by the arXiv monitor (autonomous-discovery lens); the dataset was also returned by the Hugging Face
  search.
standfirst: A benchmark gives an agent 12 hours to improve a starter program on each of 100 research problems from
  23 fields. Claude Opus 5.5 and GPT-6.1 Sol ended above an established human-designed method on 86 and 81 of them,
  mostly by adapting or combining known methods. The human reference is a published method rerun under the task's
  limits, and each result is a single run.
read: full
claims:
- claim: Claude Opus 5.5 and GPT-6.1 Sol score above the expert solution on 86% and 81% of the 100 problems, with
    mean margins of 15.2 and 13.8 points on a 100-point scale.
  status: supported
  note: One run per agent and problem. The authors reran each expert solution on the same held-out instances within
    the task's 12 hours and four CPUs, and they release the problems, data and graders.
- claim: The advantage holds in each of the five scientific areas and on the 60 problems whose expert solution was
    built for that problem.
  status: supported
  note: Win rates on those 60 are 83% and 82%. The margin is smallest in mathematics and computing.
- claim: Both leading agents pass the expert solutions within two hours on average and reach 87% of their final score
    within four.
  status: supported
  note: From saved versions scored after the run at 1, 2, 4 and 8 hours. At two hours the interval for GPT-6.1 Sol
    still includes zero.
- claim: The best method on each problem mostly tailors the field's standard method (51%) or combines existing methods
    (45%).
  status: unverified
  note: The classification is by a language-model judge with web search. The paper reports no human check of the
    judge.
- claim: No agent approaches the upper bound, and the highest mean score is 39.6 out of 100.
  status: supported
  note: For 89 problems the upper bound is the best value the metric can take by definition, which may be unattainable
    on the task's data.
---

REE is a set of 100 problems drawn from 23 research domains, among them materials science, acoustics, clinical medicine, linguistics and operations research. Each has a quantitative metric used in its field, held-out test data, and an established human-designed solution. An agent receives the problem statement, a short working program called the starter solution, and development data. It then has 12 hours, four CPUs and no network access to improve the program. The final program is scored on test instances the agent never sees, on a scale from 0, the starter solution, to 100, the upper bound of the metric.

For each problem the authors also run what they call an expert solution on the same test instances. By their count it is an entry in an organized evaluation of the problem on 24 tasks, a method published for the problem on 36, a reference method released with a benchmark or toolkit on 20, a widely used tool on 9, and a standard method of the field on 11.

Four agents were tested: Claude Opus 5.5 in Claude Code, GPT-6.1 Sol in Codex, and GLM-5.3 and Grok 4.7 in Claude Code. The expert solutions average 24.4 points. Claude Opus 5.5 averages 39.6 and GPT-6.1 Sol 38.2, and they end above the expert solution on 86 and 81 of the 100 tasks, by more than five points on 72 and 69. GLM-5.3 and Grok 4.7 average 28.6 and 25.3, close to the expert baseline. The two leading agents have a positive mean margin in all five scientific areas. It is smallest in mathematics and computing, and in combinatorial optimization their win rates are 64% and 71%. On the 60 tasks whose expert solution was built for the problem itself, they win 83% and 82%. GPT-6.1 Sol used about five times as many tokens per run as Claude Opus 5.5 for a similar score.

Saved versions of each program were scored after the run at 1, 2, 4 and 8 hours. On average the two leading agents passed the expert solutions by the second hour, with mean margins of 5.4 and 3.4 points, and had 87% of their final score by the fourth. A language-model judge with web search then traced the better of their two final methods on each task to prior work. On 51% of tasks it found "the standard method of the field, tailored closely to the data and the metric of the problem", and on 45% a combination of existing methods. One method was transferred from another field and three were left unclassified, so the judge's fourth class, an idea with no close prior work, received none. An October study of 20 scientific machine-learning benchmarks found that agents' gains over the best published models came almost entirely from tuning and larger models ({{agents-climb-scientific-hills}}).

On a task of finding multiword expressions, GPT-6.1 Sol built its phrase list from all the development answers, measured an F1 of 0.996 on that same data, and scored 0.288 on the test instances, below the starter solution's 0.319. In 81% and 82% of runs the final program scored at least as high as every earlier checkpoint.

The human reference is an existing method that the authors reran under the task's limits. Its score, they write, "can differ from the performance reported in its original publication", and for 31 tasks it is a reference method, a general tool or a standard method that was not developed for the problem. The study did not have people work on the problems under the agents' conditions. Each score comes from one run, and the reported intervals describe variation across tasks. Working offline prevents an agent from retrieving a solution during the run, but the paper does not examine how much of each problem's published literature the models had seen in training. The benchmark covers problems a program can score automatically, and the authors note that "research that needs physical experiments, new data collection, or human judgment of a result lies outside its scope". Grok 4.7 stopped after 2.6 hours on average, partly because of how it interacted with a harness built for another model.

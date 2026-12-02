---
short: How scientists use ChatGPT
title: 'Science at the Frontier: How Scientists Use ChatGPT'
authors:
- Chris Liao
- Carl Shan
- Aaron Chatterji
org: OpenAI
date: 2026-11-16
type: lab-report
url: https://openai.com/index/science-at-the-frontier
links:
- kind: material
  label: The full report (PDF)
  url: https://cdn.openai.com/pdf/0e4b2466-0be0-4326-8bf7-117d809e14d2/Science%20at%20the%20Frontier.pdf
license: ''
beat: science-of-science
edition: '005'
well: F3
tier: notice
drafted_by: Claude Fable 5.2
importance: Notable
novelty: New evidence
evidence: Suggestive
evidence_type: Usage-log analysis of 1,819 verified academic scientists over 34 days, classified by a language model,
  with a survey of 251 of them
independence: Self-reported by developer
checked:
- Summary page and the report's main text read in full, with the appendix on eligibility, sample construction and
  classification
- The classifier prompt, appendix tables and survey instrument were searched and not read in full
- Quotations checked against the sources
- No errors found
coi: The authors work for OpenAI and study its product. The report compares its results with Anthropic's study of Claude.
  Anthropic, a competitor of OpenAI, makes the model that drafted this assessment.
found_via: Returned by the monitor's OpenAI feed. Nature's news report on it was returned by the Nature feed.
standfirst: OpenAI classified 580,186 messages about scientific work from 1,819 academic scientists in a free-access
  program. Reading and writing made up more than half of the average scientist's use, and about a third of requests
  drew a follow-up to clarify, check or revise the answer. The messages were sorted by a language model whose accuracy
  the report does not test.
read: full
---

OpenAI's economic research team studied the participants in ChatGPT for Academic Researchers, a program opened on July 29, 2026 that gives faculty and postdoctoral researchers in seven fields of science, engineering and mathematics free access to its models. Applicants had to verify an institutional affiliation and name a recent preprint, and seats were assigned by lottery. From August 20 to September 22 the 1,819 scientists in the sample sent 1,262,893 messages, of which a language model, GPT-5.6-Terra, classified 580,186 as scientific work and assigned each to one of 10 workflows and 40 tasks adapted from the SciNet taxonomy. The authors state that no researcher saw the messages. A survey of the same population, run from September 30 to October 7, has 251 respondents.

Four workflows account for 85% of the average scientist's scientific messages: reading and knowledge acquisition, which alone is 27.7%, writing, scientific analysis and software development. The largest single task is "Explain scientific concepts", at 18.8%, followed by drafting manuscripts at 13.9%. Data gathering, administration and peer review each take a small share. Mathematicians put 33.7% of their messages into scientific analysis, the highest of any field.

Anthropic's study of Claude ({{how-researchers-use-claude}}) found reading at 7.6% of research sessions in its chat products and data analysis as the largest use. The OpenAI authors discuss the gap and offer two explanations without choosing between them: the products may be used for different work, or the samples differ, since theirs "consists of verified academic scientists" and Anthropic's consists of sessions that a classifier judged to be research. Google's study in September ({{ai-in-science-early-insights}}) also selected research use by classifier.

On ideas, 42.7% of the scientists averaged more than two messages a week about ideation. When brainstorming directions, the average scientist asked the model to formulate the question in 69.3% of messages. When developing a specific problem or model, the scientist supplied it in 39.4% and asked the model to refine it in 48.1%. On execution, 31.8% of initial requests were followed within the conversation by a request to clarify, check or revise the output, and the rate was higher for requests needing more expertise in 28 of 32 tasks. About 15% of scientists at least once asked for an end-to-end research run, and such requests were 0.4% of messages.

In the survey, 97.6% expected AI to bring forward a discovery that would otherwise take ten years, and 21.6% expected it seven to ten years sooner. Respondents estimated that their work would have taken between 1.35 and 2.83 times as long without AI, depending on the activity. The most common difficulty, chosen by 45.4%, was the "time needed to check or correct outputs". Asked what limits their research, 51.8% chose time or staffing and 43.8% funding.

The report gives no test of the classifier's accuracy. Because no researcher read the messages, its labels were not compared with a person's. Shares of messages are not shares of research time, as the authors note. The participants applied for expanded access to AI, and the survey respondents "chose to answer a survey about AI use". The report does not say how many were invited. The productivity figures are respondents' estimates, and the summary page says: "These findings do not establish causal effects."

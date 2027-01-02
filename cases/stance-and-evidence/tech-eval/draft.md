# Technology Evaluation: A Common Coding Agent for the Checkout Teams

*Three agents, 48 of our own tasks, and two pages that helped every agent*

2027-07-16
<a id="sec-context_and_question"></a>

# Context and Question

29 of the 38 engineers in the checkout used an AI assistant in June, with four tools. One was approved [1]. Since then everybody has had that one. It contains an agent that searches, changes files and runs tests. Two teams asked in October for another one, because a public ranking puts it first.

This evaluation answers two questions. Which agent should be the common one? And would a change bring more than the same money spent on our repositories?

**What it does not answer:** how much faster we become. That needs another kind of measurement, planned from January.

This document follows Multi-criteria decision analysis (MCDA) and [ISO/IEC 25010:2023](https://www.iso.org/standard/78176.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-options"></a>

# Evaluated Options

<a id="tbl-options"></a>**Table 1.** The three candidates in November 2026 [2]

| | Agent A | Agent B | Agent C |
| :--- | :--- | :--- | :--- |
| Today | Approved, 38 licences | Used by two people until June | Never used here |
| Place in the public ranking | Third | First | Second |
| Where commands run | In our container | In our container | In a machine of the provider |
| Way to the model | Our access to models | Our access to models | The provider's own |

They have no names here. Their versions are recorded with the runs, and a name with a rank would be out of date before this page is read. All three passed the conditions: processing in the EU, no training with our code, and records of every command.

**An option we did not evaluate** is to have no agent. In the summer, the present tool solved 41 of 60 tasks from our own past, in at least two of three attempts [3]. The question of whether agents can do some of our work has been answered.

<a id="sec-criteria_and_weights"></a>

# Criteria and Weights

<a id="tbl-anchors"></a>**Table 2.** Criteria, weights and anchors [2]

| Criterion | Weight | Score 1 | Score 3 | Score 5 |
| :--- | ---: | :--- | :--- | :--- |
| Solves our own tasks | 30% | Under 40% of the runs | 50 to 60% | Over 75% |
| Control over rights and network | 25% | None | Rights set by the provider | Our container, our access to models |
| Effort to introduce and support | 20% | New contract and environment | New tool, same environment | Nothing changes |
| Cost per solved task | 15% | Over 6 euros | 2 to 4 euros | Under 1.40 euros |
| Time per task | 10% | Over 40 minutes | About 20 minutes | Under 10 minutes |

The weights were written down on 2 November, before the first run. **The public rank is not a criterion.** It was good for a short list. A ranking measures a certain agent with certain settings on public tasks, and part of these tasks may have been in the training data [4]. In July, a provider of models withdrew its recommendation of a well-known set, after estimating that about 30% of the tasks were faulty [4].

<a id="sec-comparison"></a>

# The Comparison

**Tasks:** 48 completed changes of the past six months, from all five teams [4]. Errors, small features, refactorings and tests. We left out changes that name agent A as a writer, because its own work would favour it. Nobody had to record that before 6 November, so a small advantage for A may remain. Changes by the background agent and by the night script were recognized by their identity or their time, and left out. Each agent started from the state before the original change.

**Runs:** three attempts for each task and agent, 144 runs. An attempt may take an hour.

**A run counts as solved if two things hold.** The original tests pass, and an engineer who does not know the agent would accept the change. For the nine tasks with a business rule, somebody from the business decided with one printed example. This is the lesson of August: a change that both engineers had accepted in two minutes calculated the tax for each line. 5,900 invoices had to be corrected [3].

<a id="tbl-first"></a>**Table 3.** First round, 9 to 13 November [2]

| | Agent A | Agent B | Agent C |
| :--- | ---: | ---: | ---: |
| Solved, repositories as they were | 84 of 144, 58% | 75, 52% | 87, 60% |
| Of these, 42 runs with our own framework | 14 | 8 | 17 |
| The other 102 runs | 70 | 67 | 70 |

**The first in the public ranking came last here** [4]. In the 34 ordinary tasks, all three were alike. The difference lay in 14 tasks with our internal framework for order events. Agent B did not explore it patiently and built something of its own.

**So we asked what was missing.** The framework had no description. Two engineers wrote one in three days of work, and it has two pages: what it is for, how an event is created, three examples and two things that are forbidden. Then all tasks ran again.

<a id="tbl-second"></a>**Table 4.** Second round, 18 to 20 November [2]

| | Agent A | Agent B | Agent C |
| :--- | ---: | ---: | ---: |
| Solved with the two pages | 100, 69% | 92, 64% | 99, 69% |
| Gain | +11 points | +12 points | +8 points |
| With our own framework, 42 runs | 27 | 23 | 26 |
| Cost of a run | 1.10 euros | 2.90 euros | 0.85 euros |
| Cost per solved task | 1.58 euros | 4.54 euros | 1.24 euros |
| Time, median | 11 minutes | 26 minutes | 9 minutes |

**Did we only teach the test?** 16 of the 48 tasks had been set aside. The two authors did not know them. In these 48 runs, agent A rose from 27 to 32, or by 10 points. That is about as much as in the others. Five of the 16 use the framework: their 15 runs rose from 5 to 9, and the other 33 from 22 to 23 [2]. Sixteen tasks alone prove nothing; they only give no sign that we taught the test.

**What 48 tasks cannot decide.** The three attempts at one task resemble each other, so we have 48 observations and not 144. The gap of six points between A and B in the second round lies between about −7 and +18 [2]. A and C cannot be separated at all. The gain from the two pages can: 11 points, with a range from 3 to 19. Both comparisons are made task by task. Two agents differ on many tasks, in both directions. The same agent before and after differs on few, so the range is narrower. For B and C it lies from 4 to 20 and from 1 to 16. The control is in the other 102 runs, where the pages could not help: they rose by only two to three runs.

<a id="sec-scoring_matrix"></a>

# Scoring Matrix

| Criterion | Group | Weight | Agent A, the present tool | Agent B, first in the public ranking | Agent C, runs at its provider |
| :--- | :--- | :---: | :---: | :---: | :---: |
| Solves our own tasks | Functional Suitability | 30% | 4 | 4 | 4 |
| Control over rights and network | Security | 25% | 5 | 5 | 2 |
| Effort to introduce and support | Maintainability | 20% | 5 | 3 | 1 |
| Cost per solved task | Cost | 15% | 4 | 2 | 5 |
| Time per task | Performance Efficiency | 10% | 4 | 2 | 5 |
| **Weighted Total** |  |  | **4.45** | 3.55 | 3.15 |
| **Rank** |  |  | **1** | 2 | 3 |

<a id="tbl-rationale"></a>**Table 6.** Why each agent scored as it did [2]

| Criterion | Agent A | Agent B | Agent C |
| :--- | :--- | :--- | :--- |
| Solves our own tasks | 4: 69% | 4: 64%, not clearly different | 4: 69% |
| Control over rights and network | 5: our container, our access | 5: the same | 2: our code runs on a machine that we cannot see |
| Effort to introduce and support | 5: in use | 3: new contract, same environment | 1: new contract, new access to all repositories |
| Cost per solved task | 4: 1.58 euros | 2: 4.54 euros | 5: 1.24 euros |
| Time per task | 4: 11 minutes | 2: 26 minutes | 5: 9 minutes |

<a id="sec-sensitivity_analysis"></a>

# Sensitivity Analysis

<a id="tbl-sensitivity"></a>**Table 7.** Totals under other weightings; if one weight changes, the others keep their proportions [2]

| Weighting | Agent A | Agent B | Agent C |
| :--- | ---: | ---: | ---: |
| As agreed | **4.45** | 3.55 | 3.15 |
| All criteria equal | **4.40** | 3.20 | 3.40 |
| Cost per solved task at 40% | **4.32** | 3.09 | 3.69 |
| Control without weight | **4.27** | 3.07 | 3.53 |
| Effort to introduce without weight | **4.31** | 3.69 | 3.69 |
| As agreed, with control 5 and effort 3 for C | **4.45** | 3.55 | 4.30 |
| Effort without weight, C in our container (control 4) | 4.31 | 3.69 | 4.31 |
| The same, and through our access to models (control 5) | 4.31 | 3.69 | **4.62** |
| Effort at 10% and not 20%, with control 5 and effort 3 for C | 4.38 | 3.62 | **4.46** |

The last four lines are the ones to remember. Agent C is the **serious second choice.** Its provider has announced a version for customers' own containers. Our contract ends in December 2027, and then the effort counts for less, since a new contract has to be made in any case. How much less is the question. If agent C runs in our container and uses our access to models, it comes close with the agreed weights, and **it leads as soon as the effort counts for less than about 13% and not 20%.** Both conditions are open today. Whoever compares again in 2027 should agree on this weight before the first run.

**Is a change worth it for the cost?** The five teams start about 400 runs a week. Agent C would save 100 euros a week, about 5,000 a year. A change costs about 25 days of work, or 16,000 euros [2]. Two things are missing here: the prices of the licences, which agent C had not yet offered, and the 13 months for which we would pay two contracts. The second favours agent A until December 2027 and not beyond. The next comparison must contain both.

<a id="sec-delivery"></a>

# What a Solved Task Does Not Say

*Added on 16 April 2027.*

From 11 January to 5 March, 24 volunteers worked on 212 tasks with agent A or without an agent. A coin in the ticket system decided for each task [5].

<a id="tbl-experiment"></a>**Table 8.** The experiment [5]

| Measure | With the agent, compared with without | Range |
| :--- | ---: | ---: |
| Total time from start to production | −14% | −27% to +2% |
| Time for writing | −46% | −55% to −35% |
| Time for review | +31% | +12% to +53% |
| Defects within 30 days | 11 and 9 | No clear difference |
| What people had estimated | −30% | |

A gain in total time is **probable and not proved**, since the range includes zero. We had written down before the start that a gain of 10% would open agents for all suitable tasks. The estimate passes this mark and the range does not. We had not written down which of the two counts, and we chose the stricter reading afterwards. For the repetition, the rule is fixed: the whole range must lie below zero, and the estimate must pass 10%. For now, the decision is limited: agents for tasks with a clear goal, and work on smaller changes and automatic checks [5].

**Two notes on reading it.** People with an agent also made smaller changes, because the instructions had recommended it. The 14% is the effect of both together. And in 19 cases, people asked for the agent although the coin had said no [5]. The report counts them, because reluctance is information too.

**For this evaluation, it means that we compared the wrong part of the way.** All three agents write, and we did not measure whether one of them makes reviews shorter. The next comparison will also record the size of a change and the time for its review. An agent that solves five points more would hardly change the 14%. Smaller changes might.

*Added on 16 July 2027.* **What must not be concluded:** that fewer people can do the same work. Neither the 48 tasks nor the 212 have examined that. This sentence should have stood here in March.

<a id="sec-recommendation"></a>

# Recommendation

**Keep agent A as the common agent, and work on the repositories.** The 25 days that a change would cost pay for the descriptions and for the first two slow repositories. We ask for 27 more days for the other four, because their tests cost people time as well. Our evidence for tests is one team, before and after. These days are therefore released only when the first two repositories show it: tests under ten minutes, and more tasks solved at the first attempt. For this, 20 fixed tasks from each of the two repositories run three times before and after. The gain must be at least ten points, and its range must lie above zero [2].

<a id="fig-levers"></a>

![Three figures. Best against worst agent: 8 points before the two pages and 6 points after them, not established. Two pages about our own framework: 8 to 12 points for every agent, with ranges above zero. Faster and reliable tests in fulfilment: from 31 to 57 percent at the first attempt.](draft_files/diagram-1.svg)

Figure 1. Key figures diagram: What we know about the share of solved tasks

The gain from the two pages is established, with a range from 3 to 19 points for agent A. The gap between the agents is not; it may be nothing, and it may be larger than it looks. The third figure is of another kind and comes from the teams' records [6]. In fulfilment, the tests took 50 minutes and failed in one of six runs for no reason. An agent learns nothing from that, and a person does not either. After three weeks of work on the tests, the share of tasks solved at the first attempt rose from 31% to 57%. This was a comparison of before and after, and not an experiment.

<a id="tbl-steps"></a>**Table 9.** What we do; the first two steps take 52 days, 25 of them in place of a change [2]

| Step | Effort | Owner | Until |
| :--- | ---: | :--- | :--- |
| Two pages for each of the four other internal frameworks | 12 days, from the 25 | Owning teams | 18 December 2026 |
| Tests under ten minutes in the six slowest repositories | 40 days, 13 of them from the 25 | Fulfilment, pricing | 31 March 2027 |
| Set of tasks: replace a third each quarter, keep a third unseen | 3 days a quarter | Platform team | Each quarter |
| Repeat this comparison, with agent C in a container if available | 8 days | Checkout architect | September 2027 |

This evaluation took 17 days of work and about 1,400 euros for 864 runs [2]. The tasks are the lasting part of it.

<a id="sec-risks"></a>

# Risks and Mitigations

<a id="tbl-risks"></a>**Table 10.** Risks of the recommendation [3] [2]

| Risk | Mitigation | Owner |
| :--- | :--- | :--- |
| Our descriptions contain the solutions of the 48 tasks | 16 tasks nobody looks at; a third is new each quarter | Platform team |
| People use agent B or C privately | Approved tool within a day; reasons for each refusal | Head of engineering |
| Tests pass and the rule is broken | First question for each task: "Which rule could be broken here without a test noticing?" | Author of the change |
| A result becomes a belief | This page expires on 30 September 2027 | Checkout architect |
| Somebody quotes one number from this page (*added in July 2027*) | The sentence on what must not be concluded stands beside the figures | Checkout architect |

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 1.6: Worked Example — Mapping AI in Five Checkout Teams*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch01-ai-software-engineering-foundations.qmd
2. DocForge AI software engineering examples (2026). *Correct and incomplete: illustrative assumptions (cases/stance-and-evidence/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 2.6: Worked Example — Predicting Where an Agent Will Fail*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch02-how-models-and-coding-agents-behave.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 2.5: Benchmarks and Their Limits*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch02-how-models-and-coding-agents-behave.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 3.6: Worked Example — An Internal Experiment on Pull Requests*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch03-what-the-evidence-says.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 2.4: How Coding Agents Work*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch02-how-models-and-coding-agents-behave.qmd

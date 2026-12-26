# Quality Scenarios: Order Assistant

*Ten scenarios, each with a number, one place in the code and a test that counts*

2028-06-09
<a id="sec-business_drivers"></a>

# Business Drivers

The assistant answers customers in the web shop and employees in the contact centre. From the end of November to Christmas, it receives three times the usual load. The business and the team agreed on three figures: four seconds for 95% of the questions, 99.5% useful outcomes, and five cents for a solved concern at most [1].

Nobody has ever disputed these figures. **Both corrections of this document concern something that no figure mentioned: how often we do a thing.** In October 2027, one question became up to 27 calls. In May 2028, one change was evaluated four times until it was green. Each time, every single step was allowed.

This document follows [ISO/IEC 25010:2023, Product quality model](https://www.iso.org/standard/78176.html), [SEI ATAM utility tree (CMU/SEI-2000-TR-004) and Quality Attribute Workshop (CMU/SEI-2003-TR-016)](https://www.sei.cmu.edu/library/) and Bass, Clements and Kazman, Software Architecture in Practice, 4th edition (2021). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="tbl-qualities"></a>**Table 1.** Qualities and where they live [1]

| Quality | One number | One or two tactics | One place |
| :--- | :--- | :--- | :--- |
| Speed | 4 s for 95% | Parallel loading, short answers | Builder of the context, prompt |
| Cost | 5 cents for a solved concern | Reuse of the beginning, router | Bundle, router |
| Availability | 99.5% useful outcomes | One repetition, circuit breaker, facts without a model | Guard in the adapter |
| Change | 3 days for a model | Bundle, cases against the port | Adapter, pipeline |
| Observation | A trace in a minute | Basic data, common identity | Adapter |

The last column was the hardest. "Everywhere" had been our answer to availability, and it sounded responsible.

<a id="sec-utility_tree"></a>

# Utility Tree

<a id="tbl-utility-tree"></a>**Table 2.** Utility tree (importance, difficulty)

| Attribute | Refinement | ID | Scenario | Rating |
| :--- | :--- | :--- | :--- | :--- |
| **Functional suitability** | No loss in a critical rule | QS-09 | Changes a prompt or a tool or a model → A critical case that has become uncertain stops the change → A change that brings three cases to 70% is stopped with 96% probability; one case with 66% at once and 83% including the return by itself after the night | (H,H) |
| **Performance efficiency** | Answer in time | QS-01 | Asks a question about an order → A complete answer appears → 4 s for 95% and 8 s at most | (H,M) |
|   | Cost of a solved concern | QS-02 | Reads the bill of a month → Cost is shown for each solved concern and for each pull request → 5 cents at most | (M,M) |
| **Reliability** | Neighbours are not harmed | QS-05 | Uses its quota completely → The address check goes on → 0 orders wait for the address check; its 95% stay below 1 s | (H,M) |
|   | One question stays one question | QS-03 | Answers after 12 seconds in place of one → At most one repetition and only if the deadline allows it → At most 2 calls for one question and repetitions for at most 10% of the questions | (H,H) |
|   | Recovery without a wave | QS-10 | Returns after ten minutes without an answer; the second model is blocked for the last five → The questions return to the main model and no layer catches up on old ones → Five minutes later fewer than 1.05 calls for each question and 4 s for 95% | (H,H) |
|   | Way out within the deadline | QS-04 | Is slow or down for an hour → Status of the order from the database with a fixed sentence; for other questions a person is offered → 99.5% useful outcomes over the day | (H,H) |
| **Maintainability** | Change of a model | QS-07 | Ends a model → A new adapter passes the cases and shadow operation → 3 days of work at most | (M,M) |
|   | Change of a prompt | QS-06 | Opens a pull request → A comment shows the changed answers and a clear result → Result within 10 minutes | (H,M) |
|   | Trace of an answer | QS-08 | Asks why a customer read a sentence → The path of the answer is visible → Found within 1 minute with the number of the order | (M,L) |

QS-03, QS-04, QS-09 and QS-10 are rated high in importance and in difficulty. All four are about a protection, and all four can only be shown by letting something fail on purpose.

<a id="sec-scenarios"></a>

# Quality Attribute Scenarios

QS-01, QS-02, QS-04, QS-06, QS-07 and QS-08 are those of October. QS-03, QS-05 and QS-10 followed in November, and QS-09 in June.

<a id="tbl-scenario-stimulus"></a>**Table 3.** Scenarios: source, stimulus, artifact and environment

| ID | Source | Stimulus | Artifact | Environment |
| :--- | :--- | :--- | :--- | :--- |
| QS-03 | Supplier | Answers after 12 seconds in place of one | Every layer between the page and the supplier | Peak evening |
| QS-04 | Supplier | Is slow or down for an hour | Circuit breaker and answers from facts | Peak day |
| QS-09 | Developer | Changes a prompt or a tool or a model | Evaluation cases | Pull request |
| QS-10 | Supplier | Returns after ten minutes without an answer; the second model is blocked for the last five | Every layer and both pages | Afternoon; half of all questions |
| QS-01 | Customer | Asks a question about an order | Whole path from the page to the page | Peak day; three times the usual load |
| QS-05 | Order assistant | Uses its quota completely | Common access to models | Peak evening |
| QS-06 | Developer | Opens a pull request | Pipeline | Working day |
| QS-02 | Finance partner | Reads the bill of a month | Prompt and router | Normal operation |
| QS-07 | Supplier | Ends a model | Adapter and bundle | Announced end of support |
| QS-08 | Customer service | Asks why a customer read a sentence | Records of all steps | Any time within 30 days |

<a id="tbl-scenario-response"></a>**Table 4.** Scenarios: response and response measure

| ID | Response | Response measure | Rating |
| :--- | :--- | :--- | :--- |
| QS-03 | At most one repetition and only if the deadline allows it | At most 2 calls for one question and repetitions for at most 10% of the questions | (H,H) |
| QS-04 | Status of the order from the database with a fixed sentence; for other questions a person is offered | 99.5% useful outcomes over the day | (H,H) |
| QS-09 | A critical case that has become uncertain stops the change | A change that brings three cases to 70% is stopped with 96% probability; one case with 66% at once and 83% including the return by itself after the night | (H,H) |
| QS-10 | The questions return to the main model and no layer catches up on old ones | Five minutes later fewer than 1.05 calls for each question and 4 s for 95% | (H,H) |
| QS-01 | A complete answer appears | 4 s for 95% and 8 s at most | (H,M) |
| QS-05 | The address check goes on | 0 orders wait for the address check; its 95% stay below 1 s | (H,M) |
| QS-06 | A comment shows the changed answers and a clear result | Result within 10 minutes | (H,M) |
| QS-02 | Cost is shown for each solved concern and for each pull request | 5 cents at most | (M,M) |
| QS-07 | A new adapter passes the cases and shadow operation | 3 days of work at most | (M,M) |
| QS-08 | The path of the answer is visible | Found within 1 minute with the number of the order | (M,L) |

<a id="sec-counting"></a>

# Why Nobody Had Counted

**The evening of 28 October 2027.** The supplier did not fail. It answered after 12 seconds in place of one. The library gave up after ten seconds and tried three times. The gateway did the same around it, and our runtime did the same around the gateway [1].

<a id="fig-layers"></a>

![Three steps. The runtime receives one question of a customer and makes up to three attempts. The gateway makes three attempts for each of them, so nine. The library makes three for each of these, so 27 calls reach a supplier that is slow because of high load.](draft_files/diagram-1.svg)

Figure 1. Steps diagram: Three careful layers, one question

<a id="tbl-evening"></a>**Table 5.** 35 minutes in which 2,400 customers saw three dots [1]

| | What happened | Why the protection did not help |
| :--- | :--- | :--- |
| Quota | Exhausted after four minutes | Every layer used it |
| Circuit breaker | Stayed closed | It counted errors, and the calls had not ended yet |
| Second model | Its quota lasted 50 seconds | The wave of calls went with us |
| Answers from facts | Never reached | The customer's time was over, and nobody had passed the deadline on |
| Address check | Failed too; 900 parcels late | It shared the quota |

The evening cost 1,900 euros for answers that nobody received. Every layer had been reviewed, tested and praised. The attempts of the library were its default, on page 40 of the documentation [1].

**We had been warned, by ourselves.** The design of the runtime of 18 June says that nobody had counted the repetitions below it, and that we would draw the path by 30 September. The date passed, because everybody was busy with the goals for the peak [2]. An open point in a document is no alarm.

<a id="sec-removed"></a>

## What we removed

The work after the incident took nine days, and most of it consisted of removing things [1]. One repetition was overlooked: for an employee of the contact centre, the 27 calls could be 54.

<a id="tbl-removed"></a>**Table 6.** One place for repetitions [1] [3]

| Layer | Until October | Since 12 November |
| :--- | :--- | :--- |
| Library | Three attempts of ten seconds | None; it receives the time that is left |
| Gateway | Three attempts | None; separate shares of the quota |
| Adapter | Nothing | **One repetition,** only if time is left, and never for more than 10% of the questions |
| Page of the contact centre | One repetition after ten seconds, also when facts had come; unknown to us until 23 November | None since 23 November |
| Runtime | Three attempts, then the second model | One call of the adapter |
| Circuit breaker | Counts errors | Counts slow answers as errors |
| Deadline | Each layer its own | Eight seconds from the page, passed on to everybody |

<a id="sec-fitness_functions"></a>

# Fitness Functions

<a id="tbl-fitness-functions"></a>**Table 7.** Fitness functions

| ID | Fitness function | Automated | Measure it protects |
| :--- | :--- | :--- | :--- |
| QS-03 | A stand-in for the supplier that never answers counts the calls that arrive, starting from the page of each consumer; a load test checks the limit of 10% | Yes | At most 2 calls for one question and repetitions for at most 10% of the questions |
| QS-04 | Each month for 5% of the questions, in turn: main model slowed to 12 seconds, main model blocked; time until the breaker opens and useful outcomes are recorded; each October the second model takes the full load for ten minutes | No | 99.5% useful outcomes over the day |
| QS-09 | Planted decline each month | Yes | A change that brings three cases to 70% is stopped with 96% probability; one case with 66% at once and 83% including the return by itself after the night |
| QS-10 | Exercise each October and before every freeze | No | Five minutes later fewer than 1.05 calls for each question and 4 s for 95% |
| QS-01 | Load test with recorded waiting times of the supplier at three times the load | Yes | 4 s for 95% and 8 s at most |
| QS-05 | Load test of the assistant while the address check is measured | Yes | 0 orders wait for the address check; its 95% stay below 1 s |
| QS-06 | Duration of the gate | Yes | Result within 10 minutes |
| QS-02 | Cost from the records of each call; shown in every pull request | Yes | 5 cents at most |
| QS-07 | Second adapter answers 3% of the questions | Yes | 3 days of work at most |
| QS-08 | A sample each month | No | Found within 1 minute with the number of the order |

**QS-03 has the simplest test of all.** A stand-in for the supplier never answers. The test asks one question and counts the calls that arrive. More than two, and the build is red [1]. At first it began at the runtime. So it stayed green while the page of the contact centre repeated by itself, which only the exercise of 23 November showed. Since then it begins at the page of each consumer [2]. It took an hour to write. It would have found the 27 on any day of the summer.

**QS-09 is a test of the gate itself.** Once a month, a scheduled job opens a pull request that weakens a sentence in the prompt so that three critical cases are right in about 70% of the runs. The gate has to stop it. It will miss about one in 25. Because chance is involved, a second test does without it: a stand-in answers wrongly in the third attempt only. The gate has to be red each time, and the number of attempts has to be three. A single harmed case is stopped with 66%. If the night run sees it fail twice, the change goes back by itself, and if it fails once, three more attempts follow at once and another failure has the same effect [2].

<a id="sec-tradeoffs"></a>

# Trade-offs and Sensitivity Points

**Fewer repetitions mean more failures on good days.** With three layers, a single lost call was almost always repaired. With one repetition, about one question in 400 ends with an answer from facts [2]. For questions on the state of an order, this is still useful. For the others it is a failure, and it fits within the 0.5% that we permit ourselves. We prefer a small, steady loss to a rare and complete one.

**The deadline is a sensitivity point.** The parts of an answer took 5.8 seconds for the slowest 5% before we changed them, and 3.7 after it [4]. The first attempt may take four seconds, which is enough for more than 95% of all answers. A repetition needs about three. With a deadline of eight, there is time for one. With six, there would be none, and QS-03 and QS-04 would have to be calculated again.

**Speed against care.** The limit of 90 words saved a second, and users liked the shorter answers better [4]. A shorter answer also has less room for an exception to a rule. In February 2028, a new model filled the room that we had not given it, and its answers broke off. Since then, the length belongs to the bundle, and each new model is tested with long questions.

**The gate costs time and money on every change.** Three runs for each case take nine minutes in place of six. QS-06 permits ten minutes. A run costs about 11 euros in place of 3.70. We expect some 36 runs a month, more than before, since prompts are changed more often and one run in ten is measured again. That would be 400 euros in place of 90 in the spring, when there were 24, and the finance partner agreed. Testing the 44 critical cases 100 times cost 140 euros, once. It is paid again before each change of model [5] [2]. If the gate becomes slower, people begin to collect changes, and then nobody sees any more which of them did the damage.

<a id="sec-gaps"></a>

# What These Scenarios Do Not Cover

- **A supplier that answers quickly and wrongly.** QS-09 protects the critical cases that we know. The night run has 620 cases, and customers have more.
- **Load that we cause ourselves.** The contact centre may summarize old conversations at any time. Its share of the quota is limited, but its cost is not.
- **The loop of the agent.** It makes up to three attempts of its own to get a proposal from the model. It has its own share of the quota and its own count, which the design of the runtime describes.
- **Both suppliers at once.** Then one question in three has no answer but a person. We practised it on 23 and 24 November 2027, for five minutes, with half of the questions and at the usual load. We have never done it at the peak.

<a id="sec-review"></a>

# Review and Ownership

<a id="tbl-owners"></a>**Table 8.** Owners [2]

| Scenarios | Owner | Reviewed |
| :--- | :--- | :--- |
| QS-01, QS-02, QS-07, QS-08 | Ordering team | Every quarter |
| QS-03, QS-04, QS-05, QS-10 | Ordering team and platform team together | Every quarter, and each October before the peak |
| QS-06, QS-09 | Owner of the gate | Every month with the planted decline |

**The question for each review:** which of our protections does something repeatedly, and who counts?

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 9.6: Worked Example — Tactics for the Order Assistant*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch09-quality-attributes-of-model-backed-components.qmd
2. DocForge AI software engineering examples (2026). *Nobody had counted: illustrative assumptions (cases/evaluation-gate/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 9.3: Availability and Fallback Tactics*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch09-quality-attributes-of-model-backed-components.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 9.1: Latency and Streaming Tactics*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch09-quality-attributes-of-model-backed-components.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 10.6: Worked Example — An Evaluation Gate for Pull Requests*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch10-testing-and-evaluation-in-code.qmd

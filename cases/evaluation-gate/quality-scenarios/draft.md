---
title: "Quality Scenarios: Order Assistant"
subtitle: "Ten scenarios, each with a number, one place in the code and a test that counts"
doc_type: "quality-scenarios"
system: "Order assistant"
version: "2.1.0"
status: "Approved"
owner: "Ordering team"
language: "en"
date: "2028-06-09"
diagram_style: classic
data:
  scenarios: "data/scenarios.csv"
document_control:
  version: "2.1.0"
  status: "Approved"
  owner: "Ordering team"
  reviewers:
    - "Platform team"
    - "Checkout architect"
    - "Contact centre"
    - "Finance partner"
  approvers:
    - "Lead of the ordering team"
  history:
    - version: "1.0.0"
      date: "2027-10-08"
      author: "Ordering team"
      changes: "Goals agreed with the business for the second Christmas; every layer protects itself as well as it can"
    - version: "2.0.0"
      date: "2027-11-12"
      author: "Ordering team with the platform team"
      changes: "After the evening of 28 October: one tactic in one place for each quality; QS-03, QS-05 and QS-10 added; one repetition in total"
    - version: "2.1.0"
      date: "2028-06-09"
      author: "Ordering team"
      changes: "After the wrong period for club members in May: QS-09 added; the gate counts every run"
---

# Business Drivers {#sec-business_drivers}

The assistant answers customers in the web shop and employees in the contact centre. From the end of November to Christmas, it receives three times the usual load. The business and the team agreed on three figures: four seconds for 95% of the questions, 99.5% useful outcomes, and five cents for a solved concern at most [@gate-handbook-9-6].

Nobody has ever disputed these figures. **Both corrections of this document concern something that no figure mentioned: how often we do a thing.** In October 2027, one question became up to 27 calls. In May 2028, one change was evaluated four times until it was green. Each time, every single step was allowed.

<!-- standards -->

| Quality | One number | One or two tactics | One place |
| :--- | :--- | :--- | :--- |
| Speed | 4 s for 95% | Parallel loading, short answers | Builder of the context, prompt |
| Cost | 5 cents for a solved concern | Reuse of the beginning, router | Bundle, router |
| Availability | 99.5% useful outcomes | One repetition, circuit breaker, facts without a model | Guard in the adapter |
| Change | 3 days for a model | Bundle, cases against the port | Adapter, pipeline |
| Observation | A trace in a minute | Basic data, common identity | Adapter |

: Qualities and where they live [@gate-handbook-9-6] {#tbl-qualities}

The last column was the hardest. "Everywhere" had been our answer to availability, and it sounded responsible.

# Utility Tree {#sec-utility_tree}

<!-- utility-tree -->

QS-03, QS-04, QS-09 and QS-10 are rated high in importance and in difficulty. All four are about a protection, and all four can only be shown by letting something fail on purpose.

# Quality Attribute Scenarios {#sec-scenarios}

QS-01, QS-02, QS-04, QS-06, QS-07 and QS-08 are those of October. QS-03, QS-05 and QS-10 followed in November, and QS-09 in June.

<!-- scenario-catalog -->

# Why Nobody Had Counted {#sec-counting}

**The evening of 28 October 2027.** The supplier did not fail. It answered after 12 seconds in place of one. The library gave up after ten seconds and tried three times. The gateway did the same around it, and our runtime did the same around the gateway [@gate-handbook-9-6].

```diagram
type: steps
id: fig-layers
title: "Three careful layers, one question"
alt: "Three steps. The runtime receives one question of a customer and makes up to three attempts. The gateway makes three attempts for each of them, so nine. The library makes three for each of these, so 27 calls reach a supplier that is slow because of high load."
items:
  - {label: "Runtime", text: "3 attempts for 1 question"}
  - {label: "Gateway", text: "3 for each: 9"}
  - {label: "Library", text: "3 for each: 27 calls"}
```

| | What happened | Why the protection did not help |
| :--- | :--- | :--- |
| Quota | Exhausted after four minutes | Every layer used it |
| Circuit breaker | Stayed closed | It counted errors, and the calls had not ended yet |
| Second model | Its quota lasted 50 seconds | The wave of calls went with us |
| Answers from facts | Never reached | The customer's time was over, and nobody had passed the deadline on |
| Address check | Failed too; 900 parcels late | It shared the quota |

: 35 minutes in which 2,400 customers saw three dots [@gate-handbook-9-6] {#tbl-evening}

The evening cost 1,900 euros for answers that nobody received. Every layer had been reviewed, tested and praised. The attempts of the library were its default, on page 40 of the documentation [@gate-handbook-9-6].

**We had been warned, by ourselves.** The design of the runtime of 18 June says that nobody had counted the repetitions below it, and that we would draw the path by 30 September. The date passed, because everybody was busy with the goals for the peak [@gate-assumptions]. An open point in a document is no alarm.

## What we removed {#sec-removed}

The work after the incident took nine days, and most of it consisted of removing things [@gate-handbook-9-6]. One repetition was overlooked: for an employee of the contact centre, the 27 calls could be 54.

| Layer | Until October | Since 12 November |
| :--- | :--- | :--- |
| Library | Three attempts of ten seconds | None; it receives the time that is left |
| Gateway | Three attempts | None; separate shares of the quota |
| Adapter | Nothing | **One repetition,** only if time is left, and never for more than 10% of the questions |
| Page of the contact centre | One repetition after ten seconds, also when facts had come; unknown to us until 23 November | None since 23 November |
| Runtime | Three attempts, then the second model | One call of the adapter |
| Circuit breaker | Counts errors | Counts slow answers as errors |
| Deadline | Each layer its own | Eight seconds from the page, passed on to everybody |

: One place for repetitions [@gate-handbook-9-6] [@gate-handbook-9-3] {#tbl-removed}

# Fitness Functions {#sec-fitness_functions}

<!-- fitness-functions -->

**QS-03 has the simplest test of all.** A stand-in for the supplier never answers. The test asks one question and counts the calls that arrive. More than two, and the build is red [@gate-handbook-9-6]. At first it began at the runtime. So it stayed green while the page of the contact centre repeated by itself, which only the exercise of 23 November showed. Since then it begins at the page of each consumer [@gate-assumptions]. It took an hour to write. It would have found the 27 on any day of the summer.

**QS-09 is a test of the gate itself.** Once a month, a scheduled job opens a pull request that weakens a sentence in the prompt so that three critical cases are right in about 70% of the runs. The gate has to stop it. It will miss about one in 25. Because chance is involved, a second test does without it: a stand-in answers wrongly in the third attempt only. The gate has to be red each time, and the number of attempts has to be three. A single harmed case is stopped with 66%. If the night run sees it fail twice, the change goes back by itself, and if it fails once, three more attempts follow at once and another failure has the same effect [@gate-assumptions].

# Trade-offs and Sensitivity Points {#sec-tradeoffs}

**Fewer repetitions mean more failures on good days.** With three layers, a single lost call was almost always repaired. With one repetition, about one question in 400 ends with an answer from facts [@gate-assumptions]. For questions on the state of an order, this is still useful. For the others it is a failure, and it fits within the 0.5% that we permit ourselves. We prefer a small, steady loss to a rare and complete one.

**The deadline is a sensitivity point.** The parts of an answer took 5.8 seconds for the slowest 5% before we changed them, and 3.7 after it [@gate-handbook-9-1]. The first attempt may take four seconds, which is enough for more than 95% of all answers. A repetition needs about three. With a deadline of eight, there is time for one. With six, there would be none, and QS-03 and QS-04 would have to be calculated again.

**Speed against care.** The limit of 90 words saved a second, and users liked the shorter answers better [@gate-handbook-9-1]. A shorter answer also has less room for an exception to a rule. In February 2028, a new model filled the room that we had not given it, and its answers broke off. Since then, the length belongs to the bundle, and each new model is tested with long questions.

**The gate costs time and money on every change.** Three runs for each case take nine minutes in place of six. QS-06 permits ten minutes. A run costs about 11 euros in place of 3.70. We expect some 36 runs a month, more than before, since prompts are changed more often and one run in ten is measured again. That would be 400 euros in place of 90 in the spring, when there were 24, and the finance partner agreed. Testing the 44 critical cases 100 times cost 140 euros, once. It is paid again before each change of model [@gate-handbook-10-6] [@gate-assumptions]. If the gate becomes slower, people begin to collect changes, and then nobody sees any more which of them did the damage.

# What These Scenarios Do Not Cover {#sec-gaps}

- **A supplier that answers quickly and wrongly.** QS-09 protects the critical cases that we know. The night run has 620 cases, and customers have more.
- **Load that we cause ourselves.** The contact centre may summarize old conversations at any time. Its share of the quota is limited, but its cost is not.
- **The loop of the agent.** It makes up to three attempts of its own to get a proposal from the model. It has its own share of the quota and its own count, which the design of the runtime describes.
- **Both suppliers at once.** Then one question in three has no answer but a person. We practised it on 23 and 24 November 2027, for five minutes, with half of the questions and at the usual load. We have never done it at the peak.

# Review and Ownership {#sec-review}

| Scenarios | Owner | Reviewed |
| :--- | :--- | :--- |
| QS-01, QS-02, QS-07, QS-08 | Ordering team | Every quarter |
| QS-03, QS-04, QS-05, QS-10 | Ordering team and platform team together | Every quarter, and each October before the peak |
| QS-06, QS-09 | Owner of the gate | Every month with the planted decline |

: Owners [@gate-assumptions] {#tbl-owners}

**The question for each review:** which of our protections does something repeatedly, and who counts?

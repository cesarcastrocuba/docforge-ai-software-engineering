---
title: "Production Readiness Review: Order Assistant Before the Peak"
subtitle: "The panel asks each protection how often it acts"
doc_type: "readiness"
service: "Order assistant for customers and contact centre"
review_date: "2027-11-18"
launch_date: "2027-11-26"
decision: "go-with-conditions"
reviewers:
  - "Lead of the ordering team"
  - "Lead of the platform team"
  - "Checkout architect"
  - "Head of the contact centre"
  - "Finance partner"
  - "On-call engineer of the evening of 28 October"
language: "en"
date: "2027-11-18"
diagram_style: classic
data:
  checklist: "data/checklist.csv"
document_control:
  version: "1.1.0"
  status: "Reviewed"
  owner: "Lead of the ordering team"
  reviewers:
    - "Checkout architect"
  approvers:
    - "Head of engineering"
  history:
    - version: "1.0.0"
      date: "2027-11-18"
      author: "Lead of the ordering team"
      changes: "Review one day before changes are frozen"
    - version: "1.1.0"
      date: "2028-01-14"
      author: "Lead of the ordering team"
      changes: "Note on the results of the peak and on an error in the table of layers"
---

# Summary and Decision {#sec-summary_and_decision}

**Go, with conditions, for the peak from Friday, 26 November, to 6 January.** Changes are frozen from tomorrow evening.

Three weeks ago, this panel would have said "go" without conditions. Every layer had retries, a circuit breaker and a second model. Then the supplier became slow for an evening, and 2,400 customers looked at three dots for 35 minutes [@gate-handbook-9-6]. A message about the autumn sale had doubled the usual evening load to some 70 questions a minute, those of callers included. Nobody got beyond a first question. The peak will bring 100 [@gate-assumptions].

Since then, none of the three layers repeats any more on its own. The adapter may repeat once, if there is time. One question causes at most two calls, and a test counts them. In the exercise of Tuesday, with a slow supplier for 5% of the questions, 249 of 250 questions concerned received something useful within eight seconds [@gate-assumptions].

**"Useful" includes facts without a model,** but only for questions on the state of an order. That is two of three questions. For all others, the way to a person is offered, and it counts as a failure. The share of facts is reported beside the figure [@gate-assumptions].

**One item is not met.** The second model can carry 40% of the peak and not all of it. Behind it stand answers from facts, and since November they are reached. They do not suffice for every question. **If the main model failed in the busiest hour, one question in five would go unanswered,** and the day's goal would be lost after a quarter of an hour. The larger quota is therefore the first condition. Until it is confirmed, the head of engineering accepts this risk by name, after hearing the contact centre.

<!-- standards -->

# Scope and Service Description {#sec-scope_and_service}

| | |
| :--- | :--- |
| **What it does** | Answers questions about orders and prepares returns, for customers and for employees of the contact centre |
| **Usual load** | About 20,000 questions a day in 5,000 conversations: 1,500 with customers, and 3,500 in the contact centre, where employees have used it in each call since August [@gate-assumptions] |
| **Expected peak** | Three times that [@gate-handbook-9-6], about 60,000 on the strongest day |
| **Goals** | 4 seconds for 95%, 99.5% useful outcomes, 5 cents for a solved concern [@gate-handbook-9-6] |
| **Depends on** | Main supplier, second supplier, common access to models, Order service |
| **Not part of this review** | The agent that decides on difficult returns; the behaviour of the shop itself |

: The service {#tbl-service}

```diagram
type: dataflow
id: fig-ways
title: "Three ways to an answer, one deadline"
alt: "The page sends a question with a deadline of eight seconds to the adapter. The guard in the adapter calls the main model once and repeats at most once. If the circuit breaker is open, the guard uses the second model as far as its quota lasts. Otherwise it takes facts from the Order service with a fixed sentence. Each way ends in an answer on the page."
elements:
  - {id: page, kind: external, label: "Page or contact centre", at: [0, 1]}
  - {id: guard, kind: process, label: "Guard in the adapter", at: [1, 1]}
  - {id: main, kind: external, label: "Main model", at: [2, 0]}
  - {id: second, kind: external, label: "Second model", at: [2, 1]}
  - {id: facts, kind: store, label: "Facts from the order", at: [2, 2]}
relations:
  - {from: page, to: guard, label: "Question, 8 s"}
  - {from: guard, to: main, label: "1 call, 1 repetition"}
  - {from: guard, to: second, label: "Breaker open"}
  - {from: guard, to: facts, label: "Little time left"}
```

# Review Method {#sec-review_method}

The panel met on 16 and 18 November. On Tuesday it watched the exercise, and on Thursday it read the checklist. The platform lead had asked for one change in the method: "Each of us had done it right" [@gate-handbook-9-6]. A list on which each team ticks its own layer would have been green in October.

**We therefore follow one question through all layers,** and ask four things at each stop.

| Layer | How many attempts? | How long at most? | Who pays for the quota? | What does it do when it is slow? |
| :--- | ---: | :--- | :--- | :--- |
| Page | 1 | 8 s | | Shows the answer from facts |
| Runtime | 1 | What is left | | Passes on |
| Adapter | 2 | 4 s for the first, 3 s for the second | Assistant, own share | Opens the breaker |
| Gateway | 1 | What is left | Separate shares | Passes on |
| Library | 1 | What is left | | Ends the call |
| **Together** | **2** | **8 s** | | |

: One question on its way; the last line is a product and no sum [@gate-assumptions] {#tbl-path}

A question is what a person types. In October, the second column had contained 3, 3 and 3. Nobody had seen them in one table.

# Results by Pillar {#sec-results_by_pillar}

<!-- readiness-summary -->

**Reliability.** The exercise ran for three hours on Tuesday afternoon, with about 5,000 questions, 250 of them in the group concerned. It used the case of October and not the case of the textbook: a supplier that is slow and does not fail. The breaker opened after the third question without an answer in time, two minutes after the start. These three customers waited seven seconds and then read the facts of their order. The second model answered 246. For facts, the load test is therefore the better evidence. A fourth received nothing, because the order had no number yet [@gate-assumptions].

**Performance.** The load test repeats waiting times that were recorded in October, the bad evening included. An earlier test had used a stand-in that always answered after one second. It had confirmed our design each time.

**Operational excellence.** The monthly exercises found something in five of nine [@gate-handbook-9-3]. Once, the second model answered in English, whatever the language of the customer. Once, the form led to a page that marketing had moved. A way out that nobody uses falls into disrepair, and OE-03 is open because we have still only repaired the last case and not the kind of case.

# Open Items and Conditions {#sec-open_items}

<!-- readiness-open-items -->

1. **RE-04, the second model.** If the larger quota is not confirmed by Wednesday, 24 November, the guard sends at most 40% of the peak there. All other questions receive an answer from facts at once. Nobody waits for a model that has no room. But facts help with two of three questions only. Of the 60%, a third remains, so 20% of all questions: about 20 a minute in the busiest hour, when 100 arrive. The goal permits 300 failures on the strongest day, which would be used up after 15 minutes. About six of the 20 come from customers. At four minutes each, they would occupy 24 people. The contact centre can put 20 more on call from 26 November, and the rest would be called back the same day. The other 14 come from employees in a call, who look the answer up themselves. Each of these calls takes two or three minutes longer, which occupies about 35 employees more. Together that is some 60 people, against 20 on call. The queue gives way first, and the form second. The load test of 15 November sent the whole peak to the answers from facts for ten minutes, and 95% had their answer within 1.2 seconds [@gate-assumptions].
2. **RE-05, the wave afterwards.** What we have seen does not suffice. A block on 10 June at six in the morning met almost nobody, and the outage of 21 September met the old code with its three layers. On Tuesday, 23 November, at three in the afternoon, the main model is therefore blocked for ten minutes for half of all questions. In the last five of them, the second model is blocked as well, so that facts and pages have to carry the load. About 23 questions will then have no answer. The contact centre has agreed and has people ready, and it can end the exercise at any time. We count calls for each question that a person has typed, at the page, during the block and after it. Passed means: five minutes after its return, there are fewer than 1.05 calls for each question, and 95% of the answers arrive within four seconds. This shows recovery at 14 questions a minute and not at 100. The rest of the risk remains, and signal and switch are there for it. If the exercise fails, the main model gets its questions back in steps of 10%, by a switch and by hand, for the whole peak. A repair in the code would be an exception to the freeze, and the head of engineering decides on it the same day.
3. **OE-03, pages behind the way out.** A daily test opens the form and the order page in all languages, from 22 November.
4. **OE-04, the evaluation.** During the freeze, nobody changes a prompt, so the condition is the freeze itself. From 7 January until the gate is in force, the lead of the ordering team merges no prompt without the full evaluation, started by hand. Two of the last five incidents would have been found by an evaluation that nobody had started [@gate-handbook-10-6]. The gate for pull requests is therefore our next work. Its design begins on 6 December, and it goes live after the freeze.

**The go/no-go rule.** An open item with high risk and the status "not met" blocks the launch, unless somebody accepts the risk by name, knows its size, and has a date by which it ends. For RE-04, this is the head of engineering, for the whole peak if the quota is refused on 24 November. "No" would not cancel the peak: customers would come and find a form.

**An objection on the record.** The platform lead wanted to reserve more capacity at the main supplier, for 28,000 euros. The panel declined [@gate-assumptions]. More capacity would not have helped on 28 October, because 27 calls for each question use up any quota. The reserve of 3.4 times the usual load is enough, as long as the count holds.

# During the Peak {#sec-peak}

| Signal | Level | What happens | Who decides |
| :--- | :--- | :--- | :--- |
| Calls for each question | Above 1.05 in five minutes | Warning; look for the reason | On-call engineer |
| Calls for each question | Above 1.15 in five minutes | The cap of 10% has failed, or another layer repeats: every repetition is switched off, and the gateway rejects a question whose number it has seen | Automatic; on-call engineer looks for the layer, and bypasses the main model only if its quota runs out |
| Useful outcomes | Below 99% in 15 minutes | Answers from facts for all simple questions | On-call engineer |
| Cost | 150 euros in an hour | Alarm; look at the calls for each question | On-call engineer |
| Way out in use | More than an hour | Note on the page; contact centre receives more staff | Head of the contact centre |
| Address check | Any order that waits | The assistant gives up its share | On-call engineer |

: Signals during the peak [@gate-assumptions] {#tbl-signals}

**The way back.** Until 6 January, the code is frozen, and every part of the protection has a switch: repetition, second model, answers from facts, share of each quota. If the assistant as a whole does harm, the person on duty turns it off, and the page shows the state of the order and the form. This rollback was used in the exercise and took eight seconds [@gate-assumptions].

**The first signal is new.** On a good day it stands at 1.01. On 28 October, it would have risen above 5 within two minutes, long before the first customer complained [@gate-assumptions].

# Sign-off {#sec-sign_off}

| Role | Decision |
| :--- | :--- |
| Head of engineering | Go with the four conditions; accepts the risk of RE-04 with its size; decides on exceptions to the freeze |
| Lead of the ordering team | Go; owns the test that counts calls |
| Lead of the platform team | Go; objection recorded above; owns RE-04 and RE-05 |
| Checkout architect | Go; owns the page with all layers |
| Head of the contact centre | Go; was heard on RE-04 and agreed to the exercise of 23 November; 14 more employees on the evenings of the first week |
| Finance partner | Go |
| On-call engineer of 28 October | Go; asked for the first signal in @tbl-signals |

: Decisions on 18 November 2027 {#tbl-signoff}

*Added on 14 January 2028.* On the strongest day, the assistant received 61,000 questions, with 99.6% useful outcomes, 1.1% of them facts without a model [@gate-assumptions]. That includes an hour in which the supplier was disturbed. 95% of the questions were answered within 3.6 seconds, and a solved concern cost 4.1 cents [@gate-handbook-9-6]. The larger quota had been confirmed on 23 November. The exercise of that day failed at first. It found a wave of delayed repetitions from the page of the contact centre, which was removed by the evening. The exercise was repeated on 24 November and passed, with 1.02 calls for each question. **So @tbl-path had been wrong.** It is left as it was on 18 November. On the team's own page with all layers (OE-01), the page of the contact centre has a row now. It took facts for a failure and asked the same question again after ten seconds, so that a question of an employee in October could cause up to 54 calls and not 27. We had one row for both pages, and had asked one team. The test that counts calls had stayed green, because it began behind the page. It now begins at the page. The head of engineering permitted this exception to the freeze [@gate-assumptions].

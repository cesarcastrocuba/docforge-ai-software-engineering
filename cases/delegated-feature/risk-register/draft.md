---
title: "Risk Register: A Feature Built by Agents"
subtitle: "Twelve risks of delegated work, and the one that was described wrongly"
doc_type: risk-register
initiative: "Same-day collection"
version: "1.1.0"
status: active
owner: "Checkout architect"
review_date: "2028-10-06"
scale: 5
language: en
date: "2028-10-06"
data:
  items: "data/items.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Checkout architect"
  reviewers:
    - "Product owner of the order process"
    - "Ordering, fulfilment and storefront teams"
    - "Store organization"
    - "Security engineering"
  approvers:
    - "Head of engineering"
  history:
    - version: "1.0.0"
      date: "2028-06-19"
      author: "Checkout architect"
      changes: "Eleven risks before the first task"
    - version: "1.1.0"
      date: "2028-10-06"
      author: "Checkout architect"
      changes: "After the regional holiday of 27 September: R-01 described anew and scored higher; R-06 extended; R-12, A-01 and I-02 added; results of the treatments so far"
---

# Context and Scope {#sec-context_and_scope}

Three teams have built same-day collection for 220 stores in seven and a half weeks. Agents wrote most of the code from a specification of four pages [@del-handbook-12-6]. This register asks what that way of working can do to customers, stores and our own knowledge of the code.

It is not a list of all risks of the feature. Load, payment and the usual faults of software are treated where they always are. R-08 to R-10 are here because the first attempt failed at one of them, and stores have to live with the others.

**Six of the twelve risks had happened to us before,** in other work, and five happened in this feature: R-01, R-06, R-10, R-11 and R-12. We did not have to imagine them.

| Risk | What happened | Since then |
| :--- | :--- | :--- |
| R-02 | "Just rename the status field": 31 repositories received events without it, and for three hours no new orders were packed | A fifth question before each delegation: who else reads this? [@del-handbook-11-6] |
| R-03 | One line on an old payment client was obeyed for five weeks after it had become wrong; 3,400 partial refunds failed | Temporary lines carry a date and a condition [@del-handbook-13-6] |
| R-04 | A special path for one test: 1,900 customers paid too much in the summer sale | Hidden cases and properties; a comparison with zero cases is red [@del-handbook-14-6] |
| R-05, R-06 | 1,900 lines approved in about four minutes, among them a package nine days old; 41,000 sessions were affected | Size as a barrier; new packages turn a change red [@del-handbook-15-6] |
| R-08 | Three meanings of "available" in 2027 | One function, one owner [@del-handbook-12-6] |

: Where the risks come from {#tbl-origin}

<!-- standards -->

# Risk Criteria {#sec-risk_criteria}

Likelihood and impact go from 1 to 5, and the score is their product. 15 and more is high, 6 to 14 medium.

| Value | Likelihood within a year, with today's protection | Impact |
| ---: | :--- | :--- |
| 1 | We would be surprised | Noticed only by us |
| 2 | Possible | Single customers, repaired the same day |
| 3 | Would not surprise us | Hundreds of customers, or a store for a day |
| 4 | More likely than not | More than a thousand customers, or a promise broken in many stores; can be put right |
| 5 | Practically certain | Money, goods or data of many customers lost for good |

: Scale; the scores are judgements of the seven owners and not measurements [@del-assumptions] {#tbl-scale}

A risk that has happened to us can still have a low likelihood now, because something was done about it.

**What we accept.** The head of engineering accepts a high risk only with a date by which its treatment works. A risk of lost customer data is never retained without treatment, and the head of engineering signs what remains.

# Register Summary {#sec-register_summary}

<!-- risk-summary -->

<!-- raid-log -->

# Risks {#sec-risks}

<!-- risk-matrix -->

<!-- risk-register -->

## R-01 was on the list, and it was the wrong risk {#sec-r01}

On 19 June, R-01 read: "An agent misunderstands a rule." Likelihood 3, impact 3, treated by clear sentences, examples and reading aloud. All of that was done, and it worked: no misunderstood rule reached a customer.

On 27 September, 190 orders were accepted for 23 stores that were closed for a regional holiday [@del-handbook-12-6]. The rule on opening hours was read correctly. That the source could have no answer stood nowhere. **We had protected ourselves against a wrong reading, and what we met was silence.** A treatment for one does nothing for the other. The clearer the text, the less anybody looks for what is missing in it.

R-01 now describes silence. Its likelihood is 4, since a text of four pages leaves many things open, and it is meant to. Its impact is 4: the next gap may concern all stores.

## R-12 is new {#sec-r12}

The same incident showed a second thing. The text defines "ready" as scanned by an employee, and rule 18 sent the message "ready" by the clock. An agent has the order to stop at a contradiction. It did not notice this one, and neither did three teams. **A rule that says "stop at a contradiction" helps only against contradictions that somebody sees.**

# Assumptions {#sec-assumptions}

**A-01 is the assumption that we did not know we had.** Everybody took it for granted that the store service knows when a store is closed. It knew regular hours and national holidays. For a regional one it supplied nothing [@del-handbook-12-6]. From now on, we ask the owner of each source: for which cases do you have no answer, and what do we receive then? The action SC-11 of the postmortem makes a list of it.

A-02 is still open for 208 stores. The feature has worked there for seven weeks, but nobody has looked at how long an order takes to the device.

# Issues {#sec-issues}

**I-01 is late, and it costs more than it seems.** As long as nobody pays for a missing item, no store has a reason to correct its stock. In August and September, 2.1% of the orders had at least one missing item [@del-assumptions]. On 11 August, the start was decided with a rule for the time in between: nothing is charged to a store. For I-02, no such rule was written down, which was our mistake. **It is just as old.** A manager who does not know whether a pause counts against the store will wait too long. The trigger for open questions in @tbl-triggers is new, and both are its first cases: the two heads decide by 20 October. Until then, a pause does not count.

# Dependencies {#sec-dependencies}

D-01 has to be shown again before the changes are frozen, with the load of Christmas. D-02 is in force.

# Technical Debt {#sec-technical_debt}

T-01 is retained until spring. Joining the two reservations now would change code that everybody has just learned.

# Treatment Plan {#sec-treatment_plan}

| Risk | Treatment | What it has shown by 6 October | Residual |
| :--- | :--- | :--- | ---: |
| **R-01** | Each pull request lists the assumptions of the agent, and a person approves each one or passes it on. Before approval, an agent is asked what the text does not say. By 13 October in all three repositories | Old text as a test: "regional holidays" in fourth place [@del-handbook-12-6] | 3 × 4 |
| R-02 | Script that searches all repositories for readers; contracts in a folder of their own, where an agent stops | Task 1: four readers of the order event found, two of them unknown to us | 1 × 4 |
| R-03 | Pipeline checks dates and names in the files with instructions | Two expired lines found and deleted | 1 × 4 |
| R-04 | Cases that only the pipeline knows, one property for each function | `collection_time` failed in a hidden case, a store that closes at 19:00, and was corrected | 1 × 4 |
| R-05 | Packages younger than 30 days are blocked; a new one needs two people | Three proposals: two not needed, one known and permitted | 1 × 5 |
| **R-06** | Three classes; at most 400 lines; two open pull requests for each engineer | Median for yellow 19 minutes. But line 88 was in a small change, and the comment was taken for an explanation | 3 × 4 |
| R-07 | Two people for each module explain it on a whiteboard; exercise in an unfamiliar module | Not begun | 2 × 4 |
| R-08 | One function; a rule in the pipeline forbids access to the stock tables from elsewhere | No second calculation | 1 × 4 |
| R-09 | Pause for a store; a limit of orders for each store and hour, first as rule 24 with the store organization by 20 October (above the limit, collection by rule 5), then built by the fulfilment team by 3 November; more people on four Saturdays; decision on I-02 | Not yet tested by a strong day | 3 × 4 |
| R-10 | Retained: a code works once, and the store organization carries the loss | Two cases in seven weeks, with a loss of 94 euros together | 5 × 2 |
| R-11 | The text of 2027 was removed from the folder and stands in the archive | An agent had cited it on the first day | 1 × 3 |
| R-12 | "Ready" follows the scan now; the question before approval also asks for contradictions | Old text as a test: the contradiction in ninth place | 2 × 4 |

: Treatments and results; the residual scores are expected and not measured [@del-assumptions] {#tbl-treatment}

**What is left to do for R-02 to R-05.** The treatments work in the repository of the ordering team. Until 10 November, they come to the other two. This is why their scores have not fallen yet.

**Why R-06 goes down only to 12.** A person had read the change with the assumption about the holidays and had approved it. The change was small, and they had time. The task said that everything was in the specification, so nothing gave them a reason to use this time. The comment was honest, and they did not see that it was a decision. No limit of size helps against that. The list of assumptions is therefore a treatment for R-06 as well: it puts the decision in front of the person who has to take it.

**What we do not do.** We do not go back to writing everything by hand. The first attempt failed at R-08 because of three meanings, and not because of who typed. More typing by people would not have prevented it [@del-assumptions].

# Monitoring and Review {#sec-monitoring_and_review}

| Trigger | What follows |
| :--- | :--- |
| A list of assumptions is empty three times in a row | A person reads the change with one question: what was not said? |
| A median of less than ten minutes for yellow changes | The team talks about its open work, not about persons |
| A question to an owner stays open for more than five days | It goes to the head of engineering and the head of the store organization together |
| Fewer than 90% of the last 30 orders of a store ready in time | Somebody calls on the same day. Without a remedy within two days, the store is switched off. From 3 November, its limit goes down first |
| Any order for a closed store | R-01 is opened again as an issue |

: Triggers [@del-assumptions] {#tbl-triggers}

The owners read the register every second Friday until the freeze on 17 November. From 20 November to 24 December, R-07 and R-09 are read every Monday, because they belong to these weeks. **They begin each time with the same question:** which of our risks is described in such a way that the next incident would not fit it?

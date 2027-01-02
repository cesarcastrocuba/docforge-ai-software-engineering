# Risk Register: A Feature Built by Agents

*Twelve risks of delegated work, and the one that was described wrongly*

2028-10-06
<a id="sec-context_and_scope"></a>

# Context and Scope

Three teams have built same-day collection for 220 stores in seven and a half weeks. Agents wrote most of the code from a specification of four pages [1]. This register asks what that way of working can do to customers, stores and our own knowledge of the code.

It is not a list of all risks of the feature. Load, payment and the usual faults of software are treated where they always are. R-08 to R-10 are here because the first attempt failed at one of them, and stores have to live with the others.

**Six of the twelve risks had happened to us before,** in other work, and five happened in this feature: R-01, R-06, R-10, R-11 and R-12. We did not have to imagine them.

<a id="tbl-origin"></a>**Table 1.** Where the risks come from

| Risk | What happened | Since then |
| :--- | :--- | :--- |
| R-02 | "Just rename the status field": 31 repositories received events without it, and for three hours no new orders were packed | A fifth question before each delegation: who else reads this? [2] |
| R-03 | One line on an old payment client was obeyed for five weeks after it had become wrong; 3,400 partial refunds failed | Temporary lines carry a date and a condition [3] |
| R-04 | A special path for one test: 1,900 customers paid too much in the summer sale | Hidden cases and properties; a comparison with zero cases is red [4] |
| R-05, R-06 | 1,900 lines approved in about four minutes, among them a package nine days old; 41,000 sessions were affected | Size as a barrier; new packages turn a change red [5] |
| R-08 | Three meanings of "available" in 2027 | One function, one owner [1] |

This document follows [ISO 31000:2018](https://www.iso.org/standard/65694.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-risk_criteria"></a>

# Risk Criteria

Likelihood and impact go from 1 to 5, and the score is their product. 15 and more is high, 6 to 14 medium.

<a id="tbl-scale"></a>**Table 2.** Scale; the scores are judgements of the seven owners and not measurements [6]

| Value | Likelihood within a year, with today's protection | Impact |
| ---: | :--- | :--- |
| 1 | We would be surprised | Noticed only by us |
| 2 | Possible | Single customers, repaired the same day |
| 3 | Would not surprise us | Hundreds of customers, or a store for a day |
| 4 | More likely than not | More than a thousand customers, or a promise broken in many stores; can be put right |
| 5 | Practically certain | Money, goods or data of many customers lost for good |

A risk that has happened to us can still have a low likelihood now, because something was done about it.

**What we accept.** The head of engineering accepts a high risk only with a date by which its treatment works. A risk of lost customer data is never retained without treatment, and the head of engineering signs what remains.

<a id="sec-register_summary"></a>

# Register Summary

<a id="tbl-risk-summary-kind"></a>**Table 3.** Items per kind

| Kind | Open | In progress | Closed | Total |
| :--- | ---: | ---: | ---: | ---: |
| Risk | 3 | 7 | 2 | 12 |
| Assumption | 1 | 0 | 1 | 2 |
| Issue | 2 | 0 | 0 | 2 |
| Dependency | 1 | 0 | 1 | 2 |
| Technical debt | 1 | 0 | 0 | 1 |
| **Total** | **8** | **7** | **4** | **19** |

<a id="tbl-risk-summary-band"></a>**Table 4.** Items per band

| Band | Open | In progress | Closed | Total |
| :--- | ---: | ---: | ---: | ---: |
| High | 1 | 2 | 0 | 3 |
| Medium | 3 | 5 | 0 | 8 |
| Low | 0 | 0 | 2 | 2 |
| Not scored | 0 | 0 | 0 | 0 |
| **Total** | **4** | **7** | **2** | **13** |

<a id="tbl-raid-assumptions"></a>**Table 5.** Recorded assumptions

| ID | Title | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| A-01 | The store service knows when a store is closed | Store organization | 2028-09-28 | Closed |
| A-02 | The devices of the employees reach the network everywhere | Fulfilment team lead | 2028-10-13 | Open |

<a id="tbl-raid-issues"></a>**Table 6.** Recorded issues

| ID | Title | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| I-01 | It is not decided who pays for a missing item | Store organization | 2028-10-20 | Open |
| I-02 | It is not decided whether a pause counts against a store | Store organization | 2028-10-20 | Open |

<a id="tbl-raid-dependencies"></a>**Table 7.** Recorded dependencies

| ID | Title | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| D-01 | The stock system answers within 200 milliseconds | Stock system team | 2028-11-10 | Open |
| D-02 | The pipeline blocks packages younger than 30 days | Platform team lead | 2028-06-19 | Closed |

<a id="sec-risks"></a>

# Risks

<a id="tbl-risk-matrix"></a>**Table 8.** Likelihood × impact matrix

| Likelihood \ Impact | 1 | 2 | 3 | 4 | 5 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 5 | — | R-10 | — | — | — |
| 4 | — | — | — | R-01, R-06, R-09 | — |
| 3 | — | T-01 | — | R-04, R-07, R-12 | — |
| 2 | — | — | — | R-02, R-03 | R-05 |
| 1 | — | — | R-11 | R-08 | — |

<a id="tbl-risk-register"></a>**Table 9.** Risks and technical debt by score

| ID | Title | Score | Band |
| :--- | :--- | ---: | :--- |
| R-01 | Silence is filled and nobody hears of it | 16 | High |
| R-06 | A change is approved without being understood | 16 | High |
| R-09 | Stores cannot keep two hours on strong days | 16 | High |
| R-04 | Code satisfies the check and not the rule | 12 | Medium |
| R-07 | Nobody can explain the code at Christmas | 12 | Medium |
| R-12 | The text contradicts itself and nobody stops | 12 | Medium |
| R-05 | An invented package is installed | 10 | Medium |
| R-10 | An order is handed to the wrong person | 10 | Medium |
| R-02 | A small change reaches further than anybody knows | 8 | Medium |
| R-03 | An outdated line is obeyed | 8 | Medium |
| T-01 | Two ways to collect with separate code | 6 | Medium |
| R-08 | Available means three things again | 4 | Low |
| R-11 | An agent finds the text of the first attempt | 3 | Low |

<a id="tbl-risk-treatment"></a>**Table 10.** Treatment, ownership and status

| ID | Treatment | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| R-01 | Reduce | Product owner of the order process | 2028-10-13 | In progress |
| R-06 | Reduce | Head of engineering | 2028-10-27 | In progress |
| R-09 | Reduce | Store organization | 2028-11-03 | Open |
| R-04 | Reduce | Fulfilment team lead | 2028-11-10 | In progress |
| R-07 | Reduce | Ordering team lead | 2028-11-10 | Open |
| R-12 | Reduce | Product owner of the order process | 2028-10-13 | In progress |
| R-05 | Avoid | Platform team lead | 2028-11-10 | In progress |
| R-10 | Retain | Store organization | 2029-01-31 | Open |
| R-02 | Reduce | Ordering team lead | 2028-11-10 | In progress |
| R-03 | Reduce | Checkout architect | 2028-11-10 | In progress |
| T-01 | Retain | Ordering team lead | 2029-03-30 | Open |
| R-08 | Avoid | Checkout architect | 2028-07-07 | Closed |
| R-11 | Avoid | Product owner of the order process | 2028-06-20 | Closed |

<a id="sec-r01"></a>

## R-01 was on the list, and it was the wrong risk

On 19 June, R-01 read: "An agent misunderstands a rule." Likelihood 3, impact 3, treated by clear sentences, examples and reading aloud. All of that was done, and it worked: no misunderstood rule reached a customer.

On 27 September, 190 orders were accepted for 23 stores that were closed for a regional holiday [1]. The rule on opening hours was read correctly. That the source could have no answer stood nowhere. **We had protected ourselves against a wrong reading, and what we met was silence.** A treatment for one does nothing for the other. The clearer the text, the less anybody looks for what is missing in it.

R-01 now describes silence. Its likelihood is 4, since a text of four pages leaves many things open, and it is meant to. Its impact is 4: the next gap may concern all stores.

<a id="sec-r12"></a>

## R-12 is new

The same incident showed a second thing. The text defines "ready" as scanned by an employee, and rule 18 sent the message "ready" by the clock. An agent has the order to stop at a contradiction. It did not notice this one, and neither did three teams. **A rule that says "stop at a contradiction" helps only against contradictions that somebody sees.**

<a id="sec-assumptions"></a>

# Assumptions

**A-01 is the assumption that we did not know we had.** Everybody took it for granted that the store service knows when a store is closed. It knew regular hours and national holidays. For a regional one it supplied nothing [1]. From now on, we ask the owner of each source: for which cases do you have no answer, and what do we receive then? The action SC-11 of the postmortem makes a list of it.

A-02 is still open for 208 stores. The feature has worked there for seven weeks, but nobody has looked at how long an order takes to the device.

<a id="sec-issues"></a>

# Issues

**I-01 is late, and it costs more than it seems.** As long as nobody pays for a missing item, no store has a reason to correct its stock. In August and September, 2.1% of the orders had at least one missing item [6]. On 11 August, the start was decided with a rule for the time in between: nothing is charged to a store. For I-02, no such rule was written down, which was our mistake. **It is just as old.** A manager who does not know whether a pause counts against the store will wait too long. The trigger for open questions in [Table 12](#tbl-triggers) is new, and both are its first cases: the two heads decide by 20 October. Until then, a pause does not count.

<a id="sec-dependencies"></a>

# Dependencies

D-01 has to be shown again before the changes are frozen, with the load of Christmas. D-02 is in force.

<a id="sec-technical_debt"></a>

# Technical Debt

T-01 is retained until spring. Joining the two reservations now would change code that everybody has just learned.

<a id="sec-treatment_plan"></a>

# Treatment Plan

<a id="tbl-treatment"></a>**Table 11.** Treatments and results; the residual scores are expected and not measured [6]

| Risk | Treatment | What it has shown by 6 October | Residual |
| :--- | :--- | :--- | ---: |
| **R-01** | Each pull request lists the assumptions of the agent, and a person approves each one or passes it on. Before approval, an agent is asked what the text does not say. By 13 October in all three repositories | Old text as a test: "regional holidays" in fourth place [1] | 3 × 4 |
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

**What is left to do for R-02 to R-05.** The treatments work in the repository of the ordering team. Until 10 November, they come to the other two. This is why their scores have not fallen yet.

**Why R-06 goes down only to 12.** A person had read the change with the assumption about the holidays and had approved it. The change was small, and they had time. The task said that everything was in the specification, so nothing gave them a reason to use this time. The comment was honest, and they did not see that it was a decision. No limit of size helps against that. The list of assumptions is therefore a treatment for R-06 as well: it puts the decision in front of the person who has to take it.

**What we do not do.** We do not go back to writing everything by hand. The first attempt failed at R-08 because of three meanings, and not because of who typed. More typing by people would not have prevented it [6].

<a id="sec-monitoring_and_review"></a>

# Monitoring and Review

<a id="tbl-triggers"></a>**Table 12.** Triggers [6]

| Trigger | What follows |
| :--- | :--- |
| A list of assumptions is empty three times in a row | A person reads the change with one question: what was not said? |
| A median of less than ten minutes for yellow changes | The team talks about its open work, not about persons |
| A question to an owner stays open for more than five days | It goes to the head of engineering and the head of the store organization together |
| Fewer than 90% of the last 30 orders of a store ready in time | Somebody calls on the same day. Without a remedy within two days, the store is switched off. From 3 November, its limit goes down first |
| Any order for a closed store | R-01 is opened again as an issue |

The owners read the register every second Friday until the freeze on 17 November. From 20 November to 24 December, R-07 and R-09 are read every Monday, because they belong to these weeks. **They begin each time with the same question:** which of our risks is described in such a way that the next incident would not fit it?

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 12.6: Worked Example — Specifying Click and Collect Changes*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch12-specification-driven-development.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 11.6: Worked Example — Choosing Modes for a Sprint*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch11-from-assistance-to-delegation.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 13.6: Worked Example — An AGENTS.md That Works*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch13-context-engineering-for-codebases.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 14.6: Worked Example — Verifying a Generated Discount Engine*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch14-verification-first-development.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 15.6: Worked Example — A Review Policy by Risk*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch15-code-review-and-ownership-of-generated-code.qmd
6. DocForge AI software engineering examples (2026). *Nobody heard what was missing: illustrative assumptions (cases/delegated-feature/assumptions.yaml)*.

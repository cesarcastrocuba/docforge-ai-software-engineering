# Incident Postmortem: Type K

*A branch that runs on one day a year*

2029-12-07
<a id="sec-summary"></a>

# Summary

On the last Friday in November 2029, the new pricing module sold articles below cost price without a limit for each customer. In less than eleven hours, 5,300 orders were above the limit. The loss was 173,000 euros [1].

The old module had the limit: `if (campaign.type == 'K' && qtyPerCust > campaign.lim)`. Type K stood for "Knaller", a kind of campaign invented in 2011. It runs on one day a year [1].

**We had found this line. We had even reported it.** It was one of 19 branches for which nobody knew a use, and the report called them "very likely dead". The list was sent to the department for approval. Nobody asked, and so the line was not taken over [1].

What saved the day was a decision that two of us had wanted to save money on: the old module was still able to run.

<a id="tbl-postmortem-metrics"></a>**Table 1.** Incident metrics

| Metric | Interval | Duration |
| :--- | :--- | ---: |
| Time to detect | Started → Detected | 10h 30m |
| Time to mitigate | Detected → Mitigated | 19m |
| Time to resolve | Mitigated → Resolved | 46d 11m |
| Total duration | Started → Resolved | 46d 11h |
| Impact duration | Started → Mitigated | 10h 49m |

Resolving includes the freeze for Christmas: until January, the old module answers for slice 8.

This document follows [Google SRE book, chapter 15 and appendix D](https://sre.google/sre-book/postmortem-culture/) and [The Site Reliability Workbook, chapter 10](https://sre.google/workbook/postmortem-culture/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-impact"></a>

# Impact

<a id="tbl-impact"></a>**Table 2.** Impact; the limit and the customers without an offer are ours [2]

| Measure | Value |
| :--- | :--- |
| Orders above the limit of two for each customer | 5,300 [1] |
| Largest order | 40 espresso machines to one dealer [1] |
| Loss | 173,000 euros, or about 33 euros for each of these orders [1] |
| Customers who found the offer sold out | About 2,900, from calls and searches |
| Wrong prices | None |

**All orders were delivered at the price shown** [1]. The head of the pricing department decided this at a quarter past twelve. For the 2,900 who came too late, the offer will be repeated in January, with a limit [2].

<a id="sec-contributing_factors"></a>

# Contributing Factors

[Table 3](#tbl-factors) follows the line from the recording to the customer. At each step, something was right.

<a id="tbl-factors"></a>**Table 3.** Eight steps [1] [2]

| Step | What was right | What was missing |
| :--- | :--- | :--- |
| Recording, January to March | Ten weeks, 14,000 cases chosen by variety | No November |
| 436 unreached branches | All of them examined; 417 explained | The question "When does it live?" |
| Logs of six months | Real use instead of opinions | April to September. No November again |
| Seasonal cases by hand | 61, for sales, clocks and taxes | The calendar of the business itself, with its campaigns |
| The report | Complete and honest: "very likely" | 19 questions, written as one result |
| Approval | The right people | An answer. Silence counted as one |
| Old module calculating along | Two weeks after each switch, as planned | It ended on 6 November, and it compared prices only and no limits |
| Evening figures of the business | Read for two weeks after each switch | The reading for slice 8 ended on 6 November, and quantity for each customer was not among the figures |

<a id="sec-root_causes"></a>

# Root Causes

**We treated "not seen" as if it were "not there".** The recording and the logs together covered January to September, except for the last days of March. The branch lives in November. No observation inside these months could have shown it. The months were our own choice. Read in April, six months of logs would have reached back to the campaign of 24 November 2028. We read them for the report, in autumn.

**But people could have.** The 436 branches were known on 18 March. The engineer who knew type K retired on 29 March, and the list of the 19 was written in October. He had a contract for up to 20 hours after that, of which six had been used. His colleague was there until the end and was not asked either. And when agents extracted 412 rules, they passed over this line. It carried only the letter K and no name, so it was one of the five lines that the plan showed as unexplained. Nobody laid these five beside the list of unreached branches [2]. Three times, the knowledge was in the house, and no step of the plan sent the question to it.

**An approval was missing, and we went on.** The plan says that a branch is left out if the department approves the report. It knows no period and no approval by silence. The project lead had set the period in the mail, and the minutes turned it into an approval. Slice 8 was released without a signature [2].

**A question was written as a result.** The retired engineer had been asked 340 questions. "Type K? Of course," he said on the telephone. "Why did nobody ask me?" The report had marked the branch as a result, and nobody asks about a result [1].

[Figure 1](#fig-year) shows how the two windows lie in the year.

<a id="fig-year"></a>

![Four moments of 2029. From 8 January to 18 March, requests are recorded. From April to September, logs are read. On 23 October, slice 8 goes live. On 30 November, the branch runs for the only time in the year.](draft_files/diagram-1.svg)

Figure 1. Timeline diagram: The windows and the day

<a id="sec-department"></a>

## Why the department did not ask

The report had 60 pages. The list stood in the appendix. It arrived in the week before the holidays, and it said "very likely dead" [1]. The head of the department wrote for this review: "I read the summary. It said that 417 of 436 were explained. I thought: well done." They would have recognized the word *Knaller* at once. It was not in the report. There was only `campaign.type == 'K'` [2].

**We do not call this a failure of the department.** We had asked three people for 40 answers a week since December, and then sent them 60 pages without a question.

<a id="sec-trigger"></a>

# Trigger

The campaign of the last Friday in November. It has taken place every year since 2011 and stood in the calendar of the department.

<a id="sec-resolution"></a>

# Resolution

The engineer on duty switched back alone, 18 minutes after the call. The plan had allowed this without asking anybody. The switch itself took less than a minute [1]. A limit is checked when an order is placed and is not in the cache, so there was no additional load.

<a id="tbl-options"></a>**Table 4.** Options on 30 November [2]

| Option for the time after | For | Against | Decision |
| :--- | :--- | :--- | :--- |
| Add the limit to the new module at once | Back on the plan | A change of prices during the freeze, in a hurry | Rejected |
| Switch all eight slices back | Everything proved for years | Seven more switches on the strongest day of the year, without a sign of an error. Each one stays possible within a minute | Rejected |
| **Slice 8 stays with the old module until January** | Proved, no change during the peak | The end of the project moves by more than seven weeks | Chosen |

<a id="sec-detection"></a>

# Detection

A clerk in the warehouse noticed that a pallet was going to a private address [1]. It was half past ten, and the first such order was almost ten hours old. **All our screens were green.** They watched prices, and the prices were right. The old module would have refused the first of these orders. It had stopped calculating along on 6 November.

Would the figures of the evening have shown it? Hardly. The two weeks of reading after the last switch had ended on 6 November, and the quantity for each customer was not among the figures. By 20:00, at the same pace, there would have been about 9,800 such orders and a loss of 320,000 euros [2].

<a id="sec-action_items"></a>

# Action Items

<a id="tbl-postmortem-actions"></a>**Table 5.** Action items

| ID and action | Priority and type |
| :--- | :--- |
| K-01 · Ask for each of the 18 other branches when it lives. Verified by a named person for each answer | P0 · Prevent |
| K-02 · Take over the limit for each customer and the two branches for the leap day. Verified by cases from the campaign of 2028 and by a clock set to 29 February | P0 · Prevent |
| K-06 · Raise an alarm at the tenth order above the limit of a campaign, and at once for more than ten of an article below cost price. Verified with an order in the test shop | P0 · Detect |
| K-10 · Let the old module calculate along for all eight slices until 15 January 2031 and compare prices and limits and messages. Verified by an order above the limit | P0 · Detect |
| K-03 · Replace the word dead by not yet seen in reports and templates. The pipeline rejects a report that names an unreached branch without a question | P1 · Prevent |
| K-04 · Keep counters of branches and of requests for 13 months in every system that may be replaced one day. Verified in the merchandise system after its first 13 months | P1 · Detect |
| K-05 · An approval needs an answer. Silence sends the question to the next person after five working days. Verified in the next three approvals | P1 · Process |
| K-07 · Hold orders with more than ten of an article below cost price for one hour before they go to the warehouse. Verified with an order in the test shop | P1 · Mitigate |
| K-08 · Let a named person confirm each of the 417 explained branches, in groups with the same reason. The 58 with a date or a campaign come first and by 14 December. Verified by 417 names and a sample of 40 against the code | P1 · Prevent |
| K-09 · Read the figures of the business every evening during campaigns, with the quantity for each customer among them. Verified in the campaign of January | P1 · Detect |
| K-11 · Bring each branch without an explanation to the people who know the system before they leave. Verified in the template for migration plans, where this comes before the first slice | P1 · Process |

<a id="tbl-postmortem-action-owners"></a>**Table 6.** Action ownership

| ID | Owner | Due | Status | Ticket |
| :--- | :--- | :--- | :--- | :--- |
| K-01 | Pricing team lead | 2029-12-05 | Done | PRC-201 |
| K-02 | Pricing team | 2030-01-15 | Done | PRC-202 |
| K-06 | Pricing team | 2029-12-07 | Done | PRC-206 |
| K-10 | Platform team lead | 2030-01-15 | Done | PRC-210 |
| K-03 | Checkout architect | 2029-12-14 | Done | PRC-203 |
| K-04 | Platform team lead | 2031-01-10 | Open | PRC-204 |
| K-05 | Head of engineering | 2029-12-14 | Done | PRC-205 |
| K-07 | Fulfilment team | 2029-12-14 | Done | PRC-207 |
| K-08 | Pricing team lead | 2030-03-29 | Open | PRC-208 |
| K-09 | Head of the pricing department | 2029-12-14 | Done | PRC-209 |
| K-11 | Head of engineering | 2029-12-21 | Done | PRC-211 |

K-06 and K-07 go live while changes are frozen. The head of engineering has signed this exception, for these two only.

<a id="sec-notyetseen"></a>

## "Not yet seen"

Unreached branches are no longer called dead. They are called "not yet seen", and each one needs an answer to the question of when it lives [1].

**Why did no earlier slice stop?** The plan stops a slice when a branch without a use lies in its code. All 19 lay in the old file for special cases, which belongs to slice 8. Type K is a campaign, but this line is a limit and no price. So slice 6, campaigns, never touched it [2].

<a id="tbl-nineteen"></a>**Table 7.** The 19 branches [1] [2]

| Branch | When does it live? | Who knew | Decision |
| :--- | :--- | :--- | :--- |
| Limit for type K | Last Friday in November | Retired engineer, department | Taken over |
| Two for the leap day | 29 February, next in 2032 | Retired engineer | Taken over |
| Sixteen others | Not any more: two store formats, a printer, an old club card and others | Six different people | Not taken over, signed one by one |

**For proof of non-use, the period is now 13 months** [1]. Only months with requests count. The period would have shown type K, on 24 November 2028. It would not have shown the leap day. A longer period helps against the year and not against the calendar. This is why the question comes first and the period second.

**And the other 417?** Agents had explained them, and the department had signed them slice by slice, in lists of 20. A signature under a list is more than silence and less than an answer. When we checked statements of agents in December 2028, four of 60 were wrong. At this rate, some 28 of the 417 could be. K-08 therefore asks a named person about each of them, in groups with the same reason. The old module is not switched off before this is done. First come the 58 that have to do with a date or a campaign: they are checked by 14 December, before Christmas. The head of engineering has accepted the risk of the others until March.

<a id="sec-lessons_learned"></a>

# Lessons Learned

<a id="sec-went_well"></a>

## What went well

- The old module could still run, and one person was allowed to switch alone.
- The clerk called. Nobody had asked them to look at addresses.
- The answers to 340 questions are in the repository. Without them, there would have been more than one such day.

<a id="sec-went_wrong"></a>

## What went wrong

- We checked the agents' statements about what the code does. We did not check their statements about what it no longer does.
- The most uncertain part of the report was in its last appendix.
- We counted silence as consent, in a week in which people pack their suitcases.

<a id="sec-got_lucky"></a>

## Where we got lucky

- The offer became known in a forum for dealers at 07:20 and not on the evening before.
- The engineer who had known answered his telephone.

<a id="sec-timeline"></a>

# Timeline

<a id="tbl-postmortem-timeline"></a>**Table 8.** Incident timeline

| Offset and time | Event | Source |
| :--- | :--- | :--- |
| -1330:00 2029-10-05 14:00+01:00 | Final report on the old module: 436 branches, 417 explained, 19 very likely dead. The list is in an appendix | Repository |
| -1263:50 2029-10-08 08:10+01:00 | The pricing department receives the report of 60 pages for approval, in the week before the autumn holidays | Mail |
| -992:00 2029-10-19 16:00+01:00 | The period ends without a question. The report counts as approved | Minutes |
| -902:00 2029-10-23 10:00+01:00 | Slice 8 answers all requests for limits and special cases | Switch log |
| +0:00 00:00+01:00 | The campaign of the last Friday in November begins. Prices are right and quantities are not limited | Campaign plan |
| +0:41 00:41+01:00 | One customer orders 40 espresso machines below cost price | Order records |
| +7:20 07:20+01:00 | The offer is described in a forum for dealers | Forum |
| +10:30 10:30+01:00 | A clerk in the warehouse sees a whole pallet for a private address and calls | Telephone note |
| +10:48 10:48+01:00 | The engineer on duty finds orders above the limit and switches slice 8 back to the old module | Switch log |
| +10:49 10:49+01:00 | The old module answers. The limit applies again after 5300 orders above it | Order records |
| +12:15 12:15+01:00 | The head of the pricing department decides that all orders are delivered at the price shown | Minutes |
| +19:40 19:40+01:00 | The retired engineer explains type K on the telephone | Telephone note |
| +137:00 2029-12-05 17:00+01:00 | All 18 other branches have an answer to the question when they live | Repository |
| +1115:00 2030-01-15 11:00+01:00 | Slice 8 returns with the limit and three new cases | Switch log |

<a id="sec-supporting_information"></a>

# Supporting Information

- Migration plan for the old pricing module, version 2.0, with the three drawers for unreached branches.
- Final report on the old module, appendix D: the list of the 19 branches.
- Telephone note of 30 November, with the consent of the retired engineer.

*Added on 18 January 2030.* Slice 8 has been back in the new module since Tuesday, 15 January, with the limit and after a week of calculating along. In the repetition of the offer, 214 orders asked for more than two, and all were limited [2]. All eight slices are live. The replacement cost 1.18 million euros, of which 31,000 were for agents. The reserve of 90,000 and another 80,000 were needed: 110,000 for slice 2, which took two more people from 19 March to 12 June, and 60,000 for the return of slice 8 and the new checks [2]. A new kind of price takes eight days instead of seven weeks [1]. The old module stays able to run until 15 January 2031, a full year after the last switch [2].

Two actions are still open. **The 13 months cannot be had for the old module any more:** two weeks after each switch, it received no more requests of customers for this slice, only recalculated prices, and a counter without requests proves nothing. The rule therefore holds for the next systems, and the merchandise system has been counting since December, whether it is ever replaced or not. For the old module, the names of K-08 and the year of K-10 take its place. The new check of the 417 explained branches is half done: 209 have been checked, the 58 with a date or campaign among them. Of these, 206 were confirmed and three were wrong. A tax rule for the first weeks after a change of the rate belongs to slice 7. Two prices for round anniversaries of stores, every tenth year, belong to slice 3. None of these had occurred in 2029. A search through all orders since then found no case. They were taken over on 16 January, after the freeze [2].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 18.6: Worked Example — Migrating the Pricing Module*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch18-modernizing-legacy-systems-with-agents.qmd
2. DocForge AI software engineering examples (2026). *Very likely dead: illustrative assumptions (cases/old-pricing-module/assumptions.yaml)*.

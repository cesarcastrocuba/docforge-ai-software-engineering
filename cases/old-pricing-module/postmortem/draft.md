---
title: "Incident Postmortem: Type K"
subtitle: "A branch that runs on one day a year"
doc_type: "postmortem"
incident_id: "PRC-2029-04"
service: "Prices: slice 8, limits and special cases"
severity: "sev2"
status: "final"
authors:
  - "Pricing team lead"
  - "Engineer on duty on 30 November"
  - "Head of the pricing department"
date: "2029-12-07"
started: "2029-11-30T00:00:00+01:00"
detected: "2029-11-30T10:30:00+01:00"
mitigated: "2029-11-30T10:49:00+01:00"
resolved: "2030-01-15T11:00:00+01:00"
language: "en"
diagram_style: classic
data:
  timeline: "data/timeline.csv"
  actions: "data/actions.csv"
document_control:
  version: "1.1.0"
  status: "Final"
  owner: "Pricing team lead"
  reviewers:
    - "Pricing department"
    - "Platform team"
    - "Fulfilment team"
    - "Finance partner"
  approvers:
    - "Head of engineering"
  history:
    - version: "1.0.0"
      date: "2029-12-07"
      author: "Pricing team lead"
      changes: "Final version after the review of 6 December"
    - version: "1.1.0"
      date: "2030-01-18"
      author: "Pricing team lead"
      changes: "Return of slice 8 and results of the actions"
---

# Summary {#sec-summary}

On the last Friday in November 2029, the new pricing module sold articles below cost price without a limit for each customer. In less than eleven hours, 5,300 orders were above the limit. The loss was 173,000 euros [@pri-handbook-18-6].

The old module had the limit: `if (campaign.type == 'K' && qtyPerCust > campaign.lim)`. Type K stood for "Knaller", a kind of campaign invented in 2011. It runs on one day a year [@pri-handbook-18-6].

**We had found this line. We had even reported it.** It was one of 19 branches for which nobody knew a use, and the report called them "very likely dead". The list was sent to the department for approval. Nobody asked, and so the line was not taken over [@pri-handbook-18-6].

What saved the day was a decision that two of us had wanted to save money on: the old module was still able to run.

<!-- postmortem-metrics -->

Resolving includes the freeze for Christmas: until January, the old module answers for slice 8.

<!-- standards -->

# Impact {#sec-impact}

| Measure | Value |
| :--- | :--- |
| Orders above the limit of two for each customer | 5,300 [@pri-handbook-18-6] |
| Largest order | 40 espresso machines to one dealer [@pri-handbook-18-6] |
| Loss | 173,000 euros, or about 33 euros for each of these orders [@pri-handbook-18-6] |
| Customers who found the offer sold out | About 2,900, from calls and searches |
| Wrong prices | None |

: Impact; the limit and the customers without an offer are ours [@pri-assumptions] {#tbl-impact}

**All orders were delivered at the price shown** [@pri-handbook-18-6]. The head of the pricing department decided this at a quarter past twelve. For the 2,900 who came too late, the offer will be repeated in January, with a limit [@pri-assumptions].

# Contributing Factors {#sec-contributing_factors}

@tbl-factors follows the line from the recording to the customer. At each step, something was right.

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

: Eight steps [@pri-handbook-18-6] [@pri-assumptions] {#tbl-factors}

# Root Causes {#sec-root_causes}

**We treated "not seen" as if it were "not there".** The recording and the logs together covered January to September, except for the last days of March. The branch lives in November. No observation inside these months could have shown it. The months were our own choice. Read in April, six months of logs would have reached back to the campaign of 24 November 2028. We read them for the report, in autumn.

**But people could have.** The 436 branches were known on 18 March. The engineer who knew type K retired on 29 March, and the list of the 19 was written in October. He had a contract for up to 20 hours after that, of which six had been used. His colleague was there until the end and was not asked either. And when agents extracted 412 rules, they passed over this line. It carried only the letter K and no name, so it was one of the five lines that the plan showed as unexplained. Nobody laid these five beside the list of unreached branches [@pri-assumptions]. Three times, the knowledge was in the house, and no step of the plan sent the question to it.

**An approval was missing, and we went on.** The plan says that a branch is left out if the department approves the report. It knows no period and no approval by silence. The project lead had set the period in the mail, and the minutes turned it into an approval. Slice 8 was released without a signature [@pri-assumptions].

**A question was written as a result.** The retired engineer had been asked 340 questions. "Type K? Of course," he said on the telephone. "Why did nobody ask me?" The report had marked the branch as a result, and nobody asks about a result [@pri-handbook-18-6].

@fig-year shows how the two windows lie in the year.

```diagram
type: timeline
id: fig-year
title: "The windows and the day"
alt: "Four moments of 2029. From 8 January to 18 March, requests are recorded. From April to September, logs are read. On 23 October, slice 8 goes live. On 30 November, the branch runs for the only time in the year."
items:
  - {label: "8 Jan to 18 Mar", text: "Requests recorded: ten weeks"}
  - {label: "April to September", text: "Logs read: six months"}
  - {label: "23 October", text: "Slice 8 goes live without the branch"}
  - {label: "30 November", text: "The branch would have run: one day"}
```

## Why the department did not ask {#sec-department}

The report had 60 pages. The list stood in the appendix. It arrived in the week before the holidays, and it said "very likely dead" [@pri-handbook-18-6]. The head of the department wrote for this review: "I read the summary. It said that 417 of 436 were explained. I thought: well done." They would have recognized the word *Knaller* at once. It was not in the report. There was only `campaign.type == 'K'` [@pri-assumptions].

**We do not call this a failure of the department.** We had asked three people for 40 answers a week since December, and then sent them 60 pages without a question.

# Trigger {#sec-trigger}

The campaign of the last Friday in November. It has taken place every year since 2011 and stood in the calendar of the department.

# Resolution {#sec-resolution}

The engineer on duty switched back alone, 18 minutes after the call. The plan had allowed this without asking anybody. The switch itself took less than a minute [@pri-handbook-18-6]. A limit is checked when an order is placed and is not in the cache, so there was no additional load.

| Option for the time after | For | Against | Decision |
| :--- | :--- | :--- | :--- |
| Add the limit to the new module at once | Back on the plan | A change of prices during the freeze, in a hurry | Rejected |
| Switch all eight slices back | Everything proved for years | Seven more switches on the strongest day of the year, without a sign of an error. Each one stays possible within a minute | Rejected |
| **Slice 8 stays with the old module until January** | Proved, no change during the peak | The end of the project moves by more than seven weeks | Chosen |

: Options on 30 November [@pri-assumptions] {#tbl-options}

# Detection {#sec-detection}

A clerk in the warehouse noticed that a pallet was going to a private address [@pri-handbook-18-6]. It was half past ten, and the first such order was almost ten hours old. **All our screens were green.** They watched prices, and the prices were right. The old module would have refused the first of these orders. It had stopped calculating along on 6 November.

Would the figures of the evening have shown it? Hardly. The two weeks of reading after the last switch had ended on 6 November, and the quantity for each customer was not among the figures. By 20:00, at the same pace, there would have been about 9,800 such orders and a loss of 320,000 euros [@pri-assumptions].

# Action Items {#sec-action_items}

<!-- postmortem-actions -->

K-06 and K-07 go live while changes are frozen. The head of engineering has signed this exception, for these two only.

## "Not yet seen" {#sec-notyetseen}

Unreached branches are no longer called dead. They are called "not yet seen", and each one needs an answer to the question of when it lives [@pri-handbook-18-6].

**Why did no earlier slice stop?** The plan stops a slice when a branch without a use lies in its code. All 19 lay in the old file for special cases, which belongs to slice 8. Type K is a campaign, but this line is a limit and no price. So slice 6, campaigns, never touched it [@pri-assumptions].

| Branch | When does it live? | Who knew | Decision |
| :--- | :--- | :--- | :--- |
| Limit for type K | Last Friday in November | Retired engineer, department | Taken over |
| Two for the leap day | 29 February, next in 2032 | Retired engineer | Taken over |
| Sixteen others | Not any more: two store formats, a printer, an old club card and others | Six different people | Not taken over, signed one by one |

: The 19 branches [@pri-handbook-18-6] [@pri-assumptions] {#tbl-nineteen}

**For proof of non-use, the period is now 13 months** [@pri-handbook-18-6]. Only months with requests count. The period would have shown type K, on 24 November 2028. It would not have shown the leap day. A longer period helps against the year and not against the calendar. This is why the question comes first and the period second.

**And the other 417?** Agents had explained them, and the department had signed them slice by slice, in lists of 20. A signature under a list is more than silence and less than an answer. When we checked statements of agents in December 2028, four of 60 were wrong. At this rate, some 28 of the 417 could be. K-08 therefore asks a named person about each of them, in groups with the same reason. The old module is not switched off before this is done. First come the 58 that have to do with a date or a campaign: they are checked by 14 December, before Christmas. The head of engineering has accepted the risk of the others until March.

# Lessons Learned {#sec-lessons_learned}

## What went well {#sec-went_well}

- The old module could still run, and one person was allowed to switch alone.
- The clerk called. Nobody had asked them to look at addresses.
- The answers to 340 questions are in the repository. Without them, there would have been more than one such day.

## What went wrong {#sec-went_wrong}

- We checked the agents' statements about what the code does. We did not check their statements about what it no longer does.
- The most uncertain part of the report was in its last appendix.
- We counted silence as consent, in a week in which people pack their suitcases.

## Where we got lucky {#sec-got_lucky}

- The offer became known in a forum for dealers at 07:20 and not on the evening before.
- The engineer who had known answered his telephone.

# Timeline {#sec-timeline}

<!-- postmortem-timeline -->

# Supporting Information {#sec-supporting_information}

- Migration plan for the old pricing module, version 2.0, with the three drawers for unreached branches.
- Final report on the old module, appendix D: the list of the 19 branches.
- Telephone note of 30 November, with the consent of the retired engineer.

*Added on 18 January 2030.* Slice 8 has been back in the new module since Tuesday, 15 January, with the limit and after a week of calculating along. In the repetition of the offer, 214 orders asked for more than two, and all were limited [@pri-assumptions]. All eight slices are live. The replacement cost 1.18 million euros, of which 31,000 were for agents. The reserve of 90,000 and another 80,000 were needed: 110,000 for slice 2, which took two more people from 19 March to 12 June, and 60,000 for the return of slice 8 and the new checks [@pri-assumptions]. A new kind of price takes eight days instead of seven weeks [@pri-handbook-18-6]. The old module stays able to run until 15 January 2031, a full year after the last switch [@pri-assumptions].

Two actions are still open. **The 13 months cannot be had for the old module any more:** two weeks after each switch, it received no more requests of customers for this slice, only recalculated prices, and a counter without requests proves nothing. The rule therefore holds for the next systems, and the merchandise system has been counting since December, whether it is ever replaced or not. For the old module, the names of K-08 and the year of K-10 take its place. The new check of the 417 explained branches is half done: 209 have been checked, the 58 with a date or campaign among them. Of these, 206 were confirmed and three were wrong. A tax rule for the first weeks after a change of the rate belongs to slice 7. Two prices for round anniversaries of stores, every tenth year, belong to slice 3. None of these had occurred in 2029. A search through all orders since then found no case. They were taken over on 16 January, after the freeze [@pri-assumptions].

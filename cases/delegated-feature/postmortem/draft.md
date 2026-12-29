---
title: "Incident Postmortem: Line 88"
subtitle: "190 orders for 23 closed stores, and a comment that told the truth"
doc_type: "postmortem"
incident_id: "SDC-2028-01"
service: "Same-day collection"
severity: "sev3"
status: "final"
authors:
  - "Product owner of the order process"
  - "Engineer who approved the change"
  - "Store manager who had read the text aloud"
date: "2028-11-17"
started: "2028-09-26T18:00:00+02:00"
detected: "2028-09-27T14:25:00+02:00"
mitigated: "2028-09-27T16:30:00+02:00"
resolved: "2028-09-28T16:00:00+02:00"
language: "en"
diagram_style: classic
data:
  timeline: "data/timeline.csv"
  actions: "data/actions.csv"
document_control:
  version: "1.1.0"
  status: "Final"
  owner: "Product owner of the order process"
  reviewers:
    - "Ordering, fulfilment and storefront teams"
    - "Store organization"
    - "Contact centre"
  approvers:
    - "Head of engineering"
  history:
    - version: "1.0.0"
      date: "2028-10-06"
      author: "Product owner of the order process"
      changes: "Final version after the review of 4 October"
    - version: "1.1.0"
      date: "2028-11-17"
      author: "Product owner of the order process"
      changes: "Results of the tasks, and of the next feature"
---

# Summary {#sec-summary}

On Wednesday, 27 September 2028, one region had a holiday, and the others had none. In 23 stores, 190 orders had been accepted for this day. A customer in the north-east stood in front of a closed store and read on her phone: "Your order is ready for collection today from 14:00" [@del-handbook-12-6].

**Rule 9 was fulfilled to the letter, and the result broke rule 5,** which promises the next day on which the store is open. Rule 9 says that opening hours are taken from the store service. The service knew regular hours and national holidays. For regional ones, it supplied nothing, neither closed nor open. No rule said what a missing entry means. The agent that wrote the code had to do something, and it wrote down what it did: `# no special entry: assume regular hours` [@del-handbook-12-6].

The sentence stood in line 88 of a file. It was honest, and it was a decision. Nobody had taken it.

<!-- postmortem-metrics -->

The time to detect counts from the first order for the holiday. The first customer stood in front of a closed door at about ten.

<!-- standards -->

# Impact {#sec-impact}

| Measure | Value |
| :--- | :--- |
| Orders accepted for closed stores | 190, in 23 stores [@del-handbook-12-6] |
| Customers who went to a store | At least 58, from their answers and calls |
| Paid back on request | 31 orders |
| Cost of vouchers, deliveries and calls | About 3,400 euros |
| Share of all orders until then | 190 of some 55,000, or 0.3% |
| **Customers told "ready" too early since 14 August** | About 1,650 of 55,000, or 3% (see @sec-ready) |

: Impact; all values but the first are ours [@del-assumptions] {#tbl-impact}

**What we did for them.** Every customer could choose: collection from Thursday, delivery without cost, or the money back. Each received a voucher of ten euros. Nobody had to call for it [@del-assumptions]. The 1,650 who had read "ready" too early are a different matter. Those who had called received an apology. We did not write to the others, since their orders had been collected in the meantime.

By the numbers, this was a small incident. We rated it severity 3 on our scale: under 1% of orders and no lasting loss. The "ready" finding alone would have been severity 2. Until then, 97% of the orders had been ready in time [@del-assumptions]. We write a whole report about it because of how it came about.

# Contributing Factors {#sec-contributing_factors}

| Factor | What was there | Why it did not help |
| :--- | :--- | :--- |
| Specification | 22 rules, read aloud | It is easy to hear what is wrong and impossible to hear what is missing |
| Open questions | A list with nine entries | It contained what we knew that we did not know |
| Task for the agent | "It is all in the specification" | So the agent had no reason to ask, and the reviewer none to look |
| Comment in the code | An honest sentence | A comment asks nobody |
| Review | One person, small change | They read the comment and took it for an explanation. They did not look at the file any further, because it was "all in the specification" |
| Tests | Ten visible rows and six hidden cases for collection times | They came from the text and had the same gap |
| **Message "ready"** | Rule 18 sends it by the clock | It said that an order was ready although nobody had touched it |
| Reminder to the store | Rule 17, sent from 19:30 on the evening before | In the evening, "tomorrow from 10:00" looked like work for the morning shift. In the morning, the devices lay in locked rooms |
| Device in the store | List of orders with their times | An employee who knew of the holiday had no button for "we are closed on that day" |

: Factors and why they did not help [@del-handbook-12-6] [@del-assumptions] {#tbl-factors}

# Root Causes {#sec-root_causes}

**Silence had no owner.** Rules have numbers, tests and people who approve them. A gap has none of these. It is closed by whoever comes to it first, and that was an agent, on a Monday afternoon, with a sensible assumption.

"I did not hear anything wrong," said the store manager who had read the text aloud. "One does not hear what is missing" [@del-handbook-12-6]. They knew of the holiday, like everybody in the region. Everybody had checked the 22 rules, and nobody had asked for the 23rd.

@fig-gap shows how the assumption travelled past six people and places. At each step, a person could have seen it, and at none was it a question.

```diagram
type: steps
id: fig-gap
title: "Six chances to see the gap"
alt: "Six steps, as in the table of chances. First, everybody in the region knows of the holiday, and nobody asks them. Second, on 27 June the reviewer reads line 88 and takes the comment for an explanation. Third, on 26 September from 18:00 the 23 stores have the first orders on their devices. Fourth, on 27 September at 09:30 reminders arrive on devices in locked rooms. Fifth, at 10:25 the contact centre tells a customer to wait. Sixth, at 14:25 a customer's photo of the door is heard."
items:
  - {label: "Region", text: "Knows; not asked"}
  - {label: "Reviewer, 27 Jun", text: "Reads line 88"}
  - {label: "Stores, 26 Sep 18:00", text: "Orders on devices"}
  - {label: "Devices, 09:30", text: "Locked rooms"}
  - {label: "Contact centre, 10:25", text: "\"Please wait\""}
  - {label: "Photo, 14:25", text: "Heard"}
```

## The second finding: "ready" was not true {#sec-ready}

While we were looking for the holiday, the contact centre asked another question. Why had anybody been told that an order was ready, in a store in which nobody was working?

The specification has a definition: ready means that an employee has scanned the order. A page later, rule 18 says that the message is sent when the collection time has come. **The text contradicted itself, and an agent was obliged to stop at a contradiction.** It did not notice, and neither did we. The message had been wrong before, for each order that was late. That was 3% of all orders, and we had taken their calls for impatience [@del-assumptions].

This finding is worth more than the first. A holiday comes once a year. "Ready" was sent some 1,250 times a day. From 28 September to 6 October, until SC-03 was done, the message read: "We expect your order to be ready from …".

# Trigger {#sec-trigger}

A holiday that applies in one region. It was in the calendar of every household there.

# Resolution {#sec-resolution}

| Option | For | Against | Decision |
| :--- | :--- | :--- | :--- |
| Add rule 23 for regional holidays and nothing else | Quick, exact | Repairs this gap and not the next | Done, as part of the answer |
| **Make the specification longer** | Looks thorough | It could not contain every gap, and nobody would read 80 rules | Rejected [@del-handbook-12-6] |
| Write the code by hand again | Familiar | A person would have written the same line, perhaps without the comment | Rejected |
| **Make assumptions visible and let a person decide** | Works for gaps that we do not know | Costs time in each review | Chosen [@del-handbook-12-6] |

: Options in the review of 4 October [@del-assumptions] {#tbl-options}

**The store service now answers with one of three words** for each store and each date: open, with hours; closed; or unknown. Before, a normal Wednesday and a forgotten holiday looked the same, since neither had a special entry. Now "open" is answered only for a date that the store organization has confirmed for this store. Every other date is unknown. The new answer stands beside the old one. The script found three other readers of the store service, and they keep the old answer until they change. Rule 23 reads: "When the store service answers unknown or does not answer, the storefront MUST NOT offer collection on this date." Rule 18 now reads: "When an employee has scanned an order as ready, the customer MUST receive a message with the day and the time from which it can be collected." If the collection time comes first, the customer reads that it will take longer.

# Detection {#sec-detection}

| Who could have known | When | What became of it |
| :--- | :--- | :--- |
| Everybody who lives in the region | Always | Nobody asked them |
| The reviewer of line 88 | 27 June | Read the comment and took it for an explanation |
| The 23 stores | 26 September, 18:00 to 20:00 | Were open and had the first orders on their devices. Nothing asked them about the next day |
| The devices in 23 stores | 27 September, 09:30 | Reminders in locked rooms |
| The contact centre | 27 September, 10:25 | "Please wait a little"; three more calls until noon, taken by three other people |
| A customer with a photo of the door | 14:25 | Heard |

: Six chances [@del-assumptions] {#tbl-chances}

**Nobody counted the calls about "ready".** In seven weeks, the contact centre heard them one by one, each time as a customer who had come too early. SC-07 now gives them a reason of their own.

**The switch did not stop the messages.** It ends new orders only. Between 14:50 and 16:30, the clock sent "ready" to 21 more customers, although we knew better. SC-09 closes this gap.

**The third row is the best chance of all.** The stores were open, and people there knew. We have not looked at who was working, as agreed with the works council. SC-10 gives them the button.

From the photo to the switch it took 25 minutes. From the first call to the photo it took four hours.

# Action Items {#sec-action_items}

<!-- postmortem-actions -->

## The list of assumptions {#sec-list}

It stands in the pull request and not in the code [@del-handbook-12-6]. Each entry has three parts:

> **The text does not say** what applies when there is no entry for a date.
> **I have assumed** regular hours.
> **If this is wrong,** customers stand in front of a closed store.

The third part is ours. It lets a person see within seconds which entries deserve a conversation. A person approves each one or passes the question on to the business, with a name.

**Asked before approval.** An agent now receives the draft of each specification with one question: what does it not say? We tried this with the text of June. Among 26 answers, "regional holidays" was in fourth place [@del-handbook-12-6] [@del-assumptions]. The contradiction between "ready" and rule 18 was in ninth.

# Lessons Learned {#sec-lessons_learned}

## What went well {#sec-went_well}

- One switch for each store: only 23 were switched off, and 197 went on.
- The comment. Without it, the search on the next morning would have taken longer.
- The store service supplied the missing entries within a day. The stores had always known when they were closed [@del-handbook-12-6].

## What went wrong {#sec-went_wrong}

- We had tested in twelve stores, and none of them had a holiday in those weeks.
- We protected ourselves against misunderstandings. The risk register now describes silence as a risk of its own.
- Rule 3 already said what applies when the stock system does not answer. Nobody asked the same question for the store service. Every source outside needs a rule for "no answer" (SC-11).
- Four employees of the contact centre heard the same story within two hours, and each heard it for the first time.

## Where we got lucky {#sec-got_lucky}

- It was a holiday in one region. The same line would have applied to a store that closes for a week of rebuilding. SC-01 covers these days as well.

# Timeline {#sec-timeline}

<!-- postmortem-timeline -->

# Supporting Information {#sec-supporting_information}

- Request for comments 4, version 1.1, as approved on 16 June.
- The pull request of task 5 with its review.
- The 26 answers to the question about the old text.

*Added on 17 November 2028.* All twelve tasks are done. In the first three months, until 13 November, 118,000 orders were collected on the same day, 97% of them within the promised time [@del-handbook-12-6]. In the next feature, the agents listed eleven assumptions. Eight were harmless, and three went to the business [@del-handbook-12-6]. The search for comments (SC-08) found 34 places in three repositories. Five of them were decisions that nobody had taken. One concerned the hour that exists twice when the clocks go back, on 29 October. It was decided nine days before [@del-assumptions].

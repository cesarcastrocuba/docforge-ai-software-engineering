# Incident Postmortem: Line 88

*190 orders for 23 closed stores, and a comment that told the truth*

2028-11-17
<a id="sec-summary"></a>

# Summary

On Wednesday, 27 September 2028, one region had a holiday, and the others had none. In 23 stores, 190 orders had been accepted for this day. A customer in the north-east stood in front of a closed store and read on her phone: "Your order is ready for collection today from 14:00" [1].

**Rule 9 was fulfilled to the letter, and the result broke rule 5,** which promises the next day on which the store is open. Rule 9 says that opening hours are taken from the store service. The service knew regular hours and national holidays. For regional ones, it supplied nothing, neither closed nor open. No rule said what a missing entry means. The agent that wrote the code had to do something, and it wrote down what it did: `# no special entry: assume regular hours` [1].

The sentence stood in line 88 of a file. It was honest, and it was a decision. Nobody had taken it.

<a id="tbl-postmortem-metrics"></a>**Table 1.** Incident metrics

| Metric | Interval | Duration |
| :--- | :--- | ---: |
| Time to detect | Started → Detected | 20h 25m |
| Time to mitigate | Detected → Mitigated | 2h 5m |
| Time to resolve | Mitigated → Resolved | 23h 30m |
| Total duration | Started → Resolved | 1d 22h |
| Impact duration | Started → Mitigated | 22h 30m |

The time to detect counts from the first order for the holiday. The first customer stood in front of a closed door at about ten.

This document follows [Google SRE book, chapter 15 and appendix D](https://sre.google/sre-book/postmortem-culture/) and [The Site Reliability Workbook, chapter 10](https://sre.google/workbook/postmortem-culture/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-impact"></a>

# Impact

<a id="tbl-impact"></a>**Table 2.** Impact; all values but the first are ours [2]

| Measure | Value |
| :--- | :--- |
| Orders accepted for closed stores | 190, in 23 stores [1] |
| Customers who went to a store | At least 58, from their answers and calls |
| Paid back on request | 31 orders |
| Cost of vouchers, deliveries and calls | About 3,400 euros |
| Share of all orders until then | 190 of some 55,000, or 0.3% |
| **Customers told "ready" too early since 14 August** | About 1,650 of 55,000, or 3% (see [The second finding: "ready" was not true](#sec-ready)) |

**What we did for them.** Every customer could choose: collection from Thursday, delivery without cost, or the money back. Each received a voucher of ten euros. Nobody had to call for it [2]. The 1,650 who had read "ready" too early are a different matter. Those who had called received an apology. We did not write to the others, since their orders had been collected in the meantime.

By the numbers, this was a small incident. We rated it severity 3 on our scale: under 1% of orders and no lasting loss. The "ready" finding alone would have been severity 2. Until then, 97% of the orders had been ready in time [2]. We write a whole report about it because of how it came about.

<a id="sec-contributing_factors"></a>

# Contributing Factors

<a id="tbl-factors"></a>**Table 3.** Factors and why they did not help [1] [2]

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

<a id="sec-root_causes"></a>

# Root Causes

**Silence had no owner.** Rules have numbers, tests and people who approve them. A gap has none of these. It is closed by whoever comes to it first, and that was an agent, on a Monday afternoon, with a sensible assumption.

"I did not hear anything wrong," said the store manager who had read the text aloud. "One does not hear what is missing" [1]. They knew of the holiday, like everybody in the region. Everybody had checked the 22 rules, and nobody had asked for the 23rd.

[Figure 1](#fig-gap) shows how the assumption travelled past six people and places. At each step, a person could have seen it, and at none was it a question.

<a id="fig-gap"></a>

![Six steps, as in the table of chances. First, everybody in the region knows of the holiday, and nobody asks them. Second, on 27 June the reviewer reads line 88 and takes the comment for an explanation. Third, on 26 September from 18:00 the 23 stores have the first orders on their devices. Fourth, on 27 September at 09:30 reminders arrive on devices in locked rooms. Fifth, at 10:25 the contact centre tells a customer to wait. Sixth, at 14:25 a customer's photo of the door is heard.](draft_files/diagram-1.svg)

Figure 1. Steps diagram: Six chances to see the gap

<a id="sec-ready"></a>

## The second finding: "ready" was not true

While we were looking for the holiday, the contact centre asked another question. Why had anybody been told that an order was ready, in a store in which nobody was working?

The specification has a definition: ready means that an employee has scanned the order. A page later, rule 18 says that the message is sent when the collection time has come. **The text contradicted itself, and an agent was obliged to stop at a contradiction.** It did not notice, and neither did we. The message had been wrong before, for each order that was late. That was 3% of all orders, and we had taken their calls for impatience [2].

This finding is worth more than the first. A holiday comes once a year. "Ready" was sent some 1,250 times a day. From 28 September to 6 October, until SC-03 was done, the message read: "We expect your order to be ready from …".

<a id="sec-trigger"></a>

# Trigger

A holiday that applies in one region. It was in the calendar of every household there.

<a id="sec-resolution"></a>

# Resolution

<a id="tbl-options"></a>**Table 4.** Options in the review of 4 October [2]

| Option | For | Against | Decision |
| :--- | :--- | :--- | :--- |
| Add rule 23 for regional holidays and nothing else | Quick, exact | Repairs this gap and not the next | Done, as part of the answer |
| **Make the specification longer** | Looks thorough | It could not contain every gap, and nobody would read 80 rules | Rejected [1] |
| Write the code by hand again | Familiar | A person would have written the same line, perhaps without the comment | Rejected |
| **Make assumptions visible and let a person decide** | Works for gaps that we do not know | Costs time in each review | Chosen [1] |

**The store service now answers with one of three words** for each store and each date: open, with hours; closed; or unknown. Before, a normal Wednesday and a forgotten holiday looked the same, since neither had a special entry. Now "open" is answered only for a date that the store organization has confirmed for this store. Every other date is unknown. The new answer stands beside the old one. The script found three other readers of the store service, and they keep the old answer until they change. Rule 23 reads: "When the store service answers unknown or does not answer, the storefront MUST NOT offer collection on this date." Rule 18 now reads: "When an employee has scanned an order as ready, the customer MUST receive a message with the day and the time from which it can be collected." If the collection time comes first, the customer reads that it will take longer.

<a id="sec-detection"></a>

# Detection

<a id="tbl-chances"></a>**Table 5.** Six chances [2]

| Who could have known | When | What became of it |
| :--- | :--- | :--- |
| Everybody who lives in the region | Always | Nobody asked them |
| The reviewer of line 88 | 27 June | Read the comment and took it for an explanation |
| The 23 stores | 26 September, 18:00 to 20:00 | Were open and had the first orders on their devices. Nothing asked them about the next day |
| The devices in 23 stores | 27 September, 09:30 | Reminders in locked rooms |
| The contact centre | 27 September, 10:25 | "Please wait a little"; three more calls until noon, taken by three other people |
| A customer with a photo of the door | 14:25 | Heard |

**Nobody counted the calls about "ready".** In seven weeks, the contact centre heard them one by one, each time as a customer who had come too early. SC-07 now gives them a reason of their own.

**The switch did not stop the messages.** It ends new orders only. Between 14:50 and 16:30, the clock sent "ready" to 21 more customers, although we knew better. SC-09 closes this gap.

**The third row is the best chance of all.** The stores were open, and people there knew. We have not looked at who was working, as agreed with the works council. SC-10 gives them the button.

From the photo to the switch it took 25 minutes. From the first call to the photo it took four hours.

<a id="sec-action_items"></a>

# Action Items

<a id="tbl-postmortem-actions"></a>**Table 6.** Action items

| ID and action | Priority and type |
| :--- | :--- |
| SC-01 · Supply regional holidays and planned closures for all stores from the store service. Verified by the calendars of all regions and a confirmation from each store. An alarm comes when fewer than 30 confirmed days are left | P0 · Prevent |
| SC-02 · Answer open or closed or unknown for each store and date, and offer nothing for unknown. Verified by a normal day, a holiday taken out on purpose and a week of closure | P0 · Prevent |
| SC-03 · Send the message that an order is ready only after an employee has scanned it as ready. Verified by an order that nobody prepares and by one that is ready on the evening before | P0 · Prevent |
| SC-09 · Stop the messages of a store together with its offers and tell its customers with open orders within 15 minutes. Verified by an exercise in one store | P0 · Mitigate |
| SC-04 · List the assumptions of the agent in each pull request, where a person approves each one or passes it on. Verified by a sample of ten changes | P1 · Prevent |
| SC-05 · Ask an agent what a specification does not say before anybody approves it. Verified with old texts whose gaps are known | P1 · Prevent |
| SC-06 · Call the ordering team if three stores of a region have not begun an order for today 30 minutes after opening. Verified with three devices switched off and by an evening without an alarm | P1 · Detect |
| SC-07 · Give the contact centre one button for a closed store. Two reports from one region within an hour call the ordering team. Ten calls a week about orders that were not ready go to the product owner. Verified by an exercise | P1 · Detect |
| SC-08 · Search the three repositories for comments with assume or assumption and decide on each place. Verified by the list with decisions | P1 · Process |
| SC-10 · Give the devices a button for a day on which the store is closed. It pauses the store for this day and tells the customers. Verified in two stores with an invented day | P1 · Detect |
| SC-11 · List all sources outside the feature with a rule for no entry and one for no answer. Verified by switching off each source in the test environment | P1 · Prevent |
| SC-12 · Let each store confirm its days until the end of 2029 with planned closures. Verified by 220 confirmations | P1 · Prevent |

<a id="tbl-postmortem-action-owners"></a>**Table 7.** Action ownership

| ID | Owner | Due | Status | Ticket |
| :--- | :--- | :--- | :--- | :--- |
| SC-01 | Store organization | 2028-09-28 | Done | SDC-61 |
| SC-02 | Store service team and ordering team | 2028-09-28 | Done | SDC-62 |
| SC-03 | Ordering team | 2028-10-06 | Done | SDC-63 |
| SC-09 | Ordering team | 2028-10-13 | Done | SDC-69 |
| SC-04 | Checkout architect | 2028-10-13 | Done | SDC-64 |
| SC-05 | Product owner of the order process | 2028-10-13 | Done | SDC-65 |
| SC-06 | Fulfilment team | 2028-10-27 | Done | SDC-66 |
| SC-07 | Head of the contact centre | 2028-10-20 | Done | SDC-67 |
| SC-08 | Checkout architect | 2028-10-20 | Done | SDC-68 |
| SC-10 | Fulfilment team | 2028-10-27 | Done | SDC-70 |
| SC-11 | Checkout architect | 2028-11-03 | Done | SDC-71 |
| SC-12 | Store organization | 2028-10-27 | Done | SDC-72 |

<a id="sec-list"></a>

## The list of assumptions

It stands in the pull request and not in the code [1]. Each entry has three parts:

> **The text does not say** what applies when there is no entry for a date.
> **I have assumed** regular hours.
> **If this is wrong,** customers stand in front of a closed store.

The third part is ours. It lets a person see within seconds which entries deserve a conversation. A person approves each one or passes the question on to the business, with a name.

**Asked before approval.** An agent now receives the draft of each specification with one question: what does it not say? We tried this with the text of June. Among 26 answers, "regional holidays" was in fourth place [1] [2]. The contradiction between "ready" and rule 18 was in ninth.

<a id="sec-lessons_learned"></a>

# Lessons Learned

<a id="sec-went_well"></a>

## What went well

- One switch for each store: only 23 were switched off, and 197 went on.
- The comment. Without it, the search on the next morning would have taken longer.
- The store service supplied the missing entries within a day. The stores had always known when they were closed [1].

<a id="sec-went_wrong"></a>

## What went wrong

- We had tested in twelve stores, and none of them had a holiday in those weeks.
- We protected ourselves against misunderstandings. The risk register now describes silence as a risk of its own.
- Rule 3 already said what applies when the stock system does not answer. Nobody asked the same question for the store service. Every source outside needs a rule for "no answer" (SC-11).
- Four employees of the contact centre heard the same story within two hours, and each heard it for the first time.

<a id="sec-got_lucky"></a>

## Where we got lucky

- It was a holiday in one region. The same line would have applied to a store that closes for a week of rebuilding. SC-01 covers these days as well.

<a id="sec-timeline"></a>

# Timeline

<a id="tbl-postmortem-timeline"></a>**Table 8.** Incident timeline

| Offset and time | Event | Source |
| :--- | :--- | :--- |
| -2552:00 2028-06-12 10:00+02:00 | A store manager reads the specification aloud and nobody misses anything | Minutes |
| -2210:20 2028-06-26 15:40+02:00 | Task 5: an agent reads the opening hours from the store service. Line 88 says: no special entry: assume regular hours | Repository |
| -2190:55 2028-06-27 11:05+02:00 | The change is approved after a review and merged | Pipeline |
| -1044:00 2028-08-14 06:00+02:00 | Same-day collection starts in all 220 stores | Release record |
| +0:00 18:00+02:00 | First order with a collection time on the holiday: tomorrow from 10:00 | Order records |
| +1:30 19:30+02:00 | First reminder that nobody has begun. The order stays for the morning, as every order for tomorrow does | Device records |
| +15:30 2028-09-27 09:30+02:00 | Reminders for the orders of the night arrive on devices in locked rooms | Device records |
| +16:00 2028-09-27 10:00+02:00 | The first messages: ready for collection today. All 23 stores are closed | Message records |
| +16:25 2028-09-27 10:25+02:00 | First call of a customer in front of a closed store. The contact centre advises them to wait a little | Contact centre |
| +20:25 2028-09-27 14:25+02:00 | A customer sends a photo of the door with the notice of the holiday. The contact centre calls the ordering team | Contact centre |
| +20:50 2028-09-27 14:50+02:00 | The same day is switched off for the 23 stores | Switch log |
| +22:30 2028-09-27 16:30+02:00 | All 190 customers have a message with an apology and three choices | Message records |
| +38:40 2028-09-28 08:40+02:00 | Line 88 is found as the cause | Repository |
| +44:00 2028-09-28 14:00+02:00 | The store service supplies the regional holidays of all regions, and each store has confirmed the next 60 days | Store service |
| +46:00 2028-09-28 16:00+02:00 | The store service answers open or closed or unknown, and unknown means no offer. The 23 stores are switched on again | Release record |

<a id="sec-supporting_information"></a>

# Supporting Information

- Request for comments 4, version 1.1, as approved on 16 June.
- The pull request of task 5 with its review.
- The 26 answers to the question about the old text.

*Added on 17 November 2028.* All twelve tasks are done. In the first three months, until 13 November, 118,000 orders were collected on the same day, 97% of them within the promised time [1]. In the next feature, the agents listed eleven assumptions. Eight were harmless, and three went to the business [1]. The search for comments (SC-08) found 34 places in three repositories. Five of them were decisions that nobody had taken. One concerned the hour that exists twice when the clocks go back, on 29 October. It was decided nine days before [2].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 12.6: Worked Example — Specifying Click and Collect Changes*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch12-specification-driven-development.qmd
2. DocForge AI software engineering examples (2026). *Nobody heard what was missing: illustrative assumptions (cases/delegated-feature/assumptions.yaml)*.

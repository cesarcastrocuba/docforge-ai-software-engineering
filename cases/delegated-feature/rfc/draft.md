---
title: "Same-Day Collection in 220 Stores"
subtitle: "Four pages on behaviour, a plan for each team and 17 tasks"
doc_type: rfc
rfc_id: 4
status: "review"
authors:
  - "Product owner of the order process"
  - "Engineer of the ordering team"
  - "Engineer of the fulfilment team"
reviewers:
  - "Store manager, one of the 220"
  - "Storefront team"
  - "Checkout architect"
  - "Contact centre"
  - "Security engineering"
  - "Works council"
created: "2028-06-02"
review_until: "2028-06-16"
date: "2028-06-14"
language: en
diagram_style: classic
document_control:
  version: "1.1.0"
  status: "Review"
  owner: "Product owner of the order process"
  reviewers:
    - "Store manager, one of the 220"
    - "Contact centre"
    - "Security engineering"
  approvers:
    - "Head of the store organization"
    - "Checkout architect"
    - "Head of engineering"
  history:
    - version: "1.0.0"
      date: "2028-06-02"
      author: "Product owner of the order process"
      changes: "First version for all reviewers, with nine open questions"
    - version: "1.1.0"
      date: "2028-06-14"
      author: "Product owner of the order process"
      changes: "After reading aloud: three rules clearer, table of examples for closing times, seven of nine questions answered"
---

# Summary {#sec-summary}

A customer who orders in time collects the order in a store on the same day, two hours later. This works in all 220 stores for what lies on a shelf there [@del-handbook-12-6], except furniture, chilled food and the last piece. Payment stays online, and no store gets a new system.

The behaviour stands in 22 rules, three tables of examples and a list of what is not included. A store manager can check them in 15 minutes. Agents will write most of the code, in 17 tasks. Each task names the rules it fulfils and the check that proves it.

**We ask for three decisions by Friday, 16 June:** the rules for stores by the store organization, the three plans by the checkout architect, and the way of working with agents by the head of engineering. The product owner answers for the behaviour as a whole.

<!-- standards -->

# Motivation {#sec-motivation}

Today an order for collection travels from the distribution centre to the store and arrives after two or three days. Often, the item was in the store all the time.

**We have tried this before.** In summer 2027, three teams built three interpretations of "available" [@del-handbook-12-6]. Ordering meant "in the stock of the store". Fulfilment meant "on the shelf and not reserved". The storefront meant "available somewhere, collection possible". Each team had a ticket, each ticket was right, and two of three parts were built again before we stopped [@del-assumptions].

This time, agents write most of the code. That makes the old mistake cheaper to repeat. An agent does not ask in the corridor what was meant. It takes the most plausible meaning, and it does so three times in three repositories.

**Goals.** One meaning for all teams. Ready in eight weeks [@del-handbook-12-6]. At least 95% of the orders ready at the promised time [@del-assumptions].

# Proposal and Detailed Design {#sec-proposal}

## Words {#sec-words}

- **Available** means: on the shelf of the chosen store, according to the stock system, minus everything reserved, minus one item as a reserve. Furniture and chilled food are never available in this sense.
- **Ready** means: an employee has put the order on the collection shelf and has scanned it.
- **Collection time** is the earliest time that we promise: on the same day, two hours after the order is placed; otherwise by rule 5.
- **Later collection** is the current collection service: delivered to the store after two or three days.
- **Placed** means: when the customer sees the collection time before the payment. This time is held for 15 minutes.

## Rules {#sec-rules}

Rules 4 and 9 quote the handbook [@del-handbook-12-6] and carry no keyword, but they are normative too. The others are ours [@del-assumptions].


### Offer

| No. | Rule |
| ---: | :--- |
| 1 | When all items of an order are available in the chosen store, rule 4 permits it and the store is not paused, the storefront MUST offer collection in this store on the same day. |
| 2 | When one item is not available, the storefront MUST offer the later collection for the whole order. It MUST NOT divide the order. |
| 3 | When the stock system does not answer within 200 milliseconds, the storefront MUST NOT offer the same day. |
| 4 | When the order is placed more than two hours before closing time, collection is possible today [@del-handbook-12-6]. |
| 5 | When it is placed later, or on a day on which the store is closed, the collection time MUST be one hour after opening on the next day on which the store is open, and 10:00 at the earliest. |
| 6 | When the order is placed after midnight and before the store opens, rule 5 applies as in the evening. The next day is then the day that has just begun. |
| 7 | The storefront MUST show the collection time before the customer pays. |
| 8 | A store MUST be able to pause the same day by itself, on its device, for the rest of the day at most. Meanwhile, it offers collection on the next day on which it is open, by rule 5. |
| 9 | The opening hours are taken from the store service [@del-handbook-12-6]. |

### Order

| No. | Rule |
| ---: | :--- |
| 10 | With the payment, the order service MUST reserve the items in the store. Availability and collection time are checked again just before the payment. When an item is no longer available, or the 15 minutes are over, nothing is charged, and the customer sees the new offer. |
| 11 | A reservation MUST end when the order is collected, cancelled or expired. |
| 12 | The confirmation MUST name store, collection time and opening hours of this day, and a code. |
| 13 | The customer MAY cancel until the order is collected. The payment goes back at once. |

### In the store

| No. | Rule |
| ---: | :--- |
| 14 | The order MUST appear on the devices of the store within one minute. |
| 15 | An employee MUST confirm each item. When an item is missing, the employee reports it with one tap. |
| 16 | When an item is missing, the customer MUST be told at once and choose: the rest today, everything later, or cancellation. Without an answer within one hour, the rest is prepared. What is missing MUST be paid back. The collection time moves by the time that the choice took. When it would then lie after closing, rule 5 applies. |
| 17 | When half of the time until collection has passed, counted in opening hours, and nobody has begun, the store manager MUST receive a reminder. |
| 18 | When the collection time has come, the customer MUST receive the message "Your order is ready for collection today from …". |

### Handover

| No. | Rule |
| ---: | :--- |
| 19 | The employee MUST scan the code of the customer. It works once. Without a code, the employee types the surname from an identity document, and the device says whether it fits the order. |
| 20 | The order stays on the shelf until the end of the seventh day. The customer MUST receive a reminder on the fifth. |
| 21 | After the seventh day, the order MUST be cancelled and paid back. |
| 22 | Every step MUST be recorded with its time, and without the name of the employee. |

## Examples {#sec-examples}

| Order placed | Store closes | Collection time |
| :--- | :--- | :--- |
| 14:00, paid at 14:02 | 20:00 | Today from 16:00 |
| 17:59 | 20:00 | Today from 19:59 |
| 18:00 | 20:00 | **Tomorrow from 10:00.** "More than two hours" excludes the limit |
| 18:30 | 20:00 | Tomorrow from 10:00 |
| 18:30, store opens at 11:00 tomorrow | 20:00 | Tomorrow from 12:00 |
| 13:00, store paused at 12:30 | 20:00 | Tomorrow from 10:00 |
| 23:59, store opens at 09:00 | 20:00 | Tomorrow from 10:00 (rule 5) |
| 07:15, store opens at 09:00 | 20:00 | Today from 10:00 (rule 6) |
| Saturday 19:00 | 20:00, closed on Sunday | Monday from 10:00 |
| Sunday 12:00 | Closed on Sunday | Monday from 10:00 |

: Collection times, for rules 4 to 6 [@del-handbook-12-3] [@del-handbook-12-6] [@del-assumptions] {#tbl-times}

The third line took a quarter of an hour. The store manager said: "Nobody will open the door at eight" [@del-handbook-12-3]. The second line leaves one minute to collect. The store organization accepts this, because the page shows the closing time and the order waits for seven days [@del-assumptions].

| On the shelf | Reserved | Ordered | Available? |
| ---: | ---: | ---: | :--- |
| 5 | 1 | 3 | Yes: 5 − 1 − 1 = 3 |
| 5 | 1 | 4 | No |
| 1 | 0 | 1 | No: the last item often lies in somebody's basket |
| No answer | | 1 | No |
| 9, chilled food | 0 | 1 | No: later collection |

: Availability, for rules 1 to 3 [@del-assumptions] {#tbl-available}

Cases from the counter, for rules 15 to 21 [@del-assumptions]:

| What happens | What the customer reads | What the store sees |
| :--- | :--- | :--- |
| One of two items is missing | Three choices, valid for one hour | Order waits until the choice; new collection time |
| The same, for an order placed at 17:59; no answer until 20:30 | "Tomorrow from 10:00", and the money for the missing item | Rest is prepared in the morning |
| Somebody else buys the last item during the payment | Nothing charged; new offer | Nothing |
| The customer comes before the collection time | Nothing new | "Ready" or "in progress" |
| The customer comes on the eighth day | "Paid back on …" | Order no longer on the list |
| Somebody else comes with the code | Nothing | Handover is permitted |


## Qualities {#sec-qualities}

- Availability is shown in under 300 milliseconds for 95% of requests [@del-handbook-12-6]. Two thirds of this time belong to the stock system.
- 60 orders a minute can be placed for all stores together, four times what we expect at Christmas [@del-assumptions].
- All texts exist in every language of the shop, and all pages can be used with a screen reader.
- Pages meet the European Accessibility Act, applicable since 28 June 2025, measured against EN 301 549 [@del-eaa].
- If the ordering of the same day fails, the later collection still works.

## Not included {#sec-not_included}

Furniture, chilled food and payment in the store [@del-handbook-12-6]. Also not: a new design of the page for stores, a search for "stores near me", notifications other than those of rules 12, 16, 17, 18 and 20, and collection from lockers [@del-assumptions]. Agents complete things. Whatever stands here is not built, even if it looks useful.

## One owner for each answer {#sec-owners}

@fig-owners shows who answers which question. In 2027, each team calculated availability for itself. Ordering owns the reservations, the messages and the money, and fulfilment calls its functions.

```diagram
type: dataflow
id: fig-owners
title: "Each question has one owner"
alt: "A customer chooses a store on the storefront. The storefront asks the availability function of fulfilment whether all items are in the store, and receives yes, no or paused. Fulfilment asks the stock system what is on the shelf, and the order record what is reserved. The device in the store tells fulfilment when the store pauses. The storefront asks the collection time function of ordering when they can be collected, which in turn asks the store service for the opening hours of that date. After payment, the order goes to the ordering team's order record, and from there to the device in the store."
elements:
  - {id: cust, kind: external, label: "Customer", at: [0, 0]}
  - {id: front, kind: process, label: "Storefront", at: [0, 1]}
  - {id: avail, kind: process, label: "Fulfilment", at: [1, 0]}
  - {id: stock, kind: external, label: "Stock system", at: [2, 0]}
  - {id: time, kind: process, label: "Ordering", at: [1, 2]}
  - {id: hours, kind: external, label: "Store service: opening hours", at: [2, 2]}
  - {id: order, kind: store, label: "Order and reservation", at: [1, 1]}
  - {id: device, kind: external, label: "Device in the store", at: [2, 1]}
relations:
  - {from: cust, to: front, label: "Order, store"}
  - {from: front, to: avail, label: "Available?"}
  - {from: avail, to: front, label: "Yes, no, paused"}
  - {from: avail, to: stock, label: "On the shelf?"}
  - {from: order, to: avail, label: "Reserved"}
  - {from: front, to: time, label: "When?"}
  - {from: time, to: front, label: "Time"}
  - {from: time, to: hours, label: "Hours for this date?"}
  - {from: front, to: order, label: "Paid order"}
  - {from: order, to: device, label: "To prepare"}
  - {from: device, to: avail, label: "Pause"}
```

## Plans and tasks {#sec-plans}

| Team | Plan in short | Tasks |
| :--- | :--- | ---: |
| Fulfilment | One function `available(store, items)`, used by everybody; list and pause on the device; reminder; record of steps | 7 |
| Ordering | One function `collection_time(store, now, paused)`; reservation in the order's own transaction; messages; expiry | 7 |
| Storefront | Asks both functions and calculates nothing; choice of store; pages after the order | 3 |

: The plans; each has half a page in its repository [@del-handbook-12-6] [@del-assumptions] {#tbl-plans}

The contracts, the two functions and the reservation are done first, then the other red tasks 10, 12, 15 and 16 [@del-assumptions]:

| Task | Team | Rules | Proof |
| :--- | :--- | :--- | :--- |
| 1 Contracts of both functions, of the new event, and of message, time and refund | Ordering | 1, 4, 14, 16 | Compatibility check; readers found by the script; red class |
| 2 `available`, with reservations and pause | Fulfilment | 1, 2, 8 | @tbl-available, four hidden cases, one property |
| 3 No answer from the stock system | Fulfilment | 3 | Stand-in that never answers |
| 4 `collection_time`, also for a paused store | Ordering | 4, 5, 6, 8 | @tbl-times, six hidden cases, one property |
| 5 Opening hours from the store service | Ordering | 9 | Test against the service |
| 6 Reservation with the payment | Ordering | 10, 11 | Interruption after each step; last item sold during the payment; 60 orders a minute; red class |
| 7 Offer and collection time on the page | Storefront | 1, 2, 7 | Recorded page, screen reader; later collection without the two functions; 300 milliseconds with 200 pages a second |
| 8 Choice of store, with what a paused store offers | Storefront | 8 | Pause seen within a minute |
| 9 Pages to confirm, to cancel and to choose when an item is missing | Storefront | 12, 13, 16 | Cases from the counter; all languages; screen reader |
| 10 Cancellation, payment back in full or in part, new collection time | Ordering | 13, 16 | One of two items; no answer for an hour; red class |
| 11 List and pause on the device | Fulfilment | 8, 14, 15 | Recorded session in one store |
| 12 Missing item; calls ordering for message, time and refund | Fulfilment | 16 | Cases from the counter; red class |
| 13 Reminder in the store | Fulfilment | 17 | Clock moved in the test |
| 14 Messages to the customer, and the code | Ordering | 12, 16, 18 | Sent once, also after a restart |
| 15 Handover | Fulfilment | 19 | Recorded session; second use refused; red class |
| 16 Expiry | Ordering | 20, 21 | Clock moved; red class |
| 17 Record of steps | Fulfilment | 22 | Search for names finds none |


**How we work with agents.** We ask five questions before a task goes to an agent: goal, cost of checking, damage, learning, and who else reads this [@del-handbook-11-6]. Tasks 6, 10, 12 and 16 move money, so engineers write them in conversation. An agent MUST stop when a rule contradicts another one or the code. A change of behaviour begins in this text [@del-handbook-12-4].

# Alternatives Considered {#sec-alternatives_considered}

## Tickets for each team {#sec-alt-tickets}

Coordination takes place in meetings. Everybody knows this way. **Rejected:** it is the one that failed [@del-handbook-12-6].

## A complete specification {#sec-alt-complete}

It contains all technical details, and everything is decided before the start. **Rejected:** the draft had 40 pages, and nobody read it [@del-handbook-12-6].

## Four pages on behaviour, a plan for each team, 17 tasks {#sec-alt-short}

Everybody can read the text, and everybody has read the same. It leaves technical decisions to the plans. **Proposed** [@del-handbook-12-6].

## One agent for everything {#sec-alt-one}

One agent builds all parts in three repositories, and we look at the result. It would be quick. But "available" would again be decided by whoever writes the code, and nobody can review 9,000 lines in a day [@del-assumptions]. **Rejected.**

# Drawbacks and Risks {#sec-drawbacks_and_risks}

- **It costs nine days before the first line of code** [@del-handbook-12-6].
- **The reserve of one item** hides about 4% of what stores really have [@del-assumptions]. We prefer that to a customer in front of an empty shelf. For the same reason, up to 5% of requests lose the offer because the stock system is slow.
- **It costs the stores time:** 110 to 220 hours a day for all of them together, which the store organization pays from the sale of these orders [@del-assumptions].
- **Two hours are a promise by people.** On the Saturday before Christmas, a store may not keep it. Rule 8 exists for this.
- **A text can be complete in form and wrong in content.** The risk register of this feature treats what follows from delegated work.

# Migration and Rollout {#sec-migration_and_rollout}

1. **Weeks 1 to 5,** from 19 June: contracts, both functions and reservation, then the red tasks, then the rest. Expiry may follow until week 8, because it is needed only on the eighth day. Everything is switched off for customers.
2. **Weeks 6 and 7,** after the agreement of the works council: three of the twelve stores of week 8, with employees as customers.
   Meanwhile, each of the 220 stores is instructed: half an hour for each shift, and one order prepared as an exercise. We expect six minutes of work for each order, or half an hour to an hour a day for a store.
3. **Week 8,** to 11 August: twelve stores with customers, for one week.
4. **Friday, 11 August:** the store organization and the head of engineering decide on the next step. They need all 17 tasks accepted, an answer to the two open questions or a rule for the time until it comes, a passed test with 60 orders a minute and 200 pages a second, 95% of the orders ready in time in the twelve stores, and the expiry shown with a moved clock, since no order of a customer is seven days old by then. Orders of employees that nobody collects are cancelled by hand until then. A store that has not done its exercise starts later.
5. **Monday, 14 August:** all 220 stores. One switch for each store and one for all.

We expect five to ten orders a day for each store, so one late order says nothing. If fewer than 90% of the last 30 orders of a store were ready in time, we talk with the store on the same day. Without a remedy within two days, its switch is turned off [@del-assumptions].

# Security and Privacy {#sec-security_and_privacy}

- The code for collection says nothing about the customer and works once.
- The device in the store shows first name, initial and order, and no address.
- An identity document is looked at and never recorded. Steps and identity checks follow the data minimisation principle of the GDPR, Article 5(1)(c) [@del-gdpr].
- Steps are recorded without the name of the employee, as proposed to the works council. Times are evaluated for each store, weekly and as a share of its last 30 orders, and never for a shift or a person. **Without the agreement of the works council, no step is recorded.** The store organization brings it by 21 July, before week 6 [@del-assumptions].

# Open Questions {#sec-open_questions}

Seven of nine questions were answered within a week [@del-handbook-12-6] [@del-assumptions]:

| Question | Answer | Owner |
| :--- | :--- | :--- |
| What does "more than two hours" mean at the limit? | Exactly two hours is too late | Answered |
| May an order be divided? | No | Answered |
| May somebody else collect? | Yes, with the code | Answered |
| How many items are held in reserve? | One | Answered |
| Who may pause a store? | The store manager, for the rest of the day at most | Answered |
| How long does an order stay on the shelf? | Seven days | Answered |
| Do gift cards count as items? | No, they are sent by e-mail | Answered |
| **Who pays if the item is missing on the shelf?** | Open; nothing is charged to a store until then | Store organization, 30 June |
| **Does the pause of a store count in its figures?** | Open | Store organization, 30 June |


# Decision Record {#sec-decision_record}

On Monday, 12 June, a store manager read the text aloud, and everybody listened [@del-handbook-12-6]. Three rules were not understood at once and are clearer now: 5, 8 and 16. **The approval is on the agenda of 16 June.** It would permit the start of the tasks on Monday, 19 June.

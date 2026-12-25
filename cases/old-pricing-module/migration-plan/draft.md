---
title: "Migration Plan: The Old Pricing Module"
subtitle: "Facade, recorded behaviour and eight slices"
doc_type: "migration-plan"
program: "Replacement of the pricing module of 2006"
version: "2.0.0"
status: "Approved"
owner: "Pricing team lead"
start: "2028-11-27"
end: "2029-11-23"
language: "en"
diagram_style: classic
date: "2029-04-27"
data:
  workloads: "data/workloads.csv"
document_control:
  version: "2.0.0"
  status: "Approved"
  owner: "Pricing team lead"
  reviewers:
    - "Checkout architect"
    - "Platform team lead"
    - "Pricing department"
    - "Operations lead"
    - "Finance partner"
  approvers:
    - "Head of engineering"
    - "Head of the pricing department"
  history:
    - version: "1.0.0"
      date: "2028-11-24"
      author: "Pricing team lead"
      changes: "Choice of the way; map, recording, facade and the building of slices 1 and 2 approved"
    - version: "2.0.0"
      date: "2029-04-27"
      author: "Pricing team lead"
      changes: "Results of the map and the recording; eight slices with dates; approved before the first slice"
---

# Context and Scope {#sec-context_and_scope}

The pricing module calculates prices for the stores, the shop and the wholesale business. It dates from 2006 and consists of 84,000 lines and 310 database procedures. Support for its runtime ends on 31 January 2030 [@pri-handbook-18-6] [@pri-assumptions]. A review in November 2028 called this the most urgent finding on prices, together with a second one: of the two engineers who know the module, one retires in the spring.

**The plan has two parts.** First, we find out what the module does (November to April). Then we replace it in eight slices (May to October). Version 1.0 permitted the first part and the building of slices 1 and 2, without a switch. This version contains the results and asks for the switches. Slice 1 is built, calculates along since 23 April and has its branches in the drawers. Slice 2 is being built since 19 March, with two people of a supplier for twelve weeks, until 12 June. This costs 110,000 euros. The reserve of 90,000 is used up by it, and the head of engineering approved the other 20,000 on 16 March.

**Not included:** new kinds of price, which wait until the end; the choice of prices by the department; the database of articles. During the peak season, the calculation of prices is not changed [@pri-handbook-18-6]. For us, this means from 16 November 2029 to 6 January 2030. The prices themselves change every day.

<!-- standards -->

# Baseline {#sec-baseline}

| What we counted | Result | How we know |
| :--- | ---: | :--- |
| Rules found by agents in six weeks | 412 | Each with its place in the code [@pri-handbook-18-6] |
| Confirmed by the department | 298 | Signed in portions of 20 [@pri-handbook-18-6] [@pri-handbook-18-1] |
| Corrected | 61 | The code did something else than intended [@pri-handbook-18-6] |
| Deleted | 53 | "We never wanted that" [@pri-handbook-18-6] [@pri-handbook-18-1] |
| **Rules for the new module** | **359** | 298 + 61 |
| Lines that the agents could not explain | 31 | The engineers explained 26; five are open, each with its place in the code [@pri-assumptions] |
| Requests recorded, 8 January to 18 March | Ten weeks | At the boundary, personal data masked [@pri-handbook-18-6] [@pri-assumptions] |
| Cases chosen from them | 14,000 | By variety and not by frequency [@pri-handbook-18-6] |
| Branches that no recorded request reached | 436 of 3,970 | Counter on each branch, set by the profiler of the runtime without a restart; the nine ways past the interface were recorded at the database [@pri-handbook-18-6] [@pri-assumptions] |
| Questions to the engineer who retired on 29 March | 340 | Answers in the repository [@pri-handbook-18-6] [@pri-assumptions] |
| Restart and restore of the old module, 16 January | 47 minutes | Exercise that the review had asked for, at night, on the second instance; the profiler of 8 January was a signed exception, and its counters were saved before [@pri-assumptions] |
| Ways past the interface | 9 | Six in the code, three only in the logs of the database. All nine go through the facade or have ended since 23 February (PM-11 to PM-13) [@pri-assumptions] |

: What the module does, as far as we know it {#tbl-baseline}

**We checked the descriptions of the agents.** Of 60 statements, 56 were right. The four wrong ones all relied on a name: a procedure called `stdRound` had not rounded since 2014 [@pri-assumptions]. All 412 rules were therefore examined against the code before the department saw them.

# Target {#sec-target}

One new module with one interface. A rule stands in one place, has a name that the department uses, and has at least one example. Rounding comes from the shared `money.rounding`.

**A slice is accepted** when six things are true:

1. All its cases have been calculated by both modules, and each difference has a cause and a decision. The drawer "unknown" is empty [@pri-handbook-18-2].
2. The department has signed the intended corrections.
3. For a week, the new module has calculated along in production, and its price was only compared.
4. The switch back has been practised in the week before, with a clock.
5. Each unreached branch of the slice is in one of the drawers of @tbl-drawers.
6. The facade and the new module have carried 7,000 requests a second after a change of all prices, with 95% of the answers within 50 milliseconds and fewer than one error in 10,000 [@pri-assumptions].

# Strategy by Workload {#sec-strategy_by_workload}

Three ways were compared in November [@pri-handbook-18-6].

| Way | Estimate | Assessment |
| :--- | :--- | :--- |
| Translate everything automatically and switch at Easter | 500,000 euros, 5 months | Rejected: nobody could say what would be the same |
| Rebuild from new requirements | 2 million euros, 2 years | Rejected: ends ten months after the support, costs 900,000 euros more and leaves no year with a way back |
| **Facade, recorded behaviour, eight slices** | **1.1 million euros, 12 months** | Chosen |

: Three ways {#tbl-ways}

A rewrite had been estimated at 2.4 million in 2022 and rejected [@pri-handbook-18-6]. That was right, at the prices of 2022. What has become cheap since is the writing. Knowing and proving have not.

| Where the money goes | November 2028 | April 2029 | Share |
| :--- | ---: | ---: | ---: |
| Knowing: map, rules, questions, time of the department | 270,000 | 270,000 | 24% |
| Writing: eight slices, among it 30,000 for agents | 170,000 | 250,000 | 22% |
| Proving: recording, comparison, calculating along | 330,000 | 360,000 | 32% |
| Introducing: facade, switches, operation of both, support until January 2031 | 240,000 | 240,000 | 21% |
| Reserve | 90,000 | 0 | |
| **Total** | **1,100,000** | **1,120,000** | **rounded** |

: Budget and forecast [@pri-handbook-18-6] [@pri-assumptions] {#tbl-budget}

Of the 110,000 euros for slice 2, 80,000 are for writing and 30,000 for proving. Writing is still less than a quarter.

<!-- migration-inventory -->

<!-- migration-strategy-summary -->

# Waves and Schedule {#sec-waves_and_schedule}

The first slice is small and leads through everything. **The second has the greatest risk,** so that we learn early whether it works [@pri-handbook-18-4]. Wholesale has the most rules and customers with contracts.

| Wave | Slice | Rules | Switch, always a Tuesday |
| ---: | :--- | ---: | :--- |
| 1 | Facade; done on 23 February | | |
| 2 | 1: shelf prices in one country | 22 | 8 May |
| 3 | 2: discounts for wholesale | 96 | 29 May |
| 4 | 3: shelf prices in the other countries | 41 | 19 June |
| 5 | 4: prices in the shop | 38 | 24 July, after the summer sale |
| 6 | 5: prices for club members | 47 | 14 August |
| 7 | 6: campaigns | 52 | 4 September |
| 8 | 7: taxes and currencies | 29 | 25 September |
| 9 | 8: limits and special cases | 34 | 23 October |
| | **Total** | **359** | |

: Slices, rules and dates [@pri-assumptions] {#tbl-slices}

Slices 3 to 8 are built by the four engineers of the pricing team, two slices at a time, each in about six weeks. They need less time than slice 2, because each has about half of its rules or fewer and uses the parts that slices 1 and 2 have built. Slice 6 has 52 rules and gets eight weeks.

**The dates of slice 2.** On 4 May, wholesale sees the prices that will change on purpose. By 11 May, the slice is built and its branches are in the drawers. On 18 May, the department signs. From 22 May, it calculates along, with a practised way back. The two people stay until two weeks after the switch.

A slice that is not accepted moves by three weeks, and the following ones move with it. **The plan can bear one such delay.** After a second one, slice 8 waits until January. No switch falls into the summer sale: slice 3 would then wait until 24 July, and slice 4 until 14 August, so that slice 8 would come on 13 November. **The last possible date is 13 November.** After this, changes are frozen, and what is missing waits until January. The old module can carry it, because support has been bought until 31 January 2031.

<!-- migration-waves -->

# Dependencies {#sec-dependencies}

- **The department is the narrow place.** Its three people have eleven hours a week for this plan, agreed in writing. This is enough for 40 questions a week. No second migration uses the same people [@pri-handbook-18-5] [@pri-assumptions].
- The engineer who stays is released for half of the time until October.
- The one who retired may be called. They have offered it, and there is a contract for up to 20 hours [@pri-assumptions].
- The shared cache stands in front of the facade and is never emptied. Each entry carries the name of the module that calculated it. Before a switch, the entries of the new module are filled in. For a year, both modules calculate each changed price, and both entries are replaced. The review of November asked for this after the summer sale.
- Slices 1 to 6 take the tax from the old module, through the facade. Slice 7 replaces it for all.

# Cutover {#sec-cutover}

@fig-side shows one slice during its week of calculating along.

```diagram
type: dataflow
id: fig-side
title: "Both calculate, and one answers"
alt: "A request for a price goes to the facade. The facade asks the module that answers for this article and returns its price. It sends the same request to the other module, whose answer goes only to the comparison. The comparison writes differences with their cause to a list that the department reads."
elements:
  - {id: caller, kind: external, label: "Stores, shop, wholesale", at: [0, 0]}
  - {id: facade, kind: process, label: "Facade with switch", at: [0, 1]}
  - {id: old, kind: process, label: "Old module", at: [0, 2]}
  - {id: new, kind: process, label: "New module", at: [1, 1]}
  - {id: comp, kind: process, label: "Comparison", at: [1, 2]}
  - {id: list, kind: store, label: "Differences by cause", at: [2, 2]}
  - {id: dep, kind: external, label: "Pricing department", at: [2, 1]}
relations:
  - {from: caller, to: facade, label: "Request"}
  - {from: facade, to: caller, label: "Price"}
  - {from: facade, to: old, label: "Asks"}
  - {from: old, to: facade, label: "Answers"}
  - {from: facade, to: new, label: "Same request"}
  - {from: old, to: comp, label: "Price"}
  - {from: new, to: comp, label: "Price"}
  - {from: comp, to: list, label: "Difference"}
  - {from: list, to: dep, label: "To decide"}
```

1. **Tuesday, 07:00:** the last comparison is green. The authority for the data of this slice moves to the new module, and the old one receives copies from then on. Which module answers is decided for each article until 11:00.
2. **07:15:** the new module answers for 5% of the articles. Each article has one price at any time. Discounts, member prices, campaigns and limits depend on a customer or an order. In slices 2, 5, 6 and 8, customers are therefore divided and not articles, and an order is never calculated by two modules.
3. **09:00:** 50% of the articles, if no difference is without a cause. More than 50 milliseconds or one error in 1,000 for five minutes leads back, here and at every later step. If one module does not answer within 100 milliseconds, the facade returns the last known price.
4. **11:00:** all articles. The old module calculates along for two weeks, and the prices are compared.
5. **Every evening** for two weeks, the department reads the figures of the business: revenue, margin and discounts for each group of articles.

# Rollback {#sec-rollback}

**One switch for each slice leads back within a minute.** It works because the old module stays able to run and receives every change of a price as a copy. The decision may be made by the engineer on duty alone. They have to give no reason first. The authority for the data returns with the switch. The changes since the last copy, at most a minute old, are applied before. The cache then delivers the entries of the old module, which are warm and current.

**A rule may change during the year as well,** for example a tax rate. Until the end of the year, each change of a rule is made and tested in both modules. The engineer who stays does this for the old one, with one day a week after October. A way back also brings back the 53 rules that we have deleted and the 61 that we have corrected. The department knows this list, and the service desk has it for such a day [@pri-assumptions].

**The old module stays for a full year after the last slice,** until October 2030. That is the longest cycle of our business [@pri-handbook-18-2]. The support costs 45,000 euros for twelve months [@pri-assumptions]. Two colleagues would have preferred to save them.

A new kind of price that the old module does not know has no way back. During the year, the department signs this for each new kind.

After 31 January 2030, the old module gets no connection to the outside and answers only the facade.

# Validation and Acceptance {#sec-validation_and_acceptance}

## Branches that no request has reached {#sec-unreached}

The recording ran from January to March. What happens in other months is not in it. For each of the 436 branches, agents look for an explanation in the code, in the history and in the logs of the last six months. It ends in one of three drawers:

| Drawer | What follows |
| :--- | :--- |
| Explained and needed | A case is written by hand and belongs to its slice |
| Explained and not needed, for example a country that we have left | Not taken over; the department signs |
| **No use found** | Listed in the final report on the old module; not taken over, if the department approves the report |

: Three drawers {#tbl-drawers}

The drawers are filled slice by slice, two weeks before each switch. A branch without a use that lies in the code of slices 1 to 7 stops this slice until the department has decided. Those in the special cases are collected for one report on 5 October, before slice 8.

## Seasonal cases {#sec-seasonal}

By hand, we have added cases for the end of the year, both changes of clocks, the two sales and a change of the tax rate: 61 in total [@pri-assumptions].

# Decommissioning {#sec-decommissioning}

| What | Until | Who |
| :--- | :--- | :--- |
| Code and procedures into the archive | A year after the last switch, 1 November 2030 at the earliest | Pricing team |
| Database, after a copy for the tax authorities, ten years | 1 November 2030 | Platform team |
| Accounts, jobs, dashboards, entry in the catalogue | 15 November 2030 | Platform team |
| Contract for the runtime | Ends on 31 January 2031 | Finance partner |

: Switching off {#tbl-off}

# Risks {#sec-risks}

| Risk | What we do | What remains |
| :--- | :--- | :--- |
| A rule stands neither in the code as we read it nor in anybody's memory | Calculating along; a year with the old module | We learn of it in operation |
| No reserve is left before the first switch | Every further euro is a decision of the head of engineering, with the finance partner, within a week | A second surprise costs time or scope |
| The department agrees to everything because it is tired | Portions of 20; every tenth question has an answer we know to be wrong | Watched each month |
| Slice 2 is not ready on 29 May | It comes early, and two more people help until 12 June | Slices 7 and 8 could move to January |
| Prices are right and the business is wrong | Figures of the business every evening | Somebody has to read them |

: Risks [@pri-assumptions] {#tbl-risks}

# Communication {#sec-communication}

Stores and wholesale hear about a slice a week before its switch, in two sentences. Wholesale also sees every price of slice 2 that is to change on purpose, two weeks before the department signs. During the two weeks after it, one telephone number is answered by a person of the pricing team. The head of engineering receives one page a month: slices, differences without a cause, money.

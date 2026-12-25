---
title: "Architecture Review: Prices in the Checkout"
subtitle: "Three things that were in order on paper"
doc_type: "arch-review"
system: "Prices in the checkout: old pricing module, price service, module `pricing`"
review_date: "2028-11-09"
reviewers:
  - "Architect of the store systems (lead)"
  - "Operations lead"
  - "Security engineer"
scope: "How a price is calculated, delivered and rounded, from the old pricing module to the invoice"
method: "atam"
language: "en"
diagram_style: classic
date: "2028-11-10"
data:
  findings: "data/findings.csv"
  utility_tree: "data/utility-tree.csv"
document_control:
  version: "1.0.0"
  status: "Reviewed"
  owner: "Architect of the store systems"
  reviewers:
    - "Checkout architect"
    - "Pricing team lead"
    - "Platform team lead"
    - "Pricing department"
  approvers:
    - "Head of engineering"
  history:
    - version: "1.0.0"
      date: "2028-11-10"
      author: "Architect of the store systems"
      changes: "Result of the meeting of 9 November"
---

# Executive Summary {#sec-executive_summary}

**The architecture of prices is good enough for this Christmas if two tests of next week pass, and it is not good enough for the one after next.** The old pricing module has to be replaced before the support of its runtime ends on 31 January 2030. The decision on the way should be made by 24 November.

The review found a pattern behind the incidents of this year. Three things were in order on paper:

- A signed record named a hit rate of 97.4%. Nobody had measured it [@pri-handbook-16-6].
- The board of the architecture showed zero violations. The class for rounding existed ten times [@pri-handbook-17-6].
- The old module is described as "stable". It is, because hardly anybody dares to change it [@pri-assumptions].

**We therefore asked of each statement: how do we know?** Nine findings remain. Two are critical, and both concern the old module.

# Scope and Method {#sec-scope_and_method}

The review covers the way of a price: the old pricing module, which calculates it; the price service, which delivers it to the shop; the module `pricing` in the checkout, which applies it to a basket; and the rounding on the invoice. Payment and the choice of prices by the department are not included.

**Preparation by an agent, assessment by people.** An agent read 70 pages and four repositories. It drew up 34 questions. The teams answered 23 in writing and crossed out six. Five were left for the meeting [@pri-assumptions]. The method is the one of the handbook [@pri-handbook-16-4]: scenarios first, then what they are sensitive to.

The checkout architect had made two of the decisions under review. The lead is therefore somebody from another area.

<!-- standards -->

# Business Drivers {#sec-business_drivers}

| Driver | What it demands |
| :--- | :--- |
| Two sales and a Christmas each year | 7,000 requests a second were expected for the summer sale, five times a normal day [@pri-handbook-16-6] |
| One price in all channels | Shop, stores, wholesale and invoice agree to the cent |
| New kinds of price | One takes seven weeks today [@pri-handbook-18-6] |
| End of support | 31 January 2030, in less than 15 months [@pri-handbook-18-6] [@pri-assumptions] |

: Drivers, named by the pricing department and the head of engineering {#tbl-drivers}

# Architectural Approaches {#sec-architectural_approaches}

@fig-modules shows who depends on whom. The arrow that is missing is the interesting one: until October, nobody could get at the rounding without `pricing`.

```diagram
type: module-dependencies
id: fig-modules
title: "Modules around prices since 20 October"
alt: "Three layers. In the checkout layer, the modules checkout, fulfilment and invoice. In the price layer, pricing and money.rounding. At the bottom, the price service with its cache and the old pricing module of 2006. Checkout depends on pricing. Checkout, fulfilment, invoice and pricing depend on money.rounding. Pricing depends on the price service, and the price service on the old module."
layers: ["Checkout", "Prices", "Sources"]
modules:
  - {id: checkout, label: "checkout", layer: "Checkout"}
  - {id: fulfil, label: "fulfilment", layer: "Checkout"}
  - {id: inv, label: "invoice", layer: "Checkout"}
  - {id: pricing, label: "pricing", layer: "Prices"}
  - {id: rounding, label: "money.rounding", layer: "Prices"}
  - {id: service, label: "Price service", layer: "Sources"}
  - {id: old, label: "Old pricing module", layer: "Sources"}
dependencies:
  - {from: checkout, to: pricing}
  - {from: checkout, to: rounding}
  - {from: fulfil, to: rounding}
  - {from: inv, to: rounding}
  - {from: pricing, to: rounding}
  - {from: pricing, to: service}
  - {from: service, to: old}
```

| Approach | Decided | What it is for |
| :--- | :--- | :--- |
| Shared cache in front of the database of prices, deletion on change | 3 April 2028 | Speed; load on the database |
| Seven rules for dependencies in the pipeline | 6 March 2028 | Modules that stay separate |
| Old pricing module as the only source | 2006, never decided again | One calculation for all channels |

: Approaches in use [@pri-handbook-16-6] [@pri-handbook-17-6] [@pri-assumptions] {#tbl-approaches}

# Quality Attribute Utility Tree {#sec-utility_tree}

The five scenarios were chosen by development, operations and the pricing department together.

<!-- utility-tree -->

# Scenarios Analysed {#sec-scenarios_analysed}

## S1: the first hour of a sale {#sec-s1}

On 1 July, 40% of all prices changed at the same time, and the cache was emptied for exactly these products. The hit rate was 81%, and 19% of 6,800 requests a second reached the database, about 1,300 [@pri-handbook-16-6] [@pri-assumptions]. It had been reduced to a quarter five weeks before.

**What the smaller database could carry follows from an older measurement.** At 4,000 requests a second, the large one was at 78% [@pri-handbook-16-6]. By proportion, its limit is about 5,100, and the limit of a quarter is about 1,280.

| Hit rate | Requests at 7,000 | Quarter: limit 1,280 | Half: limit 2,560 | Full: limit 5,130 |
| :--- | ---: | :--- | :--- | :--- |
| 97.4%, invented | 180 | 14% | 7% | 4% |
| 93%, normal day, July | 490 | 38% | 19% | 10% |
| 81%, sale, 1 July | 1,330 | **104%** | 52% | 26% |
| 60%, all prices changed | 2,800 | **219%** | **109%** | 55% |
| 0%, cache lost | 7,000 | **547%** | **273%** | **136%** |

: Load on the database as a share of its limit, calculated by proportion [@pri-assumptions] {#tbl-load}

The table is a calculation and not a measurement. It is also too kind: on 1 July, the quarter was at 101% of its calculated limit, and a third of the pages already had no price. The shares are therefore a lower bound. The load test of July replayed real requests for three days [@pri-handbook-16-6]. On its last day, all prices were changed once. It measured both hit rates and went up to 7,000 requests a second, with the full database and a warm cache. The limits of the smaller sizes were not part of it [@pri-assumptions]. Before anybody reduces the database again, they have to be measured. The full size has been back since 1 July, and it stays for this Christmas. **The two tests remain a condition.** In July, the prices were changed at night, with few requests. Nobody has seen a change of all prices during a peak, and filling the cache before a change has been built since October but is not switched on. No response times were kept after the change of prices, so the test measures them too [@pri-assumptions]. Recommendation 2 says what happens if one of them fails.

## S2: the cache is lost {#sec-s2}

The last line of @tbl-load shows that even the large database does not carry a peak without the cache. The limit on requests, which the record of April provides for, is therefore not an extra. It decides whether some pages have no price or all of them. It was built in April, and nobody has tested it (AR-04). Today, the page then says "Price currently not available". The pricing department would rather show the last known price, and the legal department has agreed for up to ten minutes [@pri-assumptions].

## S3: tax is rounded differently {#sec-s3}

In September, the rule for one country changed. The pricing team adapted `PriceRounding` in a day. Nine copies in five modules remained as they were, and 8,200 invoices from 1 October had to be corrected [@pri-handbook-17-6]. The rule "only `checkout` imports `pricing`" had been satisfied each time.

| Rule | Shortest way to green without doing what we mean | Second protection |
| :--- | :--- | :--- |
| Only `checkout` imports `pricing` | Copy the class | Report of new code that resembles an existing class [@pri-handbook-17-6] |
| No access to another module's tables | Read a nightly export instead | List of exports with owners |
| Events only through contracts | A field called `extra` with free text | Contract without free fields |
| No cycles between modules | A third module between the two | A person looks at each new module |

: The question that has been asked for every rule since October [@pri-handbook-17-6] [@pri-assumptions] {#tbl-around}

## S4 and S5: the old module {#sec-s4}

**S4: a new kind of price in two weeks.** We played it through with "three for two, only in stores". Reading the module takes three weeks, changing nine places one week, and three weeks go into comparing prices by hand. The sensitive step is the first one, because nobody can say when they have read enough. Replacing the module shortens it, and recorded cases replace the third [@pri-assumptions].

**S5: an error in the old module.**
The module consists of 84,000 lines and 310 database procedures. Two engineers know it, and one retires in the spring [@pri-handbook-18-6]. We asked for an exercise: an error from 2025 was put in again, and an engineer who did not know the module had a day. They found the place after six hours and did not dare to change it [@pri-assumptions]. "I can see what it does," they said. "I cannot see who relies on it."

# Findings {#sec-findings}

<!-- review-findings -->

<!-- review-summary -->

# Risks and Non-Risks {#sec-risks_and_non_risks}

**Not a risk.** The shared cache itself is a good choice. The 95th percentile fell from 41 to 12 milliseconds, and a corrected price is everywhere after two seconds [@pri-handbook-16-6]. The seven rules are good too: 143 violations became 11, and a new discount takes six days instead of eleven [@pri-handbook-17-6].

**A risk that we accept.** Until the old module is replaced, a new kind of price takes seven weeks. The pricing department knows this and has signed it.

# Risk Themes {#sec-risk_themes}

## Statements without an origin {#sec-theme1}

Finding AR-06 concerns more than a number. In July, the pipeline began to reject numbers without an origin in new records [@pri-handbook-16-6]. Eleven older ones have not been looked at. An engineer calculated with one sentence, reduced the database and saved about 2,200 euros a month. In the 50 minutes of the sale, an estimated 210,000 euros of turnover were lost [@pri-handbook-16-6]. At a margin of 30%, this is 63,000 euros, or 29 months of this saving [@pri-assumptions]. **They had done everything right.** They had relied on a signature.

## Counters that show zero {#sec-theme2}

Finding AR-07: after 12 weeks, the rule on `pricing` still had four known exceptions, and no new violation appeared. In the same months, nine copies came into being. A counter says how often a rule was broken. It does not say whether the rule achieved its purpose. For this, one looks at the purpose: do order and invoice agree?

## Knowledge that leaves {#sec-theme3}

Findings AR-01 and AR-02 belong together. The support ends in January 2030, but the knowledge leaves on 29 March 2029. **The second date is the harder one.** Support can be bought for longer.

# Sensitivity Points and Trade-offs {#sec-sensitivity_points}

| Point | Sensitive to | What is traded |
| :--- | :--- | :--- |
| Size of the database | Hit rate after a mass change | Up to 2,200 euros a month against pages without prices |
| Deletion on change | Number of prices changed at once | A correct price within two seconds against an empty cache |
| Rule on `pricing` | Whether something is offered in its place | Separate modules against duplicated knowledge |
| Old module as the only source | Two people | One calculation against the speed of change |

: Sensitivity points and trade-offs [@pri-assumptions] {#tbl-sensitivity}

# Recommendations {#sec-recommendations}

1. **Decide by 24 November how the old module is replaced** (AR-01), and release its two experts at once (AR-02).
2. **Before a mass change of prices, fill the cache and do not empty it** (AR-03). The test runs on 14 and 15 November with 7,000 requests a second. If it fails, prices for the campaign of 24 November and for the days after Christmas are changed at night, in four portions. The test runs in the environment for load tests, which has a database of the same size. There, the cache is switched off once, to see whether the limit on requests holds (AR-04). It is set to 6,000 today, more than the database can carry, and is changed to 4,000 before the test. If it does not hold, there is one day for a repair and a second test. If this one fails too, the head of engineering decides on 16 November whether the campaign takes place. Showing the last known price is built after the freeze, by 9 February.
3. **Leave the database at its full size** until a sale has been measured.
4. **Restart the old module once, in an exercise after the freeze** (AR-05), and restore it from its copy. Whatever replaces it will need a way back to it.
5. **Mark in eleven old records** what was measured, what comes from a source and what was assumed (AR-06). "This has not been measured" is a good answer.
6. **Compare order and invoice each night** (AR-08). It would have found the wrong rounding on 2 October.

# Action Plan {#sec-action_plan}

The owners and dates stand in @sec-findings. The test for AR-03 comes first, because changes are frozen from 17 November. **On 9 February, somebody asks what has become of each finding.** The lead of the review does this, and an unanswered finding goes to the head of engineering.

# Annexes {#sec-annexes}

**Results of the two tests,** *added on 17 November 2028.* On 15 November, all prices were changed with 7,000 requests a second. The hit rate stayed at 91%, and 95% of the answers came within 38 milliseconds. On 16 November, the limit of 4,000 held without the cache. The campaign of 24 November may take place [@pri-assumptions].

**The five questions of the meeting.** The agent left them for people, and these are the answers [@pri-assumptions]:

1. The record says "measurements with production traffic". Which ones? *None existed.*
2. The board shows zero. When did it last show something else? *In the week of 14 July.*
3. Who may still change the old module on a Friday? *Two people, and one of them would not.*
4. What does a page show when neither cache nor database answers? *Nothing that we had decided.*
5. If you could keep only one test, which would it be? *Order against invoice. It did not exist.*

**What the agent did not find.** The agent noted that the hit rate had no source. It did not note that the old module was a risk, because the documents called it stable. This came from the operations lead, who had asked how often it had been restarted since 2025. The answer was: never, and nobody wanted to be the first. It became AR-05 [@pri-assumptions].

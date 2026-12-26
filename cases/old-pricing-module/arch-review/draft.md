# Architecture Review: Prices in the Checkout

*Three things that were in order on paper*

2028-11-10
<a id="sec-executive_summary"></a>

# Executive Summary

**The architecture of prices is good enough for this Christmas if two tests of next week pass, and it is not good enough for the one after next.** The old pricing module has to be replaced before the support of its runtime ends on 31 January 2030. The decision on the way should be made by 24 November.

The review found a pattern behind the incidents of this year. Three things were in order on paper:

- A signed record named a hit rate of 97.4%. Nobody had measured it [1].
- The board of the architecture showed zero violations. The class for rounding existed ten times [2].
- The old module is described as "stable". It is, because hardly anybody dares to change it [3].

**We therefore asked of each statement: how do we know?** Nine findings remain. Two are critical, and both concern the old module.

<a id="sec-scope_and_method"></a>

# Scope and Method

The review covers the way of a price: the old pricing module, which calculates it; the price service, which delivers it to the shop; the module `pricing` in the checkout, which applies it to a basket; and the rounding on the invoice. Payment and the choice of prices by the department are not included.

**Preparation by an agent, assessment by people.** An agent read 70 pages and four repositories. It drew up 34 questions. The teams answered 23 in writing and crossed out six. Five were left for the meeting [3]. The method is the one of the handbook [4]: scenarios first, then what they are sensitive to.

The checkout architect had made two of the decisions under review. The lead is therefore somebody from another area.

This document follows [SEI Architecture Tradeoff Analysis Method (ATAM)](https://www.sei.cmu.edu/library/atam-method-for-architecture-evaluation/), ISO/IEC/IEEE 42010:2022 and [ISO/IEC 25010:2023](https://www.iso.org/standard/78176.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-business_drivers"></a>

# Business Drivers

<a id="tbl-drivers"></a>**Table 1.** Drivers, named by the pricing department and the head of engineering

| Driver | What it demands |
| :--- | :--- |
| Two sales and a Christmas each year | 7,000 requests a second were expected for the summer sale, five times a normal day [1] |
| One price in all channels | Shop, stores, wholesale and invoice agree to the cent |
| New kinds of price | One takes seven weeks today [5] |
| End of support | 31 January 2030, in less than 15 months [5] [3] |

<a id="sec-architectural_approaches"></a>

# Architectural Approaches

[Figure 1](#fig-modules) shows who depends on whom. The arrow that is missing is the interesting one: until October, nobody could get at the rounding without `pricing`.

<a id="fig-modules"></a>

![Three layers. In the checkout layer, the modules checkout, fulfilment and invoice. In the price layer, pricing and money.rounding. At the bottom, the price service with its cache and the old pricing module of 2006. Checkout depends on pricing. Checkout, fulfilment, invoice and pricing depend on money.rounding. Pricing depends on the price service, and the price service on the old module.](draft_files/diagram-1.svg)

Figure 1. Module dependencies diagram: Modules around prices since 20 October

<a id="tbl-approaches"></a>**Table 2.** Approaches in use [1] [2] [3]

| Approach | Decided | What it is for |
| :--- | :--- | :--- |
| Shared cache in front of the database of prices, deletion on change | 3 April 2028 | Speed; load on the database |
| Seven rules for dependencies in the pipeline | 6 March 2028 | Modules that stay separate |
| Old pricing module as the only source | 2006, never decided again | One calculation for all channels |

<a id="sec-utility_tree"></a>

# Quality Attribute Utility Tree

The five scenarios were chosen by development, operations and the pricing department together.

<a id="tbl-review-utility-tree"></a>**Table 3.** Quality attribute utility tree

| Quality attribute | Refinement | ID | Scenario | Importance | Difficulty |
| :--- | :--- | :--- | :--- | :---: | :---: |
| **Performance efficiency** | Peak of a sale | S1 | 7,000 requests a second with 40% of all prices changed at the same minute: 95% within 50 ms | H | H |
| **Reliability** | Loss of the cache | S2 | The shared cache stops at 7,000 requests a second: every page shows a price or says why not | H | M |
| **Functional correctness** | One calculation | S3 | The rounding of tax changes in one country: order and invoice agree to the cent on the same day | H | M |
| **Maintainability** | New kind of price | S4 | The pricing department wants a new kind of price: in all channels within two weeks | M | H |
|  | Loss of a person | S5 | The engineer who knows the old module leaves: an error in it is repaired within a day | H | H |

<a id="sec-scenarios_analysed"></a>

# Scenarios Analysed

<a id="sec-s1"></a>

## S1: the first hour of a sale

On 1 July, 40% of all prices changed at the same time, and the cache was emptied for exactly these products. The hit rate was 81%, and 19% of 6,800 requests a second reached the database, about 1,300 [1] [3]. It had been reduced to a quarter five weeks before.

**What the smaller database could carry follows from an older measurement.** At 4,000 requests a second, the large one was at 78% [1]. By proportion, its limit is about 5,100, and the limit of a quarter is about 1,280.

<a id="tbl-load"></a>**Table 4.** Load on the database as a share of its limit, calculated by proportion [3]

| Hit rate | Requests at 7,000 | Quarter: limit 1,280 | Half: limit 2,560 | Full: limit 5,130 |
| :--- | ---: | :--- | :--- | :--- |
| 97.4%, invented | 180 | 14% | 7% | 4% |
| 93%, normal day, July | 490 | 38% | 19% | 10% |
| 81%, sale, 1 July | 1,330 | **104%** | 52% | 26% |
| 60%, all prices changed | 2,800 | **219%** | **109%** | 55% |
| 0%, cache lost | 7,000 | **547%** | **273%** | **136%** |

The table is a calculation and not a measurement. It is also too kind: on 1 July, the quarter was at 101% of its calculated limit, and a third of the pages already had no price. The shares are therefore a lower bound. The load test of July replayed real requests for three days [1]. On its last day, all prices were changed once. It measured both hit rates and went up to 7,000 requests a second, with the full database and a warm cache. The limits of the smaller sizes were not part of it [3]. Before anybody reduces the database again, they have to be measured. The full size has been back since 1 July, and it stays for this Christmas. **The two tests remain a condition.** In July, the prices were changed at night, with few requests. Nobody has seen a change of all prices during a peak, and filling the cache before a change has been built since October but is not switched on. No response times were kept after the change of prices, so the test measures them too [3]. Recommendation 2 says what happens if one of them fails.

<a id="sec-s2"></a>

## S2: the cache is lost

The last line of [Table 4](#tbl-load) shows that even the large database does not carry a peak without the cache. The limit on requests, which the record of April provides for, is therefore not an extra. It decides whether some pages have no price or all of them. It was built in April, and nobody has tested it (AR-04). Today, the page then says "Price currently not available". The pricing department would rather show the last known price, and the legal department has agreed for up to ten minutes [3].

<a id="sec-s3"></a>

## S3: tax is rounded differently

In September, the rule for one country changed. The pricing team adapted `PriceRounding` in a day. Nine copies in five modules remained as they were, and 8,200 invoices from 1 October had to be corrected [2]. The rule "only `checkout` imports `pricing`" had been satisfied each time.

<a id="tbl-around"></a>**Table 5.** The question that has been asked for every rule since October [2] [3]

| Rule | Shortest way to green without doing what we mean | Second protection |
| :--- | :--- | :--- |
| Only `checkout` imports `pricing` | Copy the class | Report of new code that resembles an existing class [2] |
| No access to another module's tables | Read a nightly export instead | List of exports with owners |
| Events only through contracts | A field called `extra` with free text | Contract without free fields |
| No cycles between modules | A third module between the two | A person looks at each new module |

<a id="sec-s4"></a>

## S4 and S5: the old module

**S4: a new kind of price in two weeks.** We played it through with "three for two, only in stores". Reading the module takes three weeks, changing nine places one week, and three weeks go into comparing prices by hand. The sensitive step is the first one, because nobody can say when they have read enough. Replacing the module shortens it, and recorded cases replace the third [3].

**S5: an error in the old module.**
The module consists of 84,000 lines and 310 database procedures. Two engineers know it, and one retires in the spring [5]. We asked for an exercise: an error from 2025 was put in again, and an engineer who did not know the module had a day. They found the place after six hours and did not dare to change it [3]. "I can see what it does," they said. "I cannot see who relies on it."

<a id="sec-findings"></a>

# Findings

<a id="tbl-review-findings"></a>**Table 6.** Architecture review findings

| ID | Title | Severity | Quality attribute | Status | Owner | Due | Recommendation |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AR-01 | Support for the runtime of the old module ends on 31 January 2030 | Critical | Maintainability | Open | Head of engineering | 2028-11-24 | Decide on one of three ways of replacement |
| AR-02 | Two people know the old module and one of them leaves in the spring | Critical | Maintainability | Open | Pricing team lead | 2028-11-27 | Release both for half of their time and begin with the one who leaves |
| AR-03 | After a mass change of prices the shared cache is empty for exactly these products | High | Performance efficiency | Open | Platform team lead | 2028-11-16 | Refill instead of delete and test with 7000 requests a second |
| AR-04 | Nobody has tested the limit on requests that applies when the cache is lost | High | Reliability | Open | Platform team lead | 2028-11-16 | Test the limit now and show the last known price from February |
| AR-05 | The old module has not been restarted since 2025 and no restore has been tried | High | Reliability | Open | Operations lead | 2029-01-19 | Restart and restore in an exercise before anything in the module or around it is changed |
| AR-06 | Nobody knows which decisions rest on a number in a decision record | High | Reliability | Open | Checkout architect | 2028-12-15 | Mark the origin in the eleven records from before July |
| AR-07 | A copy of forty lines satisfies the rule on pricing | High | Modifiability | Mitigated | Pricing team lead | 2028-10-20 | Offer money.rounding and name it in the message of the rule |
| AR-08 | The report of new duplicates finds copies and not similar calculations | Medium | Modifiability | Open | Checkout architect | 2029-01-26 | Compare totals of order and invoice each night |
| AR-09 | Eleven old violations have no end date | Medium | Modifiability | Open | Checkout architect | 2028-11-24 | Owner and date for each or delete the rule |

<a id="tbl-review-summary"></a>**Table 7.** Findings by severity and status

| Severity | Open | Accepted | Mitigated | Closed | Total | Share |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Critical | 2 | 0 | 0 | 0 | 2 | 22.2% |
| High | 4 | 0 | 1 | 0 | 5 | 55.6% |
| Medium | 2 | 0 | 0 | 0 | 2 | 22.2% |
| Low | 0 | 0 | 0 | 0 | 0 | 0.0% |
| **Total** | **8** | **0** | **1** | **0** | **9** | **100.0%** |

<a id="sec-risks_and_non_risks"></a>

# Risks and Non-Risks

**Not a risk.** The shared cache itself is a good choice. The 95th percentile fell from 41 to 12 milliseconds, and a corrected price is everywhere after two seconds [1]. The seven rules are good too: 143 violations became 11, and a new discount takes six days instead of eleven [2].

**A risk that we accept.** Until the old module is replaced, a new kind of price takes seven weeks. The pricing department knows this and has signed it.

<a id="sec-risk_themes"></a>

# Risk Themes

<a id="sec-theme1"></a>

## Statements without an origin

Finding AR-06 concerns more than a number. In July, the pipeline began to reject numbers without an origin in new records [1]. Eleven older ones have not been looked at. An engineer calculated with one sentence, reduced the database and saved about 2,200 euros a month. In the 50 minutes of the sale, an estimated 210,000 euros of turnover were lost [1]. At a margin of 30%, this is 63,000 euros, or 29 months of this saving [3]. **They had done everything right.** They had relied on a signature.

<a id="sec-theme2"></a>

## Counters that show zero

Finding AR-07: after 12 weeks, the rule on `pricing` still had four known exceptions, and no new violation appeared. In the same months, nine copies came into being. A counter says how often a rule was broken. It does not say whether the rule achieved its purpose. For this, one looks at the purpose: do order and invoice agree?

<a id="sec-theme3"></a>

## Knowledge that leaves

Findings AR-01 and AR-02 belong together. The support ends in January 2030, but the knowledge leaves on 29 March 2029. **The second date is the harder one.** Support can be bought for longer.

<a id="sec-sensitivity_points"></a>

# Sensitivity Points and Trade-offs

<a id="tbl-sensitivity"></a>**Table 8.** Sensitivity points and trade-offs [3]

| Point | Sensitive to | What is traded |
| :--- | :--- | :--- |
| Size of the database | Hit rate after a mass change | Up to 2,200 euros a month against pages without prices |
| Deletion on change | Number of prices changed at once | A correct price within two seconds against an empty cache |
| Rule on `pricing` | Whether something is offered in its place | Separate modules against duplicated knowledge |
| Old module as the only source | Two people | One calculation against the speed of change |

<a id="sec-recommendations"></a>

# Recommendations

1. **Decide by 24 November how the old module is replaced** (AR-01), and release its two experts at once (AR-02).
2. **Before a mass change of prices, fill the cache and do not empty it** (AR-03). The test runs on 14 and 15 November with 7,000 requests a second. If it fails, prices for the campaign of 24 November and for the days after Christmas are changed at night, in four portions. The test runs in the environment for load tests, which has a database of the same size. There, the cache is switched off once, to see whether the limit on requests holds (AR-04). It is set to 6,000 today, more than the database can carry, and is changed to 4,000 before the test. If it does not hold, there is one day for a repair and a second test. If this one fails too, the head of engineering decides on 16 November whether the campaign takes place. Showing the last known price is built after the freeze, by 9 February.
3. **Leave the database at its full size** until a sale has been measured.
4. **Restart the old module once, in an exercise after the freeze** (AR-05), and restore it from its copy. Whatever replaces it will need a way back to it.
5. **Mark in eleven old records** what was measured, what comes from a source and what was assumed (AR-06). "This has not been measured" is a good answer.
6. **Compare order and invoice each night** (AR-08). It would have found the wrong rounding on 2 October.

<a id="sec-action_plan"></a>

# Action Plan

The owners and dates stand in [Findings](#sec-findings). The test for AR-03 comes first, because changes are frozen from 17 November. **On 9 February, somebody asks what has become of each finding.** The lead of the review does this, and an unanswered finding goes to the head of engineering.

<a id="sec-annexes"></a>

# Annexes

**Results of the two tests,** *added on 17 November 2028.* On 15 November, all prices were changed with 7,000 requests a second. The hit rate stayed at 91%, and 95% of the answers came within 38 milliseconds. On 16 November, the limit of 4,000 held without the cache. The campaign of 24 November may take place [3].

**The five questions of the meeting.** The agent left them for people, and these are the answers [3]:

1. The record says "measurements with production traffic". Which ones? *None existed.*
2. The board shows zero. When did it last show something else? *In the week of 14 July.*
3. Who may still change the old module on a Friday? *Two people, and one of them would not.*
4. What does a page show when neither cache nor database answers? *Nothing that we had decided.*
5. If you could keep only one test, which would it be? *Order against invoice. It did not exist.*

**What the agent did not find.** The agent noted that the hit rate had no source. It did not note that the old module was a risk, because the documents called it stable. This came from the operations lead, who had asked how often it had been restarted since 2025. The answer was: never, and nobody wanted to be the first. It became AR-05 [3].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 16.6: Worked Example — Deciding the Pricing Cache*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch16-architecture-work-with-agents.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 17.6: Worked Example — Stopping Erosion in the Checkout*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch17-guarding-the-architecture-against-generated-code.qmd
3. DocForge AI software engineering examples (2026). *Very likely dead: illustrative assumptions (cases/old-pricing-module/assumptions.yaml)*.
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 16.4: Architecture Reviews with AI*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch16-architecture-work-with-agents.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 18.6: Worked Example — Migrating the Pricing Module*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch18-modernizing-legacy-systems-with-agents.qmd

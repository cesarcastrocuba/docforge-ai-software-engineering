---
title: Very likely dead
summary: A pricing module of 2006 has to be replaced before its support ends. On the way, a signed number, a counter at zero and a finished report turn out to be statements nobody had checked. Three documents ask of each one how we know.
source:
  title: AI Software Engineering Handbook
  url: https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch18-modernizing-legacy-systems-with-agents.qmd
  section: "16.4, 16.6, 17.6, 18.1, 18.2, 18.3, 18.4, 18.5, 18.6"
---
# Very likely dead

This is the brief the pricing team works from. Facts marked *(handbook 18.6)* or similar come from
the section of the *AI Software Engineering Handbook* named in brackets. Figures marked *(assumed)*
are illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group sells in stores, online and to wholesale customers. One module calculates all
prices. It was created in 2006 and has 84,000 lines *(handbook 18.6)*. Around it, agents have written
a growing part of the code for almost two years *(assumed)*.

## 2. Business context and drivers

- **An end that is fixed.** Support for the runtime ends in 14 months *(handbook 18.6)*.
- **Two people.** Two engineers know the module, and one retires in the spring *(handbook 18.6)*.
- **A slow business.** A new kind of price takes seven weeks *(handbook 18.6)*.

## 3. Current state

| Area | November 2028 |
| --- | --- |
| Decisions | Pricing cache in use; its record contained an invented hit rate *(handbook 16.6)* |
| Rules | Seven in the pipeline; 143 old violations became 11 *(handbook 17.6)* |
| Knowledge | Rounding copied nine times, 8,200 invoices corrected *(handbook 17.6)* |
| Old module | 310 procedures, no complete description *(handbook 18.6; description assumed)* |

## 4. The problem

*How do we replace something that nobody knows completely, and how do we notice what we do not
know?* Agents answer quickly and in good sentences. Whether a sentence is a finding, an assumption
or a question cannot be heard.

## 5. Objectives and success measures

| Objective | Measure | Baseline | Target |
| --- | --- | --- | --- |
| Leave the old runtime | Requests answered by the old module | All | None from 23 October 2029 *(assumed)* |
| Same prices | Differences without a cause | Unknown | 0 in 14,000 cases *(handbook 18.2, 18.6)* |
| Faster business | Time for a new kind of price | 7 weeks *(handbook 18.6)* | 2 weeks *(assumed)* |
| Money | Cost of the replacement | 2.4 million euros, estimated in 2022 *(handbook 18.6)* | 1.1 million euros *(handbook 18.6)* |

## 6. Scope

**In scope:** calculation, delivery and rounding of prices; the old module; the way to the new one.

**Out of scope:** what the prices should be; payment; the merchandise system.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Head of engineering | No runtime without support | Way and budget (A) |
| Head of the pricing department | Right prices and quick changes | Rules and each slice (A) |
| Pricing team | A module that more than two people know | Builds and operates it (R) |
| Checkout architect | Modules that stay separate | Rules in the pipeline (R) |
| Platform team | A database of the right size | Cache, facade, logs (R) |
| Stores, wholesale | The same price as yesterday | Consulted for each slice (C) |

## 8. Requirements

1. Say how good the architecture around prices is, and how we know.
2. Plan the replacement so that every step can be taken back.
3. After the incident of 30 November 2029, say why a line that we had found was lost.

## 9. Constraints

- In the peak season, the calculation of prices is not changed *(handbook 18.6)*.
- The department has eleven hours a week for questions *(assumed)*.
- Prices that have been displayed are honoured *(handbook 18.6)*.

## 10. Assumptions and open questions

The years, the names of the slices, the split of the budget and the times of the incident are
illustrative; `assumptions.yaml` lists them.

## 11. What is asked of the team

1. An **architecture review** of prices in the checkout.
2. A **migration plan** for the old module.
3. A **postmortem** of the last Friday in November.

## How the documents answer the brief

| Document | Date | Answers |
| --- | --- | --- |
| Architecture review | 10 November 2028 | Requirement 1 |
| Migration plan 2.0 | 27 April 2029; first version of 24 November 2028 | Requirement 2 |
| Postmortem 1.1 | 7 December 2029, with a note of 18 January 2030 | Requirement 3 |

The migration plan is shown as it was approved. The way it treats branches for which nobody finds a
use is the subject of the postmortem.

## Trade-offs accepted

- Twelve months and 1.1 million euros, where a translation promised five months and 500,000 euros.
- The old module runs for a year longer than it is needed.
- The database of prices stays larger than is necessary on most days.

## What happened

- **1 July 2028.** First day of the summer sale. For 50 minutes, a third of the pages shows no price
  *(handbook 16.6; day assumed)*.
- **1 October 2028.** 8,200 invoices differ from the orders by one or two cents *(handbook 17.6; year
  assumed)*.
- **8 January to 18 March 2029.** Requests are recorded, and 14,000 cases are chosen *(handbook 18.6;
  days assumed)*.
- **8 May to 23 October 2029.** Eight slices go live. In the 14,000 cases, there are 2,900
  differences with 23 causes: 14 errors in the new module, six intended corrections and three
  misunderstandings among the experts *(handbook 18.6; days assumed)*.
- **30 November 2029.** 5,300 orders above a limit that no longer exists *(handbook 18.6; year
  assumed)*.
- **15 January 2030.** The last slice returns with the limit. The replacement has cost 1.18 million
  euros, and a new kind of price takes eight days *(handbook 18.6; day assumed)*.

## Provenance

The facts come from Chapters 16 to 18 of the *AI Software Engineering Handbook*, mainly from Sections
16.6, 17.6 and 18.6.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Software architecture cases*: [Extracting Payment from the core](https://cesarcastrocuba.github.io/docforge-software-architecture/site/payment-extraction/index.html)
- *Software architecture cases*: [Two years of evolution](https://cesarcastrocuba.github.io/docforge-software-architecture/site/platform-evolution/index.html)
- *Secure software delivery cases*: [19 of 19: an emergency patch that was not running](https://cesarcastrocuba.github.io/docforge-secure-software-delivery/site/emergency-patch/index.html)

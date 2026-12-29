---
title: Nobody heard what was missing
summary: Coding agents build same-day collection for 220 stores from a specification of four pages with 22 rules. It is ready in time, and 97% of the orders are too. Then a region has a holiday that no rule mentions. Three documents show what a good text can do, and what it cannot.
source:
  title: AI Software Engineering Handbook
  url: https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch12-specification-driven-development.qmd
  section: "11.3, 11.6, 12.1, 12.2, 12.3, 12.4, 12.5, 12.6, 13.6, 14.5, 14.6, 15.1, 15.2, 15.3, 15.4, 15.5, 15.6"
---
# Nobody heard what was missing

This is the brief three teams work from. Facts marked *(handbook 12.6)* or similar come from the
section of the *AI Software Engineering Handbook* named in brackets. Figures marked *(assumed)* are
illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group sells in stores and online. Customers can order online and collect in one of
220 stores in nine countries, 180 of its own and 40 from an acquired chain, but not on the same day
*(handbook 12.6)*. Three teams are involved:
ordering and fulfilment from the checkout, and storefront as their neighbour. For two years, agents
have written a growing part of their code *(assumed)*.

## 2. Business context and drivers

- **Same day.** Customers want to collect within two hours *(handbook 12.6)*.
- **A first attempt that failed.** In summer 2027, three teams built three interpretations of
  "available" *(handbook 12.6; season assumed)*.
- **Eight weeks.** The stores want three months of practice before Christmas *(handbook 12.6; reason
  assumed)*.

## 3. Current state

| Area | June 2028 |
| --- | --- |
| Delegation | Five questions before a task goes to an agent *(handbook 11.6)* |
| Instructions | Files with fewer than 100 lines; temporary lines carry a date *(handbook 13.6)* |
| Proof | Visible and hidden cases, properties, and reports that count how often a rule was tested *(handbook 14.6)* |
| Review | Three classes by risk, assigned by the pipeline *(handbook 15.6)* |

Each line of this table stands for an incident.

## 4. The problem

*How do we hand a feature of three teams to agents, so that what they build is what the business
meant?* An agent follows a text more literally than any colleague, and fills its gaps with more
confidence.

## 5. Objectives and success measures

| Objective | Measure | Baseline | Target |
| --- | --- | --- | --- |
| One meaning | Parts rebuilt because of another team | Two of three in 2027 *(assumed)* | None *(handbook 12.6)* |
| In time | Weeks until the feature runs in all stores | Not finished in 2027 | Eight *(handbook 12.6)* |
| A promise that holds | Orders ready at the promised time | None | 95% *(assumed)* |

## 6. Scope

**In scope:** the specification of same-day collection, the risks of having it built by agents, and
the first incident.

**Out of scope:** payment in the store, furniture, chilled food *(handbook 12.6)*; the choice of
agents; the platform on which they run.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Product owner of the order process | A promise that customers believe | Behaviour (A) |
| Store organization | A promise that stores can keep | Rules for stores (A) |
| Ordering, fulfilment and storefront teams | Clear tasks and small reviews | Plan and code (R) |
| Checkout architect | One owner for each piece of data | Approves the plans (A) |
| Head of engineering | Agents without new kinds of incidents | Accepts risks (A) |
| Contact centre | Answers for customers outside a closed store | Consulted (C) |
| Works council | No monitoring of persons | Agrees to step records (A) |
| Security engineering | Codes, identity checks and new packages | Reviews the request (C) |
| Platform team | Pipeline checks | Owns package blocking (R) |

## 8. Requirements

1. Describe the behaviour so that a store manager can check it in 15 minutes and an agent can build it.
2. Name the risks of delegated work, with owners, before the first task starts.
3. After an incident, say why nobody noticed, and change the method and not only the text.

## 9. Constraints

- 220 stores with different opening hours *(handbook 12.6; differences assumed)*.
- Holidays differ by country and by region.
- No new store system; the devices of the employees are used *(assumed)*.
- Changes are frozen from 17 November 2028 *(assumed)*.

## 10. Assumptions and open questions

The calendar, most of the 22 rules, the scores of the risks and the times of the incident are
illustrative; `assumptions.yaml` lists them.

## 11. What is asked of the team

1. A **request for comments** with the behaviour, a plan for each team and the tasks.
2. A **risk register** for delegated work on this feature.
3. A **postmortem** of the regional holiday.

## How the documents answer the brief

| Document | Date | Answers |
| --- | --- | --- |
| Request for comments 4 | 14 June 2028, before approval | Requirement 1 |
| Risk register 1.1 | 6 October 2028; first version of 19 June | Requirement 2 |
| Postmortem 1.1 | 17 November 2028; first version of 6 October | Requirement 3 |

**An exercise for the reader.** Read the request for comments first, and list what it does not say.
It is the text that was approved on 16 June. Then read the postmortem.

## Trade-offs accepted

- Nine days of work go into a text of four pages.
- The specification stays incomplete, and says so.
- Agents stop and ask more often, and the business has to answer.

## What happened

- **16 June 2028.** The specification is approved, after a store manager has read it aloud
  *(handbook 12.6; day assumed)*.
- **9 August 2028.** The feature is ready seven and a half weeks after approval. 13 of 17 tasks are accepted
  at the first attempt *(handbook 12.6; day assumed)*.
- **14 August 2028.** Same-day collection starts in all stores *(assumed)*.
- **27 September 2028.** A region has a holiday. 23 stores are closed, and 190 orders have been
  accepted for this day *(handbook 12.6; day assumed)*.
- **13 November 2028.** After three months, 118,000 orders have been collected on the same day, 97%
  of them within the promised time *(handbook 12.6; day assumed)*.

## Provenance

The facts come from Chapters 11 to 15 of the *AI Software Engineering Handbook*, mainly from Sections
11.6, 12.6, 13.6, 14.6 and 15.6.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Secure software delivery cases*: [A coding agent that opens pull requests](https://cesarcastrocuba.github.io/docforge-secure-software-delivery/site/coding-agent/index.html)

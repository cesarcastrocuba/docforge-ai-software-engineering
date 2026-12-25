---
title: Correct and incomplete
summary: Five checkout teams want to know what coding agents can do for them and what they may do. A survey, an experiment and a page of rules are each correct, and each misses something. Three documents show how to work with evidence that has a gap, and how to look for the gap.
source:
  title: AI Software Engineering Handbook
  url: https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch04-principles-and-an-engineering-ai-stance.qmd
  section: "1.6, 2.5, 2.6, 3.6, 4.6"
---
# Correct and incomplete

This is the brief the architect of the checkout works from. Facts marked *(handbook 3.6)* or similar
come from the section of the *AI Software Engineering Handbook* named in brackets. Figures marked
*(assumed)* are illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group has 320 engineers *(handbook 4.6)*. 38 of them build the checkout, in five
teams for cart, ordering, pricing, payment and fulfilment, with 40 repositories *(handbook 1.6)*.
Since March 2026, a background agent of the platform team has taken routine work in these
repositories, with an identity and a sandbox of its own; the
[secure software delivery examples](https://github.com/cesarcastrocuba/docforge-secure-software-delivery/blob/main/cases/coding-agent/case.md)
tell that story. This case is about the agents that engineers use themselves.

## 2. Business context and drivers

- **Everybody has begun.** 29 of 38 engineers use an assistant, with four tools, of which one is
  approved *(handbook 1.6)*.
- **Management wants a number.** A supplier has promised 40% *(handbook 3.6)*.
- **The rules are missing.** Eleven repositories have instructions for agents, all different
  *(handbook 1.6)*. The policy of the enterprise leaves engineering to define its own rules
  *(handbook 4.6)*.

## 3. Current state

| Area | Summer 2026 |
| --- | --- |
| Tools | One approved, three others in use *(handbook 1.6)* |
| Judgement | Engineers predict in 55% of cases whether an agent will solve a task *(handbook 2.6)* |
| Rules | 34% of the engineers know what they are allowed to do *(handbook 4.6)* |
| Evidence | Opinions and public rankings |

## 4. The problem

*What do we know, what may we do, and what does our way of asking not show?* The third part of the
question is the difficult one. A survey sees what people remember. A ranking sees public tasks. A
check sees a folder.

## 5. Objectives and success measures

| Objective | Measure | Baseline | Target |
| --- | --- | --- | --- |
| Choose on own evidence | Tasks from our repositories | None | 48, a third of them unseen *(assumed)* |
| Judge what can be delegated | Correct predictions | 55% *(handbook 2.6)* | 80% *(reached, handbook 2.6)* |
| Know the rules | Engineers who know what is allowed | 34% *(handbook 4.6)* | 85% *(assumed)* |
| Know the effect | Total time, with a range | Unknown | A gain of 10% as the mark, set beforehand *(handbook 3.6)* |

## 6. Scope

**In scope:** the choice of a common agent, the standards for engineers and agents, and the result of
the experiment.

**Out of scope:** components with a model inside the product, such as the order assistant; the
platform on which agents run; the review policy.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Head of engineering | One page that people follow | Approves evaluation and standards (A) |
| Checkout architect | Evidence that is not misunderstood | Authors the documents (R) |
| Platform team | One agent, one environment | Tools and checks (R) |
| Payment team | Correct amounts | Approves changes that calculate money (A) |
| Works council | Nobody is measured in secret | Agrees to each measurement (C) |
| Management board | The number | Decides on positions (A) |
| Legal and data protection | Contracts, personal data | Conditions for tools (C) |

## 8. Requirements

1. Choose a common coding agent with own tasks, and say what the comparison cannot decide.
2. Set standards that are supported by checks, and keep the checks tied to their intention.
3. Correct a number that has been misunderstood, before the people who decide.

## 9. Constraints

- The page of rules must be in force before the peak season of 2026 *(handbook 4.6)*.
- No measurement may identify a person *(handbook 3.6)*.
- The contract for the present tool runs until December 2027 *(assumed)*.

## 10. Assumptions and open questions

The calendar, the results of the three agents and the catalogue behind the eight sentences are
illustrative; `assumptions.yaml` lists them. The documents of 2027 use the standards and laws known
in December 2026.

## 11. What is asked of the architect

1. A **technology evaluation** of three coding agents.
2. A **catalogue of standards** behind the one page.
3. A **presentation** that corrects the 40%.

## How the documents answer the brief

| Document | Date | Answers |
| --- | --- | --- |
| Technology evaluation 1.2 | 27 November 2026, additions of 16 April and 16 July 2027 | Requirement 1 |
| Presentation | 9 July 2027 | Requirement 3 |
| Engineering AI standards 2.0 | 23 July 2027 | Requirement 2 |

## Trade-offs accepted

- The common agent is neither the cheapest nor the first in a public ranking.
- A gain of 14% is reported as "not proved", although it would have been welcome.
- Old and new checks run side by side for ten weeks, two of them for longer, and some changes are
  reported twice.

## What happened

- **June 2026.** The survey finds four components with a model and four tools. It does not find a
  script that has let an agent work every night since February *(handbook 1.6; month assumed)*.
- **August 2026.** One solution from an experiment with 60 tasks is taken over into the product. It
  rounds the tax for each line, and 5,900 invoices are corrected *(handbook 2.6; month assumed)*.
- **October 2026.** The script is found: 214 changes in 17 repositories, 31 of them with a changed
  test *(handbook 1.6; month assumed)*.
- **6 November 2026.** The page with eight sentences is in force *(handbook 4.6; day assumed)*.
- **May 2027.** Line 14 of an appendix becomes a slide. Seven of 38 positions are removed from the
  plan *(handbook 3.6; month assumed)*.
- **14 to 25 June 2027.** One in 40 partial refunds is wrong by up to four cents. Every rule has been
  followed *(handbook 4.6; days assumed)*.
- **July 2027.** Four positions return at once *(handbook 3.6; month assumed)*.
- **August 2027.** The smaller repetition of the experiment, with smaller changes, shows a gain of 22%,
  with a range from 11% to 32% *(handbook 3.6; month assumed)*. It was published in September, on one page. The first
  sentence said what must not be concluded.
- **Summer 2028.** The last three positions return. The colleague who knew the interface to the tax
  office does not *(handbook 3.6)*.

## Provenance

The facts come from Sections 1.6, 2.4, 2.5, 2.6, 3.6 and 4.6 of the *AI Software Engineering Handbook*.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Secure software delivery cases*: [A coding agent that opens pull requests](https://cesarcastrocuba.github.io/docforge-secure-software-delivery/site/coding-agent/index.html)
- *Enterprise AI governance cases*: [From 12 known uses to 47, and a strategy on one page](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/site/inventory-and-strategy/index.html)

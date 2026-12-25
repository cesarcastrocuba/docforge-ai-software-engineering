---
title: Nobody had counted
summary: An order assistant is protected by retries in three layers and by a gate that evaluates every change. One evening a question becomes 27 calls, and one afternoon a change is evaluated until it is green. Three documents ask of every protection how often it acts.
source:
  title: AI Software Engineering Handbook
  url: https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch10-testing-and-evaluation-in-code.qmd
  section: "9.1, 9.3, 9.6, 10.3, 10.4, 10.5, 10.6"
---
# Nobody had counted

This is the brief the ordering team works from. Facts marked *(handbook 9.6)* or similar come from
the section of the *AI Software Engineering Handbook* named in brackets. Figures marked *(assumed)*
are illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group sells in stores and online. Its order assistant answers questions of customers
and of employees in the contact centre. How it is built, and why its model stands behind a port, is
the subject of the case *Unknown is a value* in this repository. This case is
about how well it works, and how the team knows.

## 2. Business context and drivers

- **The second Christmas.** Three times the usual load is expected, and six weeks are left until
  changes are frozen *(handbook 9.6)*.
- **Many changes.** Prompts, tools or models change about 15 times a month *(handbook 10.6)*.
- **An evaluation that nobody starts.** Two of the last five incidents would have been found by it
  *(handbook 10.6)*.

## 3. Current state

| Area | October 2027 |
| --- | --- |
| Goals | Agreed: 4 seconds, 99.5% useful outcomes, 5 cents *(handbook 9.6)* |
| Protection | Retries in three layers, circuit breaker, second model *(handbook 9.6)* |
| Evaluation | 620 cases, 35 minutes, 19 euros, started by hand *(handbook 10.6)* |

## 4. The problem

*How often does each of our protections act, and what does that mean?* A retry, a second model and an
evaluation are good things. Each of them has a number nobody asked for: how many times.

## 5. Objectives and success measures

| Objective | Measure | Baseline | Target |
| --- | --- | --- | --- |
| Answer in time at the peak | 95% of the questions | 3.7 s at usual load *(handbook 9.1)* | 4 s at three times the load *(handbook 9.6)* |
| Stay useful when the supplier is not | Useful outcomes | Unknown | 99.5% *(handbook 9.6)* |
| Evaluate every change | Pull requests with an evaluation | By hand | All that touch prompts, adapters, context or tools *(handbook 10.6)* |

## 6. Scope

**In scope:** quality goals of the assistant, its readiness for the peak, and the gate for changes.

**Out of scope:** the agent that decides on difficult returns; the choice of the supplier; the shop.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Lead of the ordering team | Goals that hold | Approves scenarios (A) |
| Platform team | One access to models for all | Quotas, gateway, pipeline (R) |
| Head of engineering | A peak without surprises | Approves the review (A) |
| Contact centre | Customers who are not left waiting | Second user (C) |
| Finance partner | Cost for each solved concern | Goal for cost (C) |
| Works council | No figures about persons | Agrees to counts in the pipeline (C) |

## 8. Requirements

1. Describe the qualities of the assistant so that each has a number, a place and a test.
2. Decide whether it is ready for the peak, and under which conditions.
3. After an incident at the gate, say what a repetition means.

## 9. Constraints

- Changes are frozen from 19 November 2027 to 6 January 2028 *(assumed)*.
- The quota at the supplier is limited *(handbook 9.6)*.
- A pull request must have its result in ten minutes *(assumed)*.

## 10. Assumptions and open questions

The calendar, the levels of the signals and the times of the incident are illustrative;
`assumptions.yaml` lists them.

## 11. What is asked of the team

1. **Quality scenarios** with fitness functions.
2. A **readiness review** before the peak.
3. A **postmortem** of the incident at the gate.

## How the documents answer the brief

| Document | Date | Answers |
| --- | --- | --- |
| Readiness review | 18 November 2027, version 1.1 with a note of 14 January 2028 | Requirement 2 |
| Quality scenarios 2.1 | 9 June 2028; earlier versions of 8 October and 12 November 2027 | Requirement 1 |
| Postmortem 1.1 | 9 June 2028, result of 21 July | Requirement 3 |

## Trade-offs accepted

- Two calls at most in place of 27, or of 54 for an employee, mean that two lost calls in a row are seen by the customer.
- The gate takes nine minutes and not six, because each case runs three times.
- A strict rule for critical cases sometimes stops a good change.

## What happened

- **28 October 2027.** The supplier becomes slow. One question causes up to 27 calls. For 35 minutes,
  2,400 customers look at three dots, and 900 parcels are delayed *(handbook 9.6; day assumed)*.
- **12 November 2027.** Nine days of work are done, most of it removing things *(handbook 9.6; day
  assumed)*.
- **Christmas 2027.** 61,000 questions on the strongest day, 99.6% of them with a useful outcome
  *(handbook 9.6)*.
- **17 January 2028.** The gate blocks pull requests. In its first quarter it stops 11 changes
  *(handbook 10.6; day assumed)*.
- **22 May 2028.** A change is red three times and green the fourth time. For eight days, 1,150 club
  members read a wrong period *(handbook 10.6; days assumed)*.
- **July 2028.** Red without a cause has fallen from 12% to 2% *(handbook 10.6; month assumed)*.

## Provenance

The facts come from Chapters 9 and 10 of the *AI Software Engineering Handbook*, mainly from Sections
9.6 and 10.6.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Software architecture cases*: [The order-support assistant](https://cesarcastrocuba.github.io/docforge-software-architecture/site/order-assistant/index.html)
- *AI systems architecture cases*: [Better on average](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/release-and-model-change/index.html)

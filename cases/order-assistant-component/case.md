---
title: Unknown is a value
summary: An assistant answers questions about orders and later acts for customers. Three times, its code meets something it does not know, and three times it turns this into something convenient. Three documents design a component around the answer "I do not know".
source:
  title: AI Software Engineering Handbook
  url: https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch05-model-backed-components-and-boundaries.qmd
  section: "5.6, 6.6, 7.6, 8.6"
---
# Unknown is a value

This is the brief the ordering team works from. Facts marked *(handbook 5.6)* or similar come from
the section of the *AI Software Engineering Handbook* named in brackets. Figures marked *(assumed)*
are illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group sells in stores and online. Its order assistant answers questions about
orders in the web shop and the app, with 11,000 conversations a week *(handbook 6.6)*. It lives
inside the Order service and belongs to the ordering team. Since November 2026 it has
registered simple returns, and since February 2027 an agent has handled the difficult ones and
triggered refunds of up to 20 euros *(handbook 8.6; months assumed)*. The
[AI systems architecture examples](https://github.com/cesarcastrocuba/docforge-ai-systems-architecture/blob/main/cases/returns-agent/case.md)
tell how the company decided what this agent may do. This case is about the code.

## 2. Business context and drivers

- **The model ends.** The supplier retires it in five months *(handbook 5.6)*.
- **Processes get longer.** A customer sends a photo eleven days after the question
  *(handbook 8.2)*.
- **Releases do not wait.** The Order service is released several times a day *(handbook 8.6)*.

## 3. Current state

| Area | Early 2027 |
| --- | --- |
| Supplier's library | In 14 files, prompts in six of them *(handbook 5.6)* |
| Outcomes known to the code | Answer and error *(handbook 5.6)* |
| Last change of model | Three weeks, two incidents *(handbook 5.6)* |
| Tests without a model | 12 for answers *(handbook 5.6)*, none for processes in the first version *(handbook 8.6)* |

## 4. The problem

*What does our code do when it does not know?* Every boundary receives things that its authors did
not foresee: a new reason for the end of an answer, a new state of an order, a field with another
name. Code must return something, and the easy thing to return is something convenient.

## 5. Objectives and success measures

| Objective | Measure | Baseline | Target |
| --- | --- | --- | --- |
| Change a model in one place | Working time | Three weeks *(handbook 5.6)* | Days *(assumed)* |
| Lose no process | Lost at a release | 1% *(handbook 8.6)* | 0 |
| Pay once | Double refunds a month | 23 *(handbook 8.6)* | 0 |
| Notice the unknown | An alarm for values the code does not know | None | Third occurrence *(handbook 7.6)* |

## 6. Scope

**In scope:** the port to the model, its contract, and the runtime of the agent.

**Out of scope:** the evaluation of answers and the behaviour under load, which are a case of their
own; the choice of the model; the mandate of the agent; the tools at the order system.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Lead of the ordering team | A component that can be changed | Approves design and contract (A) |
| Head of engineering | The next letter from the supplier | Decides on the port together with the lead (A) |
| Contact centre | Customers who are handed over with a reason | Second caller of the port (C) |
| Payment and fulfilment teams | One effect for one intention | Review of the design (C) |
| Internal audit | Where a refund is decided | Reads the policy (C) |
| Platform team | Access to models | Limits and records (C) |

## 8. Requirements

1. Decide how the component depends on a model, and write down what the choice will hide.
2. Specify the contract, with every way in which a call can end.
3. Design a runtime in which a process survives releases and still means the same.

## 9. Constraints

- The old model is out of use before 31 August 2027 *(assumed)*.
- The warehouse accepts no keys *(handbook 8.6)*.
- No new system for a single use *(handbook 8.6)*.
- Customers are told at the start of each conversation that they are dealing with an AI system
  (AI Act, Article 50, applicable since 2 August 2026).

## 10. Assumptions and open questions

The calendar, the fields of the contract and the names in the design are illustrative;
`assumptions.yaml` lists them. Whether an engine for durable workflows should replace part of the
runtime is open until a third agent is planned.

## 11. What is asked of the team

1. A **decision record** on the port.
2. An **interface description** of the port.
3. A **low-level design** of the runtime.

## How the documents answer the brief

| Document | Date | Answers |
| --- | --- | --- |
| Decision record 1 | 2 April 2027, notes of 11 June 2027 and 25 February 2028 | Requirement 1 |
| Low-level design 1.1 | 18 June 2027 | Requirement 3 |
| Interface description 2.0 | 10 March 2028 | Requirement 2 |

## Trade-offs accepted

- Building a port takes three times as long as adapting the 14 places.
- More customers reach a person, because an answer without proof does not count as an answer.
- A process that cannot be read stops, and the customer waits.

## What happened

- **1 February 2027.** The agent acts for customers. No process is lost at a release any more
  *(handbook 8.6; day assumed)*.
- **18 May 2027.** A field receives a better name. 1,900 waiting processes do not know it. 380
  customers are asked again, and nine send back a second item *(handbook 8.6; day assumed)*.
- **June 2027.** The model is changed in two days of work and a week in shadow operation
  *(handbook 5.6; month assumed)*.
- **4 to 20 October 2027.** The warehouse splits large orders. A helpful function reads
  `PARTIALLY_SHIPPED` as `SHIPPED`. 2,600 customers receive a false promise, and 740 items are sent
  twice *(handbook 7.6; days assumed)*.
- **7 to 15 February 2028.** Another new model writes longer answers, and 4% of them break off. The
  dashboard shows a record *(handbook 5.6; days assumed)*.
- **10 March 2028.** The contract says what an answer is. Each day, a test sends the state `BANANA`
  through the chain, and it arrives as unknown *(handbook 7.6)*.

**What the three have in common.** Each time, the code was tidy and the tests were green. In
February, a figure had even improved. Each time, somebody at the edge noticed it: an employee in
the warehouse, one in customer service, a customer who was asked twice.

## Provenance

The facts come from Chapters 5 to 8 of the *AI Software Engineering Handbook*, mainly from Sections
5.6, 6.6, 7.6 and 8.6, and from Section 9.6 for the targets.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Software architecture cases*: [The order-support assistant](https://cesarcastrocuba.github.io/docforge-software-architecture/site/order-assistant/index.html)
- *Enterprise AI governance cases*: [The work around two assistants](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/site/work-around-assistants/index.html)
- *Enterprise AI governance cases*: [One access to models, and a second provider behind it](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/site/one-access-second-provider/index.html)
- *AI systems architecture cases*: [A limit is not a format](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/returns-agent/index.html)

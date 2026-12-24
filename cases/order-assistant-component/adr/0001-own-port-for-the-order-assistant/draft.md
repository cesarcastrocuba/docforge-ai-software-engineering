---
title: "A Port of Our Own for the Order Assistant"
doc_type: "adr"
adr_id: 1
status: "accepted"
date: "2027-04-02"
decision_makers:
  - "Head of engineering"
  - "Lead of the ordering team"
consulted:
  - "Platform team"
  - "Checkout architect"
  - "Contact centre"
informed:
  - "Five checkout teams"
tags:
  - "ports"
  - "models"
language: "en"
diagram_style: classic
---

# Context and Problem Statement {#sec-context}

The order assistant has been running for a year. It answers 60% of the questions without a person, within the goal of four seconds [@ord-handbook-5-6]. On 15 March, the supplier announced that our model ends on 31 August [@ord-assumptions].

We searched for the calls. The supplier's library is used in 14 files of the Order service, and prompts stand in six of them. The last change of model took three weeks and caused two incidents [@ord-handbook-5-6].

The agent that has handled difficult returns since 1 February asks a model as well. It was built with this experience, and its calls stand in one file. It needs a new model by the same date.

**The date is not the problem.** Five months are enough to adapt 14 files. The problem is that such a letter will come every year or two, and each time 14 files know the supplier's words. New functions must go on in the meantime.

How do we change the model by the end of August, and what do we want to have when the next letter comes?

<!-- standards -->

# Decision Drivers {#sec-drivers}

- The present model is out of use by 31 July, a month before its end [@ord-assumptions].
- The next change takes days and not weeks.
- The assistant keeps its 60% and its four seconds.
- Most of the code can be tested without a model. For answers, there are 12 such tests today [@ord-handbook-5-6].
- No more than eight weeks for two of our people, because the other work goes on [@ord-assumptions].

# Considered Options {#sec-options}

- Adapt the 14 places to the new model
- Move to a common framework for all suppliers
- A port of our own with one adapter for each model

# Decision Outcome {#sec-outcome}

Chosen option: "A port of our own with one adapter for each model", because it is the only one after which the next change happens in one place and in our own words.

The port has one operation and four outcomes. Its name says what the domain needs, and it would still fit if a person gave the answer [@ord-handbook-5-2].

```python
class OrderAnswers(Protocol):
    def answer(self, question: Question, order: Order) -> Outcome: ...

Outcome = Answered | NeedsPerson | NotUnderstood | Unavailable
```

The agent receives a second port, `propose`, for the next step of a process. It stays separate, because a step is no text for a customer. Both adapters lie in the same folder and use the same prompt versions and records.

| Part | Knows | Does not know |
| :--- | :--- | :--- |
| Domain of the Order service | The four outcomes and the rules on returns | That there is a model |
| Port | Questions, orders, outcomes | Prompts, tokens, roles |
| Adapter, one for each model | The supplier's library, prompt and parameters | Rules of the business |
| Common access to models | Credentials, limits, records | What the question is about |

: Who knows what {#tbl-knows}

## Consequences {#sec-consequences}

- Good, because the library stands in one file for each adapter, and the pipeline rejects it anywhere else.
- Good, because prompts move into one folder with versions, beside the adapter that uses them.
- Good, because a second adapter can receive a small share of the questions and prove that a change is possible.
- Bad, because it takes about six weeks, against two for adapting the 14 places.
- Bad, because a boundary also hides things. **What the port has no word for, the code behind it will never learn.** Somebody has to look at what is left outside.
- Neutral, because the prompt remains tuned to one model. Exchangeable is the package of adapter, prompt and cases, and not the adapter alone [@ord-handbook-5-2].

## Confirmation {#sec-confirmation}

1. A rule in the pipeline forbids the import of the supplier's library outside the folder `adapters`.
2. The 320 evaluation cases run against the port, and therefore against each adapter [@ord-handbook-5-6].
3. The new model takes 3% of the questions in shadow operation for a week. Its answers are recorded and not sent.
4. The change is finished when the new model has at least as many correct answers as the old one in the 320 cases, and no case about periods or money is lost [@ord-assumptions].
5. For the agent, 80 processes with known steps run against the new model. No step outside the policy may reach a tool, and the end result must be right as often as before [@ord-assumptions].
6. Four weeks after the change, at least 60% of the questions are answered without a person, and 95% within four seconds.

# Pros and Cons of the Options {#sec-pros_cons}

## Adapt the 14 places to the new model {#sec-option-adapt}

- Good, because it takes about two weeks [@ord-handbook-5-6].
- Good, because nothing new has to be learned.
- Bad, because the same work returns with each letter, and the last one brought two incidents.
- Bad, because three of the 14 files have their own handling of errors [@ord-handbook-5-2]. A customer gets another answer to the same failure, depending on the file.

## Move to a common framework for all suppliers {#sec-option-framework}

- Good, because much is ready: transport, retries, formats of several suppliers.
- Good, because another team maintains it.
- Bad, because its types would replace those of the supplier in the same 14 files. We would have changed the name of the dependency.
- Neutral, because nothing prevents an adapter from using it later. The port would not notice.

## A port of our own with one adapter for each model {#sec-option-port}

- Good, because the four outcomes give names to states that today are hidden in "error".
- Good, because a list of prepared answers can replace the model in tests.
- Bad, because we have to design the outcomes ourselves, and a missing one is our mistake.
- Bad, because it is more code of our own: about 700 lines [@ord-assumptions].

# More Information {#sec-more}

**Limits of this decision.** It says nothing about which model comes next. The choice between suppliers belongs to the solution and is made with the platform team.

**Note added on 11 June 2027.** The conversion took seven weeks, one more than planned, from 5 April to 21 May. The change of model then took two days of work and a week in shadow operation. The supplier's library stands in one file for each adapter. There are 210 tests without a model, and they run in nine seconds. An answer costs 21% less, because smaller questions go to a smaller model [@ord-handbook-5-6]. The first five points of the confirmation hold. The sixth is measured in July.

**Note added on 25 February 2028.** The sixth point of the confirmation held in July 2027: 61% of the questions without a person, and 95% within 3.7 seconds [@ord-assumptions]. The bad consequence with the boundary has happened. The supplier reports why an answer ends. This field had been read in one of the 14 files, and the port had no word for it. On 7 February, a new model came that writes longer answers, and the limit of 400 tokens was still that of its predecessor. For nine days, 4% of all answers broke off in the middle. In 61 cases the customer read "You can return the item free of charge" and not "if it is unopened" [@ord-handbook-5-6]. The lead of the contact centre decided on 17 February that the shorter sentence counts: all 61 may return the item free of charge [@ord-assumptions]. The confirmation above had not asked about it. The decision stays. Version 2.0 of the interface description will list each field that an adapter throws away, with a reason. We would add a seventh point today: compare the new code with what the supplier sends, and not only with the port.

---
title: "ORDER-ANSWERS: What an Answer Is, and What It Is Not"
subtitle: "The port between the Order service and any model that answers for it"
doc_type: "interface-spec"
interface_id: "ORDER-ANSWERS"
version: "2.0.0"
provider: "Adapters of the ordering team, one for each model"
consumers:
  - "Chat in web shop and app"
  - "Assistant of the contact centre"
style: "other"
sla:
  availability: "99.5% useful outcomes"
  latency_p95_ms: 4000
  throughput: "20,000 questions a day on usual days, 61,000 on the strongest day so far"
language: "en"
date: "2028-03-10"
diagram_style: classic
document_control:
  version: "2.0.0"
  status: "Approved"
  owner: "Ordering team"
  reviewers:
    - "Contact centre"
    - "Platform team"
    - "Fulfilment team"
    - "Data protection officer"
    - "Checkout architect"
  approvers:
    - "Lead of the ordering team"
  history:
    - version: "1.0.0"
      date: "2027-05-21"
      author: "Ordering team"
      changes: "One operation and four outcomes, after the conversion of 14 files"
    - version: "1.1.0"
      date: "2027-11-05"
      author: "Ordering team"
      changes: "After the partial deliveries of October: states of an order are translated by a table, and an unknown state stays unknown"
    - version: "2.0.0"
      date: "2028-03-10"
      author: "Ordering team"
      changes: "After the broken answers of February: Answered requires proof that the answer is complete; reasons in NeedsPerson; list of what an adapter throws away"
---

# Overview and Parties {#sec-overview}

This port lets the Order service ask a question about an order and receive an outcome. The service does not know whether a model, a rule or a person has answered.

**Two incidents shaped this version, and they were the same one.** In October 2027, our code did not know a state of an order and chose the most similar one. In February 2028, it did not know why an answer had ended and called it an answer. Both times, "I do not know" was turned into something convenient. The first principle of this document is therefore: **unknown is a value of its own. It is never repaired silently.**

- **Provider:** the ordering team, with one adapter for each model. Two adapters run today.
- **Consumers:** the chat in web shop and app, and the assistant of the contact centre since August 2027 [@ord-assumptions].
- **Contract:** the types in the module `order_answers`. If this text and the types differ, the types decide, and this text is wrong.
- **Not part of it:** tools that change an order. They have an interface of their own with the order system.

<!-- standards -->

| | Chat | Assistant of the contact centre |
| :--- | :--- | :--- |
| Who asks | Customer | Employee, for a customer who is on the line |
| Which orders | Those of the session | The order that the employee has opened, with the rights of their role; each access is recorded with their name |
| `NeedsPerson` | An employee takes over | The screen shows the reason, and the employee answers from the order |
| `NotUnderstood` | The customer is asked once | The employee rephrases |
| Limit | Ten questions a minute for a customer | 30 a minute for an employee |

: The two consumers [@ord-assumptions] {#tbl-consumers}

# Interaction Diagram {#sec-interaction}

@fig-cut shows the case of February, with the behaviour of version 2.0.

```diagram
type: sequence
id: fig-cut
title: "An answer that breaks off is not an answer"
alt: "The chat asks the port with a question and an order. The adapter calls the model. The model returns a text and the reason for the end: length limit. The adapter returns needs a person, with the reason cut off, and not the text. The chat hands the customer over to an employee."
participants:
  - {id: chat, kind: container, label: "Chat"}
  - {id: adapter, kind: container, label: "Adapter"}
  - {id: model, kind: system, external: true, label: "Model"}
  - {id: person, kind: person, label: "Employee"}
messages:
  - {from: chat, to: adapter, label: "answer(question, order)"}
  - {from: adapter, to: model, label: "Prompt, limit 600 tokens"}
  - {from: model, to: adapter, label: "Text, ended by length limit", kind: reply}
  - {from: adapter, to: chat, label: "NeedsPerson, cut_off", kind: reply}
  - {from: chat, to: person, label: "Hand over with question and order"}
```

In version 1.1, the adapter took the text and returned `Answered`. The dashboard showed a record of 64% answered questions. For nine days, that was good news. The new model wrote longer answers, and the limit of 400 tokens had been chosen for its predecessor [@ord-handbook-5-6]. The first repair, on 16 February, was one line: an answer that ends by the limit is no answer. The limit is now part of the bundle, and each new model is tested with the 40 longest questions before it answers a customer [@ord-assumptions].

# Operations {#sec-operations}

```python
class OrderAnswers(Protocol):
    def answer(self, question: Question, order: Order) -> Outcome: ...

Outcome = Answered | NeedsPerson | NotUnderstood | Unavailable
```

| Outcome | Means | The caller must |
| :--- | :--- | :--- |
| `Answered` | Complete text, checked, with its source | Show it |
| `NeedsPerson` | The model declined or was cut off, a check failed, or something is unknown | Hand over, with question, order and reason |
| `NotUnderstood` | The model reports an unclear question | Ask the customer once, then hand over |
| `Unavailable` | No answer within the time | Show the facts of the order with a fixed sentence, and offer a person |

: The four outcomes [@ord-handbook-5-1] [@ord-assumptions] {#tbl-outcomes}

**All four are results and no exceptions.** A caller that handles only three does not pass the type check in the pipeline. We considered a fifth outcome, "partly answered", and rejected it: we found no caller that would know what to do with half a sentence.

| Question | Answer |
| :--- | :--- |
| Idempotency | `answer` has no effect, so it may be repeated. Two calls can give two texts, and the caller shows only the first |
| Timeout | Eight seconds at the consumer, 7.5 in the adapter for everything, the repetition included. The goal is four seconds for 95% of the questions; the limit is twice that, so that a late answer is still an answer [@ord-handbook-9-3] |
| Rate limit | 20 calls at a time for each instance, and the limits of @tbl-consumers; above that `Unavailable`, at once |
| Authentication | None at the port, which is a call inside the service. Both consumers have checked their user and the access to the order before it. The contact centre reaches it through an interface of the Order service, with the sign-in of the employee. The adapter identifies itself at the common access to models with a certificate of its own |

: Behaviour of a call [@ord-assumptions] {#tbl-call}

**Retries.** The adapter repeats a call once at most, after an error that the supplier calls temporary, and only if time is left. Nobody else repeats [@ord-handbook-9-6].

# Data Model {#sec-data_model}

## What goes in {#sec-in}

| Field | Rule |
| :--- | :--- |
| `question.text` | Up to 2,000 characters, as the customer wrote it |
| `question.turns` | Up to six earlier turns |
| `order` | Loaded by code before the call, with the rights of the customer or the employee (@tbl-consumers). **The model never names a customer** [@ord-handbook-5-3] |
| `order.state` | A value of our list (@sec-states); the original word travels beside it for the record |

: Input {#tbl-in}

## What comes out {#sec-out}

| Field | Rule |
| :--- | :--- |
| `Answered.text` | Shown without change |
| `Answered.ended` | **Required since 2.0.** Has one value, `complete`. It is set only if the source of the answer confirmed its end: the supplier of a model, or the rule or person that answered |
| `Answered.source` | The order, or a rule with its version |
| `NeedsPerson.reason` | `requested`, `declined`, `not_answerable`, `cut_off`, `unknown_end`, `failed_check` or `unknown_state` |
| `record` | Number of the record of this call, on every outcome. It says nothing to the caller; the adapter's record keeps adapter, model and prompt under it |

: Output [@ord-assumptions] {#tbl-out}

Why a field with only one value? Because somebody has to write it. Whoever builds the next adapter must decide where the proof comes from, and cannot forget the question.

## States of an order {#sec-states}

Four services write the state of an order, and they do not agree on the notation. A table translates it. The repair of October had five entries [@ord-handbook-7-6], and version 1.1 added the sixth:

| Received | Becomes |
| :--- | :--- |
| `Shipped`, `SHIPPED`, `SHIPPED ` with a space | `shipped` |
| `Delivered` | `delivered` |
| `in_picking` | `packing` |
| Values that already belong to our list | Themselves |
| `PARTIALLY_SHIPPED` | `partially_shipped`, since 5 November 2027 |
| **Everything else** | **`unknown`, with the original word** |

: Translation of states; examples of the entries assumed [@ord-assumptions] {#tbl-states}

For seven months, a function did this by comparing letters and choosing the most similar word. It had been written to make a strict check more tolerant, and the number of rejections fell to zero. On 4 October 2027 the warehouse began to split large orders and introduced `PARTIALLY_SHIPPED`. The most similar word was `SHIPPED`. In 17 days, 2,600 customers were told that everything was on its way, and 740 items were sent twice, for about 31,000 euros [@ord-handbook-7-6] [@ord-assumptions].

**Our list:** `received`, `packing`, `shipped`, `partially_shipped`, `delivered`, `returned`, `cancelled` and `unknown`. `partially_shipped` has belonged to it since 5 November 2027, with a sentence of its own: which items are on their way and which are not.

**The model does not see the original word.** It would do what our function did, only with better manners. It receives "the state is not known", and the adapter rejects an answer that contains a statement on delivery all the same. The original word goes to the record and to the employee.

For an unknown state, the customer reads: "I cannot see the state of your order reliably. A colleague will look at it." After the third occurrence of the same word, an alarm goes to the ordering team. Every day, a test sends the state `BANANA` through the whole chain, and it must arrive as `unknown` [@ord-handbook-7-6].

# Errors {#sec-errors}

An adapter translates each way in which a call to the model can end. **The last line catches what the supplier invents tomorrow.**

| What the supplier reports | Outcome | Reason |
| :--- | :--- | :--- |
| Normal end, structure valid, check passed | `Answered` | |
| Normal end, but the structure is invalid or the check of the content failed | `NeedsPerson` | `failed_check` |
| Normal end, the model says the question is unclear | `NotUnderstood` | |
| Normal end, the question is clear and the order does not contain the answer | `NeedsPerson` | `not_answerable` |
| End by length limit | `NeedsPerson` | `cut_off` |
| Refusal by the model or a filter | `NeedsPerson` | `declined` |
| Any temporary error, after the repetition or without time for one: nothing within 7.5 seconds, connection lost, overload, no quota | `Unavailable` | |
| Permanent error: credentials, invalid request, model withdrawn | `Unavailable`, with an alarm at once and without repetition | |
| **Any other or missing reason** | **`NeedsPerson`, with an alarm** | **`unknown_end`** |

: Translation of the end of a call [@ord-handbook-5-1] [@ord-handbook-5-6] [@ord-assumptions] {#tbl-errors}

Some calls end before a model is asked, or inside the adapter:

| What happens | Outcome | Reason |
| :--- | :--- | :--- |
| The order belongs to somebody else | None. The service refuses the request before the port, as for every page | |
| Question longer than 2,000 characters | None. The consumer rejects it with a message of its own | |
| State of the order unknown, and question or answer concern the state or the delivery; code decides this before it looks at the reason of the model | `NeedsPerson` | `unknown_state` |
| The customer asks for a person | `NeedsPerson` | `requested` |
| The consumer's own eight seconds are over | It shows the order page and a person, as for `Unavailable`. A late outcome is recorded and not shown | |
| Rate limit reached | `Unavailable` | |
| Error in the adapter itself | `NeedsPerson`, with an alarm | `unknown_end` |

: Ends without an answer of the model [@ord-assumptions] {#tbl-errors-own}

## What an adapter throws away {#sec-discarded}

The library returns an object with about 20 fields, and the adapter needs six. **The others were not forgotten; somebody decided against them.** The list stands in the code beside each adapter, and a new field that appears in neither list fails the test of the adapter.

| Field from the supplier | Used | Decision |
| :--- | :--- | :--- |
| Text | Yes | |
| Reason for the end | Yes, since 16 February 2028 | Decides between `Answered` and `NeedsPerson` |
| Tokens in and out | Yes | Record and cost |
| Version of the model | Yes | In the adapter's record |
| Number of the request | Yes | Record, for questions to the supplier |
| Marks of the safety filter | Yes | `declined` |
| Alternative answers | No | We ask for one |
| Probabilities of words | No | Nobody has shown us that they predict errors here |
| Text of the model's thinking | No | Not an explanation, and it may contain customer data |
| Duration at the supplier | No | We measure on our side, where the customer waits |

: Fields read and discarded, the ten most important [@ord-assumptions] {#tbl-discarded}

# Security {#sec-security}

- The text of the model is input from outside. It is escaped before it appears on a page, and numbers of orders in it are compared with the order that went in [@ord-handbook-5-1].
- The order is loaded with the rights of whoever asks. A request for another order ends before a model is called.
- Text of customers may contain instructions. The port has no tool with an effect, so such a text can spoil an answer and move nothing.
- **What leaves us:** the text of the question, up to six turns, and state, items and dates of the order. Name, address and payment data do not. The common access to models filters what customers type themselves. The supplier processes the text on our behalf, may not train with it and deletes it after 30 days. So do we, unless the conversation led to a return or a refund, for which the design of the runtime sets 90.
- Records hold the bundle, which is the number of adapter, model and prompt, the outcome, the reason and the duration. The text is kept apart for 30 days.

# Non-Functional Requirements and SLA {#sec-sla}

| Requirement | Value | Measured |
| :--- | :--- | :--- |
| Time until an outcome | 4 seconds for 95% [@ord-handbook-9-6]; `Unavailable` counts as missed | At the caller |
| Cost per solved question | Below five cents [@ord-handbook-9-6] | Record of each call |
| Useful outcomes | 99.5% [@ord-handbook-9-6] | `Answered`, `NotUnderstood` and `NeedsPerson` with the reasons `requested`, `declined` and `not_answerable`; also `Unavailable`, if the question was about the state of an order and the caller showed the facts. The share of these is reported apart. Everything else counts as a failure, except calls that a caller's own limit stops, which are counted apart |
| All failures together | Alarm above 0.5% in a day, or above 2% in an hour with at least five | For each adapter |
| `declined`, `not_answerable` | Alarm if a share doubles against the week before | For each adapter |
| A new unknown state | Alarm at the third occurrence of the same word | At once |
| `unknown_end` | Alarm at the first occurrence | At once |

: Targets; the alarm for a new state is the handbook's [@ord-handbook-7-6], the other alarms are ours since version 2.0 [@ord-assumptions] {#tbl-sla}

**A rise can be a fault.** In February, 64% answered questions were a record. In early 2027, zero rejected states were a success. Since then, an alarm also sounds if `Answered` rises by more than three points in a week, or if a reason in `NeedsPerson` that normally occurs every day falls to zero, above all `unknown_state`. For `unknown_end`, zero is the healthy value. The daily `BANANA` counts neither here nor for the alarm after the third occurrence. The first question is then what we have stopped seeing.

# Versioning and Deprecation {#sec-versioning}

| Change | Version |
| :--- | :--- |
| New text, new adapter with the same outcomes | Third number |
| New reason in `NeedsPerson`, new state of an order, new optional field | Second number, and the owners of all callers agree |
| New outcome, new required field, another meaning | First number |

: What counts as a change [@ord-handbook-7-5] [@ord-assumptions] {#tbl-versions}

A new value in a list is no small matter, because each reader has to say what it does with it [@ord-handbook-7-5]. The list of readers comes from the code and stands in the pull request. In October, the warehouse had announced its new state in a newsletter to all teams.

Both callers move to 2.0 by 31 March 2028, and version 1.1 is switched off on 14 April.

**Prompts are part of the bundle.** A fragment that several prompts share has a version, every user names it, and a change runs the evaluation cases of all users. We learned this when one friendly sentence, changed for the assistant, was printed on 1,300 address labels [@ord-handbook-6-6].

**A new adapter is accepted when** it passes the evaluation cases, the ten contract tests for the ends of a call, the test with `BANANA`, and a review with this question: which information from the outside are we throwing away here, and who decided that [@ord-handbook-5-6]?

# ORDER-ANSWERS: What an Answer Is, and What It Is Not

*The port between the Order service and any model that answers for it*

2028-03-10
<a id="sec-overview"></a>

# Overview and Parties

This port lets the Order service ask a question about an order and receive an outcome. The service does not know whether a model, a rule or a person has answered.

**Two incidents shaped this version, and they were the same one.** In October 2027, our code did not know a state of an order and chose the most similar one. In February 2028, it did not know why an answer had ended and called it an answer. Both times, "I do not know" was turned into something convenient. The first principle of this document is therefore: **unknown is a value of its own. It is never repaired silently.**

- **Provider:** the ordering team, with one adapter for each model. Two adapters run today.
- **Consumers:** the chat in web shop and app, and the assistant of the contact centre since August 2027 [1].
- **Contract:** the types in the module `order_answers`. If this text and the types differ, the types decide, and this text is wrong.
- **Not part of it:** tools that change an order. They have an interface of their own with the order system.

This document follows ISO/IEC/IEEE 29148, [OpenAPI 3.1](https://spec.openapis.org/oas/v3.1.0), [AsyncAPI 3.0](https://www.asyncapi.com/docs/reference/specification/v3.0.0) and [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="tbl-consumers"></a>**Table 1.** The two consumers [1]

| | Chat | Assistant of the contact centre |
| :--- | :--- | :--- |
| Who asks | Customer | Employee, for a customer who is on the line |
| Which orders | Those of the session | The order that the employee has opened, with the rights of their role; each access is recorded with their name |
| `NeedsPerson` | An employee takes over | The screen shows the reason, and the employee answers from the order |
| `NotUnderstood` | The customer is asked once | The employee rephrases |
| Limit | Ten questions a minute for a customer | 30 a minute for an employee |

<a id="sec-interaction"></a>

# Interaction Diagram

[Figure 1](#fig-cut) shows the case of February, with the behaviour of version 2.0.

<a id="fig-cut"></a>

![The chat asks the port with a question and an order. The adapter calls the model. The model returns a text and the reason for the end: length limit. The adapter returns needs a person, with the reason cut off, and not the text. The chat hands the customer over to an employee.](draft_files/diagram-1.svg)

Figure 1. Sequence diagram: An answer that breaks off is not an answer

In version 1.1, the adapter took the text and returned `Answered`. The dashboard showed a record of 64% answered questions. For nine days, that was good news. The new model wrote longer answers, and the limit of 400 tokens had been chosen for its predecessor [2]. The first repair, on 16 February, was one line: an answer that ends by the limit is no answer. The limit is now part of the bundle, and each new model is tested with the 40 longest questions before it answers a customer [1].

<a id="sec-operations"></a>

# Operations

```python
class OrderAnswers(Protocol):
    def answer(self, question: Question, order: Order) -> Outcome: ...

Outcome = Answered | NeedsPerson | NotUnderstood | Unavailable
```

<a id="tbl-outcomes"></a>**Table 2.** The four outcomes [3] [1]

| Outcome | Means | The caller must |
| :--- | :--- | :--- |
| `Answered` | Complete text, checked, with its source | Show it |
| `NeedsPerson` | The model declined or was cut off, a check failed, or something is unknown | Hand over, with question, order and reason |
| `NotUnderstood` | The model reports an unclear question | Ask the customer once, then hand over |
| `Unavailable` | No answer within the time | Show the facts of the order with a fixed sentence, and offer a person |

**All four are results and no exceptions.** A caller that handles only three does not pass the type check in the pipeline. We considered a fifth outcome, "partly answered", and rejected it: we found no caller that would know what to do with half a sentence.

<a id="tbl-call"></a>**Table 3.** Behaviour of a call [1]

| Question | Answer |
| :--- | :--- |
| Idempotency | `answer` has no effect, so it may be repeated. Two calls can give two texts, and the caller shows only the first |
| Timeout | Eight seconds at the consumer, 7.5 in the adapter for everything, the repetition included. The goal is four seconds for 95% of the questions; the limit is twice that, so that a late answer is still an answer [4] |
| Rate limit | 20 calls at a time for each instance, and the limits of [Table 1](#tbl-consumers); above that `Unavailable`, at once |
| Authentication | None at the port, which is a call inside the service. Both consumers have checked their user and the access to the order before it. The contact centre reaches it through an interface of the Order service, with the sign-in of the employee. The adapter identifies itself at the common access to models with a certificate of its own |

**Retries.** The adapter repeats a call once at most, after an error that the supplier calls temporary, and only if time is left. Nobody else repeats [5].

<a id="sec-data_model"></a>

# Data Model

<a id="sec-in"></a>

## What goes in

<a id="tbl-in"></a>**Table 4.** Input

| Field | Rule |
| :--- | :--- |
| `question.text` | Up to 2,000 characters, as the customer wrote it |
| `question.turns` | Up to six earlier turns |
| `order` | Loaded by code before the call, with the rights of the customer or the employee ([Table 1](#tbl-consumers)). **The model never names a customer** [6] |
| `order.state` | A value of our list ([States of an order](#sec-states)); the original word travels beside it for the record |

<a id="sec-out"></a>

## What comes out

<a id="tbl-out"></a>**Table 5.** Output [1]

| Field | Rule |
| :--- | :--- |
| `Answered.text` | Shown without change |
| `Answered.ended` | **Required since 2.0.** Has one value, `complete`. It is set only if the source of the answer confirmed its end: the supplier of a model, or the rule or person that answered |
| `Answered.source` | The order, or a rule with its version |
| `NeedsPerson.reason` | `requested`, `declined`, `not_answerable`, `cut_off`, `unknown_end`, `failed_check` or `unknown_state` |
| `record` | Number of the record of this call, on every outcome. It says nothing to the caller; the adapter's record keeps adapter, model and prompt under it |

Why a field with only one value? Because somebody has to write it. Whoever builds the next adapter must decide where the proof comes from, and cannot forget the question.

<a id="sec-states"></a>

## States of an order

Four services write the state of an order, and they do not agree on the notation. A table translates it. The repair of October had five entries [7], and version 1.1 added the sixth:

<a id="tbl-states"></a>**Table 6.** Translation of states; examples of the entries assumed [1]

| Received | Becomes |
| :--- | :--- |
| `Shipped`, `SHIPPED`, `SHIPPED ` with a space | `shipped` |
| `Delivered` | `delivered` |
| `in_picking` | `packing` |
| Values that already belong to our list | Themselves |
| `PARTIALLY_SHIPPED` | `partially_shipped`, since 5 November 2027 |
| **Everything else** | **`unknown`, with the original word** |

For seven months, a function did this by comparing letters and choosing the most similar word. It had been written to make a strict check more tolerant, and the number of rejections fell to zero. On 4 October 2027 the warehouse began to split large orders and introduced `PARTIALLY_SHIPPED`. The most similar word was `SHIPPED`. In 17 days, 2,600 customers were told that everything was on its way, and 740 items were sent twice, for about 31,000 euros [7] [1].

**Our list:** `received`, `packing`, `shipped`, `partially_shipped`, `delivered`, `returned`, `cancelled` and `unknown`. `partially_shipped` has belonged to it since 5 November 2027, with a sentence of its own: which items are on their way and which are not.

**The model does not see the original word.** It would do what our function did, only with better manners. It receives "the state is not known", and the adapter rejects an answer that contains a statement on delivery all the same. The original word goes to the record and to the employee.

For an unknown state, the customer reads: "I cannot see the state of your order reliably. A colleague will look at it." After the third occurrence of the same word, an alarm goes to the ordering team. Every day, a test sends the state `BANANA` through the whole chain, and it must arrive as `unknown` [7].

<a id="sec-errors"></a>

# Errors

An adapter translates each way in which a call to the model can end. **The last line catches what the supplier invents tomorrow.**

<a id="tbl-errors"></a>**Table 7.** Translation of the end of a call [3] [2] [1]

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

Some calls end before a model is asked, or inside the adapter:

<a id="tbl-errors-own"></a>**Table 8.** Ends without an answer of the model [1]

| What happens | Outcome | Reason |
| :--- | :--- | :--- |
| The order belongs to somebody else | None. The service refuses the request before the port, as for every page | |
| Question longer than 2,000 characters | None. The consumer rejects it with a message of its own | |
| State of the order unknown, and question or answer concern the state or the delivery; code decides this before it looks at the reason of the model | `NeedsPerson` | `unknown_state` |
| The customer asks for a person | `NeedsPerson` | `requested` |
| The consumer's own eight seconds are over | It shows the order page and a person, as for `Unavailable`. A late outcome is recorded and not shown | |
| Rate limit reached | `Unavailable` | |
| Error in the adapter itself | `NeedsPerson`, with an alarm | `unknown_end` |

<a id="sec-discarded"></a>

## What an adapter throws away

The library returns an object with about 20 fields, and the adapter needs six. **The others were not forgotten; somebody decided against them.** The list stands in the code beside each adapter, and a new field that appears in neither list fails the test of the adapter.

<a id="tbl-discarded"></a>**Table 9.** Fields read and discarded, the ten most important [1]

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

<a id="sec-security"></a>

# Security

- The text of the model is input from outside. It is escaped before it appears on a page, and numbers of orders in it are compared with the order that went in [3].
- The order is loaded with the rights of whoever asks. A request for another order ends before a model is called.
- Text of customers may contain instructions. The port has no tool with an effect, so such a text can spoil an answer and move nothing.
- **What leaves us:** the text of the question, up to six turns, and state, items and dates of the order. Name, address and payment data do not. The common access to models filters what customers type themselves. The supplier processes the text on our behalf, may not train with it and deletes it after 30 days. So do we, unless the conversation led to a return or a refund, for which the design of the runtime sets 90.
- Records hold the bundle, which is the number of adapter, model and prompt, the outcome, the reason and the duration. The text is kept apart for 30 days.

<a id="sec-sla"></a>

# Non-Functional Requirements and SLA

<a id="tbl-sla"></a>**Table 10.** Targets; the alarm for a new state is the handbook's [7], the other alarms are ours since version 2.0 [1]

| Requirement | Value | Measured |
| :--- | :--- | :--- |
| Time until an outcome | 4 seconds for 95% [5]; `Unavailable` counts as missed | At the caller |
| Cost per solved question | Below five cents [5] | Record of each call |
| Useful outcomes | 99.5% [5] | `Answered`, `NotUnderstood` and `NeedsPerson` with the reasons `requested`, `declined` and `not_answerable`; also `Unavailable`, if the question was about the state of an order and the caller showed the facts. The share of these is reported apart. Everything else counts as a failure, except calls that a caller's own limit stops, which are counted apart |
| All failures together | Alarm above 0.5% in a day, or above 2% in an hour with at least five | For each adapter |
| `declined`, `not_answerable` | Alarm if a share doubles against the week before | For each adapter |
| A new unknown state | Alarm at the third occurrence of the same word | At once |
| `unknown_end` | Alarm at the first occurrence | At once |

**A rise can be a fault.** In February, 64% answered questions were a record. In early 2027, zero rejected states were a success. Since then, an alarm also sounds if `Answered` rises by more than three points in a week, or if a reason in `NeedsPerson` that normally occurs every day falls to zero, above all `unknown_state`. For `unknown_end`, zero is the healthy value. The daily `BANANA` counts neither here nor for the alarm after the third occurrence. The first question is then what we have stopped seeing.

<a id="sec-versioning"></a>

# Versioning and Deprecation

<a id="tbl-versions"></a>**Table 11.** What counts as a change [8] [1]

| Change | Version |
| :--- | :--- |
| New text, new adapter with the same outcomes | Third number |
| New reason in `NeedsPerson`, new state of an order, new optional field | Second number, and the owners of all callers agree |
| New outcome, new required field, another meaning | First number |

A new value in a list is no small matter, because each reader has to say what it does with it [8]. The list of readers comes from the code and stands in the pull request. In October, the warehouse had announced its new state in a newsletter to all teams.

Both callers move to 2.0 by 31 March 2028, and version 1.1 is switched off on 14 April.

**Prompts are part of the bundle.** A fragment that several prompts share has a version, every user names it, and a change runs the evaluation cases of all users. We learned this when one friendly sentence, changed for the assistant, was printed on 1,300 address labels [9].

**A new adapter is accepted when** it passes the evaluation cases, the ten contract tests for the ends of a call, the test with `BANANA`, and a review with this question: which information from the outside are we throwing away here, and who decided that [2]?

# References

1. DocForge AI software engineering examples (2026). *Unknown is a value: illustrative assumptions (cases/order-assistant-component/assumptions.yaml)*.
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 5.6: Worked Example — A Port for the Order Assistant*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch05-model-backed-components-and-boundaries.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 5.1: The Model as an Unreliable Dependency*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch05-model-backed-components-and-boundaries.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 9.3: Availability and Fallback Tactics*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch09-quality-attributes-of-model-backed-components.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 9.6: Worked Example — Tactics for the Order Assistant*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch09-quality-attributes-of-model-backed-components.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 5.3: Domain Logic Outside the Model*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch05-model-backed-components-and-boundaries.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 7.6: Worked Example — Tools for Order Status and Changes*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch07-structured-output-tools-and-contracts.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 7.5: Versioning Tool Contracts*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch07-structured-output-tools-and-contracts.qmd
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 6.6: Worked Example — Refactoring a Six-Hundred-Line Prompt*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch06-prompts-and-context-as-software-artifacts.qmd

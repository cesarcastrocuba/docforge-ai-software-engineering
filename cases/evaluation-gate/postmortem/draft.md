---
title: "Incident Postmortem: Green at the Fourth Attempt"
subtitle: "How a gate that found the fault was asked until it said something else"
doc_type: "postmortem"
incident_id: "AII-2028-09"
service: "Order assistant"
severity: "sev2"
status: "final"
authors:
  - "Lead of the ordering team"
  - "Engineer who made the change"
  - "Owner of the evaluation gate"
date: "2028-06-09"
started: "2028-05-22T18:05:00+02:00"
detected: "2028-05-30T09:15:00+02:00"
mitigated: "2028-05-30T10:05:00+02:00"
resolved: "2028-06-07T16:00:00+02:00"
language: "en"
diagram_style: classic
data:
  timeline: "data/timeline.csv"
  actions: "data/actions.csv"
document_control:
  version: "1.1.0"
  status: "Final"
  owner: "Lead of the ordering team"
  reviewers:
    - "Platform team"
    - "Contact centre"
    - "Works council"
    - "Checkout architect"
    - "Data protection officer"
  approvers:
    - "Head of engineering"
  history:
    - version: "1.0.0"
      date: "2028-06-09"
      author: "Lead of the ordering team"
      changes: "Final version after the review of 1 June"
    - version: "1.1.0"
      date: "2028-07-21"
      author: "Owner of the evaluation gate"
      changes: "Result of the first six weeks with the new rule"
---

# Summary {#sec-summary}

From 22 to 30 May 2028, the order assistant told 1,150 club members that they had 30 days for a return. They have 60 [@gate-handbook-10-6]. All of them live in countries where other customers have 30.

**The gate had found the fault, three times.** A change shortened the section on return periods in the prompt. The gate was red with three critical cases, all about club members. The run was repeated: red with two of them, then with one, then green. The rule said that the gate must be green, and it was.

The night run found the decline within hours. Its report went to a channel in which nobody had answered a red message for weeks.

<!-- postmortem-metrics -->

<!-- standards -->

The engineer who made the change is one of the authors, at their own wish. They did what everybody did. In the month before, six red runs had been followed by nine repetitions [@gate-handbook-10-6].

# Impact {#sec-impact}

| Measure | Value |
| :--- | :--- |
| Club members with a wrong period | 1,150 in eight days |
| Of these, threw away the packaging or kept a product they had wanted to return | About 200 |
| Damage, mostly returns without packaging | About 14,000 euros |
| Customers without club membership in these countries | Not affected; 30 days is their period |
| Customers in the home market | Not affected; 60 days apply to everybody there |

: Impact from 22 to 30 May 2028 [@gate-handbook-10-6]; the last two lines are ours [@gate-assumptions] {#tbl-impact}

**How we found the 1,150.** The record of every answer holds the number of adapter, model and prompt. The index of the previous incident was not part of it, but the prompt was, and here that is enough. A search found all answers to club members in these countries under this bundle that name a return period: 3,900, from the shop and from the contact centre together. That is about 480 a day of some 20,000 answers, because every answer about a return names the period. Code compared them with 60 days, and two people read all that did not agree [@gate-assumptions].

**What we did for them.** All 1,150 received a message with the right period. Whoever had already let it pass received another 30 days, and packaging was not asked for [@gate-handbook-10-6] [@gate-assumptions]. 

Eight days before, another incident with wrong periods had ended. It had a different cause: a new index that an old version could not read. There, customers in three countries had read 60 in place of 30, the rule of the home market. We mention it because customers do not see two causes. They saw a shop whose periods were too long in one week and too short in the next.

# Contributing Factors {#sec-contributing_factors}

| Factor | What we knew before | Why it did not help |
| :--- | :--- | :--- |
| Red without a cause | About one run in eight | "Surely chance" was right half of the time |
| A button "Run again" | Everybody used it | Nobody had written what a repetition means |
| Night run | Red on the first night | Its channel was full of messages about flaky cases |
| Time of day | Half past five; a colleague was waiting | No reason, only a circumstance |
| Period in the prompt | "Rules belong in code" is our own principle | This one had been overlooked in the refactoring |

: Factors and the information available [@gate-handbook-10-6] [@gate-assumptions] {#tbl-factors}

The fourth line is here so that nobody uses it as an explanation. At ten in the morning, the button would have been pressed as well.

# Root Causes {#sec-root_causes}

**We had a rule for green and none for red.** The gate answered the question "Does it pass?" and we asked it until it did. Whoever repeats until it is green measures persistence and not quality [@gate-handbook-10-6].

After the change, each of the three cases was right in about 70% of the attempts. All three together pass in about one run of three.

| | All three cases green by chance |
| :--- | ---: |
| One run, each case once | 34% |
| Up to four runs until one is green | **81%** |
| One run, each case three times, all must pass | 4% |

: How often a change passes that is right in only 70% of the attempts; calculated for independent runs [@gate-assumptions] {#tbl-chance}

**The first fault was one attempt for each case, and the second was that we could ask again.** With one run, one of three such changes would have passed. With four attempts, four of five such changes would have passed. **The new rule is no guarantee either.** If a change harms one case and not three, all three attempts pass with a chance of 34%. The night run asks each case three more times, which leaves 12% unseen. Three harmed cases pass the gate in 4 of 100 changes.

**Why was red no longer a message?** Because it was right too rarely. In one month, about one run in eight was red without a cause. That is three of the month's six red runs. In the first quarter, eight of eleven had still been justified [@gate-handbook-10-6]. An engineer learned from this what everybody would learn. A gate that is wrong often trains people to pass it.

## Why was the rule in the prompt? {#sec-why-prompt}

Return periods had stood in the prompt as an explanation. The code calculated the period for the page of the return and did not give it to the assistant. The model read the section and drew the conclusion itself. Before the change, it did so almost always correctly, and "almost" was invisible. The shorter text left the club to a subordinate clause.

# Trigger {#sec-trigger}

A useful change: the section on return periods had 21 lines, and nine were enough. The gate had made such changes easier. Prompts were changed more often than before, because people dared to [@gate-handbook-10-6]. We want to keep that.

# Resolution {#sec-resolution}

| Option on 30 May | For | Against | Decision |
| :--- | :--- | :--- | :--- |
| Go back to the previous bundle | Practised, ten minutes | Four other changes since 22 May go back as well | Chosen |
| Repair the sentence | Only this change is touched | Must pass a gate that we no longer trust | Rejected |
| Switch off answers on periods | Safe | Every such question goes to a person | Kept ready for the case that going back failed |

: Options at 09:55 [@gate-assumptions] {#tbl-options}

The four other changes were submitted again on 8 June. Three passed the new gate, and one was stopped.

# Detection {#sec-detection}

| Who knew | When | What became of it |
| :--- | :--- | :--- |
| The gate | 22 May, 16:35 | Asked again |
| The night run | 23 May, 03:40 | Not read |
| An employee of the contact centre | 24 May | Corrected the customer, and recorded a misunderstanding |
| A club member with a screenshot | 30 May, 09:15 | Heard |

: Four chances [@gate-handbook-10-6] [@gate-assumptions] {#tbl-chances}

**We were informed three times before we knew.** From the screenshot to the cause it took 40 minutes, because each answer carries the number of its bundle.

# Action Items {#sec-action_items}

<!-- postmortem-actions -->

## The new rule of the gate {#sec-rule}

It has five sentences and stands in the repository [@gate-handbook-10-6]:

1. Every case runs three times in the first place.
2. A rerun is possible once. Its results are added to the first ones and do not replace them. A new commit starts a new count only if it changes something that is evaluated.
3. A case may become critical only if the main version has passed it in 100 runs in a row. Afterwards, only a specialist can take the word away.
4. A critical case that then fails once, in three attempts or in six, is a failure.
5. Flaky cases have an owner and 14 days.

**An attempt without an answer is no result.** If the supplier fails or a call is lost, the gate recognizes this by the kind of error and asks again, apart from the count [@gate-handbook-10-5]. A wrong answer is never treated in this way.

**What a rerun can change.** For the 76 cases that are not critical, the share of right answers counts, and more attempts make it more exact. For a critical case, one failure is final. More attempts only show whether it was rare or frequent, and that helps whoever repairs the prompt.

**What this costs.** 44 critical cases with three attempts each are 132 chances to fail. If each were wrong in only one of 200 attempts, almost half of all good changes would be stopped [@gate-assumptions]. The 100 passes in a row do not exclude that, since they permit an error rate of up to about 3%. So the rule is only bearable with critical cases that hardly ever vary. Whichever stops a good change is repaired, or a specialist takes the word "critical" from it.

**By night, the rule is a little milder,** because a wrong return harms as well. The night run asks each case three times. If a critical case fails once, three more attempts follow at once. After a second failure, the previous bundle comes back by itself. A single failure in six is reported at 07:00 and does not take back a change that has already passed by day. The person on duty decides by noon: measure more, or go back. "Previous" means the last bundle that passed at night, and it has to pass the failed case now. If it does not, the reason is elsewhere, for example in the calendar, and an alarm sounds instead.

**An exception** needs a second person from the team that owns the rule, a reason in the pull request and an end date. There have been none so far.

# Lessons Learned {#sec-lessons_learned}

## What went well {#sec-went_well}

- The gate had the right cases. Specialists had marked the period for club members as critical.
- The bundle made the search and the way back quick.
- The person who made the change told the story first, in the meeting of all five teams.

## What went wrong {#sec-went_wrong}

- We measured how many changes the gate had stopped, 11 in the first quarter, and never how often it was asked.
- We built the night run so that nothing would escape us, and sent it to a place where nobody looks.
- An employee knew it on the second day and had no form for "the assistant is wrong". EG-09 is the button that was missing. It would have saved six days even if the gate and the night run had both missed the fault.

## Where we got lucky {#sec-got_lucky}

- 30 days in place of 60 can be corrected afterwards. A wrong statement on the safety of a product cannot.
- The two club members wrote with a screenshot. Most people believe what they read.

# Timeline {#sec-timeline}

<!-- postmortem-timeline -->

# Supporting Information {#sec-supporting_information}

- List of the 1,150 cases with order number, date, bundle and promised period, kept until 30 May 2029 for questions from customers. The texts themselves are deleted as usual, after 30 days, or 90 if a return or a refund followed. The data protection officer agreed on 1 June [@gate-assumptions].
- The four runs of 22 May, with the result of each case.
- Calculation of @tbl-chance.

*Added on 21 July 2028.* Six weeks after the new rule, runs that are red without a cause have fallen from 12% to 2% [@gate-handbook-10-6], which is one of about 50 runs [@gate-assumptions]. Of the 37 flaky cases of the spring, 15 had a disputable answer, nine a check that was too narrow, and eight shared data with others. Only five really varied because of the model [@gate-handbook-10-5]. The button has been pressed five times in these weeks. Four times, measuring more confirmed the red. Once, a group of cases that are not critical had stood just below its limit, and all six attempts together put it above. We know that this is not quite neutral, because nobody measures a green group again [@gate-assumptions]. The four open tasks are done. EG-07 was finished on 12 July, five days late. Until then, a check of the prompts in every build held the 60 days for club members in place [@gate-assumptions].

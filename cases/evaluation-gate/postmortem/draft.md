# Incident Postmortem: Green at the Fourth Attempt

*How a gate that found the fault was asked until it said something else*

2028-06-09
<a id="sec-summary"></a>

# Summary

From 22 to 30 May 2028, the order assistant told 1,150 club members that they had 30 days for a return. They have 60 [1]. All of them live in countries where other customers have 30.

**The gate had found the fault, three times.** A change shortened the section on return periods in the prompt. The gate was red with three critical cases, all about club members. The run was repeated: red with two of them, then with one, then green. The rule said that the gate must be green, and it was.

The night run found the decline within hours. Its report went to a channel in which nobody had answered a red message for weeks.

<a id="tbl-postmortem-metrics"></a>**Table 1.** Incident metrics

| Metric | Interval | Duration |
| :--- | :--- | ---: |
| Time to detect | Started → Detected | 7d 15h 10m |
| Time to mitigate | Detected → Mitigated | 50m |
| Time to resolve | Mitigated → Resolved | 8d 5h 55m |
| Total duration | Started → Resolved | 15d 21h 55m |
| Impact duration | Started → Mitigated | 7d 16h |

This document follows [Google SRE book, chapter 15 and appendix D](https://sre.google/sre-book/postmortem-culture/) and [The Site Reliability Workbook, chapter 10](https://sre.google/workbook/postmortem-culture/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

The engineer who made the change is one of the authors, at their own wish. They did what everybody did. In the month before, six red runs had been followed by nine repetitions [1].

<a id="sec-impact"></a>

# Impact

<a id="tbl-impact"></a>**Table 2.** Impact from 22 to 30 May 2028 [1]; the last two lines are ours [2]

| Measure | Value |
| :--- | :--- |
| Club members with a wrong period | 1,150 in eight days |
| Of these, threw away the packaging or kept a product they had wanted to return | About 200 |
| Damage, mostly returns without packaging | About 14,000 euros |
| Customers without club membership in these countries | Not affected; 30 days is their period |
| Customers in the home market | Not affected; 60 days apply to everybody there |

**How we found the 1,150.** The record of every answer holds the number of adapter, model and prompt. The index of the previous incident was not part of it, but the prompt was, and here that is enough. A search found all answers to club members in these countries under this bundle that name a return period: 3,900, from the shop and from the contact centre together. That is about 480 a day of some 20,000 answers, because every answer about a return names the period. Code compared them with 60 days, and two people read all that did not agree [2].

**What we did for them.** All 1,150 received a message with the right period. Whoever had already let it pass received another 30 days, and packaging was not asked for [1] [2]. 

Eight days before, another incident with wrong periods had ended. It had a different cause: a new index that an old version could not read. There, customers in three countries had read 60 in place of 30, the rule of the home market. We mention it because customers do not see two causes. They saw a shop whose periods were too long in one week and too short in the next.

<a id="sec-contributing_factors"></a>

# Contributing Factors

<a id="tbl-factors"></a>**Table 3.** Factors and the information available [1] [2]

| Factor | What we knew before | Why it did not help |
| :--- | :--- | :--- |
| Red without a cause | About one run in eight | "Surely chance" was right half of the time |
| A button "Run again" | Everybody used it | Nobody had written what a repetition means |
| Night run | Red on the first night | Its channel was full of messages about flaky cases |
| Time of day | Half past five; a colleague was waiting | No reason, only a circumstance |
| Period in the prompt | "Rules belong in code" is our own principle | This one had been overlooked in the refactoring |

The fourth line is here so that nobody uses it as an explanation. At ten in the morning, the button would have been pressed as well.

<a id="sec-root_causes"></a>

# Root Causes

**We had a rule for green and none for red.** The gate answered the question "Does it pass?" and we asked it until it did. Whoever repeats until it is green measures persistence and not quality [1].

After the change, each of the three cases was right in about 70% of the attempts. All three together pass in about one run of three.

<a id="tbl-chance"></a>**Table 4.** How often a change passes that is right in only 70% of the attempts; calculated for independent runs [2]

| | All three cases green by chance |
| :--- | ---: |
| One run, each case once | 34% |
| Up to four runs until one is green | **81%** |
| One run, each case three times, all must pass | 4% |

**The first fault was one attempt for each case, and the second was that we could ask again.** With one run, one of three such changes would have passed. With four attempts, four of five such changes would have passed. **The new rule is no guarantee either.** If a change harms one case and not three, all three attempts pass with a chance of 34%. The night run asks each case three more times, which leaves 12% unseen. Three harmed cases pass the gate in 4 of 100 changes.

**Why was red no longer a message?** Because it was right too rarely. In one month, about one run in eight was red without a cause. That is three of the month's six red runs. In the first quarter, eight of eleven had still been justified [1]. An engineer learned from this what everybody would learn. A gate that is wrong often trains people to pass it.

<a id="sec-why-prompt"></a>

## Why was the rule in the prompt?

Return periods had stood in the prompt as an explanation. The code calculated the period for the page of the return and did not give it to the assistant. The model read the section and drew the conclusion itself. Before the change, it did so almost always correctly, and "almost" was invisible. The shorter text left the club to a subordinate clause.

<a id="sec-trigger"></a>

# Trigger

A useful change: the section on return periods had 21 lines, and nine were enough. The gate had made such changes easier. Prompts were changed more often than before, because people dared to [1]. We want to keep that.

<a id="sec-resolution"></a>

# Resolution

<a id="tbl-options"></a>**Table 5.** Options at 09:55 [2]

| Option on 30 May | For | Against | Decision |
| :--- | :--- | :--- | :--- |
| Go back to the previous bundle | Practised, ten minutes | Four other changes since 22 May go back as well | Chosen |
| Repair the sentence | Only this change is touched | Must pass a gate that we no longer trust | Rejected |
| Switch off answers on periods | Safe | Every such question goes to a person | Kept ready for the case that going back failed |

The four other changes were submitted again on 8 June. Three passed the new gate, and one was stopped.

<a id="sec-detection"></a>

# Detection

<a id="tbl-chances"></a>**Table 6.** Four chances [1] [2]

| Who knew | When | What became of it |
| :--- | :--- | :--- |
| The gate | 22 May, 16:35 | Asked again |
| The night run | 23 May, 03:40 | Not read |
| An employee of the contact centre | 24 May | Corrected the customer, and recorded a misunderstanding |
| A club member with a screenshot | 30 May, 09:15 | Heard |

**We were informed three times before we knew.** From the screenshot to the cause it took 40 minutes, because each answer carries the number of its bundle.

<a id="sec-action_items"></a>

# Action Items

<a id="tbl-postmortem-actions"></a>**Table 7.** Action items

| ID and action | Priority and type |
| :--- | :--- |
| EG-01 · Run each case three times from the beginning and count every run. Verified with a planted decline that the gate stops | P0 · Prevent |
| EG-02 · Permit one rerun whose results are added and replace nothing. The button is called Measure more. Verified when a second rerun is refused, also after an empty commit | P0 · Prevent |
| EG-03 · Treat a critical case that fails once, in three runs or in six, as a failure. Critical is only a case that main has passed in 100 runs in a row. Verified for all 44 | P0 · Prevent |
| EG-05 · Go back to the previous bundle by itself if a critical case fails twice in the night run, with three more attempts after a first failure. A single failure and every return are reported at 07:00 to the person on duty and the author. Agreed with the works council. Verified by a planted case | P0 · Detect |
| EG-06 · Keep the longer period for all 1150 club members and write to them. Verified by a sample of 40 returns | P0 · Mitigate |
| EG-09 · Put a button for wrong answers beside each answer in the contact centre. It sends the number of the record to the person on duty, who looks at it within two hours. It does not send who pressed it, as agreed with the works council. Verified by a planted wrong answer each month | P0 · Detect |
| EG-04 · Give each flaky case an owner and 14 days. Afterwards it is repaired or removed by a decision of a specialist. Verified by the share of red without a cause | P1 · Process |
| EG-07 · Calculate the return period in code and give it to the model as a fact. Verified when no prompt contains a number of days | P1 · Prevent |
| EG-08 · Show the number of attempts in each pull request and count them for the gate and never for a person. Agreed with the works council | P1 · Detect |

<a id="tbl-postmortem-action-owners"></a>**Table 8.** Action ownership

| ID | Owner | Due | Status | Ticket |
| :--- | :--- | :--- | :--- | :--- |
| EG-01 | Owner of the gate | 2028-06-07 | Done | ORD-841 |
| EG-02 | Owner of the gate | 2028-06-07 | Done | ORD-842 |
| EG-03 | Owner of the gate | 2028-06-07 | Done | ORD-843 |
| EG-05 | Platform team | 2028-06-07 | Done | ORD-845 |
| EG-06 | Head of the contact centre | 2028-06-02 | Done | ORD-846 |
| EG-09 | Head of the contact centre | 2028-06-23 | Done | ORD-849 |
| EG-04 | Ordering team | 2028-07-14 | Done | ORD-844 |
| EG-07 | Ordering team | 2028-07-07 | Done | ORD-847 |
| EG-08 | Platform team | 2028-06-30 | Done | ORD-848 |

<a id="sec-rule"></a>

## The new rule of the gate

It has five sentences and stands in the repository [1]:

1. Every case runs three times in the first place.
2. A rerun is possible once. Its results are added to the first ones and do not replace them. A new commit starts a new count only if it changes something that is evaluated.
3. A case may become critical only if the main version has passed it in 100 runs in a row. Afterwards, only a specialist can take the word away.
4. A critical case that then fails once, in three attempts or in six, is a failure.
5. Flaky cases have an owner and 14 days.

**An attempt without an answer is no result.** If the supplier fails or a call is lost, the gate recognizes this by the kind of error and asks again, apart from the count [3]. A wrong answer is never treated in this way.

**What a rerun can change.** For the 76 cases that are not critical, the share of right answers counts, and more attempts make it more exact. For a critical case, one failure is final. More attempts only show whether it was rare or frequent, and that helps whoever repairs the prompt.

**What this costs.** 44 critical cases with three attempts each are 132 chances to fail. If each were wrong in only one of 200 attempts, almost half of all good changes would be stopped [2]. The 100 passes in a row do not exclude that, since they permit an error rate of up to about 3%. So the rule is only bearable with critical cases that hardly ever vary. Whichever stops a good change is repaired, or a specialist takes the word "critical" from it.

**By night, the rule is a little milder,** because a wrong return harms as well. The night run asks each case three times. If a critical case fails once, three more attempts follow at once. After a second failure, the previous bundle comes back by itself. A single failure in six is reported at 07:00 and does not take back a change that has already passed by day. The person on duty decides by noon: measure more, or go back. "Previous" means the last bundle that passed at night, and it has to pass the failed case now. If it does not, the reason is elsewhere, for example in the calendar, and an alarm sounds instead.

**An exception** needs a second person from the team that owns the rule, a reason in the pull request and an end date. There have been none so far.

<a id="sec-lessons_learned"></a>

# Lessons Learned

<a id="sec-went_well"></a>

## What went well

- The gate had the right cases. Specialists had marked the period for club members as critical.
- The bundle made the search and the way back quick.
- The person who made the change told the story first, in the meeting of all five teams.

<a id="sec-went_wrong"></a>

## What went wrong

- We measured how many changes the gate had stopped, 11 in the first quarter, and never how often it was asked.
- We built the night run so that nothing would escape us, and sent it to a place where nobody looks.
- An employee knew it on the second day and had no form for "the assistant is wrong". EG-09 is the button that was missing. It would have saved six days even if the gate and the night run had both missed the fault.

<a id="sec-got_lucky"></a>

## Where we got lucky

- 30 days in place of 60 can be corrected afterwards. A wrong statement on the safety of a product cannot.
- The two club members wrote with a screenshot. Most people believe what they read.

<a id="sec-timeline"></a>

# Timeline

<a id="tbl-postmortem-timeline"></a>**Table 9.** Incident timeline

| Offset and time | Event | Source |
| :--- | :--- | :--- |
| -3032:05 2028-01-17 10:00+02:00 | The gate blocks pull requests from today: 120 cases, 44 of them critical | Release record |
| -681:05 2028-04-24 09:00+02:00 | First nightly report that nobody answers; seven flaky cases stand at its top | Channel of the nightly run |
| -1:30 16:35+02:00 | A pull request shortens the section on return periods; first run red with three critical cases on club members | Pipeline |
| -1:13 16:52+02:00 | Second run red with two of the three cases | Pipeline |
| -0:55 17:10+02:00 | Third run red with one case | Pipeline |
| -0:37 17:28+02:00 | Fourth run green; the change is merged at 17:31 | Pipeline |
| +0:00 18:05+02:00 | The new prompt answers customers | Release record |
| +9:35 2028-05-23 03:40+02:00 | Nightly run red: the three cases pass in 5 of 9 attempts; the report goes to the channel | Pipeline |
| +41:15 2028-05-24 11:20+02:00 | Contact centre corrects the period for a club member; the case is recorded as a misunderstanding | Contact centre |
| +183:10 2028-05-30 09:15+02:00 | A club member sends a screenshot of the answer; a second one follows at 09:40 | Contact centre |
| +183:50 2028-05-30 09:55+02:00 | On-call engineer finds the change of 22 May with the number of the bundle and goes back to the previous one | Records of the assistant |
| +184:00 2028-05-30 10:05+02:00 | The previous prompt answers customers | Release record |
| +211:55 2028-05-31 14:00+02:00 | Search in the records ends: 1150 club members with a wrong period | Records of the assistant |
| +257:55 2028-06-02 12:00+02:00 | All 1150 have received a message; the longer period holds | Contact centre |
| +381:55 2028-06-07 16:00+02:00 | The new rule of the gate is in force | Repository |

<a id="sec-supporting_information"></a>

# Supporting Information

- List of the 1,150 cases with order number, date, bundle and promised period, kept until 30 May 2029 for questions from customers. The texts themselves are deleted as usual, after 30 days, or 90 if a return or a refund followed. The data protection officer agreed on 1 June [2].
- The four runs of 22 May, with the result of each case.
- Calculation of [Table 4](#tbl-chance).

*Added on 21 July 2028.* Six weeks after the new rule, runs that are red without a cause have fallen from 12% to 2% [1], which is one of about 50 runs [2]. Of the 37 flaky cases of the spring, 15 had a disputable answer, nine a check that was too narrow, and eight shared data with others. Only five really varied because of the model [3]. The button has been pressed five times in these weeks. Four times, measuring more confirmed the red. Once, a group of cases that are not critical had stood just below its limit, and all six attempts together put it above. We know that this is not quite neutral, because nobody measures a green group again [2]. The four open tasks are done. EG-07 was finished on 12 July, five days late. Until then, a check of the prompts in every build held the 60 days for club members in place [2].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 10.6: Worked Example — An Evaluation Gate for Pull Requests*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch10-testing-and-evaluation-in-code.qmd
2. DocForge AI software engineering examples (2026). *Nobody had counted: illustrative assumptions (cases/evaluation-gate/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 10.5: Flakiness, Cost and Test Data*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch10-testing-and-evaluation-in-code.qmd

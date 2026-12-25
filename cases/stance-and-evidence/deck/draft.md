---
title: "Our experiment did not find 40% more output"
subtitle: "Correction for the management board and the works council"
author: "Checkout architect"
doc_type: "presentation"
language: "en"
template: "modern"
date: "2027-07-09"
topic: "AI software engineering"
variants: [full, condensed]
---

<!-- layout: title -->
Kicker: Management board and works council · 9 July 2027
# Our experiment did not find 40% more output
Correction, and what we ask you to decide

Note:
In May, a slide said that our own study confirmed 40% more output. It came from my report, and the report does not say that. Seven positions were removed from next year's plan. I want to show what we found, how the number left the building, and what follows. I ask for one decision today, on the positions, and for two smaller things that follow from it.

---

<!-- layout: content -->
Kicker: The one result
# A gain in total time is probable, and it is not proved

```diagram
type: stats
id: fig-deck-result
title: "212 tasks, with and without an agent"
alt: "Three figures with ranges. Total time minus 14 percent, from minus 27 to plus 2. Time for writing minus 46 percent, from minus 55 to minus 35. Time for review plus 31 percent, from plus 12 to plus 53."
items:
  - {value: "−14%", label: "Total time; range −27% to +2%"}
  - {value: "−46%", label: "Writing; range −55% to −35%"}
  - {value: "+31%", label: "Review; range +12% to +53%"}
```

Source: [@sta-handbook-3-6]

Note:
24 volunteers, eight weeks from January to March. For each task, a coin decided whether the agent could be used, so each person is compared with themselves. The range just includes zero. Writing became much faster and reviews took longer, and the customer waits for both. The people with an agent also made smaller changes, as we had recommended, so the 14% is the effect of both. Defects within 30 days were 11 with the agent and 9 without, which tells us nothing. Before the start we had written down 10% as the mark for a wider use. The estimate passes it, and the range does not. We had not said which of the two counts, and we chose the stricter reading afterwards. For August both are required: the whole range below zero, and an estimate of at least 10%.

---

<!-- layout: comparison -->
Kicker: Where the 40% came from
# The number counted smaller parcels, and not more goods

| | What it measured | Result |
| :--- | :--- | :--- |
| Line 14 of the appendix | Merged pull requests per person and week | +40% {.highlight} |
| The instructions for participants | "Divide your work into smaller pull requests" | Followed |
| Amount of work per week | Tasks of the same size | Hardly changed |

Source: [@sta-handbook-3-6]

Note:
People with an agent divided their work into smaller parts because we had recommended it. So there were more parts. The explanation stood on the next page of the report. The number also matched exactly what a supplier had promised, and that made it welcome.

---

<!-- layout: content -->
<!-- condensed: keep -->
Kicker: How it travelled
# One correct line, one wrong word, seven positions

```diagram
type: steps
id: fig-deck-way
title: "From line 14 to seven positions"
alt: "Four steps. The report of 9 April lists all values in an appendix. In May a slide says that an internal study confirms 40 percent more output. The plan for the coming year removes seven of 38 positions. In June the works council asks for the source."
items:
  - {label: "9 April", text: "The appendix lists all values"}
  - {label: "May", text: "A slide: 40% more output"}
  - {label: "May", text: "Seven of 38 positions removed"}
  - {label: "4 June", text: "The works council asks for the source"}
```

Source: [@sta-handbook-3-6]

Note:
Nobody lied. The report was correct in every line. The slide turned "merged pull requests" into "output", and that one word is the whole error. But I had made it easy. I published a number that can be misunderstood, without a sentence beside it. A number that can be misunderstood will be, if it is welcome. It took until the works council asked.

---

<!-- layout: cards -->
Kicker: What must not be concluded
# This does not mean that fewer people can do the same work

## We examined
- Suitable tasks of 24 volunteers
- Time from start to production
- Eight weeks

## We did not examine
- Fewer people in a team
- Being on call, planning, repair
- People who did not volunteer

## We know
- Much of the gain in writing is lost
- Reviews take 12% to 53% longer
- They need people who know the system

Source: [@sta-handbook-3-6]

Note:
The heading is the sentence that should have been on page one of my report. The result does not answer this question in either direction. Reviews took longer, and they need people who know the system. Two people have accepted offers elsewhere since the list became known. Knowledge that rested on one position, such as the interface to the tax office, has to be handed over now.

---

<!-- layout: comparison -->
Kicker: What would bring the gain
# The next gain lies after writing

| Measure | Evidence of our own | State |
| :--- | :--- | :--- |
| Smaller changes | Not tested alone | Trial in two teams |
| Fast, reliable tests | More tasks solved, in one team | Four of six repositories done |
| Descriptions of our own frameworks | 8 to 12 points, measured for one | Five frameworks done |
| Another, better agent | No clear difference between three | Not now |

Source: [@sta-assumptions]

Note:
In the second line, one team went from 31% to 57% of tasks solved at the first attempt after its tests had become fast. The first two repositories met the condition of the evaluation in February, with 14 points and a range from 4 to 24, so the other four were released. The six repositories were promised for 31 March; two are late and are now due on 30 September. The figures come from the evaluation of three agents and from the teams' records. They count solved tasks and not delivered changes, so please do not add them to the 14%. They stand in Sections 2.4 and 2.5 of the handbook. We repeat the experiment in August, with smaller changes in both groups. It will show what the agent does under these conditions, and not what smaller changes do alone. I do not know what will come out, and I will not promise a number.

---

<!-- layout: cards -->
Kicker: The decision
# Return the seven positions to the plan, and decide again with evidence

## We ask for
- Four positions back now
- Three with the budget from October 2028 at the latest
- Two weeks to hand over the tax interface
- A written correction to the supervisory board

## If you say no
- Fewer people for longer reviews
- We accept a risk nobody has measured

## What would change our mind
- A study of capacity itself
- Demand, on-call, planning and repair
- Agreed with the works council

Source: [@sta-assumptions]

Note:
The supervisory board saw the slide, so it should see the correction, and I have written it on one page. The tax interface is a request of its own, because this handover is needed whatever you decide. Four of the positions have only been blocked, so they can return this month. For three, the budget has been given to other areas. Finance proposes to return them with the next budget, and I would prefer it earlier. A plan with fewer people may be right one day. Then it should rest on a study of that question: how much work comes in, and who is on call, plans and repairs with fewer people. Faster delivery alone is not enough, and the result of August will not answer it either.

---

<!-- layout: cards -->
Kicker: What we have changed
# No figure leaves without its range and its sentence

## In our reports
- One page
- Range beside each number
- No appendix without interpretation

## On page one
- What must not be concluded

## If you quote us
- Ask the author first
- Answer within 24 hours

Source: [@sta-handbook-3-6]

Note:
I have followed these rules since June, and they enter our standards on 23 July. The third card is a request to you. I will answer within a day, and usually within an hour. No person can be identified in the evaluation or in the report, as we promised to the works council. Two people could see the raw data, and it was deleted on 30 April.

---

<!-- layout: closing -->
# Before you use a number, ask what it does not say
Result of the repetition: September 2027

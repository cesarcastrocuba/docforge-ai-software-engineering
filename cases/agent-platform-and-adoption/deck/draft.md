# The plan was good, and it was wrong in month seven

*Evaluation after twelve months, for the management board*

Head of engineering · 2030-01-18
# The plan was good, and it was wrong in month seven

<sub>MANAGEMENT BOARD · 18 JANUARY 2030</sub>

Twelve months with 34 teams, and one decision for the second year

<details>
<summary>Speaker notes</summary>

Thank you for the time. I have seven slides and one request. The next one is about what went wrong, and it comes before the successes. You gave us 900,000 euros. We spent 840,000, and I would like to show you what you got for it, what we do not know, and what I ask of you today.

</details>

<sub>WHAT WENT WRONG</sub>

## For three weeks, 22 teams looked for a fault in themselves

| | June | Second week of July | After four altered lines |
|:--- | ---: | ---: | ---: |
| Rejected pull requests | 18% | 41% | 14% |
| Version of the model | Old | New, set by the provider | New, fixed by us |
| Our setting | "latest" | "latest" | A name and a number |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 23.6: Worked Example — A Twelve-Month Adoption Plan*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch23-adopting-and-evolving-the-practice.qmd

<details>
<summary>Speaker notes</summary>

On 9 July, the provider made a new version the default. Our installation script said "latest", for 22 teams. The new version was better, and it took one of our sentences literally. Nobody looked at the version. The new teams thought that they were too stupid, and two teams went back to stage one. It cost about 95,000 euros, by our estimate, and a lot of confidence. We tell everybody to fix the versions of their packages, and we had forgotten the largest one. Since August, versions are fixed in one place, and a new one runs through 60 tasks and two teams first.

</details>

<sub>THE RESULT IN ONE PICTURE</sub>

## Lead time fell by 17%, and quality stayed as it was

<a id="fig-deck-result"></a>

![Three figures. Lead time minus 17 percent on average, with teams from plus 4 to minus 38. Change failure rate unchanged. 29 of 34 teams at stage two or higher.](draft_files/diagram-1.svg)

Figure 1. Key figures diagram: 34 teams after twelve months

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 23.6: Worked Example — A Twelve-Month Adoption Plan*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch23-adopting-and-evolving-the-practice.qmd

<details>
<summary>Speaker notes</summary>

The average hides a lot. In one team, the lead time rose by 4%, and in another it fell by 38%. We compare each team with itself in the year before, so this is no experiment. Other things changed too, for instance the new price module. How much of it comes from the agents, I cannot say. Twelve teams have worked this way for two months only, and their figures are provisional. The failure rate is the figure I watch most, and it did not move.

</details>

<sub>WHERE THE TEAMS STAND</sub>

## Five teams are not at stage two, and three of them are right

### 29 teams

- Stage two or higher
- They declared it themselves
- And showed how they know

### Three teams

- Stage one, on purpose
- A system that ends soon
- Or work that is not suitable

### Two teams

- Went back in July
- One begins again in February
- One has not decided

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 23.6: Worked Example — A Twelve-Month Adoption Plan*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch23-adopting-and-evolving-the-practice.qmd

<details>
<summary>Speaker notes</summary>

Please do not ask when the three will catch up. They are finished for now. The two that went back received a visit and an apology from me, because the fault was ours. One of them has asked for a new date. The other has not, and I would leave it at that until spring.

</details>

<sub>WHAT PEOPLE SAY</sub>

## 71% say that their work has become better, and we called those who said worse

<a id="fig-deck-people"></a>

![Three figures. 71 percent say that their work has become better, 18 percent see no change, 11 percent say it has become worse.](draft_files/diagram-2.svg)

Figure 2. Key figures diagram: Survey in December 2029

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 23.6: Worked Example — A Twelve-Month Adoption Plan*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch23-adopting-and-evolving-the-practice.qmd

<details>
<summary>Speaker notes</summary>

The survey had no names. Whoever wanted a call could leave a number, and everybody who said "worse" did. There were 26 of them. The most frequent reason was not fear for the job. It was: I only read code now, and I used to write it. The second was that reviews are not planned as work. We can do something about the second one at once. For the first one, each engineer has two hours of practice a month, as in the checkout.

</details>

<sub>THE MONEY</sub>

## We spent 840,000 of 900,000 euros, about half of it for people's time

| What | Budget | Spent |
|:--- | ---: | ---: |
| Accompanying and multipliers | 420,000 | 360,000 |
| Models, platform, environments | 320,000 | 325,000 |
| Community, training, evaluation | 60,000 | 60,000 |
| Month seven | Reserve: 100,000 | 95,000 |
| **Total** | **900,000** | **840,000** |
| Working time of the areas, outside this budget | 0 | 395,000 |

Source: DocForge AI software engineering examples (2026). *A day would be more convenient: illustrative assumptions (cases/agent-platform-and-adoption/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

The total is from our books, and the lines are rounded. The 95,000 for month seven are the hours that the accompanying engineers and the multipliers booked for it, and two more weeks for eight teams. The lost time of the teams is not in it, and we do not know it. Accompanying cost less than planned, because the multipliers used less of their time than planned. Month seven was nearly all time, too. The last line is not from your budget. The areas have spent about 295,000 euros of their own time on tests and on a second person for each module, and operations about 100,000 on a fourth person for the platform. What did we get? I can offer an estimate and not a proof. In the checkout, a lasting change became 21% cheaper after a year. If the 34 teams reach half of that, it is worth about 3.0 million euros a year, against 2.8 million for both years. With the lower limit that we gave you for the checkout, it is 1.5 million, and then it does not pay within two years. I would not put either figure into a plan yet, and I ask you not to do so.

</details>

<sub>WHAT WE DO NOT KNOW</sub>

## Three questions stay open, and one of them worries me

### Does it last?

- Rework after 30 days
- Unchanged in waves 1 and 2
- Wave 3 known in April

### Who still understands the code?

- Checkout: 4.1 of 5, down to 3.2, now 3.9
- First survey of the 34 teams: 3.6
- No value from before

### What if a provider changes?

- Second model tested
- Not yet for all kinds of task

Source: DocForge AI software engineering examples (2026). *A day would be more convenient: illustrative assumptions (cases/agent-platform-and-adoption/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

The second one worries me. In the checkout, the understanding of the code fell in the first year, and one night in February cost 38,000 euros and 6,100 late deliveries. For the 34 teams, we did not ask this question before the start. That was a mistake, because now we have a value and nothing to compare it with. Two people for each module is the rule that helps, and the 29 teams at stage two fulfil it for the code that agents change. In the checkout, the value has been rising again since we have this rule.

</details>

<sub>THE DECISION</sub>

## Approve 380,000 euros and time to practise, for depth and not for speed

### We ask for

- 290,000 euros for models and platform, July to December
- 90,000 euros for two engineers who accompany
- Two hours of practice a month, about 550,000 euros of working time
- No goals for the use of agents

### What you get

- All costs in 2030: about 1.5 million euros, 380,000 of them from you
- Rules read every quarter
- Lasting changes measured
- A report in June, before the 290,000 are released

### If you say no

- The areas have paid until 30 June
- Then each area pays or stops
- Accompanying ends now

Source: DocForge AI software engineering examples (2026). *A day would be more convenient: illustrative assumptions (cases/agent-platform-and-adoption/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

If you say no, I expect the gain to shrink, and I cannot say how much. Until June, models and platform cost about 240,000 euros, and the areas have agreed to pay them. The practice costs 550,000, the multipliers about 230,000 for a twentieth of their time in all 34 teams, and the fourth person of the platform 135,000. Together, 2030 costs about 1.5 million euros, and I ask you for 380,000 of them. The 290,000 euros are for the half year after that, and they are 50,000 more than for the first half, since we expect more runs in each team. The 90,000 euros pay for two engineers, half of their time, until August. They accompany teams and test new versions. The 290,000 are released in June, if three things are true: rework in wave 3 has not risen, the understanding of the code has not fallen below 3.6, and the change failure rate is not higher. You can decide on each point by itself. If you strike one, please strike the money for people and not the practice. The practice is not in the 380,000. The heads of the areas know the sums and have asked that you decide on the practice for all of them. It is working time of the areas: 282 engineers, 24 hours a year each. I say it here so that nobody finds it later. The third point needs your support. In the checkout, somebody once made the number of runs a goal. The runs rose by 210% and the merged changes by 3%. If one of you wants to know whether an area uses agents enough, please ask what has become better there. I will answer that gladly. We make no figures about persons. The record of runs knows who started them, for security only, and the agreement with the works council forbids any other use.

</details>

## We noticed it because people had written down what they were doing

Next report: June 2030

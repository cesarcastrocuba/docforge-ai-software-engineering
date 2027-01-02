# Roadmap: Thirty-Four Teams in Twelve Months

*Waves with conditions, and a condition that was missing*

2029-08-10
<a id="sec-context_and_drivers"></a>

# Context and Drivers

The checkout has worked with agents since 2027. It delivers faster, and it paid for what it knows. The remaining 282 engineers in 34 teams are to follow within a year. The board has approved 900,000 euros [1].

**The aim is not the highest stage for everybody.** The payment team has stayed at stage two for its core on purpose. It has the lowest failure rate and the highest understanding of its code [2].

Two things shape the plan: from mid-November to January, nothing changes, and the head of engineering wants a plan that can be changed without losing face [1].

This document follows [TOGAF Standard, 10th Edition, ADM phases E and F](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-baseline_architecture"></a>

# Baseline Architecture

The 34 teams differ more from each other than from the checkout. Some have good tests, others have none [1]. We asked three questions of each one [3]:

<a id="tbl-state"></a>**Table 1.** State before the start, 34 teams

| What we asked in November 2028 | Yes | No |
| :--- | ---: | ---: |
| Do your tests run without help and in less than ten minutes? | 13 | 21 |
| Do two people for each module say that they can explain it? | 19 | 15 |
| Does somebody in the team already use an agent? | 28 | 6 |

**The third line surprised us.** In 28 of 34 teams, somebody had already begun. We are not introducing agents. We are giving a place to what is happening anyway.

**The platform itself was measured again in October 2028.** 84% of the runs take place on it, 5% fail because of the environment, and it costs 4,100 euros a month. When the proxy was switched off, no run found a way out. The survey of July had found nine valid credentials on 38 computers of the checkout, none with access to production, and they were withdrawn. The head of engineering has accepted this risk of local work until the last team has the platform, with a search each quarter [3].

**Until a team has the platform,** four rules apply from January (WP-01): the approved tool, the image of the company, no run without a person beside it, and one search for permanent secrets on each computer. The last teams wait until September, and this is too long without rules.

<a id="sec-target_architecture"></a>

# Target Architecture

[Figure 1](#fig-stages) shows the four stages. A team is at a stage for an area of its code and not as a whole. The arrows back belong to the plan.

<a id="fig-stages"></a>

![Four stages. Stage 1: assistants for individuals. Stage 2: delegated tasks. Stage 3: an adapted environment with rules and measurements. Stage 4: parallel and scheduled agents. A team moves forward when it shows that the conditions are met: from 1 to 2 with trusted tests and two people who can explain each module, from 2 to 3 with a measured state and owners for the rules, from 3 to 4 with a stable failure rate, a working stop, months of evidence and a graph of the dependencies. A trigger leads one stage back.](draft_files/diagram-1.svg)

Figure 1. State machine diagram: Four stages, with ways back

**The team itself declares that a condition is met, and shows how it knows** [2]. Nobody else declares it, and no slide does.

<a id="sec-gap_analysis"></a>

# Gap Analysis

<a id="sec-paid"></a>

## What the checkout has paid for

Each line is a night, a weekend or a quarter that the 34 teams need not repeat.

<a id="tbl-paid"></a>**Table 2.** Four incidents and four conditions

| What happened | What it cost | What stands in this plan because of it |
| :--- | :--- | :--- |
| A second source of packages "for a day" [4] | Two repositories, presumably copied | One platform; safeguards that fail closed (WP-03) |
| 40 green repositories, and one combination that nobody tested [5] | 2,300 parcels announced twice; 26,000 euros | Stage 4 only with a graph of the dependencies (WP-05) |
| A table "Agent runs per person and week" [6] | 19,000 euros, and three months of useless figures | Agreement signed before the first figure (WP-02) |
| A module that one person had approved and nobody had read [7] | 6,100 late deliveries; 38,000 euros | Two people who can explain each module that agents change, before stage two |

<a id="sec-ways"></a>

## Three ways

<a id="tbl-ways"></a>**Table 3.** Ways [1]

| Way | For | Against | Decision |
| :--- | :--- | :--- | :--- |
| Everybody at once, training in the first quarter | Quick, uniform | We have tried licences by e-mail before | Rejected |
| Every team by itself | Freedom | 34 times the same errors | Rejected |
| **Waves with conditions, accompanied by people from the checkout** | Learning between the waves | Twelve teams wait until autumn | Chosen |

<a id="sec-transition_plateaus"></a>

# Transition Plateaus

<a id="tbl-plateaus"></a>**Table 4.** Plateaus [1]

| Months | Plateau | Teams | Condition for the next step |
| :--- | :--- | ---: | :--- |
| January, February | Preparation | all 34 | Everybody knows the rules; data are available |
| March to May | Wave 1 | 8 | Change failure rate not higher than before |
| June to August | Wave 2 | 14 | Platform bears the load; community is active |
| September to 9 November | Wave 3 | 12 | Each team has a multiplier; versions are fixed |
| From mid-November | No changes; evaluation | | Decision about the second year |

**In every wave, a team enters stage two when two things are true:** its tests run without help, and two people can explain each module that agents change. The 21 teams without such tests begin with them (WP-12, WP-14): one person for four weeks in each team. In 15 teams, a second person learns each module (WP-13, WP-15, WP-16): two teams before March, five before June and eight before September, two days for each, on average for four modules. This is working time of their own areas, about 220,000 and 75,000 euros. It is not in the 900,000, and the board knows this [3].

**A condition that is not met moves the wave and does not count as a delay.** This sentence was the hardest one to get through the board.

**Who comes when.** In wave 1 are teams that want to, with tests and a system that they know. Two of them are sceptical, because their judgement counts more [2]. In wave 3 are the twelve that asked for time. They are not the last ones. They are the ones with the best questions.

<a id="sec-wave1"></a>

## Wave 1: what happened

Eight teams, March to May. The change failure rate was 4.1% before and 4.0% after. Seven reached stage two and fulfilled both conditions. One decided on stage one, since its system is replaced next year. Wave 2 began on 4 June as planned [3].

<a id="sec-month7"></a>

## Month seven: what happened

On Monday, 9 July, eight teams of the second wave began. In the same week, the pull requests of all 22 teams became worse. The share of rejected ones rose from 18 to 41% [1].

<a id="tbl-thought"></a>**Table 5.** Four explanations, and none was right [1]

| What people thought | Who thought it | What they did |
| :--- | :--- | :--- |
| "We are too stupid" | The eight new teams | Nothing; they took it for normal |
| The instructions are not good enough | The engineers who accompany | Changed them, each in a different way |
| We are not ready | Two teams | Went back to stage one |
| "AI fatigue" | The community | Talked about it |

After three weeks, a multiplier in the merchandise team laid two runs beside each other, one from June and one from July. **The model had a different name.** The provider had set a new version as its default on the ninth. It had announced this by e-mail, to a collective address. Our tool was set to "latest" for 22 teams, because this was the default of the script with which it is installed. The script came from the checkout. There, somebody had changed the setting later, and nobody had thought of the script [1]. The gateway let it through, since it approves names, and "latest" was one [3].

**We had known this.** "Whether a provider changes what is behind a name, it does not see," says our reference architecture of July 2028. The sentence had an owner, the AI platform team, and no date. The review of the architecture in January 2029 passed over it, and nobody took it into version 1.0 of this plan.

The new version was better. It took one of our sentences more literally: "Leave the code cleaner than you found it." With four altered lines, the share of rejected changes fell to 14% [1].

**The eight new teams get two more weeks** of company, from 20 to 31 August. The six engineers have no wave then, and the cost is part of the 95,000 euros.

**The threat model was forgotten as well.** Its accepted risks ended in October 2028, and it was written for five teams. The security lead has renewed them until 14 September. Until then, version 1.2 treats 39 teams and the change behind a name (WP-18). Without it, wave 3 does not begin.

**Our conditions had not helped.** The failure rate was unchanged, because the reviews had stopped the bad changes. The platform bore the load. The community was active, and it discussed the wrong question. We had asked of each wave whether the teams were ready. We had not asked whether the ground would stay where it was.

**On 10 August,** eleven of the 14 teams of wave 2 are at stage two. Two went back, and one stays at stage one on purpose. Of the twelve teams of wave 3, nine have tests that run without help, and ten have a second person for each module. The others have five weeks left [3].

<a id="tbl-new"></a>**Table 6.** Added on 10 August [1]; the limit of 25%, the repetitions, the way back, the dates of an end and the check are ours [3]

| New condition for every wave | What we do |
| :--- | :--- |
| Every version of models and tools is fixed in one place | The gateway accepts only exact versions, from 17 August. The systems for customers have done this since 2027. A check in the pipeline refuses "latest" |
| A new version runs through 60 tasks, then two teams, then everybody | The platform team decides after each step and sends a message two days in advance |
| Ten of these tasks run every morning with the fixed version | Providers also change things under the same name. Failed tasks run three times more. If the fall is confirmed, all teams go to the last good version or to the second model |
| Every fixed version has a date on which it ends | One person and a deputy in the AI platform team read what providers announce, and the date stands in the list of the gateway |
| Rejected changes above 25% for a week | Somebody compares two runs before anybody changes an instruction |

<a id="sec-work_packages"></a>

# Work Packages

<a id="tbl-roadmap-packages"></a>**Table 7.** Work packages, in start order

| Work package | Plateau | Start | End | Depends on | Owner |
| :--- | :--- | :---: | :---: | :--- | :--- |
| WP-01 — Stance, approved tools and four rules until the platform comes, for all 34 teams | Preparation | 2029 Q1 | 2029 Q1 | — | Head of engineering |
| WP-02 — State before for each team and agreement with the works council | Preparation | 2029 Q1 | 2029 Q1 | — | Software architect |
| WP-03 — Platform for the first eight teams | Preparation | 2029 Q1 | 2029 Q1 | — | Platform team |
| WP-04 — Wave 1: eight teams | Wave 1 | 2029 Q1 | 2029 Q2 | WP-01, WP-02, WP-03, WP-16 | Leads of the eight teams |
| WP-07 — Community and one multiplier for each team | Wave 1 | 2029 Q1 | 2029 Q4 | — | Two hosts who rotate |
| WP-12 — Tests that run without help in nine teams of wave 2 | Preparation | 2029 Q1 | 2029 Q2 | — | Leads of these teams |
| WP-13 — A second person for each module in five teams of wave 2 | Preparation | 2029 Q1 | 2029 Q2 | — | Leads of these teams |
| WP-16 — A second person for each module in two teams of wave 1 | Preparation | 2029 Q1 | 2029 Q1 | — | Leads of these teams |
| WP-05 — Rules in the pipeline and a graph of the dependencies in each area | Wave 2 | 2029 Q2 | 2029 Q3 | WP-01 | Architects of the areas |
| WP-06 — Wave 2: fourteen teams | Wave 2 | 2029 Q2 | 2029 Q3 | WP-04, WP-11, WP-12, WP-13 | Leads of the fourteen teams |
| WP-11 — Platform for the fourteen teams of wave 2 | Wave 1 | 2029 Q2 | 2029 Q2 | WP-03 | Platform team |
| WP-14 — Tests that run without help in twelve teams of wave 3 | Wave 2 | 2029 Q2 | 2029 Q3 | — | Leads of these teams |
| WP-15 — A second person for each module in teams of wave 3 | Wave 2 | 2029 Q2 | 2029 Q3 | — | Leads of these teams |
| WP-08 — Versions of models and tools fixed in one place (new in version 1.1) | Wave 2 | 2029 Q3 | 2029 Q3 | WP-11 | Platform team and AI platform team |
| WP-09 — Wave 3: twelve teams | Wave 3 | 2029 Q3 | 2029 Q4 | WP-05, WP-06, WP-08, WP-14, WP-15, WP-17, WP-18 | Leads of the twelve teams |
| WP-17 — Platform for the twelve teams of wave 3 | Wave 2 | 2029 Q3 | 2029 Q3 | WP-11 | Platform team |
| WP-18 — Threat model 1.2 for 39 teams (new in version 1.1) | Wave 2 | 2029 Q3 | 2029 Q3 | — | Security lead |
| WP-10 — Evaluation and proposal for the second year | Evaluation | 2029 Q4 | 2029 Q4 | WP-09 | Head of engineering |

<a id="tbl-roadmap-timeline"></a>**Table 8.** Transition timeline

| ID | 2029 Q1 | 2029 Q2 | 2029 Q3 | 2029 Q4 |
| :--- | :---: | :---: | :---: | :---: |
| WP-01 | ■ |  |  |  |
| WP-02 | ■ |  |  |  |
| WP-03 | ■ |  |  |  |
| WP-04 | ■ | ■ |  |  |
| WP-07 | ■ | ■ | ■ | ■ |
| WP-12 | ■ | ■ |  |  |
| WP-13 | ■ | ■ |  |  |
| WP-16 | ■ |  |  |  |
| WP-05 |  | ■ | ■ |  |
| WP-06 |  | ■ | ■ |  |
| WP-11 |  | ■ |  |  |
| WP-14 |  | ■ | ■ |  |
| WP-15 |  | ■ | ■ |  |
| WP-08 |  |  | ■ |  |
| WP-09 |  |  | ■ | ■ |
| WP-17 |  |  | ■ |  |
| WP-18 |  |  | ■ |  |
| WP-10 |  |  |  | ■ |

<a id="sec-money"></a>

## Money and people

<a id="tbl-budget"></a>**Table 9.** Budget [1] [3]

| What | Budget in euros |
| :--- | ---: |
| Accompanying: six engineers of the checkout, each half of the time for four weeks with a team, 34 teams | 185,000 |
| Multipliers: one for each team, a tenth of their time from the start of its wave | 235,000 |
| Models | 190,000 |
| Platform and environments | 130,000 |
| Community, training, evaluation | 60,000 |
| Reserve | 100,000 |
| **Total** | **900,000** |

Almost half is for the time of people. Of the 130,000 euros for the platform, 95,000 are for environments. The checkout needs about 100 euros for each engineer in a month. We expect half of this, because new teams begin with few runs. The other 35,000 pay for special hardware and an external test of the platform [3]. Six engineers can accompany twelve teams at the same time. This is why wave 2 has two groups: six teams in June and eight in July. **Month seven has cost about 95,000 euros** [1], almost all of it time, and it uses up the reserve nearly completely. We do not ask for more. If something else happens, wave 3 becomes smaller.

<a id="sec-dependencies_and_risks"></a>

# Dependencies and Risks

<a id="tbl-risks"></a>**Table 10.** Risks [1] [3]

| Risk | What we do | What would tell us |
| :--- | :--- | :--- |
| The six engineers are missing in the checkout | At most three at the same time from one team | Lead time of the checkout |
| Agents run on the computers of engineers until September | The four rules of WP-01; the search for secrets is repeated each quarter | Secrets found |
| Three people run a platform for 39 teams instead of five | Each area names who comes when its stop is pressed; a fourth person comes from operations in April, and operations pays for them, about 100,000 euros outside this budget | Requests older than five days |
| Tests in 21 teams are too slow or missing | They begin with tests, and an agent helps with these | Share of runs that a team can check itself |
| Confidence after month seven | A visit and an apology for the two teams that went back | Do they ask for a new date? |
| A provider ends a version | A second model is tested each quarter | The date in the list of the gateway |
| Wave 3 starts later and ends against the freeze | Two weeks later, on 17 September; ends on 9 November | A team that is not ready waits until February |

<a id="sec-governance"></a>

# Governance

**The head of engineering decides on each wave, on the basis of one page.** On it are the conditions, how each team knows, and one sentence from a team that disagrees. Figures are given for teams and never for persons, as agreed with the works council.

The rules are read every quarter, all together in an hour: keep, change or delete. Whoever adds one looks at an old one [8].

**The version of this plan with the mistake in it stays available.** Month seven stands in it as it was, since the next company-wide change will also have a month seven.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 23.6: Worked Example — A Twelve-Month Adoption Plan*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch23-adopting-and-evolving-the-practice.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 23.1: Adoption Stages*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch23-adopting-and-evolving-the-practice.qmd
3. DocForge AI software engineering examples (2026). *A day would be more convenient: illustrative assumptions (cases/agent-platform-and-adoption/assumptions.yaml)*.
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 19.6: Worked Example — A Platform for Forty Repositories*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch19-the-developer-platform-for-agents.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 20.6: Worked Example — A Parallel Dependency Upgrade*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch20-multi-agent-development-workflows.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 21.6: Worked Example — A Dashboard for Five Teams*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch21-measuring-impact-and-economics.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 22.6: Worked Example — Growing Engineers in the Checkout Teams*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch22-teams-skills-and-careers.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 23.3: Policies and Guardrails That Evolve*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch23-adopting-and-evolving-the-practice.qmd

---
title: A day would be more convenient
summary: Forty repositories get one place for their coding agents, and 34 more teams follow within a year. A line meant for a day stays for eleven, and a version called "latest" moves the ground in month seven. Four documents ask what was left open because it was convenient.
source:
  title: AI Software Engineering Handbook
  url: https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch19-the-developer-platform-for-agents.qmd
  section: "19.1, 19.2, 19.3, 19.4, 19.5, 19.6, 20.6, 21.6, 22.6, 23.1, 23.2, 23.3, 23.4, 23.5, 23.6"
---
# A day would be more convenient

This is the brief the platform team and the head of engineering work from. Facts marked
*(handbook 19.6)* or similar come from the section of the *AI Software Engineering Handbook* named in
brackets. Figures marked *(assumed)* are illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group sells in stores and online. The five teams of its checkout have worked with
coding agents for a year, in 40 repositories *(handbook 19.6)*. The other 282 engineers work in 34
teams *(handbook 23.6)*.

## 2. Business context and drivers

- **Each team by itself.** A survey finds 14 kinds of environments and 61 valid credentials on ten
  computers *(handbook 19.2, 19.6)*.
- **One quarter.** The security team demands a solution, and the teams do not want to become slower
  *(handbook 19.6)*.
- **The rest of the company.** The board wants to know whether other areas should follow *(handbook
  21.6)*.

## 3. Current state

| Area | January 2028 |
| --- | --- |
| Runs of agents | On 38 computers, none of them verifiable *(handbook 19.6)* |
| Start until ready for work | 11 minutes; 34% of the runs fail because of the environment *(handbook 19.6)* |
| Records | None, except for the background agent *(assumed)* |
| Platform team | Three people *(handbook 19.6)* |

## 4. The problem

*What do we leave open because it is convenient, and what moves without asking us?* Platforms and
plans are made for the days on which they work. Both of the incidents in this case began with a
setting that nobody had regarded as a decision.

## 5. Objectives and success measures

| Objective | Measure | Baseline | Target |
| --- | --- | --- | --- |
| Nothing worth stealing | Permanent secrets in reach of agents | 61 on ten computers *(handbook 19.6)* | 0 |
| Not slower | Start until ready for work | 11 minutes *(handbook 19.6)* | 60 seconds *(assumed)* |
| Others follow | Teams at a stage that fits them | 5 | 39 *(handbook 23.6)* |
| Quality stays | Change failure rate | Before the start, for each team | Not higher *(handbook 23.6)* |

## 6. Scope

**In scope:** the place where agents run, its threats, and the way of 34 teams to it.

**Out of scope:** the agents that customers use; the choice of a coding agent; the review of changes.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Head of engineering | A company that learns only once | Plan and waves (A) |
| Security lead | No way out that nobody knows | Platform and threats (A) |
| Platform team | A platform that three people can run | Builds and operates it (R) |
| Leads of the 34 teams | A pace that fits | Declare their own stage (R) |
| Works council | No figures about persons | Agreement on data (A) |
| Management board | A use for the money | Budget (A) |

## 8. Requirements

1. Describe one place for all runs, and what each part does when it fails.
2. Say how code could leave this place, and what holds it back.
3. Plan the way of 34 teams with conditions and not only with dates.
4. After twelve months, tell the board what came of it, the mistake first.

## 9. Constraints

- The platform team has three people and a quarter *(handbook 19.6)*.
- From mid-November to January, nothing new is introduced *(handbook 23.6)*.
- The board has approved 900,000 euros for the 34 teams *(handbook 23.6)*.

## 10. Assumptions and open questions

The years, the times of the incident, the split of the money and the questions to the 34 teams are
illustrative; `assumptions.yaml` lists them.

## 11. What is asked of the team

1. A **reference architecture** of the platform.
2. A **threat model**.
3. A **roadmap** for 34 teams.
4. A **presentation** for the management board.

## How the documents answer the brief

| Document | Date | Answers |
| --- | --- | --- |
| Threat model 1.1 | 28 April 2028 | Requirement 2 |
| Reference architecture 1.2 | 7 July 2028 | Requirement 1 |
| Roadmap 1.1 | 10 August 2029; first version of 1 December 2028 | Requirement 3 |
| Presentation | 18 January 2030 | Requirement 4 |

## Trade-offs accepted

- A token for one hour, where a day would be more convenient.
- If the register fails, nobody can build. Before, everybody could, from anywhere.
- Twelve teams wait until autumn, so that they can learn from 22 others.

## What happened

- **3 March 2028.** The internal register is slow. Somebody adds a second source for a day *(handbook
  19.6; day assumed)*.
- **14 March 2028.** An agent installs a package that is two days old. Two repositories are presumably
  copied *(handbook 19.6; day assumed)*.
- **30 June 2028.** 87% of the runs take place on the platform, and no permanent secret is in reach
  there
  *(handbook 19.6; day assumed)*.
- **October 2028.** The figures are measured again: 84% of the runs on the platform. The proxy is switched
  off once more, and no run finds a way out *(assumed)*.
- **9 July 2029.** The provider of the model sets a new version as its default. For three weeks, 22
  teams look for the fault in themselves *(handbook 23.6; year assumed)*.
- **December 2029.** 29 of 34 teams are at stage two or higher, for 840,000 euros *(handbook 23.6; year
  assumed)*.

## Provenance

The facts come from Chapters 19 to 23 of the *AI Software Engineering Handbook*, mainly from Sections
19.6 and 23.6.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Secure software delivery cases*: [A coding agent that opens pull requests](https://cesarcastrocuba.github.io/docforge-secure-software-delivery/site/coding-agent/index.html)
- *Secure software delivery cases*: [The delivery platform as tier 0](https://cesarcastrocuba.github.io/docforge-secure-software-delivery/site/platform-tier-zero/index.html)

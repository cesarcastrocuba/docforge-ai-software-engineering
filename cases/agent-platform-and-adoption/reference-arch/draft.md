# Reference Architecture: A Place for Agents

*Eight blocks for forty repositories, and what each one does when it fails*

2028-07-07
<a id="sec-purpose_scope"></a>

# Purpose and Scope

This document describes where coding agents run in the 40 repositories of the checkout, with which rights, and who can stop them. It applies to every run that nobody watches. Interactive work on an engineer's own computer stays possible, with the same image [1].

It does not describe which tasks an agent may take on, or how its changes are reviewed. The stance of the teams and the three classes of review do that.

This document follows [TOGAF Standard, 10th Edition, building blocks and the Enterprise Continuum](https://www.opengroup.org/togaf) and [C4 model](https://c4model.com). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-problem_context"></a>

# Problem and Context

After the first year with agents, each team had its own set-up. Our standard had said since 2027 that agents run in a container, without credentials. It was checked inside the container, and nobody counted what ran outside. A survey found [1] [2]:

<a id="tbl-survey"></a>**Table 1.** The survey before the platform

| What we counted | Number |
| :--- | ---: |
| Kinds of environments | 14 |
| Different connections to tools | 23 |
| Credentials on the computers of ten volunteers | 212 |
| Of these, still valid | 61 |
| Of these, with access to production | 9 |

"We did not worry about that for years, because nobody read these files," the security lead said. "Now there is somebody who reads everything" [2]. The security team asked for a solution within a quarter. The teams asked not to become slower. The platform team has three people [1].

**Use this architecture** when agents work in more than a few repositories and without somebody beside them. **Do not use it** for one team with one agent: rules and a narrow token are enough there.

<a id="sec-principles_applied"></a>

# Principles Applied

1. **Nothing worth stealing.** No permanent secret is in an environment. A token lives for an hour at most [2]. One token is in the environment, for source control, since the tools there need it. The broker keeps all others. It hands them to the gateway, the register and the catalogue for each run, and the run itself never sees them. [Figure 1](#fig-overview) shows this for the gateway only.
2. **A safeguard that fails, fails closed.** If it cannot answer, the run stops and says why. This principle was added on 28 April.
3. **What happens is written down elsewhere.** An agent cannot change its own record [3]. A run reports only its steps. Hosts, uploads, packages, tokens and cost are reported by the proxy, the register, the broker and the gateway.
4. **The proper way is the quickest.** If it is not, people find another one, and they are right.

<a id="sec-architecture_overview"></a>

# Architecture Overview

[Figure 1](#fig-overview) shows one run. All ways out of the environment lead through a block that can say no.

<a id="fig-overview"></a>

![An engineer starts a run at the broker. The broker creates an environment and gives it a token for one hour. The environment gets packages from the internal register, asks models through the gateway, looks up tools and services in the catalogue, and writes to source control through the network proxy. It reports each step to the record of runs. The on-call service reads alarms from the record and can stop everything at the broker.](draft_files/diagram-1.svg)

Figure 1. Container diagram: One run and the eight blocks

<a id="sec-fail"></a>

## What each block does when it fails

This table did not exist in version 1.0. An incident in March wrote it.

<a id="tbl-fail"></a>**Table 2.** Behaviour in a failure [4]

| Block | If it does not answer | Who notices | How it is tested |
| :--- | :--- | :--- | :--- |
| Environments | No unattended run starts. People work on their own computers, with the same image | Everybody | Twice a year |
| Broker | No run starts; running ones lose models, packages and tools at once, and the token for source control within an hour | Everybody | Monthly, together with the stop |
| Register | The build fails and names the reason. **Never another source** | The run | Both are blocked for a test run each month, and the build must fail. One is switched off each quarter |
| Build of the image | The image of the day before is used for one more day, and the on-call service is called | On-call service | Monthly |
| Image | An unsigned image, or one older than two days, is not started by the broker | Platform team | Monthly |
| Network proxy | No way out. The network of our cloud account permits only the blocks, whatever an image says | The run | Monthly |
| Model gateway | The run waits for ten minutes and ends | The run | With the exercises of the gateway |
| Catalogue | The run gets no tool that is not in its own repository | The run | Monthly |
| Record of runs | No new run starts, and running ones are held after five minutes | On-call service | Monthly |
| Stop | The broker renews no token while the stop does not answer, so all end within an hour. The provider's account is blocked by hand, in 15 minutes | On-call service | The stop monthly; blocking by hand twice a year |

The register is the block at which it happened. In the seventh week, it was slow, and somebody added a line: after five seconds, ask the public one. It was meant for a day and stayed for eleven [1].

**What the gateway does not do.** It approves models by name. Whether a provider changes what is behind a name, it does not see. This gap is known and has no date yet; its owner is the AI platform team.

<a id="sec-architecture_building_blocks"></a>

# Architecture Building Blocks

<a id="tbl-reference-abbs"></a>**Table 3.** Architecture building blocks (ABBs) by domain

| ID | Domain | Name | Description | Owner |
| :--- | :--- | :--- | :--- | :--- |
| ABB-08 | Business | Stop | Ends one run, one repository, one kind or everything | On-call service |
| ABB-07 | Data | Record of runs | Who, what, with which versions, at what cost; outside the environment | Platform team |
| ABB-05 | Application | Access to models | One address, a list of approved names of models, a budget for each team | Platform team |
| ABB-06 | Application | Catalogue of tools and knowledge | What an agent may use and may ask | Platform team |
| ABB-01 | Technology | Environment for a run | Isolated place for one run that ends with it | Platform team |
| ABB-02 | Technology | Identity and broker | Gives a run what its kind of task needs, for an hour at most | Platform team |
| ABB-03 | Technology | Way to the network | List of hosts, by direction and by user | Platform team |
| ABB-04 | Technology | Source of packages | Passes on what is known and old enough | Platform team |

<a id="sec-solution_building_blocks"></a>

# Solution Building Blocks

<a id="tbl-reference-sbbs"></a>**Table 4.** Solution building blocks (SBBs)

| ID | Name | Realises | Standard | Lifecycle | Owner |
| :--- | :--- | :--- | :--- | :--- | :--- |
| SBB-01 | Environments of a provider in our own cloud account | ABB-01 | Container | Current | Platform team |
| SBB-02 | One image for each kind of repository | ABB-01 | OCI image | Current | Platform team |
| SBB-03 | Token broker | ABB-02 | OpenID Connect | Current | Platform team |
| SBB-04 | Network proxy | ABB-03 | HTTPS | Current | Platform team |
| SBB-05 | Internal register with two instances | ABB-04 | Checksums | Current | Platform team |
| SBB-06 | Model gateway of the company | ABB-05 | HTTPS | Current | AI platform team |
| SBB-07 | Tool list in the repository | ABB-06 | Model Context Protocol | Current | Platform team |
| SBB-08 | Service catalogue | ABB-06 | — | Current | Platform team |
| SBB-09 | Record store with rules for alarms | ABB-07 | OpenTelemetry | Current | Platform team |
| SBB-10 | Stop switch | ABB-08 | — | Current | On-call service |

<a id="tbl-reference-coverage"></a>**Table 5.** ABB coverage by solution building blocks

| ABB ID | ABB Name | Domain | Realising SBBs | Coverage |
| :--- | :--- | :--- | :--- | :--- |
| ABB-08 | Stop | Business | SBB-10 | Current |
| ABB-07 | Record of runs | Data | SBB-09 | Current |
| ABB-05 | Access to models | Application | SBB-06 | Current |
| ABB-06 | Catalogue of tools and knowledge | Application | SBB-07, SBB-08 | Current |
| ABB-01 | Environment for a run | Technology | SBB-01, SBB-02 | Current |
| ABB-02 | Identity and broker | Technology | SBB-03 | Current |
| ABB-03 | Way to the network | Technology | SBB-04 | Current |
| ABB-04 | Source of packages | Technology | SBB-05 | Current |

<a id="sec-key_decisions"></a>

# Key Decisions

<a id="tbl-decisions"></a>**Table 6.** Decisions

| Decision | Alternatives | Reason |
| :--- | :--- | :--- |
| Buy environments, build the control of rights | Guidelines for local use; buy everything; build everything | 38 computers cannot be verified. Three people cannot build everything in a quarter. And whoever holds the rights should be us [1] |
| A token lives for one hour | One day, which would be more convenient | Decided in the first week: "Let us take an hour" [1] |
| Local work stays possible, with the same image | Everything on the platform | Conversation with an agent needs a quick start and a person who watches |
| No second source of packages | Public register after a time limit; a mirror at a second provider | The first caused the incident. The second is not needed since there are two instances |

**What the hour costs.** About one run in 25 needs a second token, because it lasts longer. The broker gives it if the task is still the same. Engineers do not notice this, and we do: each renewal is in the record [4].

<a id="sec-quality_attributes"></a>

# Quality Attributes

<a id="tbl-quality"></a>**Table 7.** Figures [1]; the goals are ours [4]

| Quality | Before | After three months, 30 June | Goal |
| :--- | ---: | ---: | ---: |
| Start until ready for work | 11 minutes | 40 seconds | 60 seconds |
| Runs failed because of the environment | 34% | 6% | 5% |
| Valid permanent secrets in reach, on the platform | 61 on ten computers | 0 | 0 |
| Valid permanent secrets on computers of engineers | 61 on ten computers | Not measured again; survey in July | 0 |
| Share of runs on the platform | none | 87% | 90% |
| Cost of environments in a month | Unknown | 3,900 euros | 5,000 euros at most |

**How good are these figures?** In May and June, somebody had made the number of runs a goal, and the runs multiplied [5]. The shares and the cost are therefore distorted. They are measured again in October.

**Two goals are missed.** Of the runs that fail, about half wait for a database in the test. And 13% of the runs are somewhere else. We asked: most of them belong to people who work in conversation, and that is intended. About three in a hundred avoid the platform, because their repository needs special hardware [4].

<a id="sec-variations_options"></a>

# Variations and Options

<a id="tbl-variations"></a>**Table 8.** Permitted variations [2] [6] [4]

| Variation | When | Condition |
| :--- | :--- | :--- |
| Reading from more than one repository | Changes across repositories | Each one named in the task. Three at most, and more only with a second person, since nine were open on 14 March; still writing to one |
| Run without a way to the network | The task is to read text of outsiders, such as their issues | It reaches the model through the gateway and returns text, which a person reads. No token, no push |
| Longer runs, up to four hours | Migrations | A new token each hour; a named person |
| Special hardware | Payment terminals | Own environment, same broker |

<a id="sec-constraints"></a>

# Constraints

- No access to production, for nobody's agent and for no reason. Emergencies are the business of people [2].
- The platform team has three people. A block that needs a fourth is bought or left out.
- The record names who commissioned a run. By a provisional agreement of February, only the platform team and the on-call service were to read this. In May, a table with the runs of each person was made from it all the same [5]. Since then, the names are kept in a store of their own, which only security can open, with a reason that is recorded. Figures are kept for teams and not for persons. The agreement with the works council was signed on 30 June [5] [4].

<a id="sec-conformance"></a>

# Conformance

A repository conforms when five questions have the answer yes. A script answers the first four each night.

1. Does each run without a person beside it start at the broker?
2. Is the image signed and younger than two days?
3. Does a build break when a package is not pinned?
4. Is the search for permanent secrets empty?
5. Has the team seen the stop work in its own repository?

<a id="sec-governance"></a>

# Governance

**A change to the image, the lists, the broker or the register needs a second person** when it touches the network or packages [1]. The line of March had been a change to the image, and one person was enough.

**A security fix need not wait for 30 days.** Two people release it within four hours, one of them from the security team, for one version of one package. They need a published advisory and look at the difference from the version before. The register records who and why [6] [4].

A setting "for a day" gets a date in the file. Two days before the date, its owner is told. On the date, the image is built without the setting. If this fails, the on-call service is called. The platform team reads the list of these settings every Friday. On 7 July, it has two entries [4].

**Before another area joins,** its lead answers three questions: which of your repositories can an agent test by itself, who comes when your stop is pressed, and what do your people do beside the platform today? The third answer decides what we build next.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 19.6: Worked Example — A Platform for Forty Repositories*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch19-the-developer-platform-for-agents.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 19.2: Credentials and Permissions for Coding Agents*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch19-the-developer-platform-for-agents.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 19.5: Observability and Cost of Coding Agents*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch19-the-developer-platform-for-agents.qmd
4. DocForge AI software engineering examples (2026). *A day would be more convenient: illustrative assumptions (cases/agent-platform-and-adoption/assumptions.yaml)*.
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 21.6: Worked Example — A Dashboard for Five Teams*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch21-measuring-impact-and-economics.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 19.4: Supply Chain Controls for Agents*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch19-the-developer-platform-for-agents.qmd

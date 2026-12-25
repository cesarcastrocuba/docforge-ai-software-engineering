---
title: "Reference Architecture: A Place for Agents"
subtitle: "Eight blocks for forty repositories, and what each one does when it fails"
doc_type: "reference-arch"
name: "Agent Platform of the Checkout"
domain: ["business", "application", "data", "technology"]
version: "1.2.0"
status: "approved"
owner: "Platform team lead"
review_date: "2029-01-12"
language: "en"
date: "2028-07-07"
diagram_style: classic
data:
  building_blocks: "data/building_blocks.csv"
document_control:
  version: "1.2.0"
  status: "Approved"
  owner: "Platform team lead"
  reviewers:
    - "Security team"
    - "One engineer from each checkout team"
    - "Works council"
  approvers:
    - "Head of engineering"
    - "Security lead"
  history:
    - version: "1.0.0"
      date: "2028-01-14"
      author: "Platform team lead"
      changes: "Eight blocks; environments bought, control of rights built"
    - version: "1.1.0"
      date: "2028-04-28"
      author: "Platform team lead"
      changes: "After the incident of 14 March: behaviour of each block when it fails; hosts by direction"
    - version: "1.2.0"
      date: "2028-07-07"
      author: "Platform team lead"
      changes: "Figures after three months; questions before another area joins"
---

# Purpose and Scope {#sec-purpose_scope}

This document describes where coding agents run in the 40 repositories of the checkout, with which rights, and who can stop them. It applies to every run that nobody watches. Interactive work on an engineer's own computer stays possible, with the same image [@ada-handbook-19-6].

It does not describe which tasks an agent may take on, or how its changes are reviewed. The stance of the teams and the three classes of review do that.

<!-- standards -->

# Problem and Context {#sec-problem_context}

After the first year with agents, each team had its own set-up. Our standard had said since 2027 that agents run in a container, without credentials. It was checked inside the container, and nobody counted what ran outside. A survey found [@ada-handbook-19-6] [@ada-handbook-19-2]:

| What we counted | Number |
| :--- | ---: |
| Kinds of environments | 14 |
| Different connections to tools | 23 |
| Credentials on the computers of ten volunteers | 212 |
| Of these, still valid | 61 |
| Of these, with access to production | 9 |

: The survey before the platform {#tbl-survey}

"We did not worry about that for years, because nobody read these files," the security lead said. "Now there is somebody who reads everything" [@ada-handbook-19-2]. The security team asked for a solution within a quarter. The teams asked not to become slower. The platform team has three people [@ada-handbook-19-6].

**Use this architecture** when agents work in more than a few repositories and without somebody beside them. **Do not use it** for one team with one agent: rules and a narrow token are enough there.

# Principles Applied {#sec-principles_applied}

1. **Nothing worth stealing.** No permanent secret is in an environment. A token lives for an hour at most [@ada-handbook-19-2]. One token is in the environment, for source control, since the tools there need it. The broker keeps all others. It hands them to the gateway, the register and the catalogue for each run, and the run itself never sees them. @fig-overview shows this for the gateway only.
2. **A safeguard that fails, fails closed.** If it cannot answer, the run stops and says why. This principle was added on 28 April.
3. **What happens is written down elsewhere.** An agent cannot change its own record [@ada-handbook-19-5]. A run reports only its steps. Hosts, uploads, packages, tokens and cost are reported by the proxy, the register, the broker and the gateway.
4. **The proper way is the quickest.** If it is not, people find another one, and they are right.

# Architecture Overview {#sec-architecture_overview}

@fig-overview shows one run. All ways out of the environment lead through a block that can say no.

```diagram
type: c4-container
id: fig-overview
orientation: portrait
title: "One run and the eight blocks"
alt: "An engineer starts a run at the broker. The broker creates an environment and gives it a token for one hour. The environment gets packages from the internal register, asks models through the gateway, looks up tools and services in the catalogue, and writes to source control through the network proxy. It reports each step to the record of runs. The on-call service reads alarms from the record and can stop everything at the broker."
legend: auto
elements:
  - {id: eng, kind: person, label: "Engineer", description: "Commissions the run", at: [0, 0]}
  - {id: oncall, kind: person, label: "On-call service", description: "May stop without asking", at: [0, 2]}
  - {id: broker, kind: container, label: "Broker with stop", technology: "Own code", description: "Token for one hour", at: [1, 1]}
  - {id: record, kind: database, label: "Record of runs", technology: "Outside the environment", description: "Steps, hosts, cost", at: [1, 2]}
  - {id: gateway, kind: container, label: "Model gateway", technology: "Company service", description: "Approved models, budgets", at: [2, 0]}
  - {id: env, kind: container, label: "Environment", technology: "Bought", description: "One run, signed image", at: [2, 1]}
  - {id: cat, kind: container, label: "Catalogue", technology: "Own list", description: "Tools, services, owners", at: [2, 2]}
  - {id: reg, kind: container, label: "Internal register", technology: "Two instances", description: "Packages older than 30 days", at: [3, 0]}
  - {id: proxy, kind: container, label: "Network proxy", technology: "Lists by direction", description: "Everything else is refused", at: [3, 1]}
  - {id: scm, kind: system, external: true, label: "Source control", description: "Branches with a prefix", at: [3, 2]}
relations:
  - {from: eng, to: broker, label: "Starts", technology: HTTPS}
  - {from: broker, to: env, label: "Creates, gives token", technology: HTTPS}
  - {from: broker, to: gateway, label: "Adds credential", technology: HTTPS}
  - {from: env, to: gateway, label: "Asks", technology: HTTPS}
  - {from: env, to: cat, label: "Looks up", technology: HTTPS}
  - {from: env, to: reg, label: "Gets packages", technology: HTTPS}
  - {from: env, to: proxy, label: "Any other way out", technology: HTTPS}
  - {from: proxy, to: scm, label: "Pushes a branch", technology: HTTPS}
  - {from: broker, to: record, label: "Reports", technology: HTTPS}
  - {from: env, to: record, label: "Steps", technology: HTTPS}
  - {from: record, to: oncall, label: "Alarms", technology: HTTPS}
  - {from: oncall, to: broker, label: "Stops", technology: HTTPS}
```

## What each block does when it fails {#sec-fail}

This table did not exist in version 1.0. An incident in March wrote it.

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

: Behaviour in a failure [@ada-assumptions] {#tbl-fail}

The register is the block at which it happened. In the seventh week, it was slow, and somebody added a line: after five seconds, ask the public one. It was meant for a day and stayed for eleven [@ada-handbook-19-6].

**What the gateway does not do.** It approves models by name. Whether a provider changes what is behind a name, it does not see. This gap is known and has no date yet; its owner is the AI platform team.

# Architecture Building Blocks {#sec-architecture_building_blocks}

<!-- reference-abbs -->

# Solution Building Blocks {#sec-solution_building_blocks}

<!-- reference-sbbs -->

<!-- reference-coverage -->

# Key Decisions {#sec-key_decisions}

| Decision | Alternatives | Reason |
| :--- | :--- | :--- |
| Buy environments, build the control of rights | Guidelines for local use; buy everything; build everything | 38 computers cannot be verified. Three people cannot build everything in a quarter. And whoever holds the rights should be us [@ada-handbook-19-6] |
| A token lives for one hour | One day, which would be more convenient | Decided in the first week: "Let us take an hour" [@ada-handbook-19-6] |
| Local work stays possible, with the same image | Everything on the platform | Conversation with an agent needs a quick start and a person who watches |
| No second source of packages | Public register after a time limit; a mirror at a second provider | The first caused the incident. The second is not needed since there are two instances |

: Decisions {#tbl-decisions}

**What the hour costs.** About one run in 25 needs a second token, because it lasts longer. The broker gives it if the task is still the same. Engineers do not notice this, and we do: each renewal is in the record [@ada-assumptions].

# Quality Attributes {#sec-quality_attributes}

| Quality | Before | After three months, 30 June | Goal |
| :--- | ---: | ---: | ---: |
| Start until ready for work | 11 minutes | 40 seconds | 60 seconds |
| Runs failed because of the environment | 34% | 6% | 5% |
| Valid permanent secrets in reach, on the platform | 61 on ten computers | 0 | 0 |
| Valid permanent secrets on computers of engineers | 61 on ten computers | Not measured again; survey in July | 0 |
| Share of runs on the platform | none | 87% | 90% |
| Cost of environments in a month | Unknown | 3,900 euros | 5,000 euros at most |

: Figures [@ada-handbook-19-6]; the goals are ours [@ada-assumptions] {#tbl-quality}

**How good are these figures?** In May and June, somebody had made the number of runs a goal, and the runs multiplied [@ada-handbook-21-6]. The shares and the cost are therefore distorted. They are measured again in October.

**Two goals are missed.** Of the runs that fail, about half wait for a database in the test. And 13% of the runs are somewhere else. We asked: most of them belong to people who work in conversation, and that is intended. About three in a hundred avoid the platform, because their repository needs special hardware [@ada-assumptions].

# Variations and Options {#sec-variations_options}

| Variation | When | Condition |
| :--- | :--- | :--- |
| Reading from more than one repository | Changes across repositories | Each one named in the task. Three at most, and more only with a second person, since nine were open on 14 March; still writing to one |
| Run without a way to the network | The task is to read text of outsiders, such as their issues | It reaches the model through the gateway and returns text, which a person reads. No token, no push |
| Longer runs, up to four hours | Migrations | A new token each hour; a named person |
| Special hardware | Payment terminals | Own environment, same broker |

: Permitted variations [@ada-handbook-19-2] [@ada-handbook-19-4] [@ada-assumptions] {#tbl-variations}

# Constraints {#sec-constraints}

- No access to production, for nobody's agent and for no reason. Emergencies are the business of people [@ada-handbook-19-2].
- The platform team has three people. A block that needs a fourth is bought or left out.
- The record names who commissioned a run. By a provisional agreement of February, only the platform team and the on-call service were to read this. In May, a table with the runs of each person was made from it all the same [@ada-handbook-21-6]. Since then, the names are kept in a store of their own, which only security can open, with a reason that is recorded. Figures are kept for teams and not for persons. The agreement with the works council was signed on 30 June [@ada-handbook-21-6] [@ada-assumptions].

# Conformance {#sec-conformance}

A repository conforms when five questions have the answer yes. A script answers the first four each night.

1. Does each run without a person beside it start at the broker?
2. Is the image signed and younger than two days?
3. Does a build break when a package is not pinned?
4. Is the search for permanent secrets empty?
5. Has the team seen the stop work in its own repository?

# Governance {#sec-governance}

**A change to the image, the lists, the broker or the register needs a second person** when it touches the network or packages [@ada-handbook-19-6]. The line of March had been a change to the image, and one person was enough.

**A security fix need not wait for 30 days.** Two people release it within four hours, one of them from the security team, for one version of one package. They need a published advisory and look at the difference from the version before. The register records who and why [@ada-handbook-19-4] [@ada-assumptions].

A setting "for a day" gets a date in the file. Two days before the date, its owner is told. On the date, the image is built without the setting. If this fails, the on-call service is called. The platform team reads the list of these settings every Friday. On 7 July, it has two entries [@ada-assumptions].

**Before another area joins,** its lead answers three questions: which of your repositories can an agent test by itself, who comes when your stop is pressed, and what do your people do beside the platform today? The third answer decides what we build next.

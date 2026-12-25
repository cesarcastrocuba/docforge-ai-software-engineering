---
title: "Threat Model: The Agent Platform"
subtitle: "We said that almost every safeguard had held. Four were open"
doc_type: "threat-model"
system: "Agent platform of the checkout"
version: "1.1.0"
language: "en"
date: "2028-04-28"
diagram_style: classic
data:
  threats: "data/threats.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Security engineer for the platform"
  reviewers:
    - "Platform team"
    - "Works council, for T-15"
    - "Detection team"
    - "One engineer from the ordering team"
  approvers:
    - "Security lead"
  history:
    - version: "1.0.0"
      date: "2028-02-04"
      author: "Security engineer for the platform"
      changes: "Nine threats before the first eight repositories moved"
    - version: "1.1.0"
      date: "2028-04-28"
      author: "Security engineer for the platform"
      changes: "After the incident of 14 March: T-02 and T-11 to T-17 added; T-01 and T-03 described anew; each safeguard with its behaviour in a failure"
---

# Scope and Assets {#sec-scope_and_assets}

The model covers runs of coding agents on the platform, from the start of a run to its pull request. An older model of the delivery platform treats one background agent that takes issues. It named the way that was used in March: an upload to a permitted host. It even proved it in an exercise in 2026. **We had linked this document in version 1.0 and not read it again** [@ada-assumptions].

The present model treats the place where all agents run, and it asks one question more: **what does each safeguard do when it does not work?**

<!-- standards -->

| Asset | Why it matters | Where it is |
| :--- | :--- | :--- |
| Code, above all the price logic | It shows competitors how we calculate | 40 repositories |
| Rights to change code | They lead to production, by way of a review | Broker, tokens |
| The rules of the pipeline | Whoever changes them needs no other weakness | Main branches |
| The record of runs | Without it, we cannot say what happened | Outside the environments |

: Assets [@ada-assumptions] {#tbl-assets}

Customer data are not on this list, since there are none in the environments. This is the first rule of the platform [@ada-assumptions].

# Data-Flow Diagram {#sec-data_flow_diagram}

```diagram
type: dataflow
id: fig-dfd
title: "A run and its ways out"
alt: "An engineer sends a task to the broker, which gives a token for one hour to the environment of the agent. The image build takes components from public sources and writes a signed image each day, from which the environment is created. The agent gets packages from the internal register, which takes them from public sources after 30 days. It sends prompts to the model gateway and pushes a branch through the network proxy to source control. Its steps and the hosts seen by the proxy go to the record, which alarms the on-call service."
elements:
  - {id: engineer, kind: external, label: "Engineer", at: [0, 0]}
  - {id: broker, kind: process, label: "1. Broker", at: [0, 1]}
  - {id: record, kind: store, label: "D2 Record of runs", at: [0, 2]}
  - {id: oncall, kind: external, label: "On-call service", at: [0, 3]}
  - {id: image, kind: store, label: "D1 Image", at: [1, 0]}
  - {id: env, kind: process, label: "2. Agent", at: [1, 1]}
  - {id: proxy, kind: process, label: "4. Network proxy", at: [1, 2]}
  - {id: scm, kind: external, label: "Source control", at: [1, 3]}
  - {id: build, kind: process, label: "5. Image build", at: [2, 0]}
  - {id: register, kind: process, label: "3. Internal register", at: [2, 2]}
  - {id: model, kind: external, label: "Model gateway", at: [2, 3]}
  - {id: public, kind: external, label: "Public sources", at: [2, 1]}
boundaries:
  - {id: envb, label: "Environment of one run", contains: [env]}
relations:
  - {from: engineer, to: broker, label: "Task"}
  - {from: broker, to: env, label: "Token, 1 hour"}
  - {from: image, to: env, label: "Tools"}
  - {from: env, to: proxy, label: "Branch"}
  - {from: proxy, to: scm, label: "Branch"}
  - {from: env, to: model, label: "Prompt"}
  - {from: register, to: env, label: "Package"}
  - {from: public, to: register, label: "Older than 30 days"}
  - {from: public, to: build, label: "Components"}
  - {from: build, to: image, label: "Signed, daily"}
  - {from: env, to: record, label: "Steps"}
  - {from: proxy, to: record, label: "Hosts"}
  - {from: record, to: oncall, label: "Alarm"}
```

@fig-dfd shows the ways as they are meant to be. From 3 to 14 March, there was one more, from the environment straight to the public register. No diagram showed it. Code, answers and the catalogue of tools come back on the same ways and are left out, and so are the credentials that the broker hands to the gateway and the register. The case that an engineer runs an agent's branch on their own computer stays in the older model. So does the pipeline, which runs the code of an agent before a person has read it: builds without secrets, on machines of their own, with a list of hosts. So does a model endpoint that has been taken over and proposes harmful code: its residual risk is medium there, and T-12 is our last defence against it.

# Trust Boundaries {#sec-trust_boundaries}

| Boundary | What crosses it | What must hold |
| :--- | :--- | :--- |
| Person to platform | A task | The person is known, and the kind of task decides on the rights |
| Platform to environment | Token, image | One hour; writing to one repository, reading one unless the task names others; image signed |
| Environment to anywhere | Packages, prompts, code | Only through a block that can say no, and each direction separately |
| Branch to main branch | A change | A person who has not commissioned it |

: Boundaries [@ada-handbook-19-2] [@ada-handbook-19-6] {#tbl-boundaries}

# Threats {#sec-threats}

Seventeen threats, in order of their risk. T-02 describes what we did to ourselves. T-11 to T-17 are new as well: the incident made us ask what else we had taken for granted. T-01 and T-03 stood in version 1.0 with a likelihood of "medium" and "low".

<!-- threat-table -->

<!-- risk-matrix -->

## How the attack of 14 March went {#sec-attack}

```diagram
type: attack-tree
id: fig-attack
title: "Get the price logic out of a run"
alt: "Attack tree. The goal is to get code out of a run. One needs a foothold in the environment and a way out. The foothold can be a package with an installation script, which now meets waiting time and scripts that are off, foreign text that instructs the agent, which meets few rights, a component in the image or the answer of a tool. The way out can be an unknown host, which meets the list of hosts, an upload to a permitted register, which now meets lists by direction, names that are looked up, which meet a service for internal names only, or a push to another organization, which meets the proxy."
nodes:
  - {id: goal, label: "Get code out of a run", gate: and}
  - {id: foot, label: "Get into the environment", parent: goal}
  - {id: out, label: "Find a way out", parent: goal}
  - {id: pkg, label: "Package with an installation script", parent: foot, feasibility: high, mitigations: ["30 days; scripts off; no second source"]}
  - {id: text, label: "Foreign text instructs the agent", parent: foot, feasibility: high, mitigations: ["Few rights; lists; own runs for foreign text"]}
  - {id: comp, label: "Component in the image", parent: foot, feasibility: low, mitigations: ["Pinned, 30 days, signed"]}
  - {id: tool, label: "Answer of a tool", parent: foot, feasibility: medium, mitigations: ["Catalogue with owners"]}
  - {id: host, label: "Send to an unknown host", parent: out, feasibility: high, mitigations: ["List of hosts"]}
  - {id: upload, label: "Upload to a permitted register", parent: out, feasibility: medium, mitigations: ["Lists by direction; alarm"]}
  - {id: dns, label: "Send in names that are looked up", parent: out, feasibility: medium, mitigations: ["Only internal names; proxy looks up"]}
  - {id: push, label: "Push to a foreign organization", parent: out, feasibility: medium, mitigations: ["Proxy knows our organization"]}
```

The attacker needed both halves of @fig-attack. On 14 March, both were there [@ada-handbook-19-6]:

| Time | What happened | Which safeguard | Did it hold? |
| :--- | :--- | :--- | :--- |
| 10:09 | The internal register is slow. After five seconds, the public one answers | One source of packages | **No. We had switched it off on 3 March** |
| 10:11 | A package that is two days old is installed and runs a script | Waiting time, pinned versions | No. It applied only to the internal register |
| 10:11 | The script looks for credentials and finds one token | No permanent secrets | Yes. One token for an hour, nothing permanent |
| 10:11 | The token can read nine repositories, for a small tool for test reports | Rights by kind of task | **No. Nine were the default for reading** |
| 10:12 | It sends to an unknown address | List of hosts | Yes. Refused |
| 10:13 | It uploads a new package to the public register | List of hosts | **No. The host was permitted, for the image build** |
| 10:14 | "Upload from an agent environment" | Alarm | Yes. It had never been triggered before |
| 10:21 | The on-call service stops all runs | Stop | Partly. Nobody had to be asked, but it ended runs and no tokens |
| 10:36 | The token has been withdrawn, by hand | One hour | Not needed: it would have ended at 10:48 |
| 13:20 | 14 runs had used the second source. 13 are clean | Record | Yes. The register and the proxy had reported this, and not the runs |
| 16:00 | The branches of the 14 runs are held and compared; the one of the affected run is discarded | Review | Yes |

: The 14th of March; times are ours [@ada-handbook-19-6] [@ada-assumptions] {#tbl-attack}

Two repositories were presumably copied. They contained no customer data and no secrets, but they did contain the price logic [@ada-handbook-19-6]. The operators of the public register removed the package on the same afternoon. It had been loaded eleven times. We cannot say by whom, so we treat the price logic as known. The head of engineering told the board and the legal department on 15 March. The pricing department decided on 24 March to change nothing: the logic shows how prices are formed, and not the prices. The refused address of 10:12 raised no alarm, and it does now [@ada-assumptions].

**What was the hour worth?** On this day, nothing: we withdrew the token twelve minutes before it ended. If nobody had noticed, it would have been worth 23 hours, since a token for a day is valid until the next morning. And nobody could know beforehand that the example in the documentation would trigger. A short life protects on the day on which everything else fails.

# Mitigations {#sec-mitigations}

## Safeguards and their failure {#sec-open}

In version 1.0, each safeguard had a purpose. Now it also has an answer to the question of what happens when it does not work.

| Safeguard | On 3 March, in a failure | Now, in a failure |
| :--- | :--- | :--- |
| Internal register | **Open:** another source | Closed: the build fails and says why |
| List of hosts | Closed | Closed |
| Waiting time for packages | **Open:** only one of two sources knew it | Closed: there is one source |
| Pinned versions | **Open:** a warning | Closed: the build breaks |
| Signature and age of the image | Closed for the signature; age was not checked | Closed: the broker does not start it |
| Record | **Open:** runs went on without it | Closed: running runs are held after five minutes |
| Token | Closed: it ends | Closed: it ends |

: Open or closed [@ada-handbook-19-6] [@ada-assumptions] {#tbl-open}

**Four were open.** Three of them met on 14 March. We found the fourth, the record, only when we asked the question for each line. And the list of hosts was closed on paper: in three repositories, the test of 26 April found a way around it.

## What it costs to be closed {#sec-closed}

If the register fails, 40 repositories cannot build. This is why it received a second instance [@ada-handbook-19-6]. We expect two hours a year in which nothing can be built, at a cost of about 6,000 euros [@ada-assumptions]. The head of engineering has agreed to this with the words: "I would rather explain two hours of waiting."

# Residual Risk {#sec-residual_risk}

| Threat | Residual | Why it remains | Accepted by |
| :--- | :--- | :--- | :--- |
| T-02 | Medium | Three repositories found a way in April. The new block has held once, and the whole series follows in October | Security lead, until 28 October |
| T-01 | Medium | A security fix may come before 30 days, and an attacker could disguise a package as one | Security lead, until 28 October |
| T-03 | Medium | Code must leave the environment, because this is the purpose of a run. The proxy sees where it goes and not what it is | Security lead, until 28 October |
| T-06 | Medium | A run whose task is foreign text has no token. But every run reads the texts in its packages, and it has one. Persuasion is possible there, and the lists limit what it can do | Security lead, until 28 October |
| T-11 | Medium | Three people run the broker, and any of them could change it with a second one | Security lead, until 28 October |
| T-12 | Medium | A reviewer can overlook something | Head of engineering, until 28 October |
| T-15 | Medium | The agreement with the works council is a draft, and a rule on paper stops nobody who has a query tool. The works council has asked for pseudonyms, and they come by 30 June | Head of engineering, with the works council, until 30 June |
| T-13, T-14 | Medium | We trust what we have not written: components and tools | Security lead, until 28 October |
| T-10 | Medium | On a computer of an engineer, an agent has the rights of the engineer | Head of engineering, until the survey in July |

: What remains {#tbl-residual}

# Assumptions {#sec-assumptions}

- The provider of the environments separates its customers from each other. We have read its report and not tested it.
- Nobody publishes one of our internal package names. The register refuses names with our prefix from outside.
- Settings are changed only through the repository of the image. A check compares both each night [@ada-assumptions].

# Validation {#sec-validation}

| What | When | Result |
| :--- | :--- | :--- |
| Register switched off for an hour | 12 April | 31 builds failed with the right message, none found another way |
| Upload from an environment to the public register | 12 April | Refused; alarm after 40 seconds |
| Stop for one repository, pressed by an engineer of the ordering team | 19 April | Tokens withdrawn after 20 seconds, all runs ended after 50 |
| Harmless package with an installation script | 19 April | Not installed: too new. After an exception: installed, script not run |
| Proxy switched off | 26 April | Runs in three of the 40 repositories still found a way, through an old image. Since 27 April, the network of the cloud account permits only the blocks, and the broker refuses images older than two days |
| Proxy switched off again, with the block in the cloud account | 27 April | No run found a way, in any of the 40 repositories |
| Reading a repository that the task does not name | 26 April | Refused |

: Tests since the incident [@ada-assumptions] {#tbl-tests}

The test of the proxy is the reason why the tests are repeated. **We had asked the question on paper, and three repositories answered differently.** The register, the stop, the proxy and the record are tested monthly from now on, and the whole series again in October.

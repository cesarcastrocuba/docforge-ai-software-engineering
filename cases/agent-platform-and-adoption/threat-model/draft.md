# Threat Model: The Agent Platform

*We said that almost every safeguard had held. Four were open*

2028-04-28
<a id="sec-scope_and_assets"></a>

# Scope and Assets

The model covers runs of coding agents on the platform, from the start of a run to its pull request. An older model of the delivery platform treats one background agent that takes issues. It named the way that was used in March: an upload to a permitted host. It even proved it in an exercise in 2026. **We had linked this document in version 1.0 and not read it again** [1].

The present model treats the place where all agents run, and it asks one question more: **what does each safeguard do when it does not work?**

This document follows [STRIDE per element](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats) and [OWASP Threat Modeling Process](https://owasp.org/www-community/Threat_Modeling_Process). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="tbl-assets"></a>**Table 1.** Assets [1]

| Asset | Why it matters | Where it is |
| :--- | :--- | :--- |
| Code, above all the price logic | It shows competitors how we calculate | 40 repositories |
| Rights to change code | They lead to production, by way of a review | Broker, tokens |
| The rules of the pipeline | Whoever changes them needs no other weakness | Main branches |
| The record of runs | Without it, we cannot say what happened | Outside the environments |

Customer data are not on this list, since there are none in the environments. This is the first rule of the platform [1].

<a id="sec-data_flow_diagram"></a>

# Data-Flow Diagram

<a id="fig-dfd"></a>

![An engineer sends a task to the broker, which gives a token for one hour to the environment of the agent. The image build takes components from public sources and writes a signed image each day, from which the environment is created. The agent gets packages from the internal register, which takes them from public sources after 30 days. It sends prompts to the model gateway and pushes a branch through the network proxy to source control. Its steps and the hosts seen by the proxy go to the record, which alarms the on-call service.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: A run and its ways out

[Figure 1](#fig-dfd) shows the ways as they are meant to be. From 3 to 14 March, there was one more, from the environment straight to the public register. No diagram showed it. Code, answers and the catalogue of tools come back on the same ways and are left out, and so are the credentials that the broker hands to the gateway and the register. The case that an engineer runs an agent's branch on their own computer stays in the older model. So does the pipeline, which runs the code of an agent before a person has read it: builds without secrets, on machines of their own, with a list of hosts. So does a model endpoint that has been taken over and proposes harmful code: its residual risk is medium there, and T-12 is our last defence against it.

<a id="sec-trust_boundaries"></a>

# Trust Boundaries

<a id="tbl-boundaries"></a>**Table 2.** Boundaries [2] [3]

| Boundary | What crosses it | What must hold |
| :--- | :--- | :--- |
| Person to platform | A task | The person is known, and the kind of task decides on the rights |
| Platform to environment | Token, image | One hour; writing to one repository, reading one unless the task names others; image signed |
| Environment to anywhere | Packages, prompts, code | Only through a block that can say no, and each direction separately |
| Branch to main branch | A change | A person who has not commissioned it |

<a id="sec-threats"></a>

# Threats

Seventeen threats, in order of their risk. T-02 describes what we did to ourselves. T-11 to T-17 are new as well: the incident made us ask what else we had taken for granted. T-01 and T-03 stood in version 1.0 with a likelihood of "medium" and "low".

<a id="tbl-threats"></a>**Table 3.** Threats and computed risk

| ID | Element | STRIDE | Threat | Likelihood | Impact | Risk | Mitigation | Status | Residual |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T-01 | 3. Internal register | T | A package whose maintainer was taken over is installed in a run | High | High | High | Packages wait for 30 days; versions pinned with a checksum; installation scripts off; no other source when the register fails; a security fix may come earlier if two people release it | Mitigated | Medium |
| T-02 | D1 Image | T | A setting in the image opens a way that the lists do not know | High | High | High | Second person for changes to network and packages; settings for a day carry a date and are left out after it; the network permits only the blocks | Mitigated | Medium |
| T-03 | 2. Agent | I | A run sends code out through a host that is permitted | Medium | High | High | Hosts permitted by direction; upload to a register refused; alarm on each upload and each refused host; names looked up only by the proxy; proxy accepts only our organization at the source control | Mitigated | Medium |
| T-06 | 2. Agent | T | Foreign text in an issue or readme gives the agent another task | High | Medium | High | Runs whose task is text of outsiders have no token and no push; commissions only from team members; lists limit all other runs | Mitigated | Medium |
| T-07 | Source control | E | An agent changes the rules that check it | Medium | High | High | Pipeline and rule files need named people; checks run from the main branch | Mitigated | Low |
| T-08 | D2 Record of runs | R | Nobody can say afterwards what a run did | Medium | High | High | Record outside the environment; no new run without a record | Mitigated | Low |
| T-10 | Engineer | E | A run uses the rights of the person who started it | Medium | High | High | Own identity for agents; rights from the kind of task; local work without the broker stays open | Accepted | Medium |
| T-12 | Source control | T | A harmful change of an agent is merged because its reviewer overlooks it | Medium | High | High | Review by a person who has not commissioned it; two for the red class; checks that agents cannot change | Mitigated | Medium |
| T-04 | 1. Broker | E | A stolen token is used from outside | Medium | Medium | Medium | One hour; writing to one repository; reading one unless the task names others; tokens accepted only from addresses of the platform | Mitigated | Low |
| T-05 | 1. Broker | D | The broker fails and nobody can withdraw rights | Low | High | Medium | Tokens end by themselves; the account at the provider is blocked by hand; exercise twice a year | Mitigated | Low |
| T-11 | 1. Broker | E | Whoever controls the broker issues rights for all 40 repositories | Low | High | Medium | Signing key in a key service and changed every 90 days; second person for changes; alarm on tokens without a task | Mitigated | Medium |
| T-13 | 5. Image build | T | A component with malicious code enters the image and so reaches every run | Low | High | Medium | Own list of hosts for the build; components pinned with a checksum and older than 30 days; image signed; yesterday's image kept | Mitigated | Medium |
| T-14 | 2. Agent | T | The answer of a tool contains an instruction | Medium | Medium | Medium | Tools only from the catalogue; owner and check for each; reading tools without any right to write | Mitigated | Medium |
| T-15 | D2 Record of runs | I | The names in the record are used to compare people | Medium | Medium | Medium | Only the platform team and the on-call service read them; provisional agreement; a separate store for names is being built | Mitigated | Medium |
| T-16 | 2. Agent | D | A run repeats itself and uses up the budget or the environments | Medium | Medium | Medium | Limits of time and money for each run; budget for each team; alarm at half of the budget | Mitigated | Low |
| T-17 | D2 Record of runs | T | A run reports false steps or none | Medium | Medium | Medium | Hosts and packages and tokens are reported by the blocks and not by the run; both are compared; alarm for a run that is silent for five minutes | Mitigated | Low |
| T-09 | Model gateway | I | Code goes to a model that is not approved | Low | Medium | Low | One address for all models; other hosts refused | Mitigated | Low |

<a id="tbl-risk-matrix"></a>**Table 4.** Likelihood x impact matrix

| Likelihood \ Impact | Low | Medium | High |
| :--- | :--- | :--- | :--- |
| High | — | T-06 | T-01, T-02 |
| Medium | — | T-04, T-14, T-15, T-16, T-17 | T-03, T-07, T-08, T-10, T-12 |
| Low | — | T-09 | T-05, T-11, T-13 |

<a id="sec-attack"></a>

## How the attack of 14 March went

<a id="fig-attack"></a>

![Attack tree. The goal is to get code out of a run. One needs a foothold in the environment and a way out. The foothold can be a package with an installation script, which now meets waiting time and scripts that are off, foreign text or the answer of a tool that instructs the agent, which meets few rights, or a component in the image. The way out can be an unknown host, which meets the list of hosts, an upload to a permitted register, which now meets lists by direction, or a push to another organization, which meets the proxy.](draft_files/diagram-2.svg)

Figure 2. Attack tree diagram: Get the price logic out of a run

The attacker needed both halves of [Figure 2](#fig-attack). On 14 March, both were there [3]:

<a id="tbl-attack"></a>**Table 5.** The 14th of March; times are ours [3] [1]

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

Two repositories were presumably copied. They contained no customer data and no secrets, but they did contain the price logic [3]. The operators of the public register removed the package on the same afternoon. It had been loaded eleven times. We cannot say by whom, so we treat the price logic as known. The head of engineering told the board and the legal department on 15 March. The pricing department decided on 24 March to change nothing: the logic shows how prices are formed, and not the prices. The refused address of 10:12 raised no alarm, and it does now [1].

**What was the hour worth?** On this day, nothing: we withdrew the token twelve minutes before it ended. If nobody had noticed, it would have been worth 23 hours, since a token for a day is valid until the next morning. And nobody could know beforehand that the example in the documentation would trigger. A short life protects on the day on which everything else fails.

<a id="sec-mitigations"></a>

# Mitigations

<a id="sec-open"></a>

## Safeguards and their failure

In version 1.0, each safeguard had a purpose. Now it also has an answer to the question of what happens when it does not work.

<a id="tbl-open"></a>**Table 6.** Open or closed [3] [1]

| Safeguard | On 3 March, in a failure | Now, in a failure |
| :--- | :--- | :--- |
| Internal register | **Open:** another source | Closed: the build fails and says why |
| List of hosts | Closed | Closed |
| Waiting time for packages | **Open:** only one of two sources knew it | Closed: there is one source |
| Pinned versions | **Open:** a warning | Closed: the build breaks |
| Signature and age of the image | Closed for the signature; age was not checked | Closed: the broker does not start it |
| Record | **Open:** runs went on without it | Closed: running runs are held after five minutes |
| Token | Closed: it ends | Closed: it ends |

**Four were open.** Three of them met on 14 March. We found the fourth, the record, only when we asked the question for each line. And the list of hosts was closed on paper: in three repositories, the test of 26 April found a way around it.

<a id="sec-closed"></a>

## What it costs to be closed

If the register fails, 40 repositories cannot build. This is why it received a second instance [3]. We expect two hours a year in which nothing can be built, at a cost of about 6,000 euros [1]. The head of engineering has agreed to this with the words: "I would rather explain two hours of waiting."

<a id="sec-residual_risk"></a>

# Residual Risk

<a id="tbl-residual"></a>**Table 7.** What remains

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

<a id="sec-assumptions"></a>

# Assumptions

- The provider of the environments separates its customers from each other. We have read its report and not tested it.
- Nobody publishes one of our internal package names. The register refuses names with our prefix from outside.
- Settings are changed only through the repository of the image. A check compares both each night [1].

<a id="sec-validation"></a>

# Validation

<a id="tbl-tests"></a>**Table 8.** Tests since the incident [1]

| What | When | Result |
| :--- | :--- | :--- |
| Register switched off for an hour | 12 April | 31 builds failed with the right message, none found another way |
| Upload from an environment to the public register | 12 April | Refused; alarm after 40 seconds |
| Stop for one repository, pressed by an engineer of the ordering team | 19 April | Tokens withdrawn after 20 seconds, all runs ended after 50 |
| Harmless package with an installation script | 19 April | Not installed: too new. After an exception: installed, script not run |
| Proxy switched off | 26 April | Runs in three of the 40 repositories still found a way, through an old image. Since 27 April, the network of the cloud account permits only the blocks, and the broker refuses images older than two days |
| Proxy switched off again, with the block in the cloud account | 27 April | No run found a way, in any of the 40 repositories |
| Reading a repository that the task does not name | 26 April | Refused |

The test of the proxy is the reason why the tests are repeated. **We had asked the question on paper, and three repositories answered differently.** The register, the stop, the proxy and the record are tested monthly from now on, and the whole series again in October.

# References

1. DocForge AI software engineering examples (2026). *A day would be more convenient: illustrative assumptions (cases/agent-platform-and-adoption/assumptions.yaml)*.
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 19.2: Credentials and Permissions for Coding Agents*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch19-the-developer-platform-for-agents.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 19.6: Worked Example — A Platform for Forty Repositories*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch19-the-developer-platform-for-agents.qmd

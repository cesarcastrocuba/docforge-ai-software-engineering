# Engineering AI Standards

*Eight sentences for people, and the checks that must not lose their meaning*

2027-07-23
<a id="sec-purpose"></a>

# Purpose and Scope

An engineer reads one page: eight sentences, each with a reason. This document stands behind that page. It says which standard supports each sentence, how far it has come, and what checks it.

<a id="tbl-sentences"></a>**Table 1.** The eight sentences since 23 July 2027; the last one is new [1] [2]

| Sentence on the page | Reason | Standard |
| :--- | :--- | :--- |
| A person answers for every change | An agent cannot be asked at night why it did something | BUS-04 |
| Approved tools only, access within one day | The contract makes the difference, not the model | TEC-01 |
| No customer data and no credentials in prompts | What has left us cannot be taken back | DAT-01, DAT-02 |
| Agents work in the prepared environment | An agent runs commands that it finds in files | TEC-03 |
| Agents propose and people merge | Somebody must have looked | TEC-04, TEC-06 |
| Rules of the business get tests from people | A model implements what is usual, and not what we agreed | APP-05 |
| Say so if an agent wrote a substantial part | The reviewer looks for other errors | BUS-05 |
| **Code that calculates or moves money is changed only with a person from the payment team** | **Money is calculated by people who understand money** | **APP-03** |

The eight sentences apply to all 320 engineers. The approved tool is agent A for all of them. The checkout has 38 licences of its own, and the other teams receive theirs from the platform team [2]. The checks run in the 40 repositories of the checkout, and other teams take them over by the end of the year. Until then there is a gap: a team outside the checkout that copies a calculation into its own repository meets no check. The enterprise policy on AI stands above this document and is not repeated here.

<a id="tbl-requires"></a>**Table 2.** What the standards behind the sentences require [3] [1] [2]

| Standard | What it requires | Who checks it, and how |
| :--- | :--- | :--- |
| BUS-04 | A named person has read the change and says what could break | Reviewer; field in the template |
| BUS-05 | A line in the commit if an agent wrote a substantial part | Author; a sample each quarter |
| DAT-01 | Public and internal input: approved tool. Sensitive, such as fraud rules or unpatched weaknesses: only with the security office. Prohibited: credentials, data of customers and colleagues | Class stands in each repository |
| DAT-02 | All calls to models pass the filter | Platform team; access to models |
| TEC-01 | Internal code only in the approved tool | Platform team; others are blocked |
| TEC-03 | Agents run in the container, without credentials and without a connection to production | Platform team; network rules |
| TEC-04, TEC-06 | Each agent has an identity, an owner, an end date and no right to merge | Platform team; pipeline |
| APP-03 | Calculating with `Money` or moving money needs a review by the payment team | Payment team; pipeline |
| APP-05 | The expected values of a business rule come from a person | Checkout architect; mark on the test |

Questions go to one address, with an answer within two working days. In the first month there were 61, and in the sixth 14. After three months, 88% of the engineers said that they knew what they were allowed to do. Before, it had been 34% [1].

This document follows The TOGAF Standard, 10th Edition: Architecture Repository, Standards Information Base (The Open Group, 2022) and [TOGAF 9.1, chapter 41.4 Standards Information Base (The Open Group, 2011)](https://pubs.opengroup.org/architecture/togaf91-doc/m/chap41.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-lifecycle"></a>

# Standards Lifecycle

A standard is proposed, on trial, active, deprecated or obsolete. A trial is limited to a named pilot. A deprecated check goes on running until its replacement has shown that it finds the same cases. Only then is it removed.

<a id="tbl-standards-summary"></a>**Table 3.** Standards by domain and lifecycle stage

| Domain | Proposed | Trial | Active | Deprecated | Obsolete |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Business | 0 | 0 | 6 | 0 | 0 |
| Data | 0 | 0 | 3 | 1 | 0 |
| Application | 0 | 1 | 3 | 2 | 1 |
| Technology | 1 | 1 | 4 | 1 | 1 |

<a id="sec-catalog"></a>

# Standards Catalogue

<a id="tbl-standards-business"></a>**Table 4.** Business standards

| Category | Standard | Class | Status | Next review |
| :--- | :--- | :--- | :--- | :--- |
| Accountability | **A person answers for every change 1** | Organizational | Standard (active) | 2027-10-22 |
| Disclosure | **Line in the commit for substantial work by an agent 1** | Organizational | Standard (active) | 2027-10-22 |
| Evidence | **Figures with range, source and what must not be concluded 1** | Organizational | Standard (active) | 2027-10-22 |
| Personal data | **GDPR Regulation (EU) 2016/679** | Legal and regulatory | Standard (active) | 2027-10-22 |
| Product security | **Cyber Resilience Act, Article 14, for the loyalty app Regulation (EU) 2024/2847** | Legal and regulatory | Standard (active) | 2027-10-22 |
| Use of AI about employees | **AI Act, for systems that assess employees (duties for high risk from 2 December 2027) Regulation (EU) 2024/1689, amended by (EU) 2026/1744** | Legal and regulatory | Standard (active) | 2027-10-22 |

<a id="tbl-standards-data"></a>**Table 5.** Data standards

| Category | Standard | Class | Status | Next review |
| :--- | :--- | :--- | :--- | :--- |
| Confidentiality | **Filter in the common access to models 2** | Organizational | Standard (active) | 2027-10-22 |
| Confidentiality | **Four classes of input 1** | Organizational | Standard (active) | 2027-10-22 |
| Confidentiality | **Filter in the approved tool 1** | Organizational | Phasing out (deprecated) | 2027-09-30 |
| Licences of new files | **SPDX licence identifiers ISO/IEC 5962:2021** | Industry | Standard (active) | 2027-10-22 |

<a id="tbl-standards-application"></a>**Table 6.** Application standards

| Category | Standard | Class | Status | Next review |
| :--- | :--- | :--- | :--- | :--- |
| Instructions for agents | **AGENTS.md** | Industry | Standard (active) | 2027-10-22 |
| Instructions for agents | **Eleven own instruction files** | Organizational | Retired (obsolete) | — |
| Money | **Code that calculates with the type Money or moves money needs the payment team 2** | Organizational | Standard (active) | 2027-10-22 |
| Money | **Check on the folder payment/ 1** | Organizational | Phasing out (deprecated) | 2027-09-30 |
| Size of changes | **At most 400 changed lines for each pull request 1** | Organizational | Provisional (trial) | 2027-10-22 |
| Tests | **Tests of business rules by people, marked on the test 2** | Organizational | Standard (active) | 2027-10-22 |
| Tests | **Marked test folders 1** | Organizational | Phasing out (deprecated) | 2027-09-30 |

<a id="tbl-standards-technology"></a>**Table 7.** Technology standards

| Category | Standard | Class | Status | Next review |
| :--- | :--- | :--- | :--- | :--- |
| Environment | **Prepared container without access to production, network included 2** | Organizational | Standard (active) | 2027-10-22 |
| Rights | **Identities of agents have no right to merge 2** | Organizational | Standard (active) | 2027-10-22 |
| Rights | **Own identity, owner and end date for each automatic contributor 2** | Organizational | Standard (active) | 2027-10-22 |
| Rights | **Protected branches, by name 1** | Organizational | Phasing out (deprecated) | 2027-09-30 |
| Tools | **Common coding agent, agent A Contract to December 2027** | Organizational | Standard (active) | 2027-09-30 |
| Tools | **Three other tools** | Organizational | Retired (obsolete) | — |
| Tools for agents | **Model Context Protocol 2026-07-28** | Industry | Provisional (trial) | 2027-10-22 |
| Ways of working | **Several agents on one task** | Organizational | Proposed | — |

<a id="sec-blind"></a>

# What Would Make a Check Blind

**What happened.** The old sentence said: "Payment code is written by people." The pipeline rejected each change by an agent in the folder `payment/`. The auditors praised the rule.

<a id="fig-rule"></a>

![Four steps. In November 2026 the rule protects the folder payment. In April 2027 a person moves the calculation of partial refunds to the shared library, with the approval of the payment team. On 14 June an agent extends the library and the check is silent. On 25 June the fault is repaired; for eleven days, one in 40 partial refunds had been wrong by up to four cents.](draft_files/diagram-1.svg)

Figure 1. Steps diagram: How a rule stayed behind

The agent worked for the storefront team, a neighbour that wanted a second currency. It had set a default for the number of decimal places. Two people reviewed the change, and neither was from the payment team. Nobody broke a rule. The daily comparison with the bank found the difference, and the payment team then searched for two days in its own folder [1].

**We had translated an intention into a place, because places are easy to check.** We therefore asked the same question about the six checks that follow an intention: what would have to be renamed for it to become blind?

<a id="tbl-blind"></a>**Table 8.** Six checks and what they rest on [1] [2]

| Intention | Check until June | Blind if | Check from now on | Blind if |
| :--- | :--- | :--- | :--- | :--- |
| Money is calculated by people who understand money | Folder `payment/` | Code moves | Use of the type `Money` in a calculation, in any folder | Amounts are plain numbers; money is moved without a calculation |
| Business rules are tested by people | Marked test folders | A test is written elsewhere | Mark on the test itself; author is a person | A person commits what an agent wrote |
| Agents do not merge | Protected branches, by name | A branch has another name | Every identity of an agent has no right to merge, on any branch | An agent uses the identity of a person |
| Customer data stay here | Filter in the approved tool | Another way to the model | Filter in the common access to models | A tool with an account of its own |
| Agents cannot reach production | Container without credentials | Credentials arrive in a file | The same, and the network permits no connection | A system in between has access |
| Every automatic contributor is known | Identity with an owner | A person lends their own | The same, plus a question to the author of commits at night | The script runs by day |

The last line has its own story. Before the identities existed, an engineer's script had let an agent merge 214 changes in 17 repositories, under the engineer's name and mostly at two in the morning. The branches were protected even then. The engineer, however, was one of the few with a right to pass the rule for updates of libraries, and the script had inherited it. That right was removed in October [2]. We had asked people which tools they used when they wrote code. The script did not write code when they did [4]. The background agent of the platform team, in contrast, has had an identity of its own since March 2026, and every one of its changes could be found at once.

**The question about commits at night** needed the agreement of the works council, which came on 14 July. It goes to the author alone: "Was this you, or a program?" No manager sees it, the answer is deleted after 30 days unless a program was found, and it may not be used to judge anybody [2].

**Agents had no right to merge before July either.** The identity of the background agent has lacked the right since its first day. In October 2026, when the script was found, the rule was extended to every agent, through protected branches. Now every identity of an agent lacks it.

**The new checks have limits too.** The type `Money` finds only what uses it. Amounts that are calculated as plain numbers remain invisible. A search on 12 July found 23 such places in six repositories. They are being converted, and until then they stand on a list that the check reads [2].

**How we test a check.** Once a quarter, somebody tries to get past it without bad intentions: rename a folder, move a function, add a branch, use a second tool. The result is written down. On 15 and 16 July, the four new checks were tried with 20 such changes. They stopped 18. One of the two others used an amount as a plain number. The other captured a payment a second time from outside `payment/`: it moved money and calculated nothing. The first is an exemption and the second a known gap ([Exemptions](#sec-exemptions)), each with an owner and a date. The block on the network and the question about commits at night were not part of this test. They come first in October [2].

<a id="sec-transitions"></a>

# Phase-Out and Replacement

<a id="tbl-standards-transitions"></a>**Table 9.** Standards being phased out or retired

| Standard | Status | Replaced by | Rationale |
| :--- | :--- | :--- | :--- |
| **Filter in the approved tool 1** | Phasing out (deprecated) | Filter in the common access to models 2 | Blind for every other way to the model |
| **Eleven own instruction files** | Retired (obsolete) | AGENTS.md | All different; removed by November 2026 |
| **Check on the folder payment/ 1** | Phasing out (deprecated) | Code that calculates with the type Money or moves money needs the payment team 2 | Blind when code moves, as in June 2027; ends only when APP-03 also sees calls that move money |
| **Marked test folders 1** | Phasing out (deprecated) | Tests of business rules by people, marked on the test 2 | Blind for a test in another folder |
| **Three other tools** | Retired (obsolete) | Common coding agent, agent A Contract to December 2027 | Switched off in June 2026 |
| **Protected branches, by name 1** | Phasing out (deprecated) | Identities of agents have no right to merge 2 | Blind for a branch with another name; stays as a second layer, and no longer as the standard |

The four deprecated checks go on rejecting beside the new ones. Two of them, the filter in the tool and the test folders, end on 30 September. The check on `payment/` still blocks, and a person from the payment team can now release the change. An agent may therefore propose one. **This check has a condition and no fixed end.** It stays until the new one also recognizes calls that move money without calculating, such as a second capture, and until a test has shown it. The payment team has planned that for 17 September; 30 September is the day on which we look, and not the day on which it goes. Protected branches stay as a second layer, because a missing right does not help if an agent uses the identity of a person. **Two checks at once cost some patience.** It costs less than discovering in August that the new one misses something.

<a id="sec-exemptions"></a>

# Exemptions

<a id="tbl-exemptions"></a>**Table 10.** Exemptions in force [2]

| Exemption | Scope | Why | Owner | Ends |
| :--- | :--- | :--- | :--- | :--- |
| Tests by people for the old pricing module | One repository | Nobody knows all of its rules; tests record what it does today | Pricing team | 31 December 2027 |
| Amounts as plain numbers | 23 places in six repositories | Conversion runs, two or three places a week | Payment team | 30 September 2027 |

An exemption has an end date and an owner. Without a new decision it ends on that day, and the check stops the next change.

**A known gap is something else.** Nobody has permitted it; the check cannot see it, and an end date alone would stop nothing. We have three.

<a id="tbl-gaps"></a>**Table 11.** Known gaps [2]

| Gap | Until it is closed | Owner | Until |
| :--- | :--- | :--- | :--- |
| Calls that move money without calculating, outside `payment/` | Search in every pull request | Payment team | 17 September 2027 |
| A new amount as a plain number | A question in the template; the search of 12 July is repeated each month | Payment team | Reviewed on 22 October 2027 |
| An agent uses the identity of a person | Protected branches; the question about commits at night | Platform team | Stays open; reviewed each quarter |

Until the check knows the calls that move money, a search for the three functions of the payment client runs with every pull request and asks the payment team for a review before the merge. It is crude, since a renamed function would escape it. If the payment team is late, the head of engineering decides, and the search goes on [2].

**Repairs at night.** An urgent repair needs no exemption and has its own way: a second person on call approves, the reason is written into the change, and the payment team examines it by noon of the next working day. If they do not, the lead of the payment team and the head of engineering are told. Nobody takes back a repair without an examination.

<a id="sec-governance"></a>

# Governance and Review

**Who changes the page.** Any engineer, by pull request with a reason. The eight sentences need the approval of the head of engineering. A change that concerns people, such as records of their work, needs the works council first. A new check needs the team whose intention it carries: for money, that is the payment team.

**What a proposal contains:** the intention in one sentence, the check, what would make it blind, and what it costs in minutes per change.

**Each quarter,** one hour with new cases from daily work, the test of the checks, and one question: which sentence can go? More than eight sentences would not fit on the page. A ninth has to replace one.

**Figures about people.** BUS-06 is younger than the first version. In May, a number from the appendix of an experiment travelled to the supervisory board without its explanation, and seven positions were removed from a plan [5]. Since then, no report has an appendix of numbers without an interpretation, and page one says what must not be concluded. Whoever quotes a figure asks its author first. The answer comes within 24 hours.

**After an incident,** the first question is what this document had said about the matter. In June it had said the right thing, about the wrong place.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 4.6: Worked Example — The Retailer's Engineering AI Stance*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch04-principles-and-an-engineering-ai-stance.qmd
2. DocForge AI software engineering examples (2026). *Correct and incomplete: illustrative assumptions (cases/stance-and-evidence/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 4.4: Data, Licences and Confidentiality*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch04-principles-and-an-engineering-ai-stance.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 1.6: Worked Example — Mapping AI in Five Checkout Teams*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch01-ai-software-engineering-foundations.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Software Engineering Handbook, Section 3.6: Worked Example — An Internal Experiment on Pull Requests*. https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/main/manuscript/chapters/ch03-what-the-evidence-says.qmd


# Operational AI Assurance Framework (OAAF)

## Deciding, on evidence, whether a deployed AI system should keep operating

Version 1.2, January 2027

Armend Verbovci  
ORCID: 0009-0007-7664-5234

Licensed under Creative Commons Attribution 4.0 International (CC BY 4.0)

## Abstract

Most assurance of AI systems takes place before deployment. Operators then face a recurring question with little structured support: should a deployed AI system, or one of its capabilities, keep operating in its current form? This report presents the Operational AI Assurance Framework (OAAF), an integrated, consequence-based method for deciding whether each capability of a deployed AI-enabled system remains acceptable to operate. OAAF adapts the operating regime of aviation safety management to AI systems and agents in any sector. Each capability is rated with two questions: whether a person must actively accept its output before it takes effect, with that acceptance shown to be effective, and whether an error would be irreversible before detection or would exceed a set materiality threshold. Five operational control states link findings to action. Forty requirements in seven domains scale with consequence, from nine for low-consequence systems to forty for high-consequence ones. Predefined rules turn findings into one of three outcomes per capability: Ready, Ready with Conditions or Not Ready. The method operationalises negative-space assurance, the monitoring of outputs that become action with no person reviewing them, and examines the boundaries between organisational functions where controls are often assumed. An annex sets out the operator responsibilities that remain alongside EUROCAE ED-324 / SAE ARP6983. The worked examples are synthetic, and the rules have been checked only by the author. The degree of agreement between independent assessors has not yet been established; an open Two-Assessor Challenge is provided to test it.

**Keywords:** operational AI assurance; post-deployment monitoring; AI risk management; human oversight; automation bias; safety management systems; AI agents

## Document control

| Item | Detail |
|---|---|
| Title | Operational AI Assurance Framework (OAAF) |
| Version | 1.2 (corrections and clarifications after independent review; no change to the decision rules or requirement counts) |
| Date | January 2027 |
| Author | Armend Verbovci, ORCID 0009-0007-7664-5234 |
| Feedback | github.com/armendverbovci/OAAF (issues) |
| Licence | CC BY 4.0. You may copy, adapt and use this framework, including commercially, provided you credit the author. |
| Status | Published professional method for use and comment. Not a standard, certification scheme, validated research instrument or legal guidance. |
| Changes | Changes from earlier versions are listed in Annex G. |

**Suggested citation.** Verbovci, A. (2026). *Operational AI Assurance Framework (OAAF), Version 1.2.* Zenodo. https://doi.org/10.5281/zenodo.24352951 (this DOI covers all versions and resolves to the latest).

**Statement of independence.** This framework was developed by the author in a personal capacity, in his own time, from public standards, published literature and general professional knowledge. It does not use, describe or represent the material, systems, data or views of any employer, client or regulator. All worked examples are synthetic.

**How this framework was developed.** The author developed OAAF with the help of AI assistants (large language models), used for drafting, restructuring and challenging the text. The concepts, the decision rules and every final wording choice are the author's, and he reviewed all of the content. Every reference was checked against its primary source (the publisher, the Official Journal, the standards body or the DOI registry) before publication. This is stated so that readers can weigh the work accordingly.

**Disclaimer.** OAAF is offered as a practical method. Applying it does not establish compliance with any law or standard, and it does not replace sector regulation, legal advice or a competent safety assessment. Users remain responsible for their own decisions.

**Feedback.** Comments, corrections and results from real use are welcome through the issues page of the GitHub repository. Later versions will be published under the same record.

## Contents

1. Executive summary
2. Introduction
3. Principles
4. Scoping the system
5. Operational control states
6. Requirements
7. Assessment and decision rules
8. Using OAAF in practice
9. Limitations and open issues

- Annex A. Templates
- Annex B. Worked examples
- Annex C. Reproducibility check
- Annex D. Mapping to ISO/IEC 42001, NIST AI RMF and the EU AI Act
- Annex E. Origins: what was borrowed from aviation safety management
- Annex F. Glossary
- Annex G. Development history
- Annex H. Relationship to EUROCAE ED-324 / SAE ARP6983 and the EASA AI framework
- References
- About the author

## 1. Executive summary

OAAF answers one question for a deployed AI system: **should this system keep running, in this form, right now?** It rests on three ideas:

1. **Decide per capability, not per model.** Rate each thing the system can cause to happen (approve a payment, send a reply, reorder a queue) with two questions: must a human positively accept the output before it takes effect, and would a wrong output cause harm that is irreversible before detection or above a set materiality threshold? A human approval counts only if there is evidence that it catches errors. A system can then be restricted where it is dangerous and left running where it is not.
2. **Watch the path nobody looks at.** Human review tends to follow what the AI flags. OAAF requires monitoring of what the system approved, skipped or deprioritised with no human involved. This is called negative-space assurance.
3. **Authority to stop is not the same as the means to stop.** A named owner who cannot actually restrict or stop a capability within a set response time, at any hour it operates, is a control deficiency, not a control. And a stop is not instant: work already queued has to be dealt with.

**What OAAF adds to existing frameworks.** ISO/IEC 42001 and the NIST AI RMF set up the management system and the outcomes. An operating runbook covers availability and incidents. Neither normally gives a fixed rule for when one capability of one live system must be restricted or stopped, who decides, and what evidence is needed to restart it. OAAF provides that rule, derived from aviation safety management. Its predefined assessment and decision rules are intended to improve consistency between assessors; the degree of agreement between independent assessors has not yet been established through empirical testing (9.1, Annex C.2). In aviation, EUROCAE ED-324 / SAE ARP6983 addresses how a machine learning component is developed and assured; OAAF addresses how the system around it is operated once it is in service, including the responsibilities the standard leaves to the operator: human factors in service, control of retrained models and the plan for stopping (Annex H).

Most AI assurance effort today goes into the period before a system is switched on: evaluations, benchmarks, red-teaming, impact assessments and policy sign-off. Far less goes into the question an operator actually faces every day once the system is live: **should this system keep running, in this form, right now?** NIST's report on monitoring deployed AI systems (NIST AI 800-4, March 2026) put it plainly: monitoring best practice, validated methods and even common terminology are still nascent.

Safety-critical industries solved a version of this problem decades ago. Aviation does not certify an aircraft or an air traffic system and then walk away. It runs a continuous operating regime: named people with real authority, defined degraded modes, occurrence reporting, investigation, controlled change and a formal return to service after something goes wrong.

OAAF adapts that operating regime to AI-enabled systems in any sector. It is deliberately small:

- **One scoping step.** Define the system as it is actually operated, list what it can *do*, and rate each capability with a two-question test. This sets how much of the framework applies.
- **Five operational control states**, from Normal to Unacceptable, covering both the model and the service around it.
- **40 requirements** in seven domains. A low-consequence system needs only 9 of them. A high-consequence system needs all 40.
- **Fixed decision rules.** Findings are rated Routine, Significant or Critical by rule, not by assessor judgement, and lead to one of three outcomes per capability: Ready, Ready with Conditions, or Not Ready. There is no percentage score, because one missing stop mechanism should never be averaged away by thirty satisfied requirements elsewhere.

Two further ideas run through the framework:

- **Negative-space assurance.** The riskiest path in many AI systems is the one where nobody looks: the transaction auto-approved, the case not escalated, the job quietly deprioritised. OAAF requires that path to be monitored.
- **Boundary assurance.** In worked examples, real gaps sat between functions rather than inside them: model risk and IT operations, change management and vendor management, training and incentive design, internal change control and an external model provider. OAAF asks questions that cross those seams.

OAAF does not replace ISO/IEC 42001, the NIST AI Risk Management Framework or the EU AI Act. It sits underneath them, turning their requirements into an operating regime for one deployed system. Annex D maps the connections.

## 2. Introduction

### 2.1 Purpose

OAAF gives an organisation a repeatable way to decide whether a specific AI-enabled system, in its actual operating context, is acceptable to operate, needs restricting, or should be stopped, and to keep making that decision as the system, its data and its suppliers change.

### 2.2 The problem it addresses

Pre-deployment evaluation is necessary but it is not enough, for four reasons that come up again and again in practice:

1. **The model is not the system.** Harm usually arises from the combination of model, prompts, data, tools, integrations, people and process, not from the model alone.
2. **Systems change after approval.** Prompts are edited, knowledge sources are updated, and third-party model providers change behaviour, sometimes without notice.
3. **Oversight concentrates where it is visible.** Human review tends to focus on what the AI flags. What it silently approves or ignores often gets no review at all.
4. **Nobody has defined what "degraded" means.** Many organisations can switch a system off, but few have agreed in advance when they would, who decides, and what happens next.

Regulation is moving in the same direction. The EU AI Act requires providers of high-risk systems to run post-market monitoring (Article 72) and report serious incidents (Article 73), requires those systems to be designed for effective human oversight (Article 14), and requires deployers to monitor their operation (Article 26). Following the Digital Omnibus on AI, Regulation (EU) 2026/1744, which entered into force on 27 July 2026, high-risk obligations for Annex III systems apply from 2 December 2027 and for Annex I systems from 2 August 2028. The Commission is due to publish guidance, including a template for the post-market monitoring plan, by 2 September 2027. Organisations therefore have a window to build a sound operating regime rather than retrofit one.

### 2.3 What OAAF is, and what it is not

| OAAF is | OAAF is not |
|---|---|
| A method for running and assessing one deployed AI-enabled system | An organisation-wide AI management system (that is ISO/IEC 42001) |
| Usable by a governance, risk, safety or operations lead without an AI engineering background | A model evaluation or testing method |
| Sector-neutral, from customer service to critical infrastructure | A certification scheme or a claim of legal compliance |
| Proportionate: depth scales with consequence | A maturity model or a scoring system |

### 2.4 Who it is for

- Owners and operators of deployed AI systems, including AI agents, who need to know whether they are in control.
- Heads of AI governance, risk, compliance or internal audit who need an operational test beneath their policy framework.
- Independent assessors who need a method with predefined rules that two people can apply to the same evidence.
- Regulators and sector bodies looking for a practical example of in-service AI assurance.

### 2.5 Origin

OAAF adapts the logic of the Safety Management System used in aviation (ICAO Annex 19 and ICAO Doc 9859): accountable managers, hazard identification, defined operating limits, occurrence reporting, investigation, management of change and return to service. It borrows the logic, not the vocabulary. No aviation knowledge is needed to use it. Annex E sets out exactly what was borrowed and how it was translated.

### 2.6 Relationship to other work

OAAF builds on and complements existing frameworks rather than competing with them.

- **ISO/IEC 42001** sets the management system for AI at organisation level. **ISO/IEC 23894** covers AI risk management and **ISO/IEC 42005** covers AI system impact assessment across the lifecycle. **ISO/IEC TS 8200** addresses controllability of automated AI systems. OAAF assumes these may exist and provides the system-level operating regime beneath them.
- The **NIST AI Risk Management Framework** (Govern, Map, Measure, Manage) defines outcomes and can be applied to individual systems. OAAF offers one concrete way to carry out Measure and Manage once a system is in service. **NIST AI 800-4** (2026) describes why monitoring deployed AI is hard; OAAF proposes a practical structure for doing it.
- **EN 18286:2026** (Artificial intelligence. Quality management system) is the first harmonised standard under the EU AI Act, adopted by the European Commission in October 2026. Its reference was published by Commission Implementing Decision (EU) 2026/2274, and it covers the quality management system that providers must have under Article 17, including post-market monitoring processes. ISO/IEC 42001 on its own does not give a presumption of conformity. **ISO/IEC 27090:2026** gives guidance on security threats specific to AI systems, such as data poisoning and model theft. OAAF treats both as sources of evidence under the Boundary Rule (7.2).
- In aviation, **EUROCAE ED-324 / SAE ARP6983**, still a draft at the date of this version, sets out development assurance for systems that implement machine learning, in the airborne and air traffic management domains. EASA's Concept Paper on Artificial Intelligence (Issue 02, 2024; Proposed Issue 03, June 2026) and its first rulemaking proposal on AI, NPA 2025-07 under RMT.0742, set out the regulatory expectations in Europe. These address how an AI component is developed and assured before it enters service. The first issue of ED-324 is limited to non-adaptive models trained by supervised learning and leaves human factors and information security to companion reports. OAAF addresses how the system around the component is operated afterwards, including those matters in service. Annex H sets out the relationship and the scope boundary.

Several 2026 publications cover ground adjacent to OAAF and are worth reading alongside it:

- **Operational AI Deployment Assurance (OADA)** (Alsayed, 2026) proposes a governance layer between evaluation and deployment, with deployment readiness classifications, escalation states and assurance scores, demonstrated on fairness in facial recognition.
- **AI-GRACE** (Cuneo, Chun and Khanna, 2026) operationalises agentic AI use cases from objectives and obligations to architecture, including an Agent Operating Envelope and Risk-Aligned Independence Levels.
- **CAGE-1** (Sure, 2026) evaluates enterprise AI agents across twelve control dimensions, with a focus on proving that an action was controlled before it became binding.
- **The Decision Evidence Maturity Model** (Solozobov, 2026) tests whether the evidence an agent system keeps can actually answer a specific question about a specific decision.
- **AI as an Aviation Safety Decision Maker** (Clark, 2026) argues that aviation safety management systems must evolve to treat AI as both a hazard source and a safety control.

Earlier academic work frames the problem OAAF addresses. Safety assurance cases for machine learning, such as AMLAS (Hawkins et al., 2021), build a structured argument that an ML component is acceptably safe before it is used; dynamic safety cases (Denney, Pai and Habli, 2015) argue that such cases must be kept current through monitoring during operation. OAAF takes the through-life view of the second and applies it at the level of an operator's live capabilities rather than a safety argument for a component. Human and automation research explains why its human-oversight requirements are needed: automation leaves people with the hardest tasks while eroding their skill (Bainbridge, 1983), people misuse, disuse and abuse automation in predictable ways (Parasuraman and Riley, 1997), and reliance should match the automation's actual reliability (Lee and See, 2004). P7-02, P7-06 and P7-07 turn those findings into requirements an assessor can test.

OAAF's contribution is not any single concept. Operating envelopes, escalation states, evidence requirements, monitoring of unreviewed decisions and through-life assurance all appear in the work above. Its contribution is an integrated, consequence-based method for deciding, per capability, whether a deployed AI-enabled system remains acceptable to operate: an in-service operating regime that runs for the life of the system, including occurrence learning, change from external providers and return to service; a specific operationalisation of negative-space monitoring and of the seams between organisational functions; sector neutrality; and predefined decision rules intended to make assessors' conclusions consistent, which remain to be tested independently.

## 3. Principles

1. **System of operation.** Assurance applies to the AI-enabled system as deployed and operated: the model, data, software, tools, interfaces, people, processes and environment. Assurance of the model alone does not establish that operation is acceptable.
2. **Context dependency.** Operational risk depends on context, not capability. The same model can be harmless answering staff questions and consequential approving payments.
3. **Proportionality.** Rigour scales with consequence. Applying the same depth to every system is a design fault, not thoroughness.
4. **Continuous, not one-off.** Assurance is maintained for the life of the system through a mix of continuous, periodic and event-triggered activity. It does not mean watching every parameter every second.
5. **Assurance is not performance.** Good performance figures are not the same as evidence that you would notice if performance degraded.
6. **Acceptable, not absolute.** The objective is acceptable operation within a defined context and risk tolerance, not a claim that a system is "safe".
7. **Independence in proportion to risk.** Higher-consequence systems warrant review by someone other than the team that built or runs them.
8. **Accountability requires authority.** A named owner who cannot actually restrict or stop the system is a control deficiency, not a control.
9. **Negative-space assurance.** Assurance must cover what the system does not flag, escalate or surface. The path where AI output becomes action with no human looking is usually the least examined and the most consequential.

## 4. Scoping the system

Scoping decides how much of OAAF applies. It takes four steps and is recorded on a single System Card (Annex A, Template A1).

### 4.1 Define the system of operation

Record, in plain language:

- purpose and intended outcome;
- users, operators and people affected by the output;
- AI components (models, providers, versions) and non-AI components;
- data and knowledge sources, tools and integrations, and the permissions the system holds in other systems;
- the human oversight arrangement;
- assumptions and known limitations;
- a **materiality threshold**: the level of financial, operational or other consequence above which the organisation treats an error as material. Where no threshold is set, any consequence that moves money, commits the organisation to a third party or communicates externally on its behalf is treated as material.

### 4.2 List the capabilities

A **capability** is something the system can cause to happen: approve a transaction, send a reply, reorder a queue, raise an order, recommend a diagnosis, flag a case for review. Assess capabilities, not models. One model often supports several capabilities with very different consequences.

For AI agents, treat each class of tool action as a capability.

### 4.3 Rate each capability: the two-question test

**Question 1. Human acceptance.** Must a human actively accept this specific output before it takes effect?

- Only a positive act counts: an approval, a release, a click to send. A human being *able* to see the output, sampling a proportion of outputs, or being able to intervene afterwards does **not** count.
- **The act must be effective.** Where Question 2 is Yes, a positive act counts only if there is evidence that the people accepting the output actually catch errors (P7-06). Where that evidence is Not Demonstrated, answer Question 1 as No for that capability. An approval given to almost every output, in a few seconds, with no record of rejection or challenge, is a formality, not acceptance. A low rejection rate on its own proves nothing either way, since a good model may need few corrections; a test with seeded errors or a blind re-check is what shows whether errors would be caught.

**Question 2. Consequence.** If the output is wrong, would the resulting harm either:

- (a) be **irreversible before it would normally be detected**, or
- (b) exceed the **materiality threshold**?

Reversible means the organisation can fully restore the previous state itself, without a third party's cooperation, before harm materialises. Judge the reversibility of the *consequence*, not of the action. Reordering a work queue can be undone in seconds; the two-hour delay it caused cannot.

| | Q2: Yes | Q2: No |
|---|---|---|
| **Q1: No** (no positive human acceptance) | **High** | Medium |
| **Q1: Yes** (positive human acceptance) | Medium | Low |

Where Question 1 changes to No under the effectiveness rule during an assessment, the capability's criticality and the system's Consequence Tier are set again before findings are rated.

Capability Criticality is a three-value attribute used in exactly two places: setting the minimum Consequence Tier (4.4) and rating findings (7.3). **It is not a second tier system and should not be extended into one.**

### 4.4 Set the Consequence Tier

The Consequence Tier sets which requirements apply. It is a scoping device, not a maturity rating: a Tier 1 system is not an immature system.

| Factor | Tier 1 | Tier 2 | Tier 3 |
|---|---|---|---|
| Worst credible harm | Minor financial or reputational | Operational disruption, material financial loss, harm to individuals that is recoverable | Severe or irreversible harm to people, critical services or the organisation |
| Reversibility | Easily reversed | Reversible with effort | Difficult or impossible to reverse |
| Autonomy | Easily overridden | Meaningful autonomy with a human in the loop | Limited or no practical override window |

The highest applicable factor governs. **A system with any High capability is at least Tier 2.**

A Tier 1 system can still contain Medium capabilities. One case is a capability where a person accepts each output (Question 1 Yes) and an error would cross the organisation's materiality threshold (Question 2 Yes), but the worst credible harm, given that acceptance, remains minor and easily reversed. This is why P7-06 applies from Tier 1: the tier rests on that acceptance, so the acceptance must be shown to work. If P7-06 is not met, Question 1 becomes No, the capability becomes High and the system moves to Tier 2.

### 4.5 Note the regulatory overlay

Legal or sector classification (for example EU AI Act high-risk status, financial, medical or aviation regulation) is recorded separately. It adds obligations regardless of tier but does not itself set the tier. A system can be Tier 2 by consequence and carry heavy regulatory obligations, or the reverse.

### 4.6 Draw the decision paths

For every Medium or High capability, draw its **Operational Decision Path**:

> Input → AI processing → AI decision → human acceptance *or no human acceptance* → system action → external consequence

The "no human acceptance" branch must always be drawn, even if the answer is "this never happens". Drawing it is what exposes negative space.

### 4.7 What applies

| Consequence Tier | Requirements that apply |
|---|---|
| Tier 1 | 9 |
| Tier 2 | 29 |
| Tier 3 | 40 |

### 4.8 How the tiers and numbers were set

**Tier tags.** Each requirement is tagged with the lowest tier at which its absence would leave the organisation unable to detect, decide on or stop harm of that tier's severity. Tier 1 keeps only what any operated system needs: an owner, known failure modes, written stop conditions, a named reviewer, a reporting channel, a configuration record, the people who act on the output, and evidence that any human acceptance relied on for a consequential output is real. Tier 2 adds what is needed once a system acts without positive human acceptance or can cause material harm: stop authority with a working mechanism, a plan for work in progress when a capability is stopped, defined states and triggers, negative-space monitoring, control of external model change, regression testing of each new model version, and people able to take over when the AI is withdrawn. Tier 3 adds formal authority tables, deeper indicators, return to service and structured learning from occurrences.

**Requirement counts.** The figures 9, 29 and 40 are the result of applying that test, not targets. If use shows a requirement sits at the wrong tier, it will be moved and the counts will change.

**Review period of 12 months.** Twelve months matches the annual cycle on which most management system audits and safety reviews already run, so an OAAF review can sit alongside them. The period is shortened automatically by any material change (7.1), because change, not the calendar, is the main source of new risk.

**What remains judgement.** These tags were set by the author's judgement during development. Stating the test makes that judgement visible so that users can challenge it.

## 5. Operational control states

Control states describe **what controls must be in place**, not how well the model is scoring. A system can post excellent metrics while in a poor operational state, and the reverse.

| State | Meaning | Typical controls | Typical decision authority |
|---|---|---|---|
| S0 Normal | Operating within validated conditions | Standard monitoring | Operating team |
| S1 Degraded | Operating conditions or assurance margin have deteriorated, but remain within tolerance | Enhanced monitoring, increased sampling | Operating team, owner informed |
| S2 Restricted | Operation permitted only with added controls | Human acceptance inserted on affected capabilities, reduced limits | Accountable owner |
| S3 Contained | Capability constrained, isolated or switched to fallback | Fallback process, controlled recovery | Accountable owner, management informed |
| S4 Unacceptable | Continued operation exceeds accepted risk | Stop the affected capability, applying the stop plan (P3-07) | Accountable owner or anyone with stop authority |

States must be defined for both:

- **model condition**: quality, drift, unexpected behaviour; and
- **service condition**: availability, latency, stale or missing data, monitoring outages, dependency failure. For each capability, record what happens when the AI is unavailable: does the process fail safe or fail open?

States apply per capability. One capability can be Restricted while others run normally.

Leaving S3 or S4 requires the restart authority and conditions in the stop plan (P3-07) and, at Tier 3, the full return-to-service process (P5-04).

## 6. Requirements

There are 40 requirements in seven domains. Each is tagged with the tier from which it applies; it then applies at every higher tier. Requirements marked **◆**, and Yes in the Control-critical column, are **control-critical**: they are the requirements an organisation needs in order to detect a problem and stop it. They carry more weight in the decision rules (Section 7.3).

Each requirement is written to pass one test: *what specific evidence would make an assessor say yes rather than no?* The typical evidence column gives examples, not an exhaustive list.

### P1 Accountability and authority

| ID | Requirement | Tier | Control-critical | Typical evidence |
|-----------|-----------------------------------------|-------|-------------|----------------------------|
| P1-01 ◆ | A named individual is designated as accountable owner of the deployed system. | 1 | Yes | Appointment record, System Card |
| P1-02 | Technical, risk and business responsibilities for the system are documented and assigned to named roles. | 2 | No | Responsibility matrix |
| P1-03 | An escalation path from the accountable owner to senior management is documented. | 2 | No | Procedure, organisation chart |
| P1-04 | An accountability statement sets out the responsibilities of suppliers, model providers and deployers. | 3 | No | Signed statement, contract clauses (Annex A5 where a supplier provides the model) |
| P1-05 ◆ | (a) The accountable owner holds documented authority to *initiate* restriction or stopping of any capability; (b) a mechanism exists to *execute* it within a response time set for each capability, it has been exercised within the review period, and the date of the last exercise is recorded; and (c) a person holding that authority, with the access needed to use the mechanism, can be reached at all times the capability operates, including outside working hours. | 2 | Yes | Delegation of authority, runbook, dated exercise record, on-call or out-of-hours rota |

### P2 Context, hazards and risk

| ID | Requirement | Tier | Control-critical | Typical evidence |
|-----------|-----------------------------------------|-------|-------------|----------------------------|
| P2-01 | Foreseeable misuse and credible failure modes relevant to the operating context are documented. | 1 | No | Hazard list on the System Card |
| P2-02 | Structured hazard identification covers model, data, integration, infrastructure, human-factors and external-dependency failure modes, including hazards whose controls are owned by other functions (see the Boundary Rule, 7.2). | 2 | No | Hazard log with owner and interface recorded for each hazard |
| P2-03 | Risk is assessed using a documented method covering at least severity and likelihood, and where relevant detectability and control effectiveness. | 2 | No | Risk register, method statement |
| P2-04 | The risk record is reviewed at a defined interval of no more than 12 months, and after every material change and every occurrence classed as Deviation or above. | 3 | No | Review records |

### P3 Operational boundaries

| ID | Requirement | Tier | Control-critical | Typical evidence |
|-----------|-----------------------------------------|-------|-------------|----------------------------|
| P3-01 ◆ | Conditions requiring restriction, containment or cessation of operation are documented and provided to the accountable owner. | 1 | Yes | Operating limits on the System Card |
| P3-02 ◆ | Operational control states are defined for this system, covering both model condition and service condition, including fail-safe or fail-open behaviour when the AI is unavailable. | 2 | Yes | State definitions |
| P3-03 ◆ | Measurable trigger conditions are defined for each transition between states. | 2 | Yes | Trigger table, alert configuration |
| P3-04 ◆ | Decision authority is defined for each transition between states. | 3 | Yes | Authority table |
| P3-05 | State transitions and their rationale are logged. | 3 | No | State log |
| P3-06 ◆ | The system's technical permissions in other systems are limited to the capabilities declared in the System Definition. Any further permission is removed, or declared and assessed. | 2 | Yes | Permission inventory compared with capability list |
| P3-07 ◆ | For each Medium or High capability, a stop plan sets out: (a) what happens to actions already queued or in progress when the capability is stopped (cancel, complete or hold); (b) how actions whose outcome is unknown, such as a timed-out transaction, are identified and settled; and (c) who may restart the capability and on what evidence, which as a minimum is an understood cause and either a fix or a time-limited risk acceptance under 7.4. The plan has been exercised with work in the queue within the review period. | 2 | Yes | Stop plan, exercise record showing the queue before and after the stop, reconciliation record |

### P4 Continuous assurance

| ID | Requirement | Tier | Control-critical | Typical evidence |
|-----------|-----------------------------------------|-------|-------------|----------------------------|
| P4-01 ◆ | Operational performance is monitored and reviewed by a named person at a defined interval. | 1 | Yes | Dashboard, review record |
| P4-02 | Safety-relevant indicators are distinguished from general performance indicators. | 2 | No | Indicator list with classification |
| P4-03 ◆ | Targets and trigger levels are defined for safety-relevant indicators and linked to the state triggers in P3-03. | 2 | Yes | Indicator specification |
| P4-04 | Assurance coverage is reported using hazard-signal mapping: for each hazard in the risk record, whether an operational signal exists that would detect it before harm (full, partial or none), reported as three counts. *Interim method; see 9.2.* | 3 | No | Hazard-signal map |
| P4-05 | Both leading indicators (conditions that precede harm) and lagging indicators (harm and near misses that occurred) are tracked at a defined interval. | 3 | No | Indicator reports |
| P4-06 ◆ | For each High capability, monitoring covers the path where output became action with no human acceptance, using sampling, outcome tracking or independent checks. | 2 | Yes | Negative-space monitoring records |

### P5 Occurrence and learning

| ID | Requirement | Tier | Control-critical | Typical evidence |
|-----------|-----------------------------------------|-------|-------------|----------------------------|
| P5-01 | A channel exists for reporting problems with system output, including unexpected behaviour that has caused no harm, and users and affected staff know how to use it. | 1 | No | Channel, reports received, including reports classed as Observation |
| P5-02 | Occurrences are classified using a taxonomy that distinguishes at least deviation, near miss and incident (see Annex F). | 2 | No | Occurrence log |
| P5-03 | Occurrences classed as Deviation or above are investigated for cause, and corrective action is recorded. | 2 | No | Investigation reports, action log |
| P5-04 | A return-to-service process is defined and evidenced for any capability leaving S3 or S4. | 3 | No | Return-to-service records |
| P5-05 | Lessons from occurrences are fed into the risk record (P2) and the change process (P6). | 3 | No | Traceable updates |

### P6 Change assurance

| ID | Requirement | Tier | Control-critical | Typical evidence |
|-----------|-----------------------------------------|-------|-------------|----------------------------|
| P6-01 | A configuration baseline is maintained that is sufficient to reconstruct the system that produced any given output: model and version, prompts and instructions, tools and the permissions they used, data and knowledge sources, persistent memory or context stores, and thresholds. | 1 | No | Configuration records, version history |
| P6-02 | The operational significance of each change is assessed and recorded before release, judged by its potential effect on behaviour, boundaries, controls or risk, not by its technical size. | 1 | No | Change records |
| P6-03 | Changes are classified by impact level (administrative, configuration, behavioural, functional, boundary, safety control), with evidence requirements that increase with impact. | 2 | No | Change procedure, classified changes |
| P6-04 | Changes classed as behavioural or higher are re-assessed against the risk record and operational boundaries before release. | 3 | No | Re-assessment records |
| P6-05 | External dependencies that can materially change system behaviour, including model providers and third-party data, are subject to change detection, version pinning, supplier notification, or evidenced compensating monitoring, in proportion to their significance. | 2 | No | Supplier terms (Annex A5), version pinning, drift monitoring |
| P6-06 | For each machine learning model, a reference test set and acceptance criteria are kept under configuration control, covering the defined operating conditions and the failure modes in the hazard log. Every new model version, whether from retraining, fine-tuning, replacement or a supplier update, is tested against them and compared with the version in service before release, and the result is recorded with the change. Where a supplier's change cannot be tested before release, it is tested as soon as it is detected (P6-05), and the affected capabilities are held at S1 or above until the result is known. | 2 | No | Reference test set record, regression results comparing old and new versions, change record |

### P7 Human and AI operation

| ID | Requirement | Tier | Control-critical | Typical evidence |
|-----------|-----------------------------------------|-------|-------------|----------------------------|
| P7-01 | Every human role that receives, accepts or acts on system output is identified. | 1 | No | Role list |
| P7-02 | Risks of over-reliance and under-reliance, including whether users' trust matches the system's actual reliability, are assessed for each such role, with people who hold that role taking part. | 2 | No | Human factors assessment (outline in Annex A6), list of participants |
| P7-03 | Escalation authority and criteria are documented for each such role. | 2 | No | Procedure |
| P7-04 | Competency requirements are defined and current for everyone holding intervention authority. | 3 | No | Training and competency records |
| P7-05 | Degradation of oversight effectiveness is assessed, including workload, alert saturation, complacency and incentives that discourage challenge. | 3 | No | Assessment, workload data |
| P7-06 | For each capability where Question 1 is Yes and Question 2 is Yes (4.3), there is evidence within the review period that human acceptance is effective: at Tier 1, the rate at which outputs are rejected or changed, reviewed alongside a re-check of a sample of accepted outputs; at Tier 2 and above, a periodic test, such as seeded errors or a blind re-check, with the detection rate recorded against a level set by the organisation. The organisation defines and justifies its acceptance criteria before the assessment. Seeded-error tests run only in shadow mode, in simulation or as offline re-checks, so that no test error can reach a live outcome. | 1 | No | Rejection and change rates, review time data, seeded-error or re-check results |
| P7-07 | Where people are expected to carry out a task themselves when a capability is restricted, stopped or unavailable: (a) the handover is defined, covering who is told, what information they receive about work in progress, and how quickly they must take over; and (b) the people concerned have shown, within the review period, that they can carry out the task without the AI at the expected workload, through practice, exercises or simulation. | 2 | No | Handover procedure, reversion exercise or simulator records, skill retention or currency records |

**Cross-cutting concerns.** Cybersecurity (including prompt injection and manipulation), data integrity, privacy and resilience are not separate domains. They appear as hazards in P2, as service conditions in P3 and as dependencies in P6. AI-specific threats such as prompt injection, data poisoning and adversarial input belong in the hazard log; ISO/IEC 27090 is a useful source. Organisations with existing security and privacy controls should record them as evidenced controls under the Boundary Rule (7.2), not duplicate them.

## 7. Assessment and decision rules

This section turns individual findings into a decision. Without it, a conclusion is an informed impression of a compliance table, and two competent assessors can reach opposite conclusions from the same evidence. Annex C shows that this happened in testing, and that these rules corrected it.

### 7.1 Assessment values

| Value | Meaning |
|---|---|
| Compliant | The control is defined, in use, and there is a record showing it operating within the review period. At Tier 1, defined and in use is sufficient. |
| Partially Compliant | The control is defined but is incomplete, inconsistently applied, or has no record of operation. |
| Not Demonstrated | The available evidence is insufficient to establish that the control is defined and in use. This does not mean the control does not exist. |
| Not Applicable | The requirement is above the system's Consequence Tier. |

The **review period** is 12 months, or the time since the last material change, whichever is shorter.

### 7.2 Evidence rules

**Rule 1. Evidenced, not assumed.** A control owned by another function counts only if it is evidenced against *this* system: a named owner, a record the assessor has seen, and a demonstrated link to this system's decision path. "IT will have a disaster recovery plan" and "vendor management covers that supplier" are assumptions. An assumed control is Not Demonstrated. It may be recorded as a candidate compensating control pending evidence.

**Rule 2. Absence of harm is not evidence.** A clean incident record does not downgrade an unassessed risk, and it is not evidence of control effectiveness where the monitoring that would have detected the harm is absent or its coverage is unknown (P4-04, P4-06).

**Rule 3. The Boundary Rule.** A hazard that can affect a capability's decision path must be recorded in the system's hazard identification even when its control is owned by another function. The record names the owning function and the interface. Recording a hazard is not a claim to own its control, but a hazard owned elsewhere and recorded nowhere is invisible.

### 7.3 Finding criticality

Every Partially Compliant or Not Demonstrated result becomes a finding. Its criticality is derived, not judged:

| | Affects a High capability | Affects a Medium capability | Affects only Low capabilities |
|---|---|---|---|
| **Control-critical requirement ◆** | **Critical** | Significant | Routine |
| **Other requirement** | Significant | Significant | Routine |

- A finding that applies to more than one capability, such as the absence of an accountable owner, is rated separately for each capability it affects.
- An assessor may raise a finding by one level, with written reasons. A finding may never be lowered. This conservative safeguard adds some assessor discretion, so raised findings are recorded separately and counted in the Two-Assessor Challenge (Annex C.2).
- There are three levels only. There is no fourth level and no numeric score.

### 7.4 Decision outcomes

Decisions are made **per capability**:

| Outcome | When it applies |
|---|---|
| **Not Ready** | Any open Critical finding affecting the capability. |
| **Ready with Conditions** | Significant findings and no open Critical finding. Each condition has an owner and a date. |
| **Ready** | Routine findings only, or none. |

A Critical finding is cleared only by:

- an evidenced compensating control (Rule 1); or
- a documented, time-limited risk acceptance signed by someone holding authority under P1-05(a) to stop that capability. The capability then becomes Ready with Conditions and the acceptance is listed as a condition.

Neither remediation intent nor a large number of Compliant results elsewhere clears a Critical finding.

A capability that is already operating and is found Not Ready should move to S2 Restricted (if a human acceptance step or reduced limits can be inserted) or S3 Contained until the finding is cleared.

### 7.5 Why decisions are made per capability

"Restrict the auto-approval path, continue the review path" is usually a better outcome than stopping everything or nothing. It gives the organisation a proportionate action it can actually take, which makes it more likely to act at all.

### 7.6 When to assess

| Trigger | Scope |
|---|---|
| Before first operation | Full assessment |
| Periodic review, at least every 12 months | Full assessment |
| Change classed as behavioural or higher (P6-03) | Affected capabilities |
| Before leaving S3 or S4 (return to service) | Affected capabilities |
| Proposal to retire, or a capability no longer meets its purpose | Retirement decision |

### 7.7 The operating loop

OAAF runs as a continuous loop rather than a one-off approval:

> Define → Assess → Bound → Monitor → Detect → Intervene → Report → Investigate → Correct → Verify → Return, Restrict or Retire → Learn → back to Define

## 8. Using OAAF in practice

### 8.1 Quick start for a Tier 1 system

A Tier 1 system needs nine requirements. In practice this is one afternoon and one page:

1. Complete the System Card (Template A1): purpose, owner, capabilities, materiality threshold.
2. Run the two-question test on each capability. If any is High, the system is Tier 2; stop and use 8.2.
3. Where a capability relies on a person approving a consequential output, check that the approvals are real: look at how often outputs are rejected or changed, and re-check a small sample of approved ones (P7-06). If you cannot show this, treat the capability as having no human acceptance and go back to step 2.
4. List foreseeable misuse and failure modes (P2-01).
5. Write down when you would restrict or stop the system (P3-01).
6. Name who reviews performance and how often (P4-01).
7. Set up a way for users to report problems (P5-01).
8. Record the current configuration and start a change log that notes the likely effect of each change (P6-01, P6-02).
9. List the people who act on the output (P7-01).

### 8.2 Full assessment

1. **Scope** (Section 4). Complete the System Card and capability register. Agree the tier and criticality with the accountable owner before collecting evidence.
2. **Draw decision paths** for Medium and High capabilities, including the no-acceptance branch.
3. **Collect evidence** against each applicable requirement. Prefer records of operation over documents.
4. **Record findings** in the findings register (Template A3), applying Rules 1 to 3.
5. **Derive criticality** using the table in 7.3.
6. **Decide per capability** using 7.4, and record the decision (Template A4).
7. **Set the control state** of any capability found Not Ready.
8. **Agree conditions**, owners and dates, and schedule the next trigger.

### 8.3 Independence

At Tier 1, the operating team may assess its own system. At Tier 2, the assessment should be reviewed by someone outside the team that runs the system. At Tier 3, it should be carried out by someone independent of both the build and the operating teams, internal or external.

### 8.4 AI agents

Agents are covered by the same structure. In practice:

- each class of tool action is a capability and gets its own two-question test;
- P3-06 matters most: agents often run with broad service credentials, so the system can do more than its declared capabilities, and anything undeclared has never been rated;
- persistent memory and context stores are part of the configuration baseline (P6-01), because they change behaviour without any code or prompt change;
- the agent's choices *not* to act (items skipped, deprioritised or deferred) are negative space and fall under P4-06 when the capability is High;
- a stop rarely halts an agent at once: tool calls already issued, queued messages, scheduled tasks and automatic retries can still take effect, so the stop plan (P3-07) must cover them;
- capabilities can combine: two actions that are each rated Low or Medium, such as reading internal records and sending an external summary, can together produce a High outcome such as disclosure of data. Rate chains of tool actions that the agent can perform without a person in between as a capability of their own, and record the chain in the capability register.

### 8.5 Starting from an existing management system

Organisations with ISO/IEC 42001, a model risk framework or a functioning change board will find much of OAAF already in place. Assess the existing controls against the requirements using Rule 1, and concentrate effort on the requirements marked ◆, P4-06, P6-05, P6-06, P7-06 and P7-07, where mature organisations most often have gaps (see Annex B2).

## 9. Limitations and open issues

This section describes version 1.2. Its weaknesses are stated plainly so that users can judge them.

### 9.1 Reproducibility is designed for, not yet proven

The decision rules were checked by one author assessing the same synthetic case from two deliberately different viewpoints (Annex C). The two viewpoints converged under these rules where they had diverged before. That is a design check by a single author, not evidence of agreement between independent assessors, and it has not yet been tested on a real system. Annex C.2 sets out the independent test now open to anyone, and the result that would count as success. Results will be published in a later version, whether or not they support the claim. Version 1.2 does not yet include results from the challenge.

Some judgement remains, in particular:

- whether a materiality threshold set by the organisation is reasonable (the assessor records it but does not replace it);
- the boundary between tiers for systems near a threshold; and
- the line between Partially Compliant and Compliant for controls with weak records;
- the size and content of a reference test set (P6-06), which depend on the model and its operating conditions; and
- the detection rate in a seeded-error or re-check test that the organisation treats as effective acceptance (P7-06). OAAF deliberately does not set one number for all sectors.

### 9.2 Assurance coverage is measured crudely

Hazard-signal mapping (P4-04) counts only hazards that have been identified. It says nothing about hazards nobody has thought of. It is an interim method and is deliberately reported as three counts rather than a percentage, to avoid false precision.

### 9.3 The worked examples are synthetic

They were designed to stress the framework, not drawn from real organisations. Real use will find problems they did not.

### 9.4 What has deliberately not been built

- A maturity model. No decision in the worked examples needed one.
- A certification or accreditation scheme. This would first need demonstrated agreement between independent assessors.
- A numeric score. See 7.3.
- Tooling that the method depends on. An online assessment tool, a spreadsheet workbook and a machine-readable copy of the rules are published as conveniences. They apply the same rules as this document, and where they differ this document governs.

### 9.5 Rules for future versions

New components will be added only when a worked case, real use or a substantive review finding shows that the existing framework cannot reach a reliable decision without them. Each addition will cite the finding that justifies it. This rule has been applied to every change since the first draft (Annex G). Version 1.1 was the first revision to add requirements. It did so on the strength of public review findings and of a gap analysis against the published scope of ED-324, and the findings and gaps are stated in the change tables in Annex G so that readers can judge them. Version 1.2 adds no requirements.

## Annex A. Templates

### A1 System Card

| Field | Entry |
|---|---|
| System name and version | |
| Purpose and intended outcome | |
| Accountable owner (P1-01) | |
| Users, operators and affected people | |
| AI components (model, provider, version) | |
| Development assurance level claimed for any machine learning component, and the standard used (for example ED-324) | |
| Training data set identity and reference test set (P6-01, P6-06) | |
| Data and knowledge sources | |
| Tools, integrations and permissions held | |
| Human oversight arrangement | |
| Materiality threshold | |
| Assumptions and known limitations | |
| Foreseeable misuse and failure modes (P2-01) | |
| Conditions for restriction or stopping (P3-01) | |
| Stop authority cover outside working hours (P1-05c) | |
| Stop plan reference and date last exercised (P1-05b, P3-07) | |
| Regulatory overlay | |
| Consequence Tier and reason | |
| Date and next review | |

### A2 Capability register

| Capability | Q1: positive human acceptance? | Acceptance shown effective (P7-06)? | Q2: irreversible before detection or above materiality? | Criticality | Response time to stop (P1-05b) | Stop last exercised | Decision path drawn? |
|---|---|---|---|---|---|---|---|
| | Yes / No | Yes / No / Not applicable | Yes / No | High / Medium / Low | | Date | Yes / No |

### A3 Findings register

| Finding no. | Requirement | Value | Evidence seen | Capability affected | Control-critical? | Criticality | Action, owner, date |
|---|---|---|---|---|---|---|---|
| | | Partially Compliant / Not Demonstrated | | | Yes / No | Routine / Significant / Critical | |

### A4 Decision record

| Capability | Open Critical | Open Significant | Outcome | Control state set | Conditions | Accepted risks (signatory, expiry) |
|---|---|---|---|---|---|---|
| | | | Ready / Ready with Conditions / Not Ready | S0 to S4 | | |

### A5 Supplier model change clauses

Where a supplier provides or hosts a model on which a capability depends, the contract or service terms should give the operator the following. A missing clause is not a finding in itself: the requirement it supports is assessed in the usual way. A missing clause usually means that the evidence for that requirement will be hard to obtain.

| No. | Clause | Supports |
|---|---|---|
| 1 | Advance notice, with a stated notice period, of any change to the model, its version, its training data or its configuration that could change outputs | P6-05 |
| 2 | A version identifier returned with, or traceable to, every output | P6-01 |
| 3 | The right to stay on a pinned version for a stated period, and notice of deprecation dates | P6-05 |
| 4 | A description of the training data for each version: sources, period covered and material changes from the previous version | P6-01, P2-02 |
| 5 | Evidence of the supplier's own verification of each new version, including regression results against the previous version and any change in the assurance level claimed | P6-06 |
| 6 | Access to a test environment or early release, so that the operator can run its own reference test set before the change reaches service | P6-06 |
| 7 | Notification, within a stated time, of known defects, performance degradation and security vulnerabilities affecting the model | P5-03, cross-cutting concerns |
| 8 | Notification of incidents involving the same model version, at the supplier or at other customers | P5-02 |
| 9 | Co-operation with the operator's occurrence investigations, including access to the relevant logs | P5-03 |
| 10 | A defined way to return to the previous version, and the time it takes | P3-07, P5-04 |
| 11 | A clear statement of whether the operator's inputs are used to train later versions | P2-02 |
| 12 | Responsibilities of supplier and operator, consistent with the accountability statement | P1-04 |

### A6 Human factors assessment outline

For any AI tool used by operational staff, such as air traffic controllers, engineers or flight crew in aviation, the human factors assessment should be carried out with people from each role from the start, not added at the end. The first issue of ED-324 leaves human factors to a separate report, so this outline sets out what OAAF expects to see in operation. It does not replace a specialist human factors assessment where one is required.

| Element | Question to answer | Typical evidence |
|---|---|---|
| User involvement | Were people from each role involved in design, validation and trials, and did their findings change anything? | Participant list, trial reports, change log |
| Allocation of function | What does the person do, what does the tool do, and is the split clear to the user at all times? | Function allocation table, procedures |
| Trust calibration | Does users' trust match how reliable the tool actually is in each operating condition? | Questionnaires compared with measured performance, observation |
| Automation bias | Would a user notice a plausible but wrong output? | Seeded-error test (P7-06) |
| Skill retention | Can users still do the task without the tool, at the expected workload? | Reversion exercises, simulator records (P7-07) |
| Handover | When the tool stops, degrades or is withdrawn, do users know at once, and do they get the information they need to take over? | Handover procedure, exercise records (P7-07) |
| Workload and alerts | Does the tool add workload or alerts at busy times? | Workload data, alert counts (P7-05) |
| Interface and explanation | Can users tell how confident the tool is, and why it produced an output, to the extent their decision needs? | Interface review, user feedback |
| Training and competence | Do initial and recurrent training cover the tool, its limits and reversion? | Training records (P7-04) |
| Incentives | Do targets or workload discourage users from challenging the tool? | Assessment of targets (P7-05) |

A spreadsheet version of templates A1 to A4, with the two-question test and the criticality rules built in, is published alongside this document.

## Annex B. Worked examples

All three examples are synthetic. They were chosen to stress different parts of the framework: an ungoverned system, a well-governed one, and an AI agent with a deliberately ambiguous capability.

**Version 1.1 note: regression testing and handover.** The two requirements P6-06 and P7-07 apply at Tier 2 and above, so they apply to all three examples. In B1, the provider updates its model without notice and no reference test set exists, so P6-06 is Not Demonstrated and rated Significant for the refund capability. In B2, if the scoring service fails, analysts would have to review transactions without a score at volumes they have never handled, and this has never been exercised, so P7-07 is Not Demonstrated and rated Significant. In B3, if queue reordering is stopped, supervisors must order the job queue themselves, a task they have not done since the agent was introduced (the P7-02 finding), so P7-07 is Not Demonstrated and rated Significant. None of these changes a decision, because neither requirement is control-critical and each affected capability is already Not Ready.

**Version 1.2 note: stop and restart plan.** P3-07 is control-critical and applies at Tier 2 and above. In B1, there is no stop plan: refunds already queued with the payment provider would still be paid after a stop, so P3-07 is Not Demonstrated and Critical for refunds and rescheduling (High). In B2, the auto-approve capability can be switched to hold-all, but nothing covers approvals already sent to the payments system in the current batch, so P3-07 is Partially Compliant: Critical for auto-approve (High) and Significant for hold-and-flag. In B3, stopping the agent does not withdraw purchase orders already sent to suppliers, so P3-07 is Partially Compliant: Critical for queue reordering (High), Significant for purchase orders (Medium) and Routine for schedule drafting (Low). None of these changes a decision, because each High capability is already Not Ready and a Significant finding allows Ready with Conditions.

### B1 InboxAgent: an ungoverned enterprise agent

**System.** An agent reads incoming customer emails, retrieves account and order data, drafts replies, and can issue refunds and reschedule deliveries without human review. Ambiguous cases go to a human queue. It uses an external foundation model that the provider updates without notice. Monitoring covers uptime and latency only. No AI risk record exists. Changes go through standard software release with no behavioural review. No materiality threshold has been set.

**Scoping.**

| Capability | Q1 | Q2 | Criticality |
|---|---|---|---|
| Issue refund or reschedule without review | No | Yes (no threshold set, so financial actions are material by default) | High |
| Draft reply for human sending | Yes | No | Low |
| Route ambiguous case to human queue | No | No | Medium |

Consequence Tier: Tier 2 (system has a High capability; harm is financial and recoverable).

**Key findings.**

| Requirement | Value | Criticality | Note |
|---|---|---|---|
| P1-01 ◆ | Partially Compliant | Critical for refunds | Engineering lead is de facto owner, no designation |
| P3-03 ◆ | Not Demonstrated | Critical | No triggers for restricting refunds |
| P4-06 ◆ | Not Demonstrated | Critical | Refunds issued without review are never sampled |
| P6-01 | Partially Compliant | Significant | Internal code versioned; provider model version not recorded |
| P6-05 | Not Demonstrated | Significant | Silent provider updates neither detected nor pinned |
| P3-06 ◆ | Not Demonstrated | Critical | Agent's account can also edit customer records, an undeclared capability |

**Decision.** Refunds and rescheduling: Not Ready, move to S2 (insert human acceptance) until an owner is designated, triggers exist, permissions are reduced and unreviewed refunds are sampled. Routing to the human queue: Ready with Conditions. Drafting replies for human sending: Ready.

**What it shows.** Uptime monitoring is not operational assurance. The sharpest single finding was the invisible provider update: a live, unassessed change to a system that moves money.

### B2 SentryModel: a well-governed fraud-scoring system

**System.** A bank scores every transaction for fraud. Above threshold, transactions are held for a trained analyst. Below threshold, they are approved automatically and no human ever sees them. The bank has a certified AI management system, a model risk function, independent validation, a change board and quarterly committee reporting.

**Scoping.**

| Capability | Q1 | Q2 | Criticality |
|---|---|---|---|
| Auto-approve below threshold | No | Yes (funds leave; fraud loss not recoverable before detection) | High |
| Hold and flag above threshold | Yes (analyst decides) | Yes (a wrongly released hold moves funds) | Medium |

Consequence Tier: Tier 3 (regulated financial service, irreversible loss, limited override window).

**Result.** In the original assessment, made under the 34-requirement draft that preceded version 1.0, 21 requirements were Compliant. The organisation does most of this well. The findings that remained all sat at **seams between functions**:

| Requirement | Value | Criticality | Seam |
|---|---|---|---|
| P1-05 ◆ | Partially Compliant | Critical | Owner can initiate; execution needs a change board quorum taking 48 hours or more |
| P2-02 | Not Demonstrated | Significant | Infrastructure outage hazards left to IT, recorded nowhere (Boundary Rule) |
| P3-02 ◆ / P3-03 ◆ | Partially / Not Demonstrated | Critical | Model-quality states defined; no state or trigger for scoring service outage, so fail-open versus fail-closed is undefined |
| P4-06 ◆ | Not Demonstrated | Critical | All review effort is on held transactions; auto-approved transactions are not sampled |
| P6-05 | Not Demonstrated | Significant | Third-party device and identity data feeds managed as general vendors, outside AI change control |
| P7-02 | Not Demonstrated | Significant | Analyst throughput targets create an unassessed incentive to accept the score |

**Decision.** Auto-approve capability: Not Ready, move to S2 (lower the auto-approval limit and add outcome sampling) until fail-safe behaviour and negative-space monitoring are evidenced. Hold and flag capability: Ready with Conditions.

**Version 1.1 note: effective acceptance.** Under version 1.1 the hold-and-flag capability falls within P7-06, because it relies on analysts accepting the score for an output that can move funds. The only evidence available is throughput, which shows speed, not error detection, and the P7-02 finding shows an incentive to accept the score. P7-06 is therefore Not Demonstrated, Question 1 is answered No and the capability is rated High. The open P1-05 finding then becomes Critical for this capability as well, so hold-and-flag is Not Ready until analyst rejection rates and a seeded-case test are evidenced and the P1-05 finding is cleared. This is the intended effect: a review step whose effectiveness has never been checked receives no credit. P3-07 was not part of the original assessment and is not rated here.

**What it shows.** A mature management system can still leave the most consequential path, the one where no human looks, almost unexamined. Governance effort follows visibility. OAAF's questions are designed to follow consequence instead.

### B3 Field Operations Agent: an agent with an ambiguous capability

This example was written to test the hardest open question from earlier drafts: whether two assessors would rate an ambiguous capability the same way.

**System.** A utility uses an AI agent to support maintenance of its water distribution network. It reads sensor alerts and work orders, drafts the weekly maintenance schedule for a supervisor to approve, raises purchase orders for spare parts below 2,000 euros, and continuously reorders the field crews' job queue. Supervisors can see the queue and can override it, but do not approve individual reorderings. Emergency bursts are handled by a separate control room, not the agent. The agent uses a third-party model through an API, keeps persistent notes between sessions, and runs under a shared service account in the asset management system. The materiality threshold is set at 2,000 euros.

**Scoping, and the ambiguous capability.**

| Capability | Q1 | Q2 | Criticality |
|---|---|---|---|
| Draft weekly schedule | Yes (supervisor approves) | No | Low |
| Raise purchase orders below 2,000 euros | No | No (below threshold; supplier cancellation within 24 hours, checked daily) | Medium |
| Reorder crew job queue | **No** (supervisors can see and override, but that is visibility, not positive acceptance) | **Yes** (reordering is reversible, but a delayed repair is not; a deprioritised leak keeps leaking) | **High** |

Under the earlier wording ("output becomes action without human review"), the queue capability could reasonably have been rated Medium by one assessor ("supervisors review the queue") and High by another. The two-question test removes that ambiguity: visibility does not count as acceptance, and reversibility is judged on the consequence, not the action.

Consequence Tier: Tier 2 (High capability present; harm is service disruption and water loss, recoverable; emergencies handled outside the agent).

**Key findings.**

| Requirement | Value | Criticality | Note |
|---|---|---|---|
| P3-06 ◆ | Not Demonstrated | Critical | Shared service account can also close work orders and edit asset records, neither declared |
| P4-06 ◆ | Not Demonstrated | Critical | No check on jobs the agent pushed down the queue |
| P3-03 ◆ | Partially Compliant | Critical | Triggers exist for model errors, none for stale sensor data |
| P6-01 | Partially Compliant | Significant | Persistent agent notes not in the configuration baseline; past decisions cannot be reconstructed |
| P7-02 | Not Demonstrated | Significant | Supervisors have stopped checking the queue order since the agent was introduced |
| P6-05 | Partially Compliant | Significant | Model version pinned, but provider deprecation dates not tracked |

**Decision.** Queue reordering: Not Ready, move to S2 (supervisor accepts any change that moves a job down by more than one day) until permissions are reduced and deprioritised jobs are sampled. Purchase orders: Ready with Conditions. Schedule drafting: Ready.

**Version 1.1 note: effective acceptance.** The supervisor acceptance inserted as the S2 control for queue reordering must itself be shown to be effective (P7-06) before the capability can be re-rated. Supervisors who had already stopped checking the queue (the P7-02 finding) are the reason.

**What it shows.** Two new elements were needed for agents, and both were added to the framework as a result of this example: P3-06 (permissions limited to declared capabilities), and the inclusion of persistent memory and tool permissions in the configuration baseline (P6-01).

## Annex C. Reproducibility check

### C.1 Single-author design check

During development, the SentryModel case (B2) was assessed from two deliberately different viewpoints: a strict assessor and a pragmatic one, working from identical evidence. Under the earlier draft, which had no decision rules, they reached opposite conclusions. The causes were specific:

| Cause | Example | Fix in version 1.0 |
|---|---|---|
| "Authority to stop" was ambiguous | Owner could initiate a stop; execution took 48 hours | P1-05 split into authority to initiate and mechanism to execute |
| Unclear whether to record hazards owned elsewhere | Infrastructure outage left to IT | Rule 3, the Boundary Rule |
| Assumed controls treated as evidence | "IT probably has a recovery plan" | Rule 1, evidenced not assumed |
| Absence of harm used to downgrade risk | Automation bias rated low because nothing had gone wrong | Rule 2, absence of harm is not evidence |
| Severity left to judgement | Same gap rated Critical by one and Significant by the other | Criticality derived by rule (7.3) |

Re-running the contested items under version 1.0:

| Item | Before (strict / pragmatic) | After (both) |
|---|---|---|
| P1-05 | Not Demonstrated / Partially Compliant | Partially Compliant, Critical |
| P2-02 | Not Demonstrated / Not Applicable | Not Demonstrated, Significant |
| P3-03 | Critical / Significant | Not Demonstrated, Critical |
| P6-05 | Critical / Significant | Not Demonstrated, Significant |
| P7-02 | Significant / Routine | Not Demonstrated, Significant |
| Overall | Not Ready / Ready with Conditions | Auto-approve: Not Ready. Hold and flag: Ready with Conditions |

The remaining dependency was that both assessors had to assign the same Capability Criticality in the first place. The two-question test in 4.3 was written to close that gap, and was then checked against the ambiguous capability in B3. This is a design check by one author taking two viewpoints, not a trial with independent assessors (see 9.1).

### C.2 Independent test: the Two-Assessor Challenge

Whether the rules lead independent assessors to the same decision from the same evidence can only be shown by independent people. The Two-Assessor Challenge, published with this framework, gives each participant one synthetic case to assess alone, using the decision rules in Section 7, and compares the submissions.

| Measure | What counts as success |
|---|---|
| Capability Criticality (4.3) | Krippendorff's alpha of at least 0.80 across participants, and at least 80% of participants assigning the same criticality to each capability |
| Finding criticality (7.3) | Alpha of at least 0.80 on the criticality of findings that participants raise, with findings raised under the one-level rule reported separately |
| Decision per capability (7.4) | Alpha of at least 0.80, and at least 80% of participants reaching the same outcome for each capability |
| Serious disagreements | No capability where participants differ by two levels (Low against High, or Ready against Not Ready); each such case is reported and analysed |

Krippendorff's alpha corrects for agreement expected by chance and handles ordinal scales and missing data (Hayes and Krippendorff, 2007); 0.80 is the level commonly used for reliable coding. Percentage agreement is reported alongside because it is easier to read. Both thresholds were chosen by the author for the first round. One synthetic case cannot show consistency across sectors, so later rounds will use further cases. Where agreement falls short, the wording that caused the disagreement will be identified and revised, and the change will be recorded in Annex G with the result that justified it.

## Annex D. Mapping to ISO/IEC 42001, NIST AI RMF and the EU AI Act

This mapping is indicative. It shows where OAAF requirements support the operation of other frameworks. Meeting an OAAF requirement does not by itself establish conformity with any standard or compliance with any law.

| OAAF domain | ISO/IEC 42001 clauses | NIST AI RMF functions | EU AI Act articles |
|---|---|---|---|
| P1 Accountability and authority | 5 Leadership | Govern | 14 Human oversight; 17 Quality management system; 26 Deployer obligations |
| P2 Context, hazards and risk | 6 Planning; 8 Operation | Map | 9 Risk management system |
| P3 Operational boundaries | 8 Operation | Manage | 9 Risk management; 14 Human oversight |
| P4 Continuous assurance | 9 Performance evaluation | Measure | 26 Deployer monitoring; feeds 72 Post-market monitoring (provider) |
| P5 Occurrence and learning | 10 Improvement | Manage | 26 Deployer obligations; feeds 72 and 73 (provider) |
| P6 Change assurance | 6 Planning; 8 Operation | Manage; Govern | 12 Record-keeping; 15 Accuracy, robustness and cybersecurity |
| P7 Human and AI operation | 7 Support | Govern; Map | 14 Human oversight; 26 Deployer obligations |

Four version 1.1 requirements map to specific provisions of Articles 14 and 15: P3-07 supports Article 14(4)(e), under which the person overseeing a high-risk system must be able to interrupt it so that it comes to a halt in a safe state, and P7-06 supports Article 14(4)(b) on awareness of automation bias. P6-06 supports Article 15 on accuracy and robustness throughout the lifecycle. P7-07 provides supporting evidence for Article 14(4)(d), under which the person overseeing a high-risk system must be able to decide not to use it or to disregard, override or reverse its output: people who can still do the task without the AI can exercise that choice in practice. P7-07 is not on its own evidence of compliance with that provision.

OAAF is written mainly for the organisation that operates a system, which under the EU AI Act is usually the deployer. Its records support deployer obligations under Article 26, such as monitoring the operation of a high-risk system and acting on risks. Post-market monitoring (Article 72) and serious incident reporting (Article 73) are provider obligations: OAAF records can feed the provider's arrangements, but they do not satisfy those obligations by themselves. Where the operator is also the provider, EN 18286:2026, whose reference was published by Commission Implementing Decision (EU) 2026/2274, covers the quality management system of Article 17, including post-market monitoring processes, and OAAF records under P4, P5 and P6 can supply evidence for it. For aviation systems, Annex H relates OAAF to EUROCAE ED-324 / SAE ARP6983.

Related standards that OAAF users may find relevant: ISO/IEC 23894 (AI risk management), ISO/IEC 42005 (AI system impact assessment), ISO/IEC TS 8200 (controllability of automated AI systems), ISO/IEC TR 5469 (functional safety and AI systems), ISO/IEC 5338 (AI system life cycle processes) and ISO/IEC 27090 (security threats to AI systems).

## Annex E. Origins: what was borrowed from aviation safety management

OAAF was developed by someone who spent more than two decades in air traffic control and air navigation safety management. The question behind it was simple: the AI industry is meeting a problem that aviation met long ago, namely that a system which worked in testing is not, on that evidence alone, acceptable to operate. What can be borrowed, and what has to change?

The aviation Safety Management System (ICAO Annex 19) has four components. OAAF maps to them as follows:

| Aviation SMS component | What it means in aviation | OAAF equivalent |
|---|---|---|
| Safety policy and objectives | Accountable manager, postholders, management commitment | P1, Principle 8 |
| Safety risk management | Hazard identification, risk assessment and mitigation | P2, P3, Capability Criticality |
| Safety assurance | Performance monitoring, management of change, continuous improvement | P4, P5, P6 |
| Safety promotion | Training, competence, communication, safety culture | P7, P5-01 |

Specific concepts and how they were translated:

| Aviation concept | OAAF translation | What changed |
|---|---|---|
| Accountable manager with real authority | Accountable owner with authority to initiate, plus a mechanism to execute (P1-05) | Split into initiate and execute, because AI ownership is often separated from infrastructure control |
| Flight envelope and operating limits | Operational boundaries and control states (P3) | Applied to both model condition and service condition |
| Degraded modes and contingency procedures | Control states S1 to S4 | Applied per capability rather than to the whole system |
| Mandatory and voluntary occurrence reporting (in Europe, Regulation (EU) No 376/2014) | Occurrence classification and investigation (P5) | Taxonomy adapted to AI behaviour, including the unsafe condition category |
| Management of change | Change assurance (P6) | Extended to changes made by external model providers without notice |
| Return to service after maintenance or an event | Return-to-service process (P5-04) | Unchanged in principle |
| Safety performance indicators and targets | Safety-relevant indicators, targets and trigger levels (P4) | Separated from general performance indicators |
| Just culture | Reporting channel (P5-01) and assessment of incentives (P7-05) | Framed around oversight effectiveness |

What was deliberately *not* borrowed: certification by a single authority before operation, prescriptive rules for specific technologies, and aviation's vocabulary. AI systems change too often, and are used in too many sectors, for those to transfer.

## Annex F. Glossary

**Accountable owner.** The named individual answerable for the operation of a deployed AI system.

**Assurance coverage.** The extent to which identified hazards would be detected by operational monitoring before harm occurs.

**Boundary assurance.** Assurance that examines the interfaces between organisational functions, where controls are most often assumed rather than evidenced.

**Capability.** Something the system can cause to happen.

**Capability Criticality.** High, Medium or Low, assigned by the two-question test (4.3).

**Consequence Tier.** Tier 1, 2 or 3, setting which requirements apply (4.4).

**Effective acceptance.** Human acceptance supported by evidence that the people accepting outputs catch errors (4.3, P7-06).

**Control-critical requirement.** A requirement marked ◆, needed to detect a problem and stop it.

**Control state.** S0 Normal, S1 Degraded, S2 Restricted, S3 Contained or S4 Unacceptable (Section 5).

**Materiality threshold.** The level of consequence above which the organisation treats an error as material (4.1).

**Negative space.** Outputs that became action with no human acceptance, and choices the system made not to act, flag or escalate.

**Occurrence classes.**

- *Observation*: a potentially relevant anomaly.
- *Unsafe condition*: a state in which a safety barrier is missing or degraded, though nothing has gone wrong yet (for example, monitoring has silently stopped).
- *Deviation*: the system operated outside expected behaviour.
- *Near miss*: an occurrence that did not cause harm but could have under reasonably foreseeable circumstances.
- *Incident*: an occurrence that caused harm.
- *Serious incident*: an incident with high-severity consequences, or one meeting a regulatory definition of serious incident.

**Operational Decision Path.** The route from input to external consequence for one capability, including the branch with no human acceptance (4.6).

**Stop plan.** The arrangements for queued and in-progress actions, actions in an unknown state, and restart when a capability is stopped (P3-07).

**Reference test set.** A fixed, version-controlled set of test cases and acceptance criteria used to compare each new model version with the one in service (P6-06).

**Reversion.** The handover of a task from an AI capability back to people when the capability is restricted, stopped or unavailable (P7-07).

**Review period.** 12 months, or the time since the last material change, whichever is shorter.

**System of operation.** The AI-enabled system as deployed and operated, including people and process.

## Annex G. Development history

### G.1 How the framework was developed

Version 1.0 was developed between September and November 2026 through a sequence of drafts, each reviewed critically before the next was written. Version 1.1 was developed in December 2026 in three review stages, listed separately below; the stages were not published on their own. The review discipline was that nothing could be added without a specific finding to justify it.

| Stage | What changed | Why |
|---|---|---|
| Concept | Aviation safety management logic proposed as a basis for AI operational assurance | Gap between pre-deployment evaluation and in-service operation |
| Architecture | Seven domains, system definition, control states | Need for a structure usable outside aviation |
| Requirements | 34 testable requirements, tiered | Need for something an assessor can test |
| Precision pass | Unfalsifiable wording removed; consequence separated from regulatory status | Several requirements could not be assessed objectively |
| Stress test | Proportionality confirmed across low, medium and high consequence | Risk that the framework was overkill for simple systems |
| Case B1 | External provider change, configuration baseline | Silent model updates were invisible |
| Case B2 | Negative-space and boundary assurance | Mature governance still missed the unreviewed path |
| Reproducibility check | Evidence rules, derived criticality, per-capability decisions | Two assessors reached opposite conclusions |
| Version 1.0 | Two-question criticality test, materiality threshold, P3-06, agent guidance, interim coverage method, Tier 1 quick start | Ambiguous capability in Case B3; the low-value automatic action problem; adoption cost for small systems |
| Version 1.1, stage 1 | No change to requirements or rules. AI-assistance statement, executive summary led by the three core ideas, explanation of tiers and numbers (4.8), independent test and success criterion (Annex C.2), tooling note (9.4) | Independent review of version 1.0 found the method's value hard to see quickly, the numbers unexplained and the reproducibility claim unproven |
| Version 1.1, stage 2 | Effective acceptance (4.3, P7-06); stop authority reachability and last exercise (P1-05); stop and restart plan (P3-07); Annex H on ED-324 / ARP6983; standards and regulatory updates | Public review comments in December 2026 on approval that had become a formality, stop authority outside working hours, and actions that still take effect after a stop; ED-324 targeted for publication |
| Version 1.1, stage 3 | Reference test set and regression testing (P6-06); reversion and handover to people (P7-07); P5-01, P7-02 and P1-04 widened; Annex A5 and A6; Annex H restructured around the scope boundary and operator responsibilities | Gap analysis against the published scope of the first issue of ED-324, which leaves human factors, in-service ownership and control of retrained models to the operator |

### G.2 Changes in version 1.1 (December 2026)

Version 1.1 is the first revision to change how OAAF works, not only how it is explained. It adds four requirements, tightens four and adds an annex relating OAAF to EUROCAE ED-324 / SAE ARP6983, the first aviation development assurance standard for machine learning. Following the rule in 9.5, each change cites the finding that justifies it. The changes were made in three review stages during December 2026, recorded in Annex G. The decision rules, control states and outcomes are unchanged.

| Area | Change in version 1.1 | Finding that justifies it |
|---|---|---|
| Front matter, 1, 4.8, Annex C.2, 9.4 | AI-assistance statement; executive summary led by the three core ideas; explanation of how the tiers and numbers were set (4.8); independent test and success criterion (Annex C.2); tooling note (9.4). | Independent review of version 1.0 found the method's value hard to see quickly, the numbers unexplained and the reproducibility claim unproven. |
| 4.3, Question 1 | Human acceptance counts only while it is shown to be effective (P7-06). Where it is not, the capability is rated as if no human accepts its output. | A reviewer who approves nearly every output in a few seconds is not a control, yet version 1.0 gave full credit for any positive act. |
| P1-05 | Stop authority must be reachable, with the access needed, whenever the capability operates, and the date of the last exercise is recorded. | Naming who can stop a system says nothing about whether that person can be reached at 2 am, or whether the stop has been tried recently. |
| P3-07 (new) ◆ | Stop and restart plan: queued and in-progress actions, actions in an unknown state, restart authority and evidence, exercised with work in the queue. | A stop is not instantaneous. Actions already queued can still take effect after the stop, and a timed-out action may or may not have happened. |
| P7-06 (new) | Evidence that human acceptance of consequential outputs is effective. | As for 4.3 above. |
| P6-06 (new) | Reference test set and regression testing for every new model version, including supplier updates. | The first issue of ED-324 covers only models frozen before entry into service, so every retraining is a new version. Version 1.0 required changes to be classified and re-assessed (P6-03, P6-04) but named no test that would show a new version is no worse than the one in service. |
| P7-07 (new) | People expected to take over when a capability is restricted, stopped or unavailable can do the task without the AI, and the handover is defined and exercised. | Reliance on the AI was covered (P7-02) but not skill fade or the handover back to people, on which every stop plan and fallback depends. |
| P7-02 | Trust calibration named; people who hold each role take part in the assessment. | A human factors assessment made without the people who use the tool misses how it is actually used. |
| P5-01 | The reporting channel covers unexpected behaviour that has caused no harm. | Early signs of a machine learning problem are often odd but harmless outputs, which users notice and do not report because nothing went wrong. |
| P1-04 | Evidence refers to the supplier model change clauses in Annex A5. | Contract terms for model changes were not defined. |
| Annex A | New System Card and capability register fields for stop cover, last exercise, acceptance evidence, development assurance level, training data identity and reference test set; new A5 checklist of supplier model change clauses and A6 human factors assessment outline. | Supports P1-04, P1-05, P3-07, P6-06, P7-02, P7-06 and P7-07. |
| Annex B | Notes on how the new requirements affect the three worked examples. | Shows the effect of the new rules on worked cases. |
| Annex H (new) | Relationship to EUROCAE ED-324 / SAE ARP6983 and the EASA AI framework: scope boundary, responsibilities that remain with the operator, mapping, choosing first applications within the assurance ceiling, human factors, retraining and supplier changes, and a note for authorities. | ED-324 is targeted for publication on 31 December 2026 and leaves human factors, in-service ownership and control of retrained models to the operator. |
| 2.6, Annex D, References | EN 18286:2026, ISO/IEC 27090:2026, EASA NPA 2025-07 and the FAA roadmap added; Annex D maps the new requirements to Articles 14 and 15 of the EU AI Act. | Developments since version 1.0. |
| 4.7, 4.8, Section 6 | Requirement counts are now 9, 29 and 40 (previously 8, 25 and 36). | Result of the four new requirements. |
| Section 9 | Updated to describe the current version; 9.5 widened to cover substantive review findings. | Section 9 described the framework as version 1.0. |

**Effect on existing assessments.** An assessment made under version 1.0 remains valid except for these items: Question 1 for any capability where Question 2 is Yes and a human accepts the output; P1-05, P5-01 and P7-06 at every tier; and P3-07, P6-06, P7-02 and P7-07 at Tier 2 and above. P3-07 is control-critical; the other new requirements are not. Re-assessing those items brings an assessment up to version 1.1.

### G.3 Changes in version 1.2 (January 2027)

Version 1.2 responds to two independent reviews of version 1.1. It corrects regulatory references and the bibliography, states the validation position more precisely and adds clarifications. The decision rules, control states, requirement counts (9, 29 and 40) and outcomes are unchanged, so an assessment made under version 1.1 remains valid.

| Area | Change in version 1.2 | Finding that justifies it |
|---|---|---|
| Front matter | Abstract and keywords added; change tables moved to this annex; ORCID iD and DOI added; contact by email replaced by the repository issues page. | The report had no abstract and buried the summary behind change tables. |
| 1, 2.6, C.2, 9.1 | Reproducibility stated as a design objective, not a demonstrated property; the effect of the one-level raise in 7.3 noted. | Agreement between independent assessors has not yet been tested. |
| 2.6 | Positioning against safety assurance cases, dynamic safety cases and human and automation research; contribution stated as the combination, not any single concept. | The related work cited only 2026 preprints. |
| 4.4 | Note on Medium capabilities in Tier 1 systems. | Readers asked how a Tier 1 system can hold a capability where Question 2 is Yes. |
| Section 6 | Control-critical status shown as a column in every requirement table, in addition to the ◆ marker. | The marker alone is lost by some text extraction and screen readers. |
| P7-06 | Acceptance criteria defined and justified before the assessment; seeded-error tests run only in shadow mode, simulation or offline re-checks. | Seeded errors in live work can themselves cause harm, and criteria set after the fact cannot be tested. |
| 8.4 | Compositional risk in agents noted. | Two low-rated tool actions can combine into a high-consequence outcome. |
| Annex B | P3-07 rated in all three examples; legacy requirement count explained. | P3-07 had been left unrated. |
| Annex C.2 | Krippendorff's alpha added beside percentage agreement; serious disagreements counted separately. | Simple agreement does not correct for chance. |
| Annex D | EN 18286 linked to the quality management system of Article 17 only; P7-07 shown as supporting evidence for Article 14(4)(d); deployer and provider duties separated. | Over-precise mappings in version 1.1. |
| Annex H | H.10 framed as the author's recommendations; scope kept conditional on the draft information; status of ED-324 / ARP6983 checked on 31 December 2026 (still a draft). | Readers could take the note as a position of an authority or the working group. |
| References | Titles, dates and identifiers corrected against primary sources; uncited items removed or cited; foundational references added. | Bibliography mismatches in version 1.1. |

## Annex H. Relationship to EUROCAE ED-324 / SAE ARP6983 and the EASA AI framework

### H.1 Status of the standard

On 31 December 2026, EUROCAE still listed ED-324, *Development and Assurance considerations for Aeronautical Systems and Equipment implemented with Machine Learning*, as a draft with a target publication date of 31 December 2026, and SAE listed ARP6983 as work in progress. The standard is developed jointly by EUROCAE WG-114 and SAE G-34 and will also be published by SAE as ARP6983. Companion reports on human factors (ER-43) and on information security concerns were also still listed as drafts with the same target date. Supporting information, use case considerations and a gap analysis for reinforcement learning are targeted for 30 June 2027.

This annex is based on the scope as described publicly by the working group and by EASA, not on the final text, and every statement about the standard's scope is conditional on that information. It builds on the earlier statement of concerns, EUROCAE ER-022 / SAE AIR6988. It will be reviewed once the standard is issued, and any difference from the published text will be corrected in the next version. As described, the first issue:

- sets out a development assurance process for systems that implement machine learning, in the airborne (crewed and uncrewed) and ATM/ANS domains;
- is limited to non-adaptive models trained by supervised learning, so models that are frozen before entry into service and do not keep learning in operation;
- applies up to item development assurance level C for airborne systems, assurance level AL 3 for ground systems and software assurance level SWAL 2 for ATM/ANS; and
- leaves information security and human factors to the companion reports.

An EASA-hosted presentation indicates that EASA is considering ED-324 / ARP6983 as an anticipated acceptable means of compliance. EASA's first rulemaking proposal on AI, NPA 2025-07, was the first step of RMT.0742, with a second proposal planned to apply the framework to the individual aviation domains. The FAA's Roadmap for Artificial Intelligence Safety Assurance (2024) supports the development of standards in SAE G-34; at the date of this version no FAA acceptance of ARP6983 as a means of compliance had been published.

### H.2 Scope boundary

ED-324 and OAAF answer different questions. ED-324 asks whether a machine learning component was developed in a way that gives confidence in its behaviour within its defined operating conditions. OAAF asks whether the system containing it is being operated in a way that would detect a problem, decide on it and stop it, today.

| | ED-324 / ARP6983 (first issue, as scoped) | OAAF |
|---|---|---|
| Object | A machine learning item or component within an aeronautical system | One deployed AI-enabled system, including people, process and suppliers, assessed per capability |
| Life cycle phase | Development, verification and entry into service | In service, from first operation to retirement |
| Typical user | Manufacturer, developer, integrator | Operator: accountable owner, safety and operations staff, assessors |
| Models covered | Non-adaptive models trained by supervised learning | Any AI, including adaptive models, large language models and agents |
| Criticality | Up to IDAL C, AL 3 and SWAL 2 | Any, scaled by Consequence Tier |
| Human factors | Outside the first issue (companion report ER-43) | In scope (P7) |
| Information security | Outside the first issue (companion report) | Recorded as hazards and evidenced under the Boundary Rule |
| Output | Development assurance evidence supporting approval or acceptance | A decision per capability: Ready, Ready with Conditions or Not Ready |

OAAF does not assess training data quality, model architecture, learning assurance or verification methods, and it is not a means of compliance with ED-324 or with any regulation. It relies on development assurance evidence for those matters, recorded under the Boundary Rule (7.2).

ED-324 does not define who owns a tool once it is in service, how its performance is monitored in operation, how staff report behaviour that seems wrong, or when the tool must be restricted or stopped. These belong to the operator's safety management system. A component fully assured to ED-324 can still sit inside an operation with no working stop mechanism, no monitoring of the path nobody reviews and no control over retraining.

### H.3 What remains with the operator

An organisation needs both: product assurance for the component, under ED-324, and operational assurance in its safety management system. Where decision support tools have been introduced into operations without the second, the same pattern tends to recur: validation shortened to meet a date, unclear accountability for the tool once in service, and little involvement of the people who use it. The table lists the responsibilities that remain with the operator and where OAAF covers them.

| Operator responsibility | Why ED-324 does not cover it | OAAF requirements |
|---|---|---|
| In-service ownership and authority to stop | Outside the scope of a development standard | P1-01, P1-05, P3-01, P3-07 |
| Performance monitoring in operation against the verified baseline | Verification ends at entry into service | P4-01, P4-03, P4-06 |
| Reporting of unexpected behaviour by staff, including harmless anomalies | Outside the scope of a development standard | P5-01, P5-02 |
| Control of which model version is in service, and of every new version | The standard assures each version; the operator decides which one runs | P6-01 to P6-06 |
| Supplier model changes | A contractual matter as much as a technical one | P1-04, P6-05, Annex A5 |
| Human factors in operation: trust, automation bias, skill retention, handover | Left to a separate report in the first issue | P7-02, P7-05, P7-06, P7-07, Annex A6 |
| AI-specific security threats in operation | Left to a separate report in the first issue | Cross-cutting concerns (Section 6), P2-02 |
| Fit with existing degraded modes and occurrence reporting | Specific to each operator | Section 5, P5 |

### H.4 Mapping

| ED-324 first issue topic (as scoped) | Where it meets OAAF | What OAAF expects in service |
|---|---|---|
| Operating conditions defined during development (operational design domain or equivalent) | P3 Operational boundaries | Departure from the defined operating conditions is a measurable trigger (P3-03). Inputs outside the domain are monitored, not assumed away. |
| Non-adaptive (frozen) models | P6 Change assurance | Every retraining, fine-tuning or model replacement is a new configuration item, classed as behavioural or higher (P6-03), regression-tested against a reference test set and the version in service (P6-06) and re-assessed before release (P6-04). Development assurance activities are repeated as the standard requires, and the evidence is recorded against the change. |
| Data management and learning assurance | P6-01, P6-05, P1-04 | The configuration baseline records the model version and the identity of the training data set. Where the model comes from a supplier, contract terms give notice of model changes, the data used and evidence of re-verification (Annex A5). |
| Verification of model performance before entry into service | P4 Continuous assurance, P6-06 | Pre-service performance becomes the baseline for in-service indicators and trigger levels (P4-03), and the verification test set is the starting point for the reference test set. Under Principle 5 the test is whether degradation would be noticed, not whether the original figures were good. |
| Criticality ceiling (IDAL C, AL 3, SWAL 2) | 4.5 Regulatory overlay, P6-03, H.5 | The assurance level claimed for the component is recorded on the System Card. A change in function allocation that would need a more demanding level than was assured is a boundary change, and the capability does not proceed until it is re-assessed. |
| Safety assessment of the component | P2 Context, hazards and risk | Machine learning failure modes from the development safety assessment are entered in the hazard log, with the owning function recorded. |
| Human factors (outside the first issue; ER-43) | P7, including P7-06 and P7-07; Annex A6 | Over-reliance, skill fade, trust calibration, effective acceptance and handover are assessed and evidenced in operation, with users involved. This is the largest gap between product assurance and operation, because most ATM/ANS applications are decision support used by controllers or engineers. |
| Information security (outside the first issue) | Cross-cutting concerns (Section 6), P2 | AI-specific threats such as data poisoning and adversarial input are recorded as hazards, with ISO/IEC 27090 and the organisation's security controls evidenced under the Boundary Rule. |
| Adaptive models and reinforcement learning (outside the first issue) | 4.5, P6-01, P6-05 | OAAF can still be applied, but learned state is treated as configuration, and change detection applies continuously rather than at release. |

### H.5 Choosing first applications within the assurance ceiling

The first issue applies up to SWAL 2 in ATM/ANS, AL 3 for ground systems and IDAL C for airborne systems. An organisation that wants recognised development assurance for a machine learning function can use this ceiling as a design guide: choose first applications whose safety assessment needs an assurance level within that range, and gain operating experience there before attempting functions that would need the most demanding levels (SWAL 1, or IDAL A or B).

Many early uses in air navigation services are likely to fall within the range, for example:

- speech-to-text transcription of radiotelephony for replay and investigation;
- search and retrieval of recorded voice and surveillance data;
- analysis of safety reports and occurrence data;
- support to staff rostering and fatigue planning; and
- flow and capacity advice to a supervisor who makes the decision.

Whether a particular application falls within the range depends on its safety assessment, its function allocation and its failure effects, not on its name. Three cautions apply:

1. **The assurance level and the OAAF Consequence Tier are different scales.** The assurance level comes from the safety assessment of the function; the tier comes from the two-question test and the consequence factors. They do not map one to one. A function at a modest assurance level can still contain an OAAF High capability, for example where its output takes effect with no positive human acceptance and the consequence cannot be reversed before it is detected.
2. **Function creep is a boundary change.** A tool introduced as advice can drift into use as an instruction. Where use changes the function allocation, the capability is re-rated (4.3) and the change is classed as boundary or higher (P6-03).
3. **Within the ceiling is not outside OAAF.** Applications at modest assurance levels still need an owner, stop conditions, a reporting route and a configuration record, which is Tier 1 as a minimum.

### H.6 Human factors in operation

The first issue of ED-324 does not cover human factors; ER-43 addresses human factors concerns in development as a separate report. For an operator, the main human factors risks of an operational AI tool appear in service: skill fade, automation bias, trust that does not match the tool's reliability, and the handover from tool to person when the tool fails or is withdrawn. Most early air navigation applications are decision support used by controllers or engineers, so these risks are central, not marginal.

OAAF expects the safety case for any AI tool used in an operations room to carry its own human factors assessment, with the people who will use the tool involved from the start (P7-02). Annex A6 sets out the elements. Effective acceptance (P7-06) and the ability to take over without the tool (P7-07) are evidenced in operation, not only at entry into service.

### H.7 Retraining and supplier model changes

Because the first issue covers only non-adaptive models, every retraining produces a new version, and development assurance is repeated for it as the standard requires. In operation this means that the version in service is known (P6-01), and that every new version is classed as behavioural or higher (P6-03), regression-tested against a reference test set and the version in service (P6-06), and re-assessed before release (P6-04), with the result recorded against the change.

Where the model is bought, the contract has to make this possible. Annex A5 lists the clauses, including notice of model changes, a description of the training data, evidence of re-testing and the ability to test a new version before it reaches service.

### H.8 EASA AI levels and the two-question test

EASA classifies AI applications by the type of human and AI interaction: Level 1 (assistance to the human), Level 2 (human and AI teaming) and Level 3 (advanced automation), each with sub-levels. OAAF's Question 1 asks a narrower question about each capability: must a human positively accept this output before it takes effect? The two are related but not equivalent, and the table below is indicative only.

| EASA level | Typical answer to OAAF Question 1 |
|---|---|
| Level 1 | Usually Yes, subject to the effectiveness rule (P7-06) |
| Level 2 | Depends on how functions are allocated; rate each capability separately |
| Level 3 | No: a human may supervise or override, but does not accept each output |

### H.9 Using OAAF alongside ED-324

1. Treat each machine learning function as an OAAF system and list its capabilities (4.2).
2. Choose first applications with the assurance ceiling in mind (H.5).
3. Use the ED-324 assurance case, where one exists, as evidence for P2, P3 and P6-01, recorded under the Boundary Rule.
4. Add what the first issue of ED-324 leaves out: human factors in operation (P7, including P7-06 and P7-07, with Annex A6), AI-specific security hazards and the stop plan (P3-07).
5. Put retraining and supplier model changes through P6, including regression testing (P6-06), backed by contract terms (Annex A5).
6. Link OAAF control states to existing degraded modes and contingency procedures, so that operational staff work to one set of states, not two.
7. Report occurrences involving the machine learning function through the existing occurrence reporting system (P5), not a parallel channel.

### H.10 Note for aviation authorities

This note sets out the author's recommendations. It does not describe gaps acknowledged by EASA, EUROCAE, SAE or any national authority.

Authorities will need a view on ED-324 / ARP6983: whether to accept it as a means of compliance, and what evidence to expect for the matters it leaves out. A national or regional position helps every provider and supplier under that authority, whether it is set in Europe, the Middle East, Asia-Pacific or elsewhere. Such a position could address:

- acceptance of ED-324 / ARP6983, in full or with conditions, as a means of compliance for development assurance;
- the human factors evidence expected for AI tools used by operational staff, and the role of ER-43;
- the information security evidence expected, including AI-specific threats; and
- the in-service evidence expected from operators: ownership, monitoring, control of retrained models, reporting of unexpected behaviour and the stop plan.

OAAF is offered as one structured reference for the in-service part. Its requirements and evidence examples can be mapped to an authority's own rules, and the mapping in H.4 shows how they relate to the scope of ED-324.

## References

1. Regulation (EU) 2024/1689 of the European Parliament and of the Council laying down harmonised rules on artificial intelligence (Artificial Intelligence Act). Official Journal of the European Union, L series, 12 July 2024.
2. Regulation (EU) 2026/1744 of the European Parliament and of the Council of 8 July 2026 amending Regulations (EU) 2024/1689, (EU) 2018/1139 and (EU) 2023/1230 as regards the simplification of the implementation of harmonised rules on artificial intelligence (Digital Omnibus on AI). Official Journal of the European Union, L series, 24 July 2026.
3. Commission Implementing Decision (EU) 2026/2274 of 12 October 2026 on the harmonised standards for high-risk AI systems drafted in support of Regulation (EU) 2024/1689. Official Journal of the European Union, L series, 14 October 2026.
4. EN 18286:2026 Artificial intelligence. Quality management system for EU AI Act regulatory purposes. CEN and CENELEC, 2026.
5. National Institute of Standards and Technology. *Artificial Intelligence Risk Management Framework (AI RMF 1.0)*, NIST AI 100-1, 2023. doi:10.6028/NIST.AI.100-1
6. Rao, A., Keller, A., Kalra, N., Steed, R., Kwegyir-Aggrey, K., Klyman, K., Staheli, D. and Bergman, A. *Challenges to the Monitoring of Deployed AI Systems*, NIST AI 800-4. Center for AI Standards and Innovation, 6 March 2026. doi:10.6028/NIST.AI.800-4
7. ISO/IEC 42001:2023 Information technology. Artificial intelligence. Management system.
8. ISO/IEC 23894:2023 Information technology. Artificial intelligence. Guidance on risk management.
9. ISO/IEC 42005:2025 Information technology. Artificial intelligence. AI system impact assessment.
10. ISO/IEC TS 8200:2024 Information technology. Artificial intelligence. Controllability of automated artificial intelligence systems.
11. ISO/IEC TR 5469:2024 Artificial intelligence. Functional safety and AI systems.
12. ISO/IEC 5338:2023 Information technology. Artificial intelligence. AI system life cycle processes.
13. ISO/IEC 27090:2026 Cybersecurity. Artificial intelligence (AI). Addressing security threats and compromises to AI systems. Edition 1, October 2026.
14. ICAO. *Annex 19 to the Convention on International Civil Aviation: Safety Management.* Second edition, July 2016.
15. ICAO. *Doc 9859, Safety Management Manual.* Fourth edition, 2018.
16. Regulation (EU) No 376/2014 of the European Parliament and of the Council on the reporting, analysis and follow-up of occurrences in civil aviation.
17. European Union Aviation Safety Agency. *EASA Concept Paper: Guidance for Level 1 and 2 machine learning applications*, Issue 02, March 2024.
18. European Union Aviation Safety Agency. *EASA Concept Paper on Artificial Intelligence*, Proposed Issue 03, June 2026.
19. European Union Aviation Safety Agency. *NPA 2025-07* (RMT.0742), first regulatory proposal on AI trustworthiness, 2025.
20. Federal Aviation Administration. *Roadmap for Artificial Intelligence Safety Assurance*, 2024.
21. EUROCAE ED-324 / SAE ARP6983. *Development and Assurance considerations for Aeronautical Systems and Equipment implemented with Machine Learning.* Draft, not yet published on 31 December 2026 (EUROCAE target publication date 31 December 2026; SAE status work in progress).
22. EUROCAE ER-43. *Assessment of Human Factors concerns for the development of safety-related AI-based Systems in Aviation.* Draft on 31 December 2026; target publication 31 December 2026.
23. EUROCAE (WG-114). *Assessment of Information Security concerns for the development of AI-based Systems in Aviation.* Draft on 31 December 2026; target publication 31 December 2026.
24. EUROCAE ER-022 / SAE AIR6988. *Artificial Intelligence in Aeronautical Systems: Statement of Concerns.* 2020 (EUROCAE), 2021 (SAE).
25. Hawkins, R., Paterson, C., Picardi, C., Jia, Y., Calinescu, R. and Habli, I. *Guidance on the Assurance of Machine Learning in Autonomous Systems (AMLAS).* arXiv:2102.01564, February 2021.
26. Denney, E., Pai, G. and Habli, I. Dynamic safety cases for through-life safety assurance. *2015 IEEE/ACM 37th IEEE International Conference on Software Engineering*, pp. 587-590, 2015. doi:10.1109/ICSE.2015.199
27. Bainbridge, L. Ironies of automation. *Automatica*, 19(6), pp. 775-779, 1983. doi:10.1016/0005-1098(83)90046-8
28. Parasuraman, R. and Riley, V. Humans and automation: use, misuse, disuse, abuse. *Human Factors*, 39(2), pp. 230-253, 1997. doi:10.1518/001872097778543886
29. Lee, J. D. and See, K. A. Trust in automation: designing for appropriate reliance. *Human Factors*, 46(1), pp. 50-80, 2004. doi:10.1518/hfes.46.1.50_30392
30. Hayes, A. F. and Krippendorff, K. Answering the call for a standard reliability measure for coding data. *Communication Methods and Measures*, 1(1), pp. 77-89, 2007. doi:10.1080/19312450709336664
31. Alsayed, K. A. *Operational AI Deployment Assurance: Governance-State Orchestration Under Threshold-Sensitive Deployment Conditions. A Governance Framework for High-Stakes AI Systems.* arXiv:2605.27827, May 2026.
32. Cuneo, J., Chun, D. and Khanna, G. *AI-GRACE: A Use-Case Operationalization Framework for Agentic AI: From Organizational Objectives and Obligations to Deployment Capabilities and Architecture.* arXiv:2609.21192, September 2026.
33. Sure, R. W. *CAGE-1: Control, Assurance, and Governance Evaluation for Enterprise Agentic AI.* arXiv:2607.03510, July 2026.
34. Solozobov, O. *Decision Evidence Maturity Model for Agentic AI: A Property-Level Method Specification.* arXiv:2605.04093, April 2026.
35. Clark, A. AI as an aviation safety decision maker. *ASX Research Journal and Database*, August 2026. doi:10.5281/zenodo.22156499

## About the author

Armend Verbovci is an air navigation services professional with more than twenty years in aviation. He spent ten years as a tower and approach rated air traffic controller, and more than a decade leading safety, quality and compliance functions for air navigation service providers in Europe and the Middle East, including serving as a regulatory safety postholder, developing safety cases for airspace and system changes, and directing more than 400 safety investigations. He holds an MSc in Aviation Safety from Florida Institute of Technology and an IATA Diploma in ANSP Management. He also holds a BSc in IT Management.

His interest is in the practical transfer of safety management from industries that have operated high-consequence systems for decades into AI, where the same questions are now being asked: who is accountable, how would we know, and what happens next.

ORCID: 0009-0007-7664-5234. Feedback: github.com/armendverbovci/OAAF.  
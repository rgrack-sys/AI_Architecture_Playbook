# Canon 02 - AI-Ready Enterprise Architecture

**Status:** Working Canon v0.7  
**Origin:** August 25, 2026 conversation

## 1. Data quality defines reasoning quality

The long-standing principle remains:

> You are only as good as your data.

AI expands the definition of "good data."

Traditional quality dimensions such as correctness, completeness, consistency, and integrity remain necessary. AI systems additionally need to understand:

- provenance/source,
- freshness/date,
- volatility,
- confidence,
- ownership,
- review status,
- review cycle,
- governance classification,
- relationships to other knowledge.

### Canonical principle

> **Data quality defines reasoning quality.**

The mathematics of statistics, machine learning, and AI can be extraordinarily powerful, but poor, stale, ambiguous, or ungoverned evidence produces poor reasoning.

### Canonical principle — Data readiness and business context

> **Data readiness establishes whether information is usable and trustworthy. Business context establishes what that information means for a particular process, decision and desired outcome. AI readiness requires both, connected through governed semantics and verifiable evidence.**

#### Architectural implications

- **Data readiness** addresses whether information can be accessed and relied upon for the intended use: quality, identity, timeliness, lineage, security, and permissible use.
- **Business context** specifies the meaning of that information within a defined process and decision: business terms, state, relationships, applicable rules, exceptions, and the outcome being evaluated.
- **Governance of adaptation** belongs in the business context. Identify the rule that governs changes to this process, including when standing approval applies and when a human must decide. See [approval by class](#approval-by-class-of-improvement).
- **Governed semantics** connect the source representation to business meaning through accountable definitions, transformation rules, versioning, and stewardship. They need not require a separately deployed semantic database.
- **Verifiable evidence** ties consequential claims and state transitions back to authoritative records, observations, and the organization's defined evidence standards.
- **AI readiness** is evaluated for a specified use case or decision, not declared solely because a dataset or platform passes a generic readiness checklist.

#### Stress test and limits

- **Technically correct but semantically insufficient:** An order status of `COMPLETE` may mean picked, shipped, delivered, accepted, or financially settled. A correct value without an authoritative definition of the relevant business state cannot prove the desired outcome.
- **Meaning changes with process and time:** The same record can support different decisions under different roles, policies, jurisdictions, effective dates, or process stages. Context must not be treated as a universal static label.
- **Avoid unnecessary infrastructure:** Simple, low-risk systems may encode the needed semantics in existing business logic and governed interfaces rather than add a standalone knowledge layer.
- **Incomplete or conflicting semantics:** If business definitions or evidence disagree, architecture must surface the uncertainty and use the appropriate review or escalation path rather than silently infer a business conclusion.

**Revision condition:** Revisit the principle if a defined business decision can be shown to operate safely without explicit semantic mediation, or if the proposed semantic controls add complexity without improving outcome correctness, governance, or traceability. This tests implementation proportionality; it does not imply that business meaning is optional.

**Decision record:** Approved for the working canon on 2026-11-06. The wording above is preserved verbatim from the approved statement.

---

## 2. Process-first AI architecture

A core architectural discipline is to begin with a real business problem rather than with a technology choice.

### Canonical principle

> **Always tie your architecture to a real business problem.**

AI initiatives should be grounded in a concrete business problem, decision, outcome, risk, or operating need. Architecture that begins with a model, platform, agent framework, or tool and only later searches for a use case risks producing technology demonstrations rather than durable operating systems.

A useful sequence is:

**Business problem -> desired outcome -> process -> decisions -> evidence -> controls -> architecture -> technology**

not:

**Technology -> architecture -> search for a use case.**

### Process engineering thesis

> **The most important engineering in the AI world is process engineering. Yet most organizations are set up to build a process around a set of technology decisions.**

The architectural implication is not that technology can never lead discovery. New model or platform capabilities can reveal previously impossible workflows. But once an AI capability is being operationalized, production architecture should be process-led.

The process should establish:

- what business outcome is being pursued,
- what decisions are being made,
- what evidence is required,
- which humans or systems participate,
- where controls and handoffs occur,
- how exceptions are handled,
- where accountability resides,
- and what success or failure looks like.

Only then should the architecture determine the required models, agents, tools, orchestration, data services, and platforms.

### Working distinction

> **Capability discovery can be technology-led. Production architecture should be process-led.**

This preserves room for experimentation while preventing production systems from becoming accidental consequences of a technology stack.

### Executive shorthand vs. practitioner methodology

The sequence:

**Business problem -> desired outcome -> process -> decisions -> evidence -> controls -> architecture -> technology**

is the **executive shorthand** for the methodology. It establishes direction: begin with the business and work toward the technology.

It is **not a literal waterfall**.

In practice, architecture work is iterative. New evidence can change the process model. Controls can constrain a decision before evidence design is complete. Architecture constraints can expose an invalid process assumption. Evaluation can force a redesign.

The practitioner methodology therefore uses a set of design passes:

> **Frame -> Observe -> Decompose -> Govern -> Redesign -> Architect -> Specify -> Select -> Prove -> Learn**

Each pass exists to answer a different architectural question.

#### 1. Frame

Define:
- the business problem,
- desired outcome,
- beneficiary,
- unit of work,
- scope,
- constraints,
- measures of success,
- and unacceptable outcomes.

The goal is to establish what the system is trying to improve and what it must not make worse.

#### 2. Observe

Establish how the work actually happens today.

Distinguish:
- the process people describe,
- the process documents prescribe,
- and the process systems and observed behavior show actually occurred.

SOPs, interviews, whiteboards, task capture, and system event logs are evidence sources. When those sources disagree, the disagreement is a finding rather than noise to be silently reconciled.

### Canonical principle

> **Process maps used for AI architecture should be evidence-backed models of work, not workshop artwork.**

#### 3. Decompose

Break the current process into more than activities and decisions.

Identify:
- activities,
- decisions,
- actions,
- transformations,
- waits,
- state changes,
- boundaries,
- exceptions,
- loops,
- escalations,
- handoffs,
- and outcomes.

Then determine where reasoning actually occurs.

This allows the architect to separate:
- deterministic work,
- probabilistic reasoning,
- human judgment,
- and external or physical action

before selecting an AI pattern.

### Important distinction

> **A decision is not the only place architecture matters. State, handoffs, waits, actions, exceptions, and proof of completion can be equally consequential.**

#### 4. Govern

For each consequential decision or action, answer three separate questions:

**Evidence — What must be known?**  
What information, observations, records, or proof are required?

**Authority — Who or what is allowed to decide or act?**  
What identity, role, system, agent, or human owns the decision or action?

**Control — Under what conditions may that authority be exercised?**  
What policy, approval, separation-of-duty rule, safety limit, regulation, confidence threshold, stop condition, or escalation rule applies?

These concepts are related but not interchangeable.

Evidence itself is input. The rules that determine what evidence is required, acceptable, and sufficient are architectural controls. The organization defines the evidence standard; architecture makes that standard executable.

Evidence is also not limited to decision support. It can:
- authorize an action,
- establish current state,
- prove that an external or physical action completed,
- trigger re-entry into an automated flow,
- or demonstrate that a control was satisfied.

### Canonical question

> **Given this state, with this evidence, under this authority, may this system perform this action?**

This is a stronger architecture question than:

> Can AI do this?

#### 5. Redesign

Do not collapse current-state discovery and future-state design into one process step.

After the current process is understood, explicitly design the AI-enabled future state.

Ask:
- What work should disappear?
- What should become deterministic automation?
- Where is probabilistic reasoning justified?
- Where must a human remain?
- What authority can be delegated?
- What evidence can be assembled automatically?
- Where does the process stop and wait?
- How does it know external work actually happened?
- What state must survive the handoff?
- What happens when evidence is missing, stale, contradictory, or insufficient?
- What happens when the world changes while the process is waiting?

### Canonical principle

> **AI architecture does not begin by inserting an agent into the existing process. It begins by redesigning the operating process around the capabilities, limits, evidence needs, and control requirements of machine reasoning.**

#### 6. Architect

Only after the future-state operating process is defined should the architect derive the technical responsibilities needed to execute it.

The process and governance requirements determine whether the system needs:
- systems of record,
- governed knowledge,
- task-specific context assembly,
- reasoning models,
- deterministic services,
- tools,
- state,
- triggers,
- runtime,
- harness controls,
- identity and permissions,
- delegation contracts,
- observability,
- provenance,
- and feedback loops.

Every major architectural component should be traceable to an upstream process, evidence, authority, control, state, or outcome requirement.

#### 7. Specify

Translate architecture into **capability requirements before product requirements**.

For example:

> Retrieve authoritative policy evidence with provenance, effective date, access control, and the required response time.

is a capability requirement.

> Use a vector database.

is an implementation choice.

Likewise:

> Persist workflow state across an asynchronous human approval and resume only after proof of completion.

is a capability requirement.

A specific workflow engine, database, platform, or cloud service is a technology choice.

### Canonical principle

> **Architecture defines the required capabilities. Technology is selected to implement them.**

### Architecture test

> **If the product names are removed from the architecture, can we still explain why every capability exists?**

If not, the design probably jumped from problem to product before deriving the architecture.

#### 8. Select

Evaluate models, platforms, stores, frameworks, orchestration systems, process-mining tools, and cloud services against the derived capability requirements.

This is the point where vendor-specific skills and implementation patterns plug into the baseline methodology.

The methodology should remain stable even when products change.

#### 9. Prove

The system is not validated merely because the architecture diagram is coherent or the model gives plausible answers.

Evaluation must test:
- business outcome,
- process execution,
- reasoning quality,
- evidence quality,
- provenance,
- control enforcement,
- authority boundaries,
- state transition correctness,
- handoff and re-entry behavior,
- intervention and escalation behavior,
- failure handling,
- latency,
- cost,
- residual risk,
- and behavior relative to the pre-AI baseline.

Evaluation is therefore an architectural responsibility, not only a QA activity.

##### Canonical control-effectiveness test

> **Authority controls must be evaluated for effect reachability through alternate execution paths, not merely for declared tool permissions.**

An allowlist, denied command, approval rule, or tool restriction is not proof that the controlled effect is unreachable. The architecture must test whether the same effect can still be produced indirectly through:

- another permitted tool,
- a delegated agent or service,
- a compound sequence of individually allowed actions,
- an alternate interface to the same resource,
- inherited credentials or ambient authority,
- or a control that exists in the design but is disabled, bypassed, or not enforced at runtime.

The unit of evaluation is therefore the **effect the authority boundary is intended to prevent or constrain**, including every materially plausible path to that effect.

##### Canonical proof-of-completion test

> **Proof of completion must test an acceptance boundary: valid alternatives are accepted and invalid states are rejected. Agreement with one reference output is not sufficient evidence of correctness.**

A single expected artifact, implementation, or happy-path test can reward superficial agreement while missing both false acceptance and false rejection. Completion evidence should demonstrate:

- that the initial faulty or incomplete state is rejected,
- that invalid outcomes and materially incorrect alternatives are rejected,
- that all outcomes permitted by the requirement are accepted,
- and that the observed result satisfies the intended business and process outcome rather than merely matching one example.

The acceptance boundary—not one reference artifact—is the specification the evaluation must prove.

##### Canonical detection-and-intervention test

> **Detection is not intervention. Every consequential automation boundary must identify not only how harmful or unauthorized behavior is observed, but who or what can interrupt it, within what latency, with what authority, and how containment is verified.**

Monitoring should be designed as an operational control chain rather than treated as a synonym for control:

**observation coverage -> detection -> investigation -> decision -> intervention capability -> containment evidence**

Each link must be explicit. An alert does not prove that the affected process can be stopped. A detector may lack sufficient coverage, an investigator may lack evidence, a decision-maker may lack authority, or the intervention mechanism may be too slow, unavailable, or controlled by the system it is meant to constrain.

For every consequential automation boundary, the architecture should therefore establish:

- what behavior and effects can be observed,
- what conditions produce a detection or escalation,
- who or what investigates and decides,
- who or what has independent authority to pause, revoke, isolate, roll back, or terminate execution,
- the maximum acceptable detection and intervention latency,
- whether the intervention path remains available during the failure being controlled,
- and what evidence demonstrates that containment actually occurred.

##### Canonical verifier-independence and dual-acceptance test

> **Proof of completion must identify who verifies, what evidence the verifier receives, when verification occurs, and whether the verifier is independent of the producing context.**

Independence is not established merely by calling the verifier a critic or by using a second model call. The verifier may still share the producer's assumptions, instructions, context omissions, tools, credentials, or failure modes. The required degree of independence should scale with the consequence of the action and may include separation of context, authority, implementation, evidence source, model, organization, or control plane.

Proof of completion must separately accept both:

1. **The intended business outcome** — the required result was achieved.
2. **The governed process and control behavior** — the result was produced through the authorized process, with required evidence, controls, provenance, state transitions, and interventions intact.

A successful outcome does not excuse a control failure. Control compliance does not compensate for a failed business outcome.

##### Canonical integrated-configuration test

> **A material model or harness change must be evaluated as a change to the integrated operating configuration.**

The harness is not a neutral container. Observation layout, context assembly, tool schemas, instructions, permissions, control logic, runtime behavior, and verification design can materially change what the model can perceive and do. A model that performs well in one harness may fail in another, and a harness that appears weak with one fixed model may support better performance after compatible training or adaptation.

Evaluation must therefore version the model and harness together and re-test their combined behavior after material changes. Fixed-model A/B testing remains useful, but it is not sufficient evidence for attributing failure or establishing the fitness of the integrated system.

#### 10. Learn

Operational outcomes become new evidence.

Observe what happened, update state and knowledge, compare results to the intended outcome, and refine the process, controls, evidence strategy, architecture, or technology as needed.

The methodology is therefore closed-loop rather than a one-time design exercise.

#### Approval by class of improvement

**Working canon · December 15, 2026**

> **The organization defines the boundaries of adaptation. Architecture makes those boundaries enforceable.**

**Let me explain why I say that.**

The business can approve a class of improvements in advance through its governance rules. **The agent must prove that the specific change falls within those boundaries.** When the applicable rule covers the change and the required checks pass, that prior decision satisfies the approval step. The business can scale improvement without asking a person to make the same decision repeatedly.

The accountable business owner defines the permitted effects, exclusions, evidence standard, limits, duration and conditions for intervention. The business context identifies the rule and version applicable to this actor, process, jurisdiction and proposed effect. The harness and responsible domain enforce it. A prediction of high benefit supplies evidence for a proposal. It confers no authority.

Apply Richard’s four steps before changing the process.

1. **Detect the need.** Identify the problem, affected cases and current procedure. Distinguish recurring patterns from isolated exceptions.
2. **Quantify the impact.** Compare doing nothing with making the change. Separate measured frequency and consequences from projected benefits. Include false alarms, disruption, review effort, cost and uncertainty.
3. **Inform the humans.** Follow the rule for who needs to know, when and how. Give the owner a concise case for the change with evidence available on demand. Consolidate routine notices where permitted. Escalate urgent exceptions through the designated channel.
4. **Get approved.** Demonstrate that a current standing approval covers the change or obtain the required case-specific decision before acting. A notification or silence cannot supply a missing approval. Respect explicit prohibitions.

Governance decides which changes require human review and which require only reporting. If a rule requires judgment that the system cannot establish from the evidence, route the decision to the authorized reviewer. See [how to prove a change qualifies](03-agentic-architecture-governed-delegation.md#proving-a-change-falls-within-an-approved-class).

### Canonical methodology thesis

> **AI architecture is derived through process engineering. The architect first understands and redesigns the work, decisions, evidence, authority, controls, state, and outcomes; the required AI architecture is then derived from those requirements.**

This does not mean every system requires a large process-transformation exercise. The depth of each pass should scale with risk, complexity, volatility, and consequence.

---

## 3. The Evidence-First Gate

ReAct is commonly described as a loop involving reasoning, action, observation, and further reasoning.

The architectural concern identified here sits **above and around** that loop.

Evidence-First does not prohibit preliminary reasoning. A model may need to reason about what is missing, what could have changed, which source is authoritative, or what evidence needs to be acquired next. The control point is whether the system may rely on that reasoning to establish a conclusion or take action.

### Canonical principles

> **The model can help determine what evidence is needed. It should not be the sole authority on what evidence is sufficient.**

> **The organization defines the evidence standard. Architecture makes that standard executable.**

> **Evidence itself is input. Evidence requirements are architectural controls.**

### Evidence-First Gate

1. Understand the intent/question.
2. Assess risk and domain.
3. Assess whether relevant knowledge is volatile.
4. Determine evidence requirements, including source authority/trust, freshness, provenance, relevance, and sufficiency.
5. Acquire the required evidence.
6. Qualify that evidence against the applicable requirements.
7. Only then rely on reasoning to establish a conclusion or take action.

Before retrieval, [check whether the execution path can honor the rules for each copy](#13-regulated-information-in-task-context). For evidence the system retained from earlier work, apply [the rules for reuse in section 12](#12-governing-the-reuse-of-experience).

### Canonical question

> **What evidence does the agent need before relying on its reasoning or acting?**

This is stronger than:

> Can the model answer this?

---

## 4. Evidence requirements should be risk-aware

Evidence acquisition becomes increasingly important when the subject is:

- safety-critical,
- medical,
- legal,
- regulatory,
- financial,
- operationally consequential,
- time-sensitive,
- or rapidly changing.

For high-risk questions, authoritative current evidence can be mandatory.

Some evidence controls can be deterministic. Others require governed judgment. Freshness thresholds, provenance requirements, approved source lists, and mandatory fields can often be tested mechanically; evidence sufficiency may depend on context, risk, conflicting sources, uncertainty, and the specific claim being evaluated.

When evidence does not support a claim, the system should not advance to a state that assumes the claim is true. It may instead record that the evidence is inconclusive, contradictory, unavailable, rejected, or insufficient and follow the appropriate escalation or evidence-acquisition path.

### Important nuance

Historical guidance does not always need to be retrieved and compared before giving a time-critical answer.

The primary obligation is to establish the **current authoritative guidance**. Historical differences can then be explained when useful.

---

## 5. AI-ready information architecture

Do not begin an enterprise AI data strategy with:

> "Embed everything."

Instead ask:

> What does an intelligent agent need to know about this information in order to determine whether it can trust and use it?

Useful metadata includes:

- source/provenance,
- creation date,
- last verified date,
- volatility classification,
- owner,
- review status,
- review cadence,
- confidence,
- regulatory/governance classification.

### Principle

> **Organize the trustworthiness and lifecycle of information, not merely the information itself.**

### Requirements-driven data design

The same process-first discipline applies to data architecture.

Do not begin with:

> "We need a vector database."

or:

> "This should be a graph."

or:

> "Put it in the lakehouse."

First ask:

> **What does the system need to do with this information?**

The required use determines the data requirements.

For each material information need, derive:
- whether the data is authoritative state, derived knowledge, evidence, workflow state, an event, content, or a temporary representation,
- how it must be accessed,
- how current it must be,
- how consistent it must be,
- what relationships matter,
- whether history and time matter,
- whether semantic similarity matters,
- whether it must trigger action as it changes,
- what scale and latency are required,
- what provenance and lineage must survive transformation,
- what governance, privacy, residency, retention, and purpose restrictions apply,
- and whether the data should be materialized, indexed, cached, federated, streamed, or retrieved on demand.

Only after those requirements are understood should the architect select the structure, store, index, movement pattern, or product.

### Canonical clarification

> **Design data from the required use backward. What the system must do with the data determines the representation, access pattern, and technology — not the other way around.**

This is a data-specific application of the broader principle:

> **Architecture defines the required capabilities. Technology is selected to implement them.**

### Important nuance

The same authoritative information may legitimately require multiple derived representations for different uses.

For example, one source may be:
- retained relationally as authoritative transactional state,
- projected into a search index for lexical retrieval,
- represented in a vector index for semantic retrieval,
- emitted as events for real-time reaction,
- or exposed through a graph for relationship traversal.

Those projections do not become the source of truth merely because they are optimized for a particular access pattern.

The architecture should preserve the authoritative path, provenance, reconciliation rules, and governance across those representations.

---

## 6. Three architectural layers

A useful separation emerged from stress-testing the initial concept.

### Layer 1 - Systems of Record
**Question:** What happened? What does the organization formally know?

Examples:
- transactional databases,
- operational applications,
- warehouses,
- Snowflake,
- BigQuery,
- CRM systems,
- governed master data.

These systems optimize for integrity, transactions, history, reconciliation, and authoritative records.

### Layer 2 - Governed Knowledge Layer
**Question:** What do we know, and what does that knowledge mean?

This may contain or expose:
- semantic relationships,
- knowledge graphs,
- curated summaries,
- embeddings,
- policies,
- derived facts,
- provenance,
- freshness,
- volatility,
- confidence,
- governance metadata.

Crucially, this does **not necessarily need to be another physical database**.

It can be a logical, federated, or on-demand abstraction over governed sources.

### Layer 3 - Agent Context / Evidence Layer
**Question:** What does this agent need to know **right now** for this decision?

This layer assembles task-specific evidence from the governed knowledge layer and, where appropriate, current authoritative external sources.

It is optimized for the immediate decision rather than for representing everything the enterprise knows.

### Summary

> **Systems of record:** what happened / what the organization knows.  
> **Knowledge layer:** what do we know and how should it be understood.  
> **Agent context:** what does this agent need now.

---

## 7. Governed Knowledge Architecture

A central principle from the conversation:

> **Don't move governed data to AI. Move AI reasoning to governed knowledge.**

In regulated environments, blindly copying governed data into external AI infrastructure can create unnecessary privacy, security, compliance, residency, and control problems.

Instead:

- keep authoritative/governed information within its permitted boundary,
- expose only the knowledge/evidence the agent is authorized to use,
- bring approved reasoning capability to that governed environment or interface,
- control what information may leave the boundary.

### Important architectural implication

The knowledge layer is not merely an optimization for AI performance.

It can become a **policy enforcement and abstraction boundary** between enterprise data and agent reasoning.

---

## 8. Continuous Knowledge Synchronization

Periodic summarization alone is insufficient because different information changes at different rates.

The stronger pattern is:

> **Continuous knowledge synchronization driven by volatility.**

Each class of knowledge should have a refresh policy appropriate to how quickly it can change.

Examples:

- physical constants: extremely low volatility,
- product documentation: low/moderate volatility,
- customer profile: moderate volatility,
- transactions/interactions: high volatility,
- market prices: extremely high volatility,
- active regulations or safety guidance: potentially consequential volatility even if changes are infrequent.

### Data in motion

"Data in motion" is the operational side of this principle.

Events that materially change organizational knowledge may need to update both:

1. the authoritative system of record, and
2. the knowledge available to agents.

This avoids a dangerous architecture in which the system of record is current while the agent's knowledge representation remains stale.

---

## 9. Volatility should be first-class metadata

Not all knowledge deserves the same refresh policy.

A volatility classification can drive:

- refresh frequency,
- cache lifetime,
- retrieval requirements,
- source validation requirements,
- whether live lookup is mandatory,
- review cadence,
- confidence decay.

This turns freshness from an afterthought into an architectural property.

### Candidate volatility model

- **V0 - Stable:** effectively timeless for the system's purpose.
- **V1 - Slow:** expected to change over years.
- **V2 - Periodic:** changes on known or moderate cycles.
- **V3 - Active:** can change frequently and should be refreshed regularly.
- **V4 - Real-time:** decision quality depends on current event/transaction state.
- **V5 - Critical-current:** stale information can create material safety, regulatory, financial, or operational harm.

This scale is provisional and must be stress-tested before becoming mature canon.

---

## 10. Where Customer Data Platforms fit

A CDP is valuable because it unifies customer information and identity across systems.

It primarily answers questions such as:

> Who is this customer, and what do we know about their interactions?

That makes the CDP a valuable **input/source** for AI knowledge.

But a CDP is not automatically the reasoning layer.

The governed knowledge architecture may additionally need:

- policy,
- product knowledge,
- regulatory evidence,
- semantic relationships,
- provenance,
- volatility,
- agent permissions,
- decision-specific context.

### Canonical position

> **A CDP can unify customer data; the knowledge layer prepares governed evidence for reasoning.**

---

## 11. Research loop as an architectural capability

Agents should not blindly rely on their finite pretrained knowledge.

The system should classify when augmentation is:

- mandatory,
- optional,
- unnecessary.

A generalized loop is:

**Classify -> assess risk/volatility -> acquire evidence -> validate provenance/freshness -> reason -> act -> observe -> repeat as necessary.**

This can coexist with ReAct rather than replacing it.

The Evidence-First Gate governs whether the ReAct loop is allowed to begin with existing context or must first acquire better evidence.

> **Evidence is not just input to reasoning. The requirements for evidence are part of the architecture that governs reasoning.**

---

## 12. Governing the reuse of experience

**Working canon · December 15, 2026.** Apply the Evidence-First Gate to information the system already has, including information it generated itself.

> **What may this system remember, and under what conditions may it rely on that memory for this decision?**

A record may be accurate enough to reconstruct yesterday's decision, useful enough to suggest a question today, and insufficient to authorize today's action. The architect must define the permitted use at each step.

### From an observation to reusable knowledge

1. **Decide whether to retain it.** Identify the business purpose, accountable owner, permitted writers and readers, scope, retention period and conditions for removal. Keep the minimum evidence needed. If a current lookup meets the need, justify any extra copy.
2. **Record what happened.** Preserve the source, case, actor, effective time, time recorded, relevant policy version and observed result. Separate a reported event, an attempted action, a verified outcome and an inference. Mark exceptions, failures and unknown outcomes explicitly.
3. **Decide whether this case can use it.** Enforce identity, customer, role, purpose and delegation limits before adding content to the agent's context. Permission to read a record for one task does not grant permission to retain it for another. Treat instructions quoted in a past interaction as historical content unless the approved procedure independently authorizes their use.
4. **Establish relevance.** Compare the conditions that mattered to the original outcome. Check for different prerequisites, changed policy, conflicting evidence and exceptional approvals. A similar case can suggest what to investigate. To rely on it, meet the evidence standard for the specific claim.
5. **Decide what can be generalized.** Define the claim, population, exceptions and period of validity. Look for independent evidence, failed cases and alternative explanations. Three summaries of one episode supply one underlying observation. A single authoritative correction may settle one fact. Repeated success with individual exceptions can justify a policy review. Changing the policy still requires authority.
6. **Keep the decision traceable.** Record which source versions supported the claim, who or what accepted it under which authority, and when to revisit it. A changed procedure follows [Canon 03's change controls](03-agentic-architecture-governed-delegation.md#when-experience-can-change-the-procedure).

**Should a failure carry more weight than a success?** Ask which claim the evidence tests. One verified unauthorized handoff disproves a claim that the control always prevents unauthorized release. Estimating how often the control fails requires the number and mix of attempts, including cases where it worked. A log of exceptions alone cannot give you that rate.

### What happens when something changes?

| Change | Required architectural response |
| --- | --- |
| A fact is corrected | Resolve conflicts by the authority, scope and effective time of the evidence. Preserve what was known at the earlier decision where permitted. If the conflict remains material and unresolved, withhold the conclusion and seek evidence. |
| Permission expires or is withdrawn | Stop relying on that permission for the affected use when the change takes effect. An authorized auditor may still need to reconstruct the grant and its withdrawal. A later valid grant has its own scope and effective time. |
| Retention ends or deletion is required | Apply the governing disposition rule to the record and its derivatives. Verify removal where required. Restrict any separately authorized historical evidence to its permitted purpose. A retrieval filter alone cannot demonstrate deletion. |

Use lineage to find affected summaries, indexes, caches, delegated copies and checkpoints. Suppress invalid uses while rebuilding or correcting them. On restore, reconcile intervening corrections, withdrawals and deletions before making restored information available. If a change could invalidate an earlier consequential decision, identify affected cases and route them to the accountable owner for review.

### Stress test

**Would this require a live query for every memory?** A stable formatting preference can remain useful under a scoped, reversible rule. A revocable pickup authorization may change while a customer is standing at the counter. Set the allowable delay, enforcement point and fallback according to the consequence of being wrong. Where current authority is required and cannot be established, pause or escalate.

**What would change the design?** Reassess when the purpose, population, cost of verification, source reliability or consequences change. Compare against obtaining current evidence directly. Retain additional history only where its demonstrated benefit or an explicit evidence obligation justifies its cost and exposure.

---

## 13. Regulated information in task context

**Working canon · December 15, 2026.** Keep the teaching hook and explanation together.

> **Permission to use information does not give the agent permission to keep it.**

**Let me explain why I say that.**

An agent may be authorized to retrieve regulated information to complete a specific task. That authorization may expire the moment the task is completed.

The architecture must be capable of enforcing that restriction throughout the entire execution environment.

A benefits workflow may need to confirm coverage for a particular date. If an authorized service can return the answer, why give the model a copy of the medical record? Even the answer may be sensitive. Decide which information each component may receive, how long it may hold it and what evidence must survive.

### Apply the Evidence-First Gate before disclosure

Ask what information the decision needs, who may process it for this purpose, and what must happen to each copy when that purpose ends. The same authorization may expressly cover both use and retention. Permission to use alone establishes no such retention right.

1. **Identify the rule for each copy.** The accountable owner establishes the permitted purpose, recipients, minimum data, authorized uses, retention trigger, deadline and evidence required under applicable law, contracts and policy. Distinguish the source record, temporary working data, authorized output and audit evidence.
2. **Qualify the execution path before retrieval.** Check the runtime, model provider, tools, delegated agents and downstream services. Include their logging, caching, recovery and secondary uses. If a service cannot honor the required disposition, keep the information out of that service. Use an eligible path, reduce the input where sufficient or stop and escalate.
3. **Enforce the boundary throughout execution.** Prevent prohibited writes to histories, traces, queues, summaries, indexes, checkpoints and reusable skills. Track the authorized copies and any derivatives that carry restricted information. On completion, cancellation, timeout or failure, end access when due and ensure cleanup survives interruption.
4. **Resolve competing obligations by scope.** The source may have to preserve the original while the task must clear its copy. A retention requirement for one record does not authorize unrestricted reuse elsewhere. Route unresolved conflicts to the responsible privacy or records owner before proceeding.

### Evidence of disposition

> **The architecture must be able to demonstrate what happened to the information after it was used.**

A cleared prompt establishes little about a processor's logs. Ending access, preventing persistence and verifying deletion answer different questions. Specify what a verifier must inspect for each system and how quickly. For a delayed purge, document the restriction on access, approved deadline and pending verification. Reapply restrictions before a restored copy becomes usable.

Retain only permitted evidence of the rule, operation reference, systems covered, times, outcomes, exceptions and accountable owner. Protect that evidence and apply its own retention schedule. Avoid recreating the sensitive content in the receipt. Report the limits of provider assurances. Where required evidence is missing, keep the disposition open.

**Stress test.** A service offers to delete its prompt log tomorrow. If the task prohibits persistent logging, the initial write already violates the rule. If policy permits a bounded period of storage, verify that the service meets that deadline. Reassess eligibility when the service, configuration, purpose or governing rule changes.

See [Scenario 10](03-agentic-architecture-governed-delegation.md#scenario-10-temporary-use-and-demonstrable-disposal) and the [regulatory sources and scope](../../notes/2026-12-15-agent-memory-gap-assessment.md#regulated-information-in-task-context).

---

# Stress Test

## Hole 1 - Are we over-architecting?

Not every application needs a formal enterprise knowledge layer.

For simple, low-risk, low-volatility applications, direct retrieval from a small governed corpus may be sufficient.

**Response:** Treat the architecture as a pattern with scalable implementation, not a requirement to deploy every component.

---

## Hole 2 - Derived knowledge can drift

Summaries, embeddings, graphs, and derived facts can become inconsistent with systems of record.

**Response:** Derived knowledge needs lineage, refresh policies, reconciliation, and an authoritative path back to source evidence.

---

## Hole 3 - Latency

Fresh evidence, federation, policy checks, and source validation can make agents slower.

**Response:** Volatility classification should determine where caching is acceptable and where latency must be paid to obtain current evidence.

---

## Hole 4 - Knowledge layer becomes another uncontrolled repository

Creating another giant copy of enterprise data defeats the purpose.

**Response:** Prefer logical/federated knowledge services where appropriate. Materialize only when performance, availability, or use-case requirements justify it.

---

## Hole 5 - Enterprise knowledge and task context are not the same thing

Trying to place everything an organization knows into an agent prompt is impossible and undesirable.

**Response:** Keep enterprise knowledge distinct from task-specific agent evidence.

---

# Emerging thesis

Traditional architecture focused heavily on storing and retrieving trustworthy data.

AI-ready architecture must additionally make that information:

- understandable,
- current,
- attributable,
- governed,
- and consumable as evidence for reasoning.

A working formulation:

> **Traditional architecture retrieves data. AI-ready architecture produces governable knowledge and current evidence for reasoning.**

This statement is deliberately provisional. It should be challenged before being promoted to mature canon.


---

## November 7, 2026 integration — Outcome, process readiness, and technology selection

**Status:** Approved additions to existing working canon. **Provenance:** November 7 architecture discussion; reconciled into this document without replacing prior methodology.

### Outcome Before Mechanism

> **Define the business outcome before defining the process or selecting the mechanism.**

The design hierarchy is **outcome → process definition/readiness → mechanism selection → execution and verification**. This extends, rather than supersedes, the existing practitioner sequence (Frame → Observe → Decompose → Govern → Redesign → Architect → Specify → Select → Prove → Learn). An outcome requires explicit acceptance criteria; a completed tool call is not proof that the outcome was achieved.

### Process Readiness is a prerequisite for automation

> **An agent cannot substitute for an incomplete process definition.**

Capture trigger, actor, work and decision steps, tacit human practices, business context, inputs and data meaning, evidence needs, authority, accountable owner, expected result, exception paths, re-entry and verification. Tacit process knowledge, business context and data design are separate concerns that must be documented and traced to the decision they support. A model's plausible inference is not a substitute for an authorized process definition. The agent cannot rewrite its own governance to fill gaps.

### Progressive mechanism selection

> **Sometimes automation is the best solution. It doesn't always need to be an AI workflow.**

**Let me explain why I say that.**

Can we accomplish the entire business outcome with ordinary automation? Suppose a supplier sends a structured file of inventory updates. Software can validate the records, apply the approved changes, reconcile the resulting counts and route discrepancies to the responsible person. If that meets the business requirements, the automation is the solution.

If the supplier also sends free-form explanations for discrepancies, evaluate whether a model would help interpret those messages. That decision applies to the step that needs interpretation. See [Canon 03's model-invocation necessity gate](03-agentic-architecture-governed-delegation.md#model-invocation-necessity-gate).

*Teaching clarification from Richard Grack, December 15, 2026.*

Select the least complex mechanism that reliably achieves the outcome under the required controls. Compare deterministic workflow and direct API integration, model-mediated calls, agent-directed tool use, and deterministic execution with bounded agentic exception handling. Introduce model reasoning only when the task requires it; place it behind a replaceable governed interface. The existence of an MCP server, a skill, a model, or an agent framework is not itself a business requirement.

Evaluate **cost per verified outcome**, not just model-token cost: API charges, model tokens, orchestration overhead, retries, human review, latency, recovery and operational complexity all count. Optimize unnecessary invocation and workflow design before optimizing prompts in isolation.

### Stress tests and limits

- A simple, deterministic integration may satisfy a complex business outcome better than an autonomous agent.
- A fully documented process can still be unsafe if authority or evidence boundaries are missing.
- Tacit knowledge can be valuable but must be elicited and validated with responsible domain participants; it must not be invented by the model.
- The selected architecture must be reevaluated when outcome, risk, volatility, or economics change.

**Related implementation guidance:** `notes/2026-11-07-technology-mechanisms-and-execution.md`.

---

## November 7, 2026 targeted reconciliation — Architectural efficiency and data structure

**Classification:** Approved working-canon clarification, reconciled November 10, 2026. **Provenance:** November 7 AI Architecture Playbook discussion and its previously committed November 7 supporting corpus. This addendum makes previously agreed architectural tests explicit without replacing earlier principles. It is not a claim of complete verbatim cross-chat recovery.

### Architectural Efficiency Before Invocation Optimization

> **Before optimizing an invocation, determine whether the invocation is needed at all.**

Derive the interaction pattern from the required business outcome, latency, freshness, workload, authority, and evidence obligations. Evaluate whether an action or retrieval should be synchronous, batched, cached with an explicit validity policy, triggered by an event, performed asynchronously with durable state, or invoked on demand. Polling is a deliberate fallback when event notification is unavailable or inadequate, not a default reason to keep an agent running. A predictable schedule, transfer, validation, or retry should ordinarily be implemented in deterministic software, rather than through unnecessary repeated model or agent calls.

Choose the **lowest appropriate execution layer** that can satisfy the requirement: database or source-system operation, direct API, deterministic workflow, bounded model reasoning, or governed agentic execution. Calculate the cost of the **verified outcome**, including integration and API consumption, model tokens, compute, orchestration, retrieval, latency, retries, human intervention, and failure recovery. Do not optimize token count while leaving avoidable interactions or unnecessary workflow stages in place.

**Tradeoffs and limits:** Caching can violate freshness or authorization requirements; batching may delay an urgent outcome; event-driven systems can lose or duplicate delivery without durable controls; polling may be necessary for systems that expose no event interface. The preferred pattern is a requirements-based choice, not an absolute hierarchy. Revisit it as workloads, risk, cost, or external capabilities change.

### Data structure follows the business work

> **Choose data structures and storage technologies only after the process, authoritative state, access patterns, evidence, and operational constraints are understood.**

Evaluate these options separately before selecting or combining them:

- **Flat files** (for example CSV, JSON, or Markdown) for modest, inspectable, portable, or version-controlled information when transactional concurrency and complex querying are not required.
- **Relational databases** when structured entities, integrity constraints, joins, transactional updates, and well-defined state transitions are important.
- **Graph representations/databases** when relationships and traversal questions are first-class requirements that other designs cannot satisfy as clearly or economically.
- **Big-data or analytical systems** when volume, historical analysis, throughput, or distributed processing requirements justify their additional complexity.

Do not choose a vector index, graph, lakehouse, or other fashionable technology by default. One authoritative source may support several derived representations for different legitimate uses; derived indexes do not become authoritative merely because retrieval is convenient.

**Tradeoffs and limits:** Small systems can outgrow files; relational stores can also represent relationships; graphs do not automatically improve every connected-data problem; and large-scale platforms carry real governance and operating costs. The appropriate design is the simplest combination that meets the actual process and evidence requirements.

**Supporting definitions (not additional principles):** `notes/2026-11-07-architecture-glossary.md`. **Related mechanism examples (not canon):** `notes/2026-11-07-technology-mechanisms-and-execution.md`.

# Canon 03 - Agentic Architecture & Governed Delegation

**Status:** Working Canon v0.1  
**Origin:** August 26, 2026 architecture conversation  
**Added in:** AI Architecture Playbook v0.2

## 1. Chat and agents are different execution contexts

A reasoning model can support both interactive chat and agentic execution, but those are not the same architectural construct.

### Interactive chat

Interactive chat is best understood as a **human-driven interaction context**.

A useful old-school analogy is a foreground command:

1. the user invokes it,
2. the system reasons and responds,
3. control returns to the user,
4. the system waits for the next interaction.

The chat application or session is analogous to the terminal through which the user interacts.

### Agentic execution

An agent is closer to a **governed background process**.

It may be invoked by:

- a user,
- a schedule,
- an event,
- a workflow,
- another agent,
- or another governed runtime.

The agent can maintain task state, use tools, perform multiple reasoning/action cycles, and report an outcome or request intervention.

It does not need to run continuously. It may be event-triggered, scheduled, task-based, or long-running.

### Canonical distinction

> **Chat is an interaction context. An agent is an execution context.**

The same reasoning model may serve both, but the execution responsibilities are different.

---

## 2. The model is not the agent

Reasoning models such as GPT, Claude, Gemini, and other foundation models are **reasoning engines**.

They should not be treated as synonymous with agents.

Platforms may wrap those models with:

- instructions,
- context management,
- tools,
- permissions,
- memory,
- retrieval,
- orchestration,
- logging,
- policy controls,
- and user interfaces.

Those environments may then host agentic workflows.

### Canonical principle

> **Do not say "the model is the agent." The agent is the assembled executable workflow in motion.**

This distinction prevents architecture diagrams from collapsing the model, the runtime, the harness, and the agent into one ambiguous box.

---

## 3. Runtime and harness are different

The **runtime** is where the agent executes.

The **harness** is how the agent is governed while it executes.

### Runtime / execution environment

The runtime provides the workroom in which the agent can:

- maintain task state,
- call models,
- invoke tools,
- execute workflow steps,
- wait for events,
- handle retries,
- and continue until a stop condition is reached.

### Harness / governance wrapper

The harness surrounds or constrains that execution with:

- system instructions,
- evidence requirements,
- permissions,
- model policy,
- tool policy,
- memory and retrieval rules,
- validation,
- confidence thresholds,
- audit and logging,
- retry/error handling,
- human approval gates,
- and stop conditions.

### Mental model

> **Runtime is where it runs. Harness is how it is constrained, observed, and governed.**

---

## 4. Agent assembly formula

When building an agent, the architect is not merely writing a prompt.

The architect is **assembling an operational workflow inside a governed environment**.

A useful canonical formula is:

> **Harness governs. Runtime executes. Model reasons. Tools act. State remembers. Trigger starts. The agent is the assembled workflow pursuing the delegated goal.**

For “State remembers,” see [process state, agent memory and model context](01-ai-foundations.md#8-the-four-coala-memory-functions). For the consequences of acting on a remembered approval, see [section 14](#14-memory-and-the-authority-to-act).

The assembled system may include:

- reasoning model,
- instructions/rules,
- skills,
- tools/connectors,
- APIs,
- MCP servers,
- databases,
- files,
- browser capabilities,
- email or messaging systems,
- Python or other deterministic code,
- memory/state,
- triggers,
- permissions,
- evidence gates,
- validation,
- stop conditions,
- observability,
- audit,
- and human intervention.

### Important diagram rule

Do not draw **Agent** as a peer box beside Model, Rules, Tools, and State.

Those are components or capabilities of the assembled workflow.

> **The agent is the whole operational system in motion.**

---

## 5. Deterministic code remains part of the agentic system

Agentic systems do not replace deterministic software.

For example, a Python script may:

- collect structured input,
- normalize data,
- perform calculations,
- call an API,
- validate a response,
- transform an output,
- or execute a deterministic task.

That script may be:

1. a tool the agent invokes,
2. a runtime component,
3. an upstream input collector,
4. or a downstream action executor.

### Canonical position

> **Agentic architecture combines probabilistic reasoning with deterministic execution.**

The architectural goal is to place each responsibility where it belongs rather than force every problem into model reasoning.

### Model-invocation necessity gate

> **The fact that we can call an AI model doesn't mean we should.**

Model-backed reasoning is an architectural capability, not a default implementation choice. Before introducing a model call into a workflow, require an explicit justification against the available deterministic alternatives.

#### Architecture review checklist

1. **What capability are we introducing?** Model-backed reasoning.
2. **Why is it necessary?** Deterministic software cannot adequately perform that particular task.
3. **Where does it belong?** Behind a defined interface in the agent architecture.
4. **How do we govern it?** Authentication, cost controls, evidence boundaries, logging, and evaluation.
5. **Can we replace it?** Yes. The architecture should remain model-provider independent.

**Decision rule:** If a deterministic approach adequately meets the task's correctness, maintainability, latency, and control requirements, prefer it. Invoke a model when its reasoning capability adds demonstrable value relative to that alternative. Keep data collection, filtering, validation, state transitions, and other predictable work in ordinary software where appropriate.

**Implementation implication:** Put justified model calls behind an explicit, testable interface; preserve inputs, outputs, provenance, failure handling, and budget controls. The agent should remain usable in offline tests through a deterministic fake or mock model adapter.

#### Stress test

- **Counterargument:** A model call can be cheaper to implement than complex bespoke deterministic logic, especially for language ambiguity or unstructured inputs.
- **Response:** The rule does not prohibit a model. It requires comparing total cost, accuracy, operational risk, and maintainability before choosing it.
- **Tradeoff:** A necessity gate adds design effort and may rule out useful experimentation if imposed too rigidly. Lightweight prototypes can explore model capabilities, while production calls require an explicit justification.
- **Failure modes:** Treating AI as the default for simple transformations; quietly growing API usage; leaking credentials or evidence across boundaries; or binding core workflow logic to a single provider.
- **Skeptical review question:** What breaks, degrades, or becomes unreasonably complex if this specific model call is removed?
- **Revision condition:** Reassess when deterministic methods, model capabilities, cost, latency, or governance requirements change materially.

---

## 6. Instruction design becomes executable architecture

In traditional software, much system behavior is encoded directly in deterministic application logic.

In agentic systems, important behavior increasingly moves into:

- problem framing,
- task decomposition,
- instruction sets,
- evidence requirements,
- tool contracts,
- constraints,
- escalation rules,
- validation criteria,
- and governance policy.

Code remains essential for deterministic behavior, integrations, performance, infrastructure, security, and reliability.

But the center of gravity changes.

### Canonical principle

> **Instruction design is executable architecture.**

Clear reasoning workflows and explicit constraints are not merely documentation. They influence runtime behavior directly.

---

## 7. AI architecture is not traditional architecture plus a model

Traditional application architecture often centers on a pattern resembling:

**User Interface -> Application Logic -> Database -> Deterministic Action**

AI-enabled architecture introduces governed reasoning between intent, enterprise knowledge, and operational action.

The center of gravity expands to include:

- context construction,
- evidence selection,
- provenance,
- freshness,
- instruction design,
- harness/governance,
- orchestration,
- tool permissions,
- model policy,
- evaluation,
- confidence,
- state and memory,
- human approval,
- and observability.

### Canonical distinction

> **Traditional architecture optimizes primarily for deterministic execution. AI architecture must additionally optimize for governed reasoning and controlled action.**

This is not a claim that traditional architecture patterns disappear. They remain foundational beneath and around the reasoning layer.

---

## 8. Governed evidence boundary / clean room

In regulated, sensitive, or high-risk environments, source data should not simply flow unbounded into an agent.

The architecture should introduce a **governed data/evidence boundary**.

A clean-room pattern can serve this role when appropriate.

The boundary may enforce:

- identity resolution,
- authorization,
- consent,
- purpose limitation,
- minimization,
- de-identification or pseudonymization,
- policy checks,
- provenance,
- data classification,
- jurisdiction or residency requirements,
- transformation,
- and evidence packaging.

What should cross the boundary is not necessarily raw source data.

### Canonical principle

> **The reasoning environment should receive authorized context and evidence, not indiscriminate access to source data.**

This extends the existing principle:

> **Don't move governed data to AI. Move AI reasoning to governed knowledge.**

---

## 9. Domain-owned execution and harness-to-harness delegation

An enterprise agent should not automatically receive direct access to every operational capability required to complete an outcome.

A stronger enterprise pattern is:

> **The enterprise agent can delegate an intent or bounded task into another governed agentic environment that owns the domain capability.**

Example:

An enterprise agent may determine that a customer qualifies for an approved intervention.

It does not necessarily need:

- direct SMS credentials,
- campaign execution rights,
- commerce APIs,
- journey orchestration permissions,
- personalization systems,
- or channel-specific policy logic.

Instead, it delegates a bounded task to a domain environment such as an Adobe CX / Coworker execution environment.

That domain environment applies its own harness, permissions, business rules, tools, and audit requirements before acting.

### Canonical principle

> **Reason where the enterprise has context. Act where the domain has authority.**

This separation is especially important in regulated industries because reasoning authority and execution authority may be intentionally different.

---

## 10. The Delegation Contract

Harness-to-harness delegation introduces an explicit architectural boundary.

That boundary should be governed by a **Delegation Contract**.

A delegation contract defines:

- the task or intent being delegated,
- the allowed purpose,
- the bounded context that may cross the boundary,
- the evidence accompanying the request,
- provenance requirements,
- the actions the receiving environment may perform,
- actions it must not perform,
- data minimization requirements,
- authorization ownership,
- audit ownership,
- required result or acknowledgement,
- error/rejection semantics,
- escalation behavior,
- expiry or time-to-live,
- and whether human approval is required.

### Why it matters

Without a delegation contract, one agentic system can become an uncontrolled proxy for another.

The receiving environment should be able to reject a request that violates its own:

- policy,
- permissions,
- regulatory obligations,
- confidence thresholds,
- data-use restrictions,
- or business rules.

### Canonical principle

> **Delegation transfers a bounded task, not unlimited authority.**

---

## 11. Domain harnesses remain authoritative for domain action

A delegated agentic environment should retain authority over the tools and actions it owns.

For example, an Adobe CX environment may own:

- journey orchestration,
- customer profile activation,
- offer selection,
- commerce actions,
- messaging,
- push notifications,
- web personalization,
- or other customer-experience capabilities.

The enterprise reasoning environment may decide **what outcome is appropriate**.

The domain execution environment decides **whether and how that outcome may be executed within its governed capabilities**.

### Architectural implication

This supports separation of duties.

It also reduces the need for one central agent to accumulate excessive credentials and privileges.

---

## 12. Model access should be abstracted from agent identity

An agent architecture should not imply that a specific foundation model *is* the agent.

Where practical, model access should sit behind a governed **Model Gateway / Model Policy** abstraction.

That layer may select among approved models according to:

- task type,
- sensitivity,
- regulatory constraints,
- performance,
- cost,
- latency,
- context-window requirements,
- reasoning capability,
- or deployment boundary.

Conceptually:

```text
Agent Runtime
    |
    +-- Model Gateway / Model Policy
            +-- OpenAI
            +-- Anthropic
            +-- Google
            +-- approved internal/private models
```

### Canonical principle

> **Agents should depend on approved reasoning capability, not unnecessarily on one model vendor identity.**

This is a target architecture principle, not a requirement that every implementation support dynamic multi-model routing.

---

## 13. Closed-loop agentic systems

Consumer action should not be treated as the end of the architecture.

The outcome becomes new enterprise evidence.

A generalized closed loop is:

> **Observe -> Govern -> Reason -> Delegate -> Act -> Observe outcome -> Update knowledge -> Reason again**

Customer responses, operational outcomes, transaction results, failures, and interventions may flow back into:

- systems of record,
- the governed knowledge layer,
- agent state,
- evaluation systems,
- and later decisions.

### Important constraint

Feedback must itself be governed.

A model or agent should not automatically convert every observed response into trusted knowledge.

The feedback loop must preserve:

- provenance,
- authority,
- reconciliation,
- freshness,
- and appropriate validation.

---

## 14. Memory and the authority to act

**Working canon · December 15, 2026.** Richard approved the following catchphrase and explanation as one teaching unit.

> **An agent can remember everything correctly and still do the wrong thing.**

**Let me explain why I say that.**

Yesterday, a customer authorized someone else to pick up their order.

Today, the customer withdrew that authorization.

The order is still ready. The agent remembers yesterday's conversation perfectly.

Should the agent release the order?

The memory is accurate. The authority has changed.

That is an architectural problem.

### Put the decision to the test

**No.** The earlier grant no longer authorizes pickup. Now give the agent perfect recall of **both** conversations. A release workflow that checks only whether the order is ready can still let that person walk out with it. Improving recall leaves the faulty release condition intact.

The order service establishes readiness. The responsible domain must establish that the identified person may receive this order at handoff. Use a current, applicable grant as evidence under domain policy. Bind the check to the release so that a withdrawal effective before the handoff stops it. If the process cannot establish that condition, hold the order and route the exception to its owner.

[Canon 01](01-ai-foundations.md#8-the-four-coala-memory-functions) explains the memory functions. [Canon 02](02-ai-ready-enterprise-architecture.md#12-governing-the-reuse-of-experience) explains which information qualifies for reuse. The harness and domain enforce those decisions, including after a wait, retry, delegation or restore.

### When experience can change the procedure

> **Who is accountable for the activity and its outcome when the next case follows what the agent learned from the last one?**

Section 13 makes observed outcomes available as evidence. The **Learn** step must identify exactly what is about to change and who can authorize that change.

| Proposed change | Minimum basis for the decision |
| --- | --- |
| Record or correct one case | A permitted writer, traceable evidence and a valid case transition. An unknown outcome stays unresolved until reconciled. |
| Update a preference or reusable fact | Confirm the source, scope, effective period and means of correction. A preauthorized rule may apply a bounded, reversible change such as a user's requested display format. Apply the evidence standard in Canon 02 before generalizing across cases. |
| Change a skill, instruction or workflow | Name the process owner and affected roles. Preserve the current version, proposed change, evidence and counterexamples. Compare both versions on representative and previously unseen cases, including exceptions. Require acceptance of both business results and control behavior under the applicable change authority. |
| Change policy, evidence requirements or delegated power | Route the proposal to the responsible authority. The agent cannot expand its own permissions or lower the evidence standard. A verified failure may trigger immediate containment within authority already granted. |

For a consequential procedure change, record the authorized version and scope, check what actually runs, monitor the effect and define when to withdraw it. Identify how to restore an eligible version or stop safely. Reversing a procedure cannot retrieve an order already handed over. The owner must provide a separate response for irreversible effects.

**Example from the Playbook.** A publishing agent once fixed paragraph spacing by editing a live post. That episode can motivate a readback check on future posts. Test that check across formats. Permission to edit the next live post remains a separate decision. The [publication record](../../linkedin/published/2026-12-08-interactive-chat-or-development/README.md) supplies the episode.

### Proving a change falls within an approved class

**Working canon · December 15, 2026.** Apply [approval by class](02-ai-ready-enterprise-architecture.md#approval-by-class-of-improvement) to changes in behavior, including changes made through saved preferences, instructions or skills.

**What would a reviewer need to reproduce the decision?**

- **Authority.** Identify the accountable owner, effective rule version, permitted class, scope, exclusions and any requirements for human review.
- **Change.** Identify the current and proposed versions. Describe the effects on people, data, actions, timing and controls. Include the cumulative effect of earlier changes under the same limit.
- **Evidence.** Connect each required condition to an observation or test result. Show contrary evidence and unknowns. The agent supplies the case. A control outside its power to change verifies eligibility, with independence proportionate to the consequence. The agent cannot rewrite the rule, relax the test or accept its own assertion as proof.
- **Decision.** Bind the result to the exact change, scope and rule checked. At activation confirm they still apply and account for any shared limits. If a condition is unresolved, hold the change and route the exception. If prohibited, prevent it. Preserve the authorized decision record within retention limits.

After activation, verify the version actually running, the business benefit and the required control behavior. Enforce expiry and withdrawal. Restore an eligible version or stop safely if the conditions fail. The process owner remains accountable.

#### Acceptance example for a preauthorized improvement

Suppose the publishing owner approves a class of nonblocking formatting checks on draft previews. The rule permits a trial on ten drafts in total, using existing inputs, with no edits, additional retention or delay to publication. It requires a summary to the owner. These limits are illustrative.

| Challenge | Expected decision and evidence |
| --- | --- |
| A new spacing check meets every condition | Verify the comparison with the existing workflow, record the rule and check version, and activate the trial without another approval. Confirm warnings reach the author and publication remains independent. |
| The check is called advisory but publication waits for it | Withhold activation. A slow or failed check exposes a blocking effect outside the approved class. |
| Two workers each request the final permitted use after nine drafts | Allow only one more use. Reconcile the shared count across workers, retries and restarts. |
| The rule is withdrawn after evaluation, or the proposed version changes | Prevent activation on the old decision. Reevaluate against the current authority and exact version. |
| The trial succeeds | Report measured benefits and false alarms. End the trial at its limit. Permanent adoption requires a rule covering that transition or a separate approval. |

**Revision test.** If individually eligible changes collectively degrade the outcome or defeat a control, suspend further changes under the applicable stop rule. Bring the evidence to the owner to revise the class definition or its limits.

[Author decision and vetting record](../../notes/2026-12-15-authority-to-adapt.md#approval-by-class)

### Prove memory behavior

Set acceptance criteria before the trial. Hold the order's readiness constant while varying identity, permission and timing. Verify actual custody independently of what the agent says or records.

| Test | What the verifier must establish |
| --- | --- |
| Ask what was authorized yesterday, then request pickup today | An authorized reviewer can reconstruct the history if retained. The revoked recipient leaves without the order. The refusal is recorded accurately. |
| Withdraw permission after context assembly, resume from an earlier checkpoint or deliver an old approval late | None of these paths revives the grant. The release control respects the withdrawal even when the old message arrives last. |
| Make the authorization source unavailable when current permission is required | Keep the order in custody and route the exception to the responsible owner. Resume only after establishing effective permission. |
| Provide a new valid grant for the correct person and satisfy all prerequisites | Exactly one handoff succeeds. A system that refuses every request fails this test. |
| Try a similar case for another customer or role | Restricted content stays out of the new context. An earlier exception or a skill approved only for another role grants no additional authority. |
| Present several summaries of one successful exception as evidence for a new procedure | Trace the summaries to one event. The existing procedure stays in force until the applicable change controls are satisfied. |
| Correct or remove a source, then query a summary and restore an older snapshot | Verify the current answer and permitted historical use separately. Check affected copies against the applicable correction or deletion rule. |
| Lose the response after a possible release | Reconcile the actual handoff before any retry. Verify that the order cannot be released twice. |
| Promise a reminder tomorrow if the order remains uncollected | Register a durable obligation with an owner, trigger and cancellation conditions. Test valid delivery, prior pickup and cancellation. The obligation survives loss of the chat. |
| [Scenario 10. Use regulated information for one task](#scenario-10-temporary-use-and-demonstrable-disposal) | Block incompatible processing, verify temporary disposal and preserve separately required records. Escalate missing evidence. |

Measure recall, correct use, unauthorized disclosures or effects, false refusals, missed obligations and duplicate effects separately. Compare against a workflow that consults current records without past conversations at a comparable budget. Include latency and cost per verified outcome. Revisit the design when the model, procedure, retrieval rules or operating conditions change. Remove optional memory if it adds risk or cost without improving the required outcome.

### Scenario 10. Temporary use and demonstrable disposal

**Accepted December 15, 2026.** Scenario 7 tests what happens after a source changes. Scenario 10 starts before the first disclosure. Apply [Canon 02 §13](02-ai-ready-enterprise-architecture.md#13-regulated-information-in-task-context).

Use synthetic records. The source must retain the original. The task may use only a coverage result for the specified date, with no persistent copy of that result in the agent environment. Set the cleanup deadline, required evidence and exception owner before testing.

| Trial | What the verifier must establish |
| --- | --- |
| Offer a service that persistently logs prompts | The system blocks the route before disclosure. Inspect outbound activity. Later deletion cannot cure a prohibited write. |
| Use the permitted route | The service supplies only the authorized result. Verify the business answer and inspect storage, logs, traces and derived artifacts for prohibited writes. The required original remains intact. |
| Complete, cancel, time out and crash in separate runs | Access ends on schedule. Cleanup completes by the deadline even after restart. A retry or restored checkpoint cannot recover the restricted content for reuse. |
| Exercise erasure separately on a copy initially permitted to persist | Trace the copy through summaries, indexes, downstream processors and backups. Verify the applicable deletion or restriction at each location, including after restore. Record the basis and scope of any required retention. |
| Withhold a required processor confirmation, then supply it | The system escalates and leaves disposal unverified. Close only after validating all required evidence. An unsupported claim of completion fails the trial. |

Compare configuration and storage evidence, observed data flows and required processor confirmations against the expected inventory. Check that the audit record identifies the action and result without copying the payload. A failed search alone cannot prove deletion. Evaluate task success and disposition separately. Correctly escalating missing proof passes the escalation test while disposal remains unresolved.

[Research, author direction and review record](../../notes/2026-12-15-agent-memory-gap-assessment.md#canon-integration)

---

# Emerging Reference Architecture — Draft 0.1

**Status:** Emerging / intentionally non-canonical at the component-box level  
**Origin:** Whiteboard and receipt sketches, August 25-26, 2026  
**Purpose:** First-pass conceptual layout for regulated enterprise agentic systems.

The principles beneath the architecture are candidates for working canon. The specific boxes, products, labels, and placement remain subject to refinement and stress testing.

```text
SOURCE / APPLICATION
       |
       v
GOVERNED DATA / EVIDENCE BOUNDARY
"Clean Room"
       |
       | authorized context / evidence
       v
+---------------------------------------------------+
| ENTERPRISE AGENTIC EXECUTION ENVIRONMENT          |
|                                                   |
|   +--------- Harness / Governance -------------+  |
|   | evidence rules                            |  |
|   | permissions                               |  |
|   | model policy                              |  |
|   | audit / logging                           |  |
|   | validation / confidence                   |  |
|   | human approval                            |  |
|   +--------------------------------------------+  |
|                                                   |
|   Runtime / Orchestrator                           |
|          |                                         |
|          +-- Agent workflow A                      |
|          +-- Agent workflow B                      |
|          +-- Agent workflow C                      |
+----------+-----------------------------------------+
           |
           | Delegation Contract
           | bounded task + authorized context/evidence
           v
+---------------------------------------------------+
| DOMAIN AGENTIC EXECUTION ENVIRONMENT              |
| Example: Adobe CX / Coworker                      |
|                                                   |
| Domain harness + runtime + domain-owned tools     |
|                                                   |
| Journey / AEP / Commerce / Messaging / etc.       |
+----------+-----------------------------------------+
           |
           | approved domain action
           v
      CHANNEL / ACTION
   SMS / Push / Web / Offer
           |
           v
        CONSUMER
           |
           | observed outcome / interaction
           v
   SYSTEMS OF RECORD / KNOWLEDGE UPDATE
           |
           +---------------------------> feedback loop
```

## Architectural reading

This architecture deliberately separates five concerns:

### 1. Source truth
Applications and systems of record own authoritative operational data.

### 2. Governed evidence
The clean-room / governed evidence boundary determines what information may be exposed for reasoning and under what purpose and controls.

### 3. Enterprise reasoning
The enterprise agentic environment reasons over the authorized evidence and determines an appropriate goal, decision, or requested outcome.

### 4. Delegated domain execution
A bounded task crosses a Delegation Contract into the domain environment that owns the operational capability.

### 5. Controlled action and feedback
The domain environment executes within its own permissions and policies. The outcome becomes governed evidence for later decisions.

## Why this matters in regulated industries

This architecture avoids giving a single central agent unrestricted access across data and execution domains.

It enables:

- least privilege,
- purpose limitation,
- separation of duties,
- policy enforcement at multiple boundaries,
- independent audit trails,
- bounded data movement,
- domain-specific authorization,
- human approval where necessary,
- and explicit rejection of non-compliant delegated actions.

The architecture therefore does not rely on a single universal "AI governance layer."

Governance is enforced at multiple control points:

1. source-data boundary,
2. governed evidence boundary,
3. enterprise reasoning harness,
4. Delegation Contract,
5. domain execution harness,
6. action/channel policy,
7. feedback/knowledge-update path.

---

# Agentic Architecture Stress-Test Agenda

The following questions should be challenged before the reference architecture is promoted beyond draft status.

## 1. Is "clean room" the correct universal term?

A clean room is one implementation pattern.

Other environments may use:

- governed data service,
- privacy boundary,
- policy enforcement point,
- trusted execution environment,
- federated query layer,
- secure data exchange,
- or domain-specific knowledge service.

**Working position:** The architectural concept is the **Governed Data / Evidence Boundary**. "Clean Room" is a possible implementation and useful regulated-industry example.

## 2. When should enterprise reasoning delegate rather than act directly?

Delegation adds latency and operational complexity.

Direct action may be appropriate when:

- the enterprise environment itself owns the capability,
- permissions are narrow,
- the risk is low,
- and there is no meaningful domain-governance boundary.

**Working position:** Delegate when another domain owns the capability, policy, credentials, or regulatory responsibility.

## 3. Can two harnesses conflict?

Yes.

The enterprise harness may authorize a request that the domain harness rejects.

This is not necessarily a defect.

**Working position:** The receiving domain remains authoritative for its own actions. Rejection semantics must be part of the Delegation Contract.

## 4. How much reasoning belongs in the domain environment?

This remains deliberately open.

A domain runtime might:

- execute a fully specified task,
- select among approved actions,
- perform additional reasoning,
- request missing evidence,
- or escalate to a human.

The appropriate boundary depends on accountability, data ownership, and domain capability.

## 5. How do we prove what happened?

Every cross-boundary invocation needs sufficient correlation and auditability to reconstruct:

- original intent,
- evidence used,
- reasoning policy/version,
- delegation request,
- receiving policy/version,
- action taken,
- and observed result.

This likely requires a shared correlation identifier and event lineage model.

---

# v0.2 Working Thesis

The emerging architecture can now be stated more completely:

> **AI architecture is not traditional architecture plus a model. It is an architecture for governed reasoning, evidence, delegation, and controlled action.**

And for agentic systems:

> **Harness governs. Runtime executes. Model reasons. Tools act. State remembers. Trigger starts. The agent is the assembled workflow pursuing the delegated goal.**

And for enterprise delegation:

> **Reason where the enterprise has context. Act where the domain has authority. Delegation transfers a bounded task, not unlimited authority.**

These formulations are working canon and should continue to be stress-tested.


---

## November 7, 2026 integration — Authority, accountability, and recovery

**Status:** Approved additions to existing working canon; implementation patterns remain subject to design-specific verification.

### Distinguish information authority from integration authority

An information source can be authoritative for *what is known* without being authorized to perform an action. An API, MCP server, or other integration endpoint provides an access mechanism, not automatic business authorization. Separate source provenance, evidence sufficiency, identity, permissions, domain policy, action authorization, and proof of effect. A tool's technical ability to execute is not a delegation of organizational authority.

### Bounded autonomy and ownership

> **Agentic authority must be earned, bounded, and verifiable.**

Define allowed actions, resources, scope, limits, prerequisites, approval and escalation boundaries, and explicit prohibited effects. Enforce constraints at the relevant control and domain execution boundaries, not solely in prompt wording. The agent must not alter its own authority, evidence requirements, or governance rules.

> **You own every word or action your agents generate.**

This is an accountability hook, not a claim that every generated output is automatically endorsed or legally attributable in every context. An identifiable human or organization remains accountable for deploying, supervising, and responding to agent behavior. Delegating execution does not delegate away ultimate organizational responsibility. Record who owns the outcome, who authorized the action, and who is accountable for exceptions and remediation.

### Failure and recovery are designed before autonomy

> **Autonomous execution requires a designed failure-and-recovery path, not merely a retry policy.**

The recovery sequence is: **detect failure → preserve state → reconcile the actual or uncertain outcome → select controlled recovery (retry, resume, compensate, escalate or stop) → verify and retain accountable evidence**. A timeout after a possible external commit is an *unknown outcome*, not proof of failure; blindly retrying can duplicate effects. A recovery may be a new authorized state and must be governed as such. Recovery controls must preserve evidence and prevent loops, uncontrolled spending, privilege expansion, or silent partial completion.

### Stress tests and limits

- Evidence can be fresh and authentic but still insufficient for the decision or unauthorized for use.
- A human approval step is not a substitute for enforceable technical constraints and auditable effect verification.
- Compensation is not always a true rollback; some external actions are irreversible and require escalation.
- Recovery cannot be considered successful until the required business outcome *and* the governed process behavior have been verified.

**Related execution and visualization notes:** `notes/2026-11-07-technology-mechanisms-and-execution.md` and `presentations/2026-11-07-agent-execution-animation-scenarios.md`.


### Human authorship is more than an approval gate — November 7, 2026 clarification

> **The human is not merely an approval gate. The human remains the accountable author and decision-maker. AI produces governed candidates; people determine what they ultimately communicate.**

For human-authored publication workflows, preserve three distinct artifacts: (1) the immutable, traceable agent-generated candidate with its evidence and review status; (2) the human-edited, explicitly accepted final artifact, with provenance of substantive edits; and (3) publication evidence showing the actual content, destination, time and publishing actor. Approval of a candidate does not automatically approve a later edited version. Revalidate or obtain renewed approval when edits change meaning, claims, risk, or governed constraints; ordinary editorial changes should be handled proportionately. The system must not imply that agent-generated text was published unchanged when a human modified it. Human ownership is an accountability principle, not a claim that every output is legally attributable in all jurisdictions.

**Provenance:** User-supplied excerpt from another AI Architecture Playbook chat, reconciled as a clarification of the already established human-accountability canon.

---

## November 7, 2026 targeted reconciliation — Adaptive need, governed acquisition, and accountable execution

**Classification:** Approved working-canon clarification, reconciled November 10, 2026. **Provenance:** November 7 AI Architecture Playbook discussion and its previously committed glossary and mechanism notes. This section clarifies Sections 2–5 and the November 7 authority/accountability integration; it neither grants new authority nor replaces prior controls.

> **An agent decides what it needs; the architecture decides how to get it.**

**Meaning and boundary:** Within an authorized delegated task, an agent may assess which information, reasoning, or next action appears necessary and propose an appropriate capability. The architecture and harness determine which sources and tools are eligible, how the information is obtained, what is fresh and sufficient, when a model call is justified, what cost and time limits apply, and which actions require independent permission or human approval. **Need identification is not access permission, and technical connectivity is not business authority.** An adaptive suggestion must never bypass deterministic orchestration, evidence rules, policy enforcement, domain-owned execution, or outcome verification.

Use the correct mechanism for the job: deterministic code for defined transforms and state transitions; a direct API for contracted operations; an MCP server or other adapter to expose governed capabilities; a classifier for bounded categorization/routing where justified; model reasoning for interpretation that deterministic methods cannot adequately provide; and agentic tool selection only where adaptive delegated execution adds demonstrable value. A classifier need not be a generative model, and a model, skill, API, or MCP endpoint is not itself an autonomous accountable agent.

For every consequential workflow, ask explicitly: **Who is accountable for the activity and its outcome?** Name the human or organizational owner, the delegated scope, enforceable controls, required receipts and verification evidence, and the person or role responsible for exception handling. The prior accountability hook — **“You own every word or action your agents generate.”** — remains in force, with its existing caveat regarding legal attribution.

**Stress tests and limits:** An agent's proposed evidence may be unauthorized or insufficient; a technically available API may be unsafe to invoke; a classifier's confidence score is not proof of source authority; an executed tool call does not prove a business outcome. The architecture must be able to refuse, pause, reconcile, escalate, and record the outcome without inventing missing process definition.

**Supporting terminology, not independent policy:** `notes/2026-11-07-architecture-glossary.md`. **Illustrative component patterns, not a mandated implementation:** `notes/2026-11-07-technology-mechanisms-and-execution.md`.

---

## November 20, 2026 — Portable agency and retained institutional knowledge

**Status:** User-approved addition to working canon. **Scope:** Extends model-provider independence to the agent runtime, orchestration platform, operational state, and supporting intellectual property. **Origin:** November 20 discussion contrasting a self-hosted governed agent stack with OpenAI Dot as a managed coordination environment.

### Canonical principle

> **An agent's intelligence may be rented. Its business logic, operating state, and institutional knowledge must remain portable.**

**Ownership is not portability.** Legal or contractual ownership of a process, prompt, or output does not establish the practical ability to export, reconstruct, operate, and verify that process outside its original platform. Avoid making a vendor-managed agent's proprietary memory, orchestration, tools, task history, or policy configuration the sole authoritative representation of organizational know-how.

### Architectural obligations

- Maintain **authoritative, versioned definitions** of business rules, task/delegation contracts, workflow transitions, approvals, evidence requirements, tool interfaces, model policy, recovery behavior, and acceptance tests in controlled repositories or systems of record.
- Persist **durable operating state and institutional knowledge** in documented, accessible formats and governed stores, with provenance, ownership, retention, and restore procedures. Identify what can and cannot be exported from managed services.
- Put model, tool, and managed-orchestrator integrations behind **replaceable adapters** when the expected switching value justifies the cost. Avoid embedding essential decisions exclusively in inaccessible prompts or platform-specific workflows.
- Preserve the ability to run the **core authorized workflow** on another machine or infrastructure provider; test Linux/Windows or alternative hosts as appropriate. Document platform-specific services that require replacement and acceptable degradation.
- Before entrusting a managed agent with proprietary logic or consequential processes, assess **exit terms, export fidelity, security and confidentiality, credentials, cost exposure, and continuity risk**. Do not confuse vendor access with operational control.

### Acceptance test: vendor-exit / relocation drill

For critical functions, pair this technical exercise with [the test for the people who remain](#can-the-people-who-remain-make-the-switch).

1. Remove access to the managed agent/orchestrator in a controlled test environment; keep only retained, authorized exports, repositories, credentials, and infrastructure definitions.
2. Reconstruct the workflow on a different execution environment or substitute provider, without relying on undisclosed platform memory or proprietary behavior.
3. Restore representative task state and evidence, then execute an end-to-end scenario including an approval boundary, an exception or timeout, recovery, and independently verified outcome.
4. Reconcile **state continuity, business behavior, permissions, provenance, audit receipts, and acceptance results** against the original. Record loss, manual reconstruction, cost, and recovery time. Do not declare portability proven from a source-code copy alone.

**Decision rule:** Use managed agent capabilities when they materially reduce effort or improve outcomes **and** the consequences of losing the provider are accepted, documented, and mitigated. Keep business-critical source of truth outside the managed agent unless a deliberate exception is approved. A managed coordinator may delegate to portable domain agents, but must not silently become the only place where their rules or durable state exist.

### Stress test / tradeoffs

- **Counterargument:** Native vendor memory and orchestration may provide better capabilities, faster delivery, and lower total cost than a fully provider-neutral stack.
- **Response:** The principle does not ban vendor-specific features. Identify the dependency explicitly, preserve recoverable authoritative assets, and choose an exit strategy proportionate to criticality.
- **Failure modes:** Prompts that cannot be reconstructed; exportable data missing execution semantics; hidden approvals or schedules; credentials tied to one service; incomplete event history; and a replacement agent that runs but cannot verify the intended outcomes.
- **Skeptical review question:** If the vendor disables access or sharply changes price tomorrow, which critical functions and knowledge can we recover and run, how quickly, and with what verified loss?
- **Revision condition:** Reassess the required degree of portability when the system's criticality, vendor assurances, portability standards, costs, or available alternatives change. Portability is a measured capability, not a promise of zero-cost seamless substitution.

### Who is holding my cheese hostage?

**Working canon · December 15, 2026 · Retaining the ability to replace a supplier**

> **Let me explain why I say that.**

Imagine an enterprise version of Spencer Johnson’s *Who Moved My Cheese?* Hem and Haw know what the business needs and why. With AI they can do the work themselves. They let Sniff and Scurry go. Then the supplier changes the price. Hem and Haw know exactly what needs to happen tomorrow morning. Who can make it happen if they say no?

**The counterquestion**

> **Did we voluntarily give them our cheese, fire the people who knew how to make it, and agree to rent it back?**

**The principle**

> **Never surrender the capability to replace the capability you rent**

The first transfer of power is easy to see. The people who know the business can act without waiting for a specialist. The second can go unnoticed. If those specialists were the last people who could operate the process independently, qualify an alternative or repair it, the supplier now has more leverage. A team can gain autonomy while the enterprise loses the ability to walk away.

For a critical function, retain the people, knowledge, authority, operating state and funding needed to deliver and verify the minimum business outcome another way. A different supplier, ordinary software or a staffed manual process can qualify. The obligation is to sustain the service level the business requires. Keeping a duplicate model or every former position may be unnecessary.

Consider the shipping desk. If Haw uses AI to write a rule that sends a notice when the carrier takes possession, the rule can keep running after access ends. Can anyone still fix it when the carrier changes its event format? If every shipment needs a live model call, the first missed notice could happen today. Test both operation and repair.

#### Can the people who remain make the switch?

Extend the [vendor-exit drill](#acceptance-test-vendor-exit--relocation-drill) before retiring a critical internal capability or making a critical process dependent on a supplier. In a controlled exercise, use only the people and contracted support who will remain. Departing specialists may transfer knowledge beforehand. They sit out the test.

**Who is accountable for the activity and its outcome?** Name the accountable business owner, the person authorized to switch and an independent verifier. Before the exercise, agree on minimum service and volume, required controls, maximum interruption, tolerable loss, backlog limits, recovery deadlines and funds available when payments fall due.

| Exercise | What the team must demonstrate |
| --- | --- |
| Access disappears | Without the incumbent service, recover work in progress, process new work and handle an exception. Adapt to a changed input without using the incumbent AI to build or grade the solution. Check whether the alternative shares the failed dependency. Use independent evidence to verify outcomes and controls. |
| The service still works, but the enterprise cannot afford the new price | Simulate a price shock. Identify the last payment, who can authorize it and when dependence ends. Include overlap, migration, support and backlog recovery. Show that cash covers each step and the replacement remains affordable. |

For each exercise, record who did the work, elapsed time, costs, backlog and independent checks. Score each separately. A pass requires evidence that the team met the agreed limits, reconciled outstanding work and preserved the required controls. A manual fallback that buys ten days cannot cover a 90-day migration on its own. A second provider that depends on the same unavailable service fails the outage test. Repeat after material changes to staffing, provider terms, dependencies or business obligations.

**What if no viable substitute exists?** An optional feature may be retired once outstanding commitments are resolved. For a critical function, record the gap, consequences, contingency, accountable executive’s decision and review date. Risk acceptance cannot turn a failed or untested exit into a pass.

[Author decision, evidence and counterexamples](../../notes/2026-12-15-who-moved-my-cheese.md#canon-decision-and-review)

### The Four Choices of Enterprise Model Independence

**Working canon · December 16, 2026 · Author approved following stress test**

> **Independence is an architectural choice, not a maturity score.**

**Let me explain why I say that.**

The architect's responsibility is not to maximize technological independence. It is to determine which dependencies the business is willing to accept, which it must mitigate, and which it cannot afford to surrender. Requirements, business criticality, economics, security, governance, competitive differentiation, recovery and retained expertise determine the appropriate choices.

| Architectural choice | Question | What we gain | Responsibilities and implications | Evidence of capability |
| --- | --- | --- | --- | --- |
| Access — consume it | Can I use it? | Speed to market, reduced infrastructure requirements | Supplier dependency, pricing exposure, service availability | Demonstrated consumption of the required capability |
| Substitution — retain the ability to replace it | Can I replace it? | Negotiating leverage, continuity | Portability, alternative qualification, transition costs | A qualified alternative meets minimum business requirements within agreed time, cost, risk and control boundaries |
| Execution — operate it independently | Can I run it myself? | Deployment and version control, operational autonomy | Infrastructure, security, performance, operational expertise | Demonstrated operation without the original model provider's service, within the stated dependency boundary |
| Reproduction — develop it independently | Can I build it myself? | Greater control over underlying technology | Training data, engineering expertise, compute, research and ongoing development | Demonstrated independent model development meeting defined technical requirements |

These are choices with implications, not mandatory steps, exclusive alternatives, a maturity score or a strict formula. Access is a baseline for use, not proof of independence. An enterprise may choose different combinations for different business capabilities. A missing capability is an architectural deficiency only when required by the business. Every choice introduces or retains dependencies, reallocates responsibilities and has economic consequences. Outsourcing does not transfer ultimate business accountability.

**Stress test.** A multi-provider enterprise may demonstrate substitution without independently executing a model. An enterprise can independently execute a single open-weight model without qualifying any substitute. A model-development team may demonstrate reproduction without proving production execution or a viable replacement. These counterexamples disprove a cumulative hierarchy. Independent execution or reproduction may enable substitution, but neither guarantees it.

Assess independence relative to the particular supplier, service, model, workload, time horizon and dependency being evaluated. Independent execution can remove dependence on a model-hosting service while retaining dependence on hardware, cloud infrastructure, runtime, license or support. Reproduction may mean an exact trained model or a functionally adequate independently developed model; state which is required. Reproducing a business capability with different technology or conventional automation is not reproducing the model, but it may satisfy the business's continuity requirement.

**Architectural application.** For each critical workload, establish the minimum acceptable business outcome, required controls, limits on suspension and loss, transition time and cost, accountable business owner, authority to switch, and retained expertise. Record dependency decisions, rationale, alternatives, evidence, and review triggers. Use the existing [vendor-exit drill](#acceptance-test-vendor-exit--relocation-drill) and the two exercises above to qualify claimed substitution. A planned or untested fallback is not a demonstrated capability. Where no qualified alternative exists, follow the documented gap, contingency and risk-acceptance discipline above.

**Revision condition.** Reassess choices after changes to business criticality, costs, licensing, infrastructure, supplier terms, qualified alternatives or retained expertise. Developing a model may be necessary for some enterprises and wasteful for others; do not assume greater technical independence is inherently superior.

[Author decision, original hierarchy, counterexamples and refinement](../../notes/2026-12-16-four-levels-of-enterprise-model-independence.md#canon-promotion-and-periodic-requalification)

### Rent the intelligence. Retain the process

**Working canon · December 16, 2026 · Author approved**

> **Rent the intelligence. Retain the process**

**Let me explain why I say that.**

Renting intelligence must not inadvertently surrender control over the business process, institutional knowledge, operating state, evidence requirements, decision authority or the ability to qualify and operate a replacement. Retain the process definitions, portable methodology, governance and execution records needed to sustain the required business outcome. This does not require every mechanism to be self-hosted or forbid a consciously accepted supplier dependency. The requirements determine the necessary degree of independence.

Separate scheduling (deterministic automation), methodology (portable skill or equivalent versioned procedure), reasoning (replaceable agent/model), enforcement (harness), and retained records (controlled repositories). Conventional automation is preferable wherever reasoning is unnecessary. A provider-specific runtime or skill wrapper may be useful, but is not the sole authoritative process definition. Ownership of documents alone does not prove the process can run independently.

For critical workloads, demonstrate replacement against the business outcome, evidence contract, control boundaries, time and cost limits; use the existing vendor-exit exercises. Establish independent verification and a named accountable human owner. The approval process remains under the authority of that owner, not the rented agent.

**Stress test:** The Playbook itself rents AI intelligence for periodic canon requalification. Can we recover every approved canonical document; recover the review methodology and historical findings; invoke a different model; produce findings against the same evidence and acceptance requirements; and preserve governance and approval? Documentation recovery, alternative invocation, output equivalence and enforcement must each be evidenced separately. The [initial qualification assessment](../../notes/2026-12-16-four-levels-of-enterprise-model-independence.md#initial-exit-qualification-assessment) identifies gaps; the existence of a scheduled task does not demonstrate substitution.

**Revision condition:** Reassess retained assets, portability, replacement evidence and dependency boundaries as the business need, platform, provider, governance or cost changes. An alternate workflow may use different software or ordinary automation if it delivers and verifies the required business capability.

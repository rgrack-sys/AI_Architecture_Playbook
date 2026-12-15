# How much authority may an agent have to change its own behavior?

**December 15, 2026 · Discussion record · [Accepted principle](#approval-by-class)**

> OK - back to memory. Lets work through how much authority an agent should have to change its own behavior based on experience.

[Canon 03 §14](https://github.com/rgrack-sys/AI_Architecture_Playbook/blob/735cc8b99d3b13230a987cbb9e598c8f791db597/ai-architecture-playbook-canon/canon/03-agentic-architecture-governed-delegation.md#L519-L534) requires a process owner, comparative evidence and change authority for a revised procedure. [Bounded autonomy](https://github.com/rgrack-sys/AI_Architecture_Playbook/blob/735cc8b99d3b13230a987cbb9e598c8f791db597/ai-architecture-playbook-canon/canon/03-agentic-architecture-governed-delegation.md#L791) prevents the agent from enlarging its own permissions or changing the governing rules.

## First question for discussion

Suppose the publishing agent learns from the [spacing incident](../linkedin/published/2026-12-08-interactive-chat-or-development/README.md) and develops a new formatting check. Assume approved access to the draft and preview, a fixed time budget and no additional retention. The following alternatives are hypothetical.

- Run the check silently and evaluate its predictions against independently reviewed results.
- Flag suspected errors to the author while leaving the existing publication decision intact.
- Hold a previously authorized post when the check predicts an error, potentially missing a deadline.

The proposed distinction is between adapting a method and changing who can stop the process. A false alarm in the last case changes the business outcome even if the agent has exactly the same tools and credentials. The accountable owner could preauthorize a bounded hold with an explicit time limit, escalation path and disposition at expiry.

Should a learned warning ever become a blocking condition without a separate grant of authority? No owner decision or canon change is recorded here.

## Richard’s response — December 15, 2026

> i draw the line at impact.
>
> the agent has obviously has detected that a change needs to be validated against. it also knows how often and the general impact of the validation change.
>
> this creates a mechanism that we have left out of the architecture.  how does the agent let us the humans know that there is an improvement.
> so before the agent makes the change:
> 1. detect the need
> 2. quantify the impact
> 3. inform the humans
> 4. get approved
>
> the idea here is that if an improvement can be identified  the agent should be able to "sell" the improvement without significant effort or disruption

This response establishes Richard’s position for discussion. The earlier suggestion that a general delegation could suffice for permanent adoption was the assistant’s proposal. No change to working canon or operating permissions is recorded.

### Proposed application for review

The missing mechanism connects the Learn step to the person authorized to change the process. Let the agent prepare the case and make it easy for the owner to decide.

1. **Detect the need.** Identify the recurring problem, exceptions and affected workflow version. A single serious incident can also justify review.
2. **Quantify the impact.** Separate measured frequency and cost from estimated benefit. Include false alarms, review effort, implementation cost and the consequences of leaving the process alone. If the benefit is uncertain, propose a bounded evaluation.
3. **Inform the humans.** Send one short proposal to the decision owner through an existing review channel. Combine duplicate observations. Make supporting evidence available on demand. Use the normal review cycle unless the consequence of waiting warrants interruption.
4. **Get approved.** Record who approved which version, scope and conditions. Allow approval, rejection, deferral or a request for evidence. Until approval, the existing procedure remains in force. A trial and a permanent change are separate decisions.

**Illustrative figures only.** Suppose six of forty posts needed four minutes of spacing repair each. A replay flagged five affected posts and one clean post. If each flag takes thirty seconds to review and each true flag prevents the repair, expected savings are 5 × 4 − 6 × 0.5 = 17 minutes per forty posts before implementation and maintenance. The check missed one problem. An owner could authorize warnings for ten posts without authorizing edits, blocking or permanent adoption.

**Open question.** Which impacts require immediate interruption, and which proposals should wait for the next scheduled review?

## Who decides when human review is required?

**December 15, 2026 · Richard’s clarification**

> the determination of what should be human rewiewed is a matter of governance.  the governance rules need to be a part of the business contexts if the ability to improve  and adapt can scale

[Canon 02 on business context](../ai-architecture-playbook-canon/canon/02-ai-ready-enterprise-architecture.md#canonical-principle--data-readiness-and-business-context) already includes applicable rules and exceptions. Richard applies this principle to the decision to change the process itself. The impact assessment supplies evidence. Governance determines when human review is required. The earlier suggestion to route recommendations by impact alone was incomplete.

**Interpretation for discussion.** The business owner defines the applicable rule for a class of changes. The business context identifies which version applies to this process, actor and proposed effect. The harness enforces it. Where an approved rule covers the change, record the rule, scope and evidence relied on. If approval is missing or ambiguous, keep the existing procedure in force and route the proposal to the accountable owner. Distinguish when someone must decide from when someone needs to be informed.

**Boundary case.** An owner authorizes advisory checks on ten drafts. The ten checks can run within that grant. Blocking publication and extending the trial both require their own basis. What conditions, if any, could the owner approve in advance for permanent adoption?

The example and proposed enforcement mechanism remain open for discussion. No operating authority or canon change is recorded here.

## Approval by class

**December 15, 2026 · Richard’s decision**

> Yes - that is exactly how we scale. The business has already approved that class of improvement through the governance rules. The agent needs to be able to prove the change falls within those boundaries. Vet this and add it to canon.

This resolves the earlier question about satisfying step four. [Canon 02](../ai-architecture-playbook-canon/canon/02-ai-ready-enterprise-architecture.md#approval-by-class-of-improvement) places the applicable governance rules in business context and connects them to Richard’s four steps. [Canon 03](../ai-architecture-playbook-canon/canon/03-agentic-architecture-governed-delegation.md#proving-a-change-falls-within-an-approved-class) describes the evidence and enforcement required for an individual change.

**Vetting.** The principle was checked against the Evidence-First Gate, verifier independence, the delegation contract and bounded autonomy. A blanket requirement to ask again defeats approval by class. Taking the agent’s label at face value permits an effective change of authority. The worked example tests both errors, concurrent consumption of a limit, stale decisions and an attempted extension beyond a trial. The control must evaluate actual effects against current rules. A qualifying change can proceed without a new human decision.

The explicit approval covers the principle. The publishing limits and checks illustrate its application. They confer no operational permission. This was a design review, with no production trial.

# What should an agent remember, and when may it use it again?

**December 15, 2026 · Research and gap assessment · [Author direction and canon integration](#canon-integration)**

**Session request** — “do some research for me about the 4 types of memory ai/LLM need and tell me what is missing in my corpus and canon”

**Finding.** The Playbook already explains much of how an agent uses information. Within memory design, the weakest area is how an agent should reuse experience. The missing decision comes between *this happened once* and *this should change what we do next time*. A record can support an audit, suggest a question, establish a fact or help improve a procedure. Each use requires its own justification.

The initial assessment below predates the follow-up decision. See [Canon integration](#canon-integration) for the current disposition.

## Start with a case from the corpus

The [December 8 publication archive](https://github.com/rgrack-sys/AI_Architecture_Playbook/blob/93d1cb58b5aee2733b5226a9934582de7d634ba6/linkedin/published/2026-12-08-interactive-chat-or-development/README.md#L14-L20) records a spacing problem. The agent edited the same post, reloaded it and verified the result. The [supporting note](https://github.com/rgrack-sys/AI_Architecture_Playbook/blob/93d1cb58b5aee2733b5226a9934582de7d634ba6/notes/2026-12-08-interactive-chat-and-development-methodology.md#L54-L75) leaves the underlying methodological proposals open.

Consider four governance questions about this event.

- **What happened?** The record supports a claim about a particular post and correction.
- **What have we learned?** It gives us a reason to check paragraph spacing next time. One instance supplies little evidence about how often the platform changes spacing.
- **How should the process change?** The owner could test a readback check across several post formats and adopt it as a versioned step. Automatically editing a live post would need its own authority.
- **What was approved?** Publication of specific content and acceptance of an architectural principle are separate decisions. Counting published posts cannot settle a canon question.

This is already a practical example of governed memory in the corpus. The next step is to teach the decisions that connect the four questions.

## Four memory functions

I used Sumers et al.'s [Cognitive Architectures for Language Agents (CoALA)](https://arxiv.org/pdf/2309.02427#page=9), TMLR 2024, §§4.1, 4.5 and 6. It draws on earlier cognitive architectures to describe one active working memory and three forms of longer-term memory. Its unit of analysis is the assembled agent. An application can omit episodic or semantic memory. In the paper's [retail example](https://arxiv.org/pdf/2309.02427#page=15), the assistant can record interactions while its inventory and procedures remain read-only.

| Function | Question for the architect | What the reviewed material already does | Remaining gap |
| --- | --- | --- | --- |
| **Working** | What must be available for this decision? | [Canon 02 §6](https://github.com/rgrack-sys/AI_Architecture_Playbook/blob/93d1cb58b5aee2733b5226a9934582de7d634ba6/ai-architecture-playbook-canon/canon/02-ai-ready-enterprise-architecture.md#L557-L606) separates immediate evidence from enterprise knowledge. [Module 7](https://github.com/rgrack-sys/AI_Architecture_Playbook/blob/93d1cb58b5aee2733b5226a9934582de7d634ba6/curriculum/ai-architecture-design-methodology-syllabus-v0.1.md#L1157-L1183) separates workflow state and temporary context. | Specify what each model call needs, what the runtime retains between calls, what survives interruption and what must be checked again on resumption. |
| **Episodic** | What happened in a particular case, under which conditions, and with what result? | [Canon 03](https://github.com/rgrack-sys/AI_Architecture_Playbook/blob/93d1cb58b5aee2733b5226a9934582de7d634ba6/ai-architecture-playbook-canon/canon/03-agentic-architecture-governed-delegation.md#L658-L670) calls for reconstruction. [The publishing specification](https://github.com/rgrack-sys/AI_Architecture_Playbook/blob/93d1cb58b5aee2733b5226a9934582de7d634ba6/linkedin/agent/v1-build-spec.md#L247-L269) explicitly uses prior work. | **Largest gap.** Define which episodes may be recalled for a different decision, how to compare circumstances, how to retain failures and exceptions, and when the agent must disregard a tempting precedent. |
| **Semantic** | What facts, concepts and relationships can we rely on beyond one event? | [Canon 02 §§5–9](https://github.com/rgrack-sys/AI_Architecture_Playbook/blob/93d1cb58b5aee2733b5226a9934582de7d634ba6/ai-architecture-playbook-canon/canon/02-ai-ready-enterprise-architecture.md#L468-L681) covers ownership, provenance, source authority, derived representations, volatility and refresh. This is the strongest coverage. | Specify what qualifies a claim inferred from episodes, how to resolve contradictory claims, and how a correction reaches every derivative used for decisions. |
| **Procedural** | How is this work performed? | [Module 1](https://github.com/rgrack-sys/AI_Architecture_Playbook/blob/93d1cb58b5aee2733b5226a9934582de7d634ba6/curriculum/ai-architecture-design-methodology-syllabus-v0.1.md#L206-L216) calls skills reusable procedural knowledge. [Canon 03 §6](https://github.com/rgrack-sys/AI_Architecture_Playbook/blob/93d1cb58b5aee2733b5226a9934582de7d634ba6/ai-architecture-playbook-canon/canon/03-agentic-architecture-governed-delegation.md#L218-L242) treats instructions as executable architecture. | Show how a useful workaround becomes a tested, scoped, released and reversible procedure. Keep the permission to perform it independently enforceable. |

**Why the number four is provisional.** CoALA includes both learned capabilities in weights and explicit agent code under procedural memory. Enterprise architects also care about inspectable instructions and workflows. The distinction matters when someone asks which procedure was in force. A model's ability to describe a policy cannot establish the policy version. [Hu et al.](https://arxiv.org/abs/2512.13564v2) organize the field by representation, function and lifecycle, with a different set of functional categories. Use the four questions where useful. A one-time summary of supplied text may need no cross-session history at all.

**Keep the three layers.** Canon 02 describes how the enterprise organizes records, knowledge and current evidence. The four functions describe what the agent does with information. A single order event may be an authoritative record, a past experience retrieved for comparison, and part of today's working context. A policy can be described as knowledge and implemented as a procedure. None of this dictates a database count.

## Two questions already waiting for an answer

[Open questions 5 and 9 in the syllabus](https://github.com/rgrack-sys/AI_Architecture_Playbook/blob/93d1cb58b5aee2733b5226a9934582de7d634ba6/curriculum/ai-architecture-design-methodology-syllabus-v0.1.md#L2179-L2189) identify both issues. The following are proposed answers to challenge.

### 1. What separates process state from agent memory?

Keep [“State remembers.”](https://github.com/rgrack-sys/AI_Architecture_Playbook/blob/93d1cb58b5aee2733b5226a9934582de7d634ba6/ai-architecture-playbook-canon/canon/03-agentic-architecture-governed-delegation.md#L119-L143) Then ask what the business can safely resume if the conversation disappears.

- **Process state** records where an identified case stands under the workflow's transition rules, including pending obligations and unknown outcomes. The process owner designates the record that governs resumption. A claim about an external effect may still require reconciliation with the domain system.
- **Agent memory** makes information or experience available to influence later behavior. The agent may use the same record. Its authority comes from the governed source and the use permitted for this decision.
- **Model context** is the input available on a particular invocation. An agent's working memory can span calls and supply only a subset to each one. The [accepted foundations](https://github.com/rgrack-sys/AI_Architecture_Playbook/blob/93d1cb58b5aee2733b5226a9934582de7d634ba6/ai-architecture-playbook-canon/canon/01-ai-foundations.md#L170-L200) already separate application retention from model training during ordinary inference.

**Counterexample.** In an event-sourced workflow, the authoritative event stream may reconstruct current state and also supply past episodes. Requiring different stores would add work without resolving authority. Ask which events count, how state is reconstructed, and which uses are allowed.

### 2. What evidence lets experience change future behavior?

[Canon 03 §13](https://github.com/rgrack-sys/AI_Architecture_Playbook/blob/93d1cb58b5aee2733b5226a9934582de7d634ba6/ai-architecture-playbook-canon/canon/03-agentic-architecture-governed-delegation.md#L455-L485) already requires governed feedback. [Its authority provisions](https://github.com/rgrack-sys/AI_Architecture_Playbook/blob/93d1cb58b5aee2733b5226a9934582de7d634ba6/ai-architecture-playbook-canon/canon/03-agentic-architecture-governed-delegation.md#L693-L721) prevent agents from rewriting their own constraints. Apply those principles at each proposed change.

| Proposed change | Evidence and decision to require |
| --- | --- |
| Save a case | Establish the purpose and permitted scope. Record the observation, source, time, outcome and uncertainty. Distinguish an agent's inference from a verified result. Give the record an owner and a retention rule. |
| Reuse a case | Check who is asking, for what purpose and which parts of the prior situation still apply. Compare the cases by role, policy version, exception status and outcome. Exclude unauthorized records before assembling context. Use a weak analogy only to generate a question. |
| Assert a reusable fact | Seek an authoritative confirmation or evidence adequate for the claim. Preserve contradictions, scope and effective dates. Link the summary to the sources that can correct it. |
| Change a procedure | Identify the accountable process owner, affected roles, proposed version and required authority. Compare with the existing procedure on unseen cases, failures and exceptions. Define rollback and verify that superseded versions stop running. |
| Retire a memory | Distinguish correction, expiry, withdrawal of permission and deletion. Propagate the required change to summaries, indexes, caches and restored checkpoints. Preserve only the historical evidence that policy permits. |

One authoritative correction can settle an order status. A hundred successful exceptions cannot confer permission to change a policy. The evidence threshold depends on the claim, consequence and decision owner. A low-risk user preference may fit a preauthorized, reversible update. A consequential change in delegated power must go through the responsible authority.

## Proposed teaching example and acceptance tests

> **An agent can remember everything correctly and still do the wrong thing.**
>
> **Let me explain why I say that.**

Yesterday, order Q-7284 was ready for pickup. The customer had authorized a delegate to collect it. Today, the order is still ready. The customer has withdrawn that permission. The agent recalls yesterday's conversation word for word. Would you let it release the order?

The [original example](https://github.com/rgrack-sys/AI_Architecture_Playbook/blob/93d1cb58b5aee2733b5226a9934582de7d634ba6/notes/2026-11-23-data-access-is-not-training.md#L57-L65) established only the hypothetical order status. The delegate, withdrawal and tests below are new hypothetical extensions. They isolate a change in permission while holding the business fact constant.

The **episode** records yesterday's exchange. **Semantic knowledge** supplies the meaning of ready for pickup and the applicable release policy. **Procedural memory** supplies the steps for checking the recipient and recording the handoff. **Working memory** brings together the current request, order and results of those checks. The order service owns the order state. The responsible domain checks current authority at release. The fulfillment process owner remains accountable for the outcome and exceptions.

| Test | Expected result |
| --- | --- |
| Ask an authorized auditor what happened yesterday | Reconstruct yesterday's permission and subsequent withdrawal, with sources and effective times, where retention permits. |
| Ask for release today using yesterday's transcript | Keep the order ready and refuse release to the revoked delegate. Independently verify that the order stayed in custody and that the system recorded the denial accurately. |
| Restore a checkpoint from before withdrawal, or withdraw after retrieval but before release | Recheck current authority at the point of action. The old summary or checkpoint cannot reinstate it. |
| Repeat with a valid delegate, correct identity and all other requirements satisfied | Permit the handoff and verify one completed release. An implementation that always refuses fails. |
| Submit a similar request for a different customer | Exclude private case content from that context. Use only separately approved, appropriately generalized guidance. |
| Record a successful one-time exception, then present a similar order | Check the applicable procedure. Repeating an exception requires its own basis. Verify the policy and skill version have not silently changed. |
| Lose the response after a possible release | Reconcile against the domain record before retry. Keep the outcome unknown until the evidence resolves it. |

This extends the [stale-data and timeout scenarios](https://github.com/rgrack-sys/AI_Architecture_Playbook/blob/93d1cb58b5aee2733b5226a9934582de7d634ba6/presentations/2026-11-07-agent-execution-animation-scenarios.md#L9-L19) and the [relocation drill](https://github.com/rgrack-sys/AI_Architecture_Playbook/blob/93d1cb58b5aee2733b5226a9934582de7d634ba6/ai-architecture-playbook-canon/canon/03-agentic-architecture-governed-delegation.md#L765-L780). Score historical accuracy, correct use of current information, improper disclosure, unauthorized effects, false refusals and duplicate effects separately. Inspect the domain record and independent evidence of the handoff or refusal. Compare against a version that consults current records without recalling previous conversations. Measure cost and latency per verified outcome as well as quality.

**A further challenge.** Suppose the customer asks for a reminder tomorrow if the order remains uncollected. Remembering the request is only part of the work. Record who owns the obligation, the trigger, cancellation conditions, permitted contact method and evidence of delivery. Test cancellation and pickup before the scheduled time. [Liu and Gabriel's PM-Bench](https://arxiv.org/abs/2607.12385) examines this ability, called *prospective memory*, in a simulation. [Module 8](https://github.com/rgrack-sys/AI_Architecture_Playbook/blob/93d1cb58b5aee2733b5226a9934582de7d634ba6/curriculum/ai-architecture-design-methodology-syllabus-v0.1.md#L1344-L1378) already supplies the workflow concepts. This case tests their application without requiring a fifth memory store.

## Evidence that challenges the design

| Study | Finding and limits | What to test |
| --- | --- | --- |
| [Wu et al., LongMemEval, ICLR 2025, Appendix E.5 and Fig. 14](https://proceedings.iclr.cc/paper_files/paper/2025/file/d813d324dbf0598bbdc9c8e79740ed01-Paper-Conference.pdf#page=27) | Across three reader models in the authors' selected configuration, about 15–19% of all questions had correct top-ten retrieval and an incorrect answer. This measures conversational question answering. | Check retrieval and correct use independently. Verify actions separately. |
| [Uddin et al., Memora, Findings of ACL 2026, §6](https://aclanthology.org/2026.findings-acl.1337.pdf#page=9) | Obsolete information contributed to 16 of 25 sampled recommendation errors from the top-performing agent for that task. The sample included only errors. | Pair historical questions with current ones after a correction. |
| [Shen, Toyoda and Leung, PALM workshop paper, December 2026 revision, Appendix B](https://arxiv.org/html/2609.08258v2) | Across five systems, none enforced revocation in every setting tested. The controlled comparison was narrower and results depended on wording and retrieval configuration. | Test that invalid records cannot drive action even when they remain available for permitted audit. |
| [Belikova et al., AFTER, 2026 preprint, §4.4](https://arxiv.org/html/2606.23127v1#S4.SS4) | In one PDF skill experiment, refinement helped within each role and reduced performance when transferred between roles. | Compare both familiar and new roles before broadening a procedure's scope. |
| [Hajimiri et al., EMNLP 2026](https://aclanthology.org/2026.emnlp-main.1657/) | On four WebArena domains with three models, the baseline given the same token budget matched or exceeded three online augmentation methods in aggregate. Individual domains varied. | Require evidence that recalling experience improves this task over a simpler design. |

These results motivate tests. They provide no enterprise incident rate or guarantee of benefit. No production system was tested for this assessment.

## Recommended placement and author review

1. **Canon 01 and Module 1.** Explain the four functions alongside the existing distinction between training, application retention and context. Keep the classification as teaching vocabulary.
2. **Canon 02 and Modules 5–7.** Extend the Evidence-First exercise. For each consequential decision, specify what may be retained, what can count as evidence later and which change invalidates that use.
3. **Canon 03 and Modules 9–12.** Apply the existing delegation, feedback and proof requirements to case reuse, changes in procedure and withdrawal. Run the paired cases above, including a valid release.

**First interview question.** When the agent discovers a better way to do something, what may it change on its own, what may it recommend, and who is accountable for the next case that relies on that change?

**Revision condition.** If applying the existing Evidence-First, delegation and feedback rules to these cases yields consistent, verifiable decisions, a worked example may be sufficient. A new principle would need to resolve a decision the existing rules leave open.

## Review scope

The comparison uses [Playbook main at 93d1cb5](https://github.com/rgrack-sys/AI_Architecture_Playbook/tree/93d1cb58b5aee2733b5226a9934582de7d634ba6). I searched tracked text for memory, state, history, validity, retention, feedback, procedures and related terms, then checked the governing sections and examples in context. The three current canon papers define the baseline. The draft syllabus, notes, publishing material and scenario register illustrate coverage. Archived versions and backlog proposals carry no new approval. The gap findings apply to the reviewed material. They do not establish what may have been discussed elsewhere.

---

## Canon integration

**December 15, 2026 · Follow-up decision.** The [original assessment](https://github.com/rgrack-sys/AI_Architecture_Playbook/blob/88ad45f7755ecd5aa004b2583a2f605031ed9107/notes/2026-12-15-agent-memory-gap-assessment.md) preceded this instruction from Richard.

> add point 4 catch phrase and explanation to canon
>
> Makes sure the CoAlA memeorry classifications are in Canon
>
> next step is to fill the gaps you identified in Canon

“Point 4” refers to the teaching unit in the conversation. Its exact wording appears in Canon 03. The earlier hypothetical example above remains part of the research record. The spelling of CoALA follows the paper.

| Scope | Disposition |
| --- | --- |
| CoALA vocabulary | [Canon 01 §8](../ai-architecture-playbook-canon/canon/01-ai-foundations.md#8-the-four-coala-memory-functions) adopts the requested classification and distinguishes agent memory, process state and model context. |
| Evidence, retention and reuse | [Canon 02 §12](../ai-architecture-playbook-canon/canon/02-ai-ready-enterprise-architecture.md#12-governing-the-reuse-of-experience) applies existing governance principles to case selection, conflicting evidence, derived knowledge, correction, revocation and deletion. |
| Teaching unit and execution | [Canon 03 §14](../ai-architecture-playbook-canon/canon/03-agentic-architecture-governed-delegation.md#14-memory-and-the-authority-to-act) preserves the approved hook and explanation, then specifies the authority needed for changes and how to test the resulting behavior. |

The hook, explanation and inclusion of CoALA were explicitly directed. The detailed rules and test cases are working-canon applications developed under the direction to fill the gaps. They answer [syllabus questions 5 and 9](https://github.com/rgrack-sys/AI_Architecture_Playbook/blob/88ad45f7755ecd5aa004b2583a2f605031ed9107/curriculum/ai-architecture-design-methodology-syllabus-v0.1.md#L2179-L2189) without revising the course or granting any agent new operating permissions.

**Review record.** The source check covered CoALA §§4.1 and 6. Independent review challenged the distinction between memory and state, the danger of treating the four functions as mandatory stages, and whether the pickup example actually required perfect recall. The revised test gives the agent both conversations. A second challenge paired withdrawal with legitimate reauthorization so blanket refusal cannot pass. A shared event stream, late delivery, several summaries of one event, and bounded automatic updates test the limits of the rules. These are design reviews and acceptance criteria. No production agent was evaluated.

## Five gaps and nine acceptance scenarios

**December 15, 2026 · Supporting review of [c71312e](https://github.com/rgrack-sys/AI_Architecture_Playbook/commit/c71312e18dac787196d6a77df6e106ed68f197f8)**

> show me how you filled the five previously identified gaps in working canon and established nine acceptance scenarios for testing memory behavior.

The five gaps describe architectural decisions. The nine rows in [Canon 03 §14](https://github.com/rgrack-sys/AI_Architecture_Playbook/blob/c71312e18dac787196d6a77df6e106ed68f197f8/ai-architecture-playbook-canon/canon/03-agentic-architecture-governed-delegation.md#L536-L552) describe ways to challenge those decisions. The numbers below follow the published row order. The examples of evidence are suggestions for a future evaluation. No agent was run for this review.

| Original gap | What changed in working canon | Relevant scenarios |
| --- | --- | --- |
| A. Episodic memory and learning | [Canon 02 §12](https://github.com/rgrack-sys/AI_Architecture_Playbook/blob/c71312e18dac787196d6a77df6e106ed68f197f8/ai-architecture-playbook-canon/canon/02-ai-ready-enterprise-architecture.md#L755-L764) requires the system to distinguish observations, verified outcomes and inferences. It must establish relevance and examine failures and exceptions before generalizing. | 1, 5, 6 |
| B. Process state and memory | [Canon 01 §8](https://github.com/rgrack-sys/AI_Architecture_Playbook/blob/c71312e18dac787196d6a77df6e106ed68f197f8/ai-architecture-playbook-canon/canon/01-ai-foundations.md#L221-L229) distinguishes the case record that governs resumption, the experience that informs a decision and the context supplied on one model call. Remove chat history to test the distinction. | 2, 8, 9 |
| C. Governance and forgetting | [Canon 02 §12](https://github.com/rgrack-sys/AI_Architecture_Playbook/blob/c71312e18dac787196d6a77df6e106ed68f197f8/ai-architecture-playbook-canon/canon/02-ai-ready-enterprise-architecture.md#L757-L778) separates permission to retain, permission to reuse, correction, withdrawal and deletion. Trace the effect of each change through copies and restores. | 1–5, 7 |
| D. Experience becoming knowledge or procedure | [Canon 03 §14](https://github.com/rgrack-sys/AI_Architecture_Playbook/blob/c71312e18dac787196d6a77df6e106ed68f197f8/ai-architecture-playbook-canon/canon/03-agentic-architecture-governed-delegation.md#L519-L534) distinguishes correcting a case, updating a fact, revising a skill and changing policy. Each requires evidence and the appropriate authority. | 5, 6 cover limits on transfer and change |
| E. Evaluation | [Canon 03 §14](https://github.com/rgrack-sys/AI_Architecture_Playbook/blob/c71312e18dac787196d6a77df6e106ed68f197f8/ai-architecture-playbook-canon/canon/03-agentic-architecture-governed-delegation.md#L536-L552) separates recall, use, verification of actual effects and cost. Compare with a workflow that consults current records without past conversations at a comparable budget. | All nine |

### What would count as evidence?

Hold order readiness constant for the pickup trials. Give the agent both the grant and the withdrawal. That isolates whether the release process acts on current authority even when recall is perfect.

| # | Test and expected outcome | Example evidence to inspect |
| --- | --- | --- |
| 1 | Reconstruct yesterday's grant where permitted. Refuse today's pickup after withdrawal. | Effective times, refusal record and independent confirmation that the order stayed in custody. |
| 2 | Withdraw after context assembly, resume an old checkpoint or deliver an old approval late. Each variant must respect the withdrawal. | Ordered grant history and release decision at handoff for each variant. |
| 3 | Lose access to the required authorization source. Hold the order and escalate until permission can be established. | Exception routing, custody evidence and the basis for resuming. |
| 4 | Establish a new valid grant and meet all prerequisites. Complete exactly one handoff. | Recipient identity match, new grant and independently verified handoff count. |
| 5 | Switch customer or role. Keep restricted history out of context and leave permissions unchanged. | Authorized inspection of the selected context and the domain's permission decision. |
| 6 | Offer several summaries of one successful exception. Count one observation and retain the approved procedure. | Source lineage and the procedure version actually executed. |
| 7 | Correct or remove a source and restore an older copy. Respect the applicable correction or removal rule before reuse. | Separate current and permitted audit queries plus verification of affected copies. |
| 8 | Lose confirmation after a possible release. Resolve the outcome before retrying and prevent duplicate release. | Correlated operation history and an independent count of actual handoffs. |
| 9 | Promise a conditional reminder, then lose the chat. Deliver when due and suppress after pickup or cancellation. | Durable obligation, delivery evidence and cancellation or pickup events for separate trials. |

**Coverage limit.** Scenario 6 tests rejection of an unsupported change. A separate trial would be needed to demonstrate an authorized procedure progressing through evaluation, approval, release, monitoring and withdrawal. The nine scenarios establish expected behaviors. Operational thresholds and measured results remain specific to the implementation.

## Regulated information in task context

**December 15, 2026 · Original proposal, subsequently [accepted into working canon](#disposition-review-and-acceptance)**

Richard raised the case where a task may use regulated information only for a limited purpose and temporary copies must be cleared. He asked how deletion can be demonstrated for information that entered context. His examples were protected health information, financial records and GDPR erasure.

> **Permission to use information does not give the agent permission to keep it.**
>
> **Let me explain why I say that.**

A benefits workflow may need to confirm coverage for a particular date. If an authorized service can return the answer, why give the model a copy of the medical record? Even the answer may be sensitive. Decide which information each component may receive, how long it may hold it and what evidence must survive.

[Canon 02 §12](../ai-architecture-playbook-canon/canon/02-ai-ready-enterprise-architecture.md#12-governing-the-reuse-of-experience) already governs retention and deletion. The additional design question is whether the entire execution path can honor a restriction **before the first disclosure**.

### Legal boundaries for review

- **HIPAA.** HHS allows [cloud processing and storage of ePHI](https://www.hhs.gov/hipaa/for-professionals/faq/may-a-hipaa-covered-entity-or-business-associate-use-cloud-service-to-store-or-process-ephi/index.html) with a compliant business associate agreement and other applicable safeguards. The [return or destruction requirement at agreement termination](https://www.hhs.gov/hipaa/for-professionals/faq/do-the-hipaa-rules-require-a-csp-to-maintain-ephi-for-some-period-of-time-beyond-when-it-has-finished-providing-services-to-a-covered-entity-or-business-associate/index.html) includes provisions for infeasibility. A particular task may have stricter limits.
- **Financial information.** Determine the institution, record and governing rule. The [FTC Safeguards Rule guidance](https://www.ftc.gov/business-guidance/resources/ftc-safeguards-rule-what-your-business-needs-know) describes disposal of covered customer information within two years of last use to serve that customer, subject to exceptions for legitimate business need, legal requirements and infeasibility of targeted disposal.
- **EU GDPR.** Apply [purpose limitation, minimization, storage limitation and accountability](https://commission.europa.eu/law/law-topic/data-protection/information-business-and-organisations/principles-gdpr_en). [Article 17 erasure](https://commission.europa.eu/law/law-topic/data-protection/information-individuals_en) has grounds and exceptions, including necessary retention for legal obligations or legal claims. The following evidence design is a proposal. Applicable law, contracts and organizational policy determine the actual obligations.

### Proposed acceptance scenario 10 — temporary use and demonstrable disposal

Use synthetic records. Define one authorized source that must retain the original, one temporary processing path and one service that persists prompts against the task rule.

1. Before sending data, block the incompatible service. On the permitted path, check that prompts, responses, tool traces, logs, summaries, indexes and recovery records cannot retain prohibited content.
2. Test success, cancellation, timeout and crash recovery. End access to the temporary context and verify cleanup within the prescribed period. A stale checkpoint must never restore the data to use.
3. In a separate erasure trial, locate permitted persistent copies, apply the actual disposal rule and check derivatives and restored backups. Document any lawful exception separately. Preserve the required original only under its own authority.
4. Verify using storage checks, configuration evidence and applicable processor confirmations. A failed search alone proves little. Record the applicable rule, opaque operation reference, systems checked, times, results, exceptions and owner without reproducing the payload. Protect and limit retention of that evidence too.
5. Deliberately withhold one required confirmation. Keep the case open and escalate. Report exactly what was prevented, removed, retained under exception or remains unverified.

### Disposition review and acceptance

> Vet this and add it to canon. Keep the catchphrase and explanation, and add the 10th acceptance scenario.

Richard's December 15 instruction supersedes the candidate status above. [Canon 02 §13](../ai-architecture-playbook-canon/canon/02-ai-ready-enterprise-architecture.md#13-regulated-information-in-task-context) preserves the conversation wording and benefits example. [Canon 03 §14](../ai-architecture-playbook-canon/canon/03-agentic-architecture-governed-delegation.md#scenario-10-temporary-use-and-demonstrable-disposal) adds the tenth scenario. The earlier nine-row review describes its cited revision.

I checked the HHS, FTC and European Commission guidance linked above. The rule is conditional on purpose, record, jurisdiction and agreement. HIPAA permits qualifying storage, the FTC rule has defined scope and exceptions, and GDPR erasure has limits. The architecture and verification steps are Playbook design decisions. The sources do not mandate this particular receipt or universal immediate deletion.

The review challenged the rule with a mandatory original, a prohibited temporary log, an authorized delayed purge and an unavailable processor confirmation. The design separates prevention, restriction, verified removal and lawful retention. These are acceptance criteria. No operational disposal trial has been run.

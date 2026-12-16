# Four Levels of Enterprise Model Independence

**Date:** December 16, 2026  
**Disposition:** Author requested preservation; framework candidate pending stress-testing and explicit canon adoption. Not an industry standard or approved presentation content.

## Session provenance

In the AI Architecture Playbook conversation on common LLM model families, Richard asked for a walkthrough of proprietary versus open-weight models. The discussion distinguished access to intelligence from possession of executable trained weights and from the ability to reproduce a model.

Richard's direction:

> the 4 level indepence framework is interesting.  lets make sure we preserve it

## Framework as proposed

| Level | Designation | Defining capability | Fundamental question |
| --- | --- | --- | --- |
| 1 | Access | Consume a model's capabilities | Can I use it? |
| 2 | Substitution | Replace a model or provider | Can I replace it? |
| 3 | Execution | Independently operate a model | Can I run it myself? |
| 4 | Reproduction | Independently develop or reproduce a model | Can I build it myself? |

The objective is not necessarily to achieve Level 4. It is to consciously determine the level of independence the business requires and architect accordingly.

The framework offers a candidate assessment tool for enterprise dependency, negotiating leverage, operational sovereignty and vendor exit strategies.

## Discussion context (working notes, not vetted canon)

The initial synopsis separated model families (e.g., GPT, Claude, Gemini, Llama, Mistral, DeepSeek and Qwen) from architectures (dense Transformer, mixture of experts and state-space/hybrid), functional roles and deployment strategies. It proposed model selection according to the needs of the business workload rather than the vendor. This was a family-level overview, not a verified current model inventory.

The follow-up made the following distinctions:

- Closed-weight services generally grant access to model capabilities without releasing the executable weights to the customer.
- Open-weight distribution makes trained parameters available under a license; independent operation also requires a compatible runtime, tokenizer/configuration, infrastructure, operational expertise and applicable rights.
- Open weights are not synonymous with open source. The relevant licenses, available training code, data and methodology vary. Proprietary ownership and downloadable weights can coexist.
- Self-hosting transfers operational responsibility and does not itself guarantee equivalent capability, lower costs or independence from other suppliers.
- The proposed catchphrase **“Owning the weights is not the same as owning the capability”** is separate, unvetted supporting material. The weights are an asset; operational capability depends on the whole architecture.

## Existing canon relationship

This candidate supports the existing principle, **“Never surrender the capability to replace the capability you rent”**, in [Canon 03 — Who is holding my cheese hostage?](../ai-architecture-playbook-canon/canon/03-agentic-architecture-governed-delegation.md#who-is-holding-my-cheese-hostage).

The established vendor-exit exercise tests both disappearance of access and unaffordable pricing. A model is one component of the business capability; a replacement might be a different supplier, conventional software or manual operation. The candidate does not supersede that broader requirement.

## Deferred vetting questions (assistant proposals, not author decisions)

1. Are the four levels genuinely cumulative, or should execution, substitution and reproduction be separately measured? Self-hosting a single model may not establish substitutability; an enterprise can substitute among hosted services without independent execution.
2. What constitutes a qualified substitution: equivalent model behavior or the minimum verified business outcome, controls, capacity, price and recovery time?
3. Does running a downloadable checkpoint prove execution independence if its hardware, runtime, license or support depends on a common supplier?
4. Does reproduction mean exact reproduction, independent training of a functionally adequate model, or independent development of equivalent capability? Distinguish these before claiming Level 4.
5. What evidence, accountable business owner and periodic exercises would establish the required independence for each critical workload?

Preserve the original framework while evaluating these questions. No new canon, syllabus or presentation revisions are authorized or implied by the preservation decision.

## Stress test — December 16, 2026

**Author request:** “Lets vet the 4 levels now - are they truly progressive levels of independence or are they independent capabilities?”

**Review disposition (assistant analysis; awaiting author decision):** Retain the four capabilities; reject the claim that they necessarily form a cumulative maturity hierarchy. Recommend renaming the candidate **The Four Dimensions of Enterprise Model Independence**. The original formulation above remains intact.

### Counterexamples

- Substitution without independent execution: an enterprise qualifies multiple hosted services but cannot self-host any of them.
- Execution without substitution: an enterprise independently operates a single model but has no qualified replacement for the workload.
- Reproduction without proven production execution or substitution: a research team develops a model but has not qualified its production runtime, controls or replacement behavior.

A strict level model requires higher levels to imply all lower levels. The examples defeat that implication. Access is a baseline for consuming or operating a model, not proof of independence. Other capabilities can be assessed separately; they are not mathematically independent in every interpretation. Define the assessed workload, model, timeframe and dependency boundary first.

Two broad forms of independence emerge: supplier/operational independence (continuity despite loss or unacceptable terms of the incumbent) and technological independence (control of execution or development without the original developer's service). Execution and development may enable substitution; neither guarantees it.

### Proposed revised assessment

| Dimension | Question | Evidence |
| --- | --- | --- |
| Access | Can I use it? | Demonstrated ability to consume the required capability. |
| Substitution | Can I replace it? | Qualified alternative meets business requirements within acceptable time, cost and risk boundaries. |
| Execution | Can I run it independently? | Demonstrated operation without the original model provider's service, within a stated dependency boundary. |
| Reproduction | Can I build it independently? | Demonstrated ability to develop a model meeting defined technical requirements. |

An enterprise need not achieve every dimension. Hardware, cloud infrastructure, runtime, licensing and support may remain dependent on other suppliers. Scope independence relative to the dependency being assessed. Profiles are illustrative, not scored enterprise evidence.

Distinguish exact model reproduction (same model and parameters), functional model reproduction (another model meeting defined technical requirements) and business-capability reproduction (same required outcome, potentially using non-LLM technology). The last is not model reproduction; it may satisfy the broader vendor-exit obligation. A model developer is not automatically a qualified production operator or substitute provider.

### Architectural application and limits

Ask: **What independence does this business capability require, and can we prove that we have it?**

For each critical workload determine acceptable external dependencies, interruption and cost boundaries, qualified alternatives, accountable owner, authority to switch, retained operational expertise, and independent evidence of the required outcome and controls. Reuse Canon 03's access-loss and price-shock exercises. This logical review uses hypothetical counterexamples, not external empirical evidence or completed operational tests.

**Proposed teaching hook (not approved):** “You don't need to be able to build it. You need to be able to replace it.”

Let me explain why I say that. The enterprise architecture objective is sustaining the business capability within business-approved limits, rather than technological self-sufficiency. Independent development can be necessary where no qualified alternative exists; it is a requirements-derived decision, not a universal starting assumption. Replacement may also be conventional automation or a staffed manual process, if independently demonstrated to meet the required outcome.

### Disposition

Retain the four concepts, reject strict hierarchy, retain separate assessment, reject a universal requirement to attain all four, support business-requirements-derived independence using existing canon, and reject equivalence of model reproduction and business-capability reproduction. The framework renaming, revised definitions and teaching hook remain candidates until the author explicitly accepts them. No approved canon or presentation materials changed.

## Author refinement — choices with implications, not a strict formula

**Date:** December 16, 2026

> it never felt right as a heirarchy . we need to enhance the notion that these are choices with implications - not a strict formula

**Decision captured:** The hierarchy is rejected. The framework should support architectural choices and their consequences, not prescribe progression or assign maturity rankings. Preserve the original concepts and earlier review as provenance. The following wording and teaching hook are proposed refinements, not yet approved canon.

### The Four Choices of Enterprise Model Independence (proposed title)

| Architectural choice | What we gain | What we assume responsibility for |
| --- | --- | --- |
| Access — consume it | Speed to market, reduced infrastructure requirements | Supplier dependency, pricing exposure, service availability |
| Substitution — retain the ability to replace it | Negotiating leverage, business continuity | Portability, alternative qualification, transition costs |
| Execution — operate it independently | Deployment control, version control, operational autonomy | Infrastructure, security, performance, operational expertise |
| Reproduction — develop it independently | Greater control over underlying technology | Training data, engineering expertise, compute, research and ongoing development |

These are not mutually exclusive options or steps in a formula. Access is a baseline for use; substitution, autonomous execution and independent development are capabilities architects may choose to invest in, retain, or deliberately forgo. Each is assessed against a defined workload, timeframe and supplier boundary. Choose combinations by requirements; retain evidence that claimed capabilities have actually been qualified.

Every choice introduces or retains dependencies, reallocates responsibilities, and has economic consequences. Greater control can reduce one dependency while increasing another. Outsourcing does not transfer ultimate business accountability. There is no presumption that developing a model is superior to renting access.

Illustrative choices: hosted access for low-criticality meeting summaries, qualified substitutes for customer service, autonomous execution for sensitive analysis if requirements warrant it, independent model development for a business whose competitive advantage depends on it. These are hypothetical, not prescribing those choices for every such workload.

### Proposed teaching unit

**Independence is an architectural choice, not a maturity score.**

Let me explain why I say that. The architect's responsibility is not to maximize independence. Determine which dependencies are acceptable, which must be mitigated, and which are unacceptable, in light of business criticality, cost, risk, security, regulatory obligations, competitive differentiation, recovery requirements and retained expertise.

The choice is justified by the business outcome, not by the existence of the technology. A chosen dependency must be explicit, understood, owned and governed. A claimed alternative should be proven against expected outcomes, budget, capacity, recovery limits and controls. See the existing vendor-exit principle and its two exercises in Canon 03.

Do not interpret the absence of a capability as a deficiency without a business requirement for it. No single score or sequence is implied. Revisit decisions when the business need, economics, supplier terms or available alternatives change.

**Status:** Author direction on choice framing accepted as a refinement request; proposed title, hook and final canon wording remain subject to author acceptance. No canon, curriculum or presentation files changed.

## Canon promotion and periodic requalification

**Date:** December 16, 2026

**Author decision:**

> lets promote them to canon.  
> there is a rule that we need to make sure is in this process, ans that rule is periodically review all of canon to make sure we are not contradicting old canon.  it may be outdated or we may not being logically consistent.   
> this doesnt need to be every time we add to canon, but it should be something we do

**Disposition:** Approve the four choice-based concepts following the recorded counterexample review. The original hierarchy and interim dimensions proposal are historical; they are not current canon. Canon 03 adds [The Four Choices of Enterprise Model Independence](../ai-architecture-playbook-canon/canon/03-agentic-architecture-governed-delegation.md#the-four-choices-of-enterprise-model-independence), its teaching hook, implications, evidence and scope limits, alongside the established supplier-dependency principle. The canon index adds the [Periodic canon requalification rule](../ai-architecture-playbook-canon/README.md#periodic-canon-requalification), including evidence, recorded findings and author disposition rather than silent revision.

**Targeted reconciliation:** The new choice framework supports the existing requirements-first technology-selection principle in Canon 02 and the vendor-exit/relocation and price-shock tests in Canon 03. Deliberate risk acceptance is not proof of substitutability. Independent execution does not eliminate all supplier dependencies. The review uses previously recorded conceptual counterexamples; no operational experiment or comprehensive canon-wide requalification has yet been performed. Curriculum and presentation files are unchanged.

The author requested periodic review but did not specify a frequency; a monthly default is proposed as a practical initial cadence given the current volume of canon additions. The review is not a gate on every addition, and findings should be submitted for author disposition before changing approved principles.

## Applying the principle to our own canon review architecture

**Author challenge · December 16, 2026**

> should the periodic review be an agent or a skill or an automation. 
> keep in mind the canon we just created“Never surrender the capability to replace the capability you rent"
> i rent you, so i need to architect as if i might need to replace you

**Proposed design, not an implemented or approved architecture:** Schedule deterministically; invoke a replaceable reasoning agent; execute a portable, version-controlled review skill within an independently controlled harness. Git retains the governing canon, methodology, state and review history. The current ChatGPT scheduled task is an initial invocation mechanism, not the sole authoritative definition or proven replacement capability.

| Responsibility | Proposed owner |
| --- | --- |
| Trigger and schedule | Replaceable deterministic scheduler, initially ChatGPT automation; target Linux systemd timer or equivalent |
| Review methodology | Platform-neutral instructions, review policy, findings schema and acceptance fixtures in Git; provider-specific skill wrapper is an adapter |
| Reasoning | Replaceable agent and model via an adapter, grounded against a pinned canon revision |
| Controls | Independently controlled harness for read/write scope, execution budgets, evidence, verification and human disposition |
| Persistent state | Git repository, dated findings, approval records and source revision |
| Accountability | Richard; agent proposes findings, never silently changes canon |

Use deterministic checks where possible (file inventory, broken links, schema and version consistency); reasoning for substantive contradictions and evidence review. Independently executing the review workflow does not imply independently operating a model. Hosted model execution can be retained while the orchestration, skill and data are controlled locally. No present business justification for reproducing a foundation model.

Proposed repository paths: `skills/canon-requalification/` (SKILL.md, review policy, schema and acceptance fixtures), `src/canon_reviewer/` (harness, model adapter and runner), `reviews/`, `tests/`, `deploy/`. Follow project bootstrap and existing repository conventions before implementation. Target Hugo-1 with manual invocation and a replaceable scheduler.

**Exit qualification:** simulate loss of incumbent OpenAI access; without that service, retrieve current canon and review methodology, invoke a qualified substitute, produce findings against the same evidence/acceptance contract, and preserve governance and review history. Verify outcomes within agreed cost and time limits. This is a proposed test, not executed evidence. The recurring ChatGPT task remains active; no portable runtime, skill, local timer or actual provider substitution has yet been implemented or qualified. Do not represent this design note as implementation.

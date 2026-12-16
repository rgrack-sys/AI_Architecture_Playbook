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

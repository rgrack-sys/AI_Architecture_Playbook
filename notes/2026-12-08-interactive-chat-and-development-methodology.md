# When interactive chat is enough and when development methodology is needed

**Classification:** Proposed supporting note for review. The published decision rule remains author guidance. This contribution does not approve or change Playbook canon.

**Origin:** Richard Grack's [LinkedIn post published December 8, 2026](https://www.linkedin.com/feed/update/urn:li:share:7536160933354598400/), preserved in the [publication archive](../linkedin/published/2026-12-08-interactive-chat-or-development/README.md). The Playbook source revision was `974fe99b662c6db6d43f0a6fbbbd015aad7f44a5`.

## Proposed teaching unit

> The distinction is dependable delivery - not whether some entity writes code.

Let me explain why I say that.

The post proposes a decision rule based on the required outcome, dependence on the result, and consequences of failure. Exploring an idea or completing an isolated task may be suitable for interactive chat when the person can inspect the result. A repeatable capability that other people depend on is a signal to apply development methodology. A one-off task involving sensitive data, irreversible actions, or serious consequences calls for stronger controls before starting.

The proposed boundary is a practical starting point, not a universal threshold. Personal inspection does not establish that every result is correct. The chat interface does not determine whether a capability requires development practices, and applying development methodology does not automatically require a custom application or an agent.

For a repeatable capability, the post proposes six questions:

- What must happen reliably?
- Who depends on the result?
- What counts as success, and how will we test it?
- What permissions are required?
- What happens when a step fails?
- Who will maintain the workflow?

The published closing recommendation is retained exactly:

> Before choosing the implementation, define what must work reliably and how you will know that it works mechanically, and how you will verify that the results are correct.

## Existing support and proposed contribution

The [source provenance](../linkedin/published/2026-12-08-interactive-chat-or-development/source-provenance.json) preserves all nine reviewed passages and the original approval records' hashes. C1-C3 have direct source support; C4 is a supported author inference. P1-P5 retain their proposal or mixed classifications.

| Reviewed item | Contribution and retained classification |
| --- | --- |
| C1 | Select the least complex mechanism that reliably achieves the outcome under the required controls. Direct support in Canon 02, evidence E2. |
| C2 | Keep predictable work in ordinary software and justify model calls explicitly. Direct support in Canon 03, evidence E1. |
| C3 | Put justified model calls behind a testable interface with preserved inputs and outputs, provenance, failure handling, and budget controls. Direct support in E1; retention qualification F1 remains acknowledged below. |
| C4 | A repeatable workflow does not automatically need a custom application or an agent. Supported author inference from E1-E3. |
| P1 | Chat sufficiency and the chat/development boundary. Author-proposed decision rule; direct evidence for the exact boundary was not supplied. |
| P2 | Stronger controls for sensitive data, irreversible actions, or serious consequences in a one-off task. Author risk recommendation. |
| P3 | The complete six-question development checklist. Author synthesis, not a checklist established in full by the supplied excerpts. |
| P4 | A practical calculation for cost per accepted outcome. Source-backed cost principle with an author-proposed calculation. |
| P5 | Define reliable mechanical operation and verification of correct results before choosing implementation. Author closing recommendation. |

For P4, the post proposes a defined comparison period, model and infrastructure charges, and development, review, rework, and maintenance time valued at an agreed hourly rate. The total cost is divided by the number of outcomes meeting defined acceptance criteria. Comparisons use the same outcome unit and quality threshold. Turnaround time is tracked separately; delays are priced only when business impact can be estimated. The detailed calculation remains guidance for review rather than a prescribed Playbook formula.

Pinned sources:

- [E1: Canon 03, deterministic code and model-invocation necessity](https://github.com/rgrack-sys/AI_Architecture_Playbook/blob/974fe99b662c6db6d43f0a6fbbbd015aad7f44a5/ai-architecture-playbook-canon/canon/03-agentic-architecture-governed-delegation.md#L162-L216).
- [E2: Canon 02, progressive mechanism selection and cost per verified outcome](https://github.com/rgrack-sys/AI_Architecture_Playbook/blob/974fe99b662c6db6d43f0a6fbbbd015aad7f44a5/ai-architecture-playbook-canon/canon/02-ai-ready-enterprise-architecture.md#L826-L830).
- [E3: Supporting technology-mechanisms note](https://github.com/rgrack-sys/AI_Architecture_Playbook/blob/974fe99b662c6db6d43f0a6fbbbd015aad7f44a5/notes/2026-11-07-technology-mechanisms-and-execution.md#L26-L33).

## Preserved research and Critic findings

G1 records the absence of direct evidence establishing chat sufficiency for the proposed examples. G2 records that the complete checklist is an author synthesis. Richard dispositioned both gaps as `AUTHOR_PROPOSAL`. The original gaps remain in the research history; publication did not supply missing evidence.

The final Critic reviewed the exact published draft. Richard acknowledged both remaining MINOR findings and locked draft 4 unchanged:

- **F1, retention:** Preserving audit evidence does not necessarily require keeping complete raw inputs and outputs. The Critic identified approved access, minimization, redaction, and retention constraints as an implementation qualification, particularly for sensitive information or credentials.
- **F2, cost scope:** The cost paragraph does not state whether infrastructure includes non-model application programming interface (API), service, and workflow-platform fees. The Critic recommended testing both subscription and metered approaches and avoiding double counting.

These observations are retained as acknowledged limitations. This note does not revise the historical post, mark either finding resolved, or create a new backlog capture. The series review passed against one prior post; the supplied publication history was incomplete.

## Questions for any later canon proposal

The Playbook's canon rule requires trying to break an important principle before accepting the principle. The following questions are review prompts, not completed validation:

- What competence, evidence, and controls make personal inspection adequate for a particular task?
- How should development practices scale for a low-risk workflow compared with a repeatable capability with serious consequences?
- Does the six-question checklist expose the important failure paths and maintenance responsibilities in concrete examples?
- Can a cost comparison include the full service and labor boundary without double counting, while holding outcome quality constant?
- What would require revising the proposed boundary when risk, dependence, capability, or operating conditions change?

Approval to archive the post or retain this supporting note would not answer these questions or promote the proposed decision rule to canon.

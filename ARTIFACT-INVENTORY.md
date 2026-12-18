# AI Architecture Playbook Artifact Inventory

**Last reconciled:** November 4, 2026

GitHub is the project source of truth. ChatGPT Library is a durable artifact surface, but it does not synchronize automatically with the repository.

## Repository structure

- `ai-architecture-playbook-canon/` — current canon and archived canon snapshots
- `curriculum/` — architectural methodology curriculum
- `linkedin/` — LinkedIn post source
- `GIT-WORKFLOW.md` — synchronization and publication procedure

## Library artifacts added to the repository

| Library artifact | Repository path | Status |
| --- | --- | --- |
| `01_ai_architecture_starts_before_the_ai.md` | `linkedin/01_ai_architecture_starts_before_the_ai.md` | Added |
| `linkedin_post_2_automation_boundaries-posted.md` | `linkedin/02_automation_boundaries.md` | Added with normalized series filename |
| `03_evidence_before_reasoning.md` and identical numbered copies | `linkedin/03_evidence_before_reasoning.md` | Added once; duplicates excluded |
| Post 4 final — Evidence Is an Architectural Control | `linkedin/04_evidence_is_an_architectural_control.md` | Final posted text captured October 21, 2026 |

## Agent workflow specifications

| Artifact | Repository path | Status |
| --- | --- | --- |
| `linkedin-publishing-agent` V1 build specification | `linkedin/agent/v1-build-spec.md` | Added; implementation target is a separate repository |
| `linkedin-publishing-agent` V1 core build status | `linkedin/agent/build-status-2026-11-02.md` | Review capture ledger merged through PR #10; source-linked follow-on/Critic backlog artifacts; 59 tests; six-job PR and merged-main CI passed; draft-v004 final Critic pass complete |

| LinkedIn content / Critic backlog | `linkedin/backlog/content-backlog.md` | Added; BL-001 preserves authority-boundary follow-on question from live-smoke-001 critique-v004/F1; backlog is not canon |

## Library-only binary artifacts

The following binaries remain durable in ChatGPT Library but are not currently tracked by Git. The authenticated GitHub connector used by ChatGPT Work can publish repository text and Git objects but cannot stream these local binary files. The 43.5 MB source deck should be added only through a Git LFS-capable checkout or another explicitly approved binary-storage policy.

| Library artifact | Status |
| --- | --- |
| `post1.png` | Library-only; pending binary publication path |
| `Post2.png` | Library-only; pending binary publication path |
| `Evidence Before Reasoning.png` | Library-only; pending binary publication path |
| `Adobe_AI - EA Coworker_Methodology.pptx` | Library-only; pending binary publication path |
| `Data_in_Motion_REVISED_05162026.pptx` | Library-only; use Git LFS if added to the repository |

## Library artifacts deliberately not copied over current GitHub files

The Library copies of `README.md`, `GIT-WORKFLOW.md`, `01-ai-foundations.md`, `02-ai-ready-enterprise-architecture.md`, and `02-ai-ready-enterprise-architecture-v0.2.md` are older snapshots or duplicates. They remain in Library but are not authoritative and must not overwrite the current GitHub canon.

## Duplicate handling

`03_evidence_before_reasoning.md`, `03_evidence_before_reasoning(1).md`, and `03_evidence_before_reasoning(2).md` were byte-equivalent in content. The repository retains one normalized file.

## Overlimit conversation recovery — 2026-11-04

The terminal portion of the overlimit LinkedIn development chat is archived in the private `rgrack-sys/linkedin-publishing-agent` repository as `docs/overlimit conversation.md` (commit `3e522b0c1e14672cd3c6026df019e7e0565e0f0f`). It is a partial, 552-line transcript, not proof of full original chat coverage.

The non-canonical audit records are:

| Artifact | Repository path | Status |
| --- | --- | --- |
| Recovered decision register | `linkedin/agent/recovery/2026-11-04-decision-register.md` | Documented decisions, source-linked; distinguishes approval from executed state |
| Preservation gap analysis | `linkedin/agent/recovery/2026-11-04-gap-analysis.md` | Open verification and archival gaps, prioritized |
| Session handoff | `linkedin/agent/recovery/2026-11-04-session-handoff.md` | Resumption instructions; TEXT_LOCKED and publication remain unverified |

No new canon was promoted by this audit. Local working artifacts in Git-ignored `workspace/live-smoke-001` have not been independently verified or published to GitHub.

## Reviewed-artifact recovery source addition — 2026-11-04

| Artifact | Repository path | Status |
| --- | --- | --- |
| Recovery service, CLI and tests | `rgrack-sys/linkedin-publishing-agent` PR #13, commit `a7e6a1cfa2f7f2cbeec47974cf7dfa86cb054740` | Implemented, six PR CI jobs passed |
| Recovery operator guide | `linkedin-publishing-agent/docs/reviewed-artifact-recovery.md` | Added |
| Live author disposition / text-lock record | Hugo-1 `workspace/live-smoke-001/` | **Pending** author approval and execution; not yet Git archived |

This implementation is not canon. The exact post-specific author approval, lock artifacts, and Git archival must still be performed.

### Verified private Git archive for live-smoke-001 — 2026-11-05

The locked text, exact draft, Critic evidence, author disposition, approval, adoption and state/event records, two captures, and SHA-256 manifest are now in private `rgrack-sys/linkedin-publishing-agent` `docs/decisions/live-smoke-001/` at [commit `29851bf`](https://github.com/rgrack-sys/linkedin-publishing-agent/commit/29851bfaf1f59fd623c33aa5211b682bc4a1d689). The verified repository state is `TEXT_LOCKED`, with `publication_approved=false`; no graphic or publication stage is yet complete. Earlier pending-archive notes are historical and superseded by this entry.

### Storage boundary made explicit in agent CLI — 2026-11-05

The private agent repository now provides `artifacts <post-id>` and the `status.artifact_locations` object to distinguish the ignored runtime `workspace/<post-id>/` from tracked decision evidence `docs/decisions/<post-id>/`. It compares local hashes, reports local HEAD archive tracking, and does not claim remote GitHub push confirmation. Implemented in [agent PR #14](https://github.com/rgrack-sys/linkedin-publishing-agent/pull/14), merged at `47e690eb066eae1fa7e9a270032381ce3b7ec6df`; README, `docs/artifact-storage.md`, Git workflow and other docs were updated. Not a change to canon or publication status.

### Manual visual V001/V002 governance pilot — 2026-11-05

Visual source and raster pilot bundle generated locally for `live-smoke-001` (original PNG, editable SVG reconstruction and V002 revision, provisional QA, manifests and validation scripts). Governance documents/index are present on [agent draft PR #16](https://github.com/rgrack-sys/linkedin-publishing-agent/pull/16). **The full ZIP contents are not yet pushed to agent GitHub** and require the operator's explicit import before the PR can merge. Operational visual automation is tracked in [issue #15](https://github.com/rgrack-sys/linkedin-publishing-agent/issues/15). Graphic and publication approvals remain pending.

### V003 visual candidate and process — 2026-11-05

Private agent PR #16 includes V002-F1/F2/F3 findings and reusable visual-preflight command + documentation, while V003 SVG/PNG/source review package is awaiting Git import. Locked text and V001/V002 remain unchanged. New source digest `51f1880d927373c95f1408bca579d58c0cc70407eb76d673f2b83fb1f590065c` and PNG digest `28e16fafea5274e3872f6b3122ff5382f018d4f1f4423da2a6a389aa4fb9c829`. This is a controlled visual QA *candidate*, not a graphic lock nor an operational image pipeline. See [agent PR #16](https://github.com/rgrack-sys/linkedin-publishing-agent/pull/16) and [issue #15](https://github.com/rgrack-sys/linkedin-publishing-agent/issues/15).


## November 7, 2026 architecture conversation reconciliation

**Remote baseline:** `main` at `c816732fe365d8cdb57a60ad3df3d7d250cdfb8e` (November 6). **Audit scope:** November 7 architecture discussion available in the conversation context and recovered decision summary; *not* a complete historical transcript export or local Windows/Linux checkout audit.

| Decision or artifact | Destination | Classification | Status |
| --- | --- | --- | --- |
| Outcome Before Mechanism; process readiness; tacit process/business context/data distinction | `ai-architecture-playbook-canon/canon/02-ai-ready-enterprise-architecture.md` | Approved working canon | Integrated November 7 |
| Progressive technology justification and cost per verified outcome | `ai-architecture-playbook-canon/canon/02-ai-ready-enterprise-architecture.md` | Approved working canon | Integrated November 7 |
| Information vs integration authority; bounded autonomy; human accountability | `ai-architecture-playbook-canon/canon/03-agentic-architecture-governed-delegation.md` | Approved working canon | Integrated November 7 |
| Failure detection, state preservation, outcome reconciliation and governed recovery | `ai-architecture-playbook-canon/canon/03-agentic-architecture-governed-delegation.md` | Approved working canon | Integrated November 7 |
| Concrete technical components, invocation patterns and example execution | `notes/2026-11-07-technology-mechanisms-and-execution.md` | Supporting corpus | Added November 7 |
| Five scenarios and future animation framing | `presentations/2026-11-07-agent-execution-animation-scenarios.md` | Presentation backlog | Added November 7; storyboard deferred |
| Terms and alternate meanings | `notes/2026-11-07-architecture-glossary.md` | Supporting glossary | Added November 7 |

**Unverified:** Full conversation-by-conversation coverage of all historical Playbook chats; any uncommitted local Windows/Linux files; whether separate agent repository artifacts have since changed. Do not equate this scoped reconciliation with a complete historical or multi-machine audit. Preserve existing Library-only binary exclusions above.


### Human authorship clarification — November 7, 2026

User-supplied excerpt from another Playbook chat integrated into `ai-architecture-playbook-canon/canon/03-agentic-architecture-governed-delegation.md`. Clarifies agent candidate, human-edited final artifact, and publication receipt as separate records. Classification: clarification of existing approved working canon; not a claim of full historical chat coverage.

## November 10, 2026 targeted reconciliation of November 7 discussion

**Scope and provenance:** User-requested follow-up to the November 7 mobile architecture conversation, reconciled against previously committed Canon 02–03, supporting notes, and the November 7 artifact inventory. This is an **additive clarification**: Canon 01 is unchanged; prior content of Canon 02 and Canon 03 is preserved. It is **not** an assertion that the complete November 7 chat transcript, all historical conversations, or either local machine was inspected.

| Restored item | Classification | Authoritative location |
| --- | --- | --- |
| Architectural Efficiency Before Invocation Optimization, including synchronous/batch/cache/event/asynchronous/polling choices and cost per verified outcome | Approved working-canon clarification | `ai-architecture-playbook-canon/canon/02-ai-ready-enterprise-architecture.md` |
| Explicit fit assessment of flat files, relational, graph, and big-data approaches | Approved working-canon clarification | `ai-architecture-playbook-canon/canon/02-ai-ready-enterprise-architecture.md` |
| “An agent decides what it needs; the architecture decides how to get it,” qualified by evidence and authority controls | Approved working-canon clarification | `ai-architecture-playbook-canon/canon/03-agentic-architecture-governed-delegation.md` |
| Explicit accountable-owner question | Approved working-canon clarification of existing human-accountability principle | `ai-architecture-playbook-canon/canon/03-agentic-architecture-governed-delegation.md` |
| Model, agent, API, classifier, deterministic workflow, data stores, and invocation-pattern definitions | Supporting glossary, not new policy | `notes/2026-11-07-architecture-glossary.md` |
| Lexical match and semantic sufficiency definitions in LinkedIn Publishing Agent Issue #29 | Proposal only; not promoted to Playbook canon | Separate LinkedIn Publishing Agent repository, commit `3d271bb9` |

**Verification boundary:** GitHub `main` commit and changed-file integrity must be checked after the update. Hugo-1 and Windows checkout branch, HEAD, working-tree state, and fetch comparison require commands executed on those devices; a remote repository inspection alone cannot certify local synchronization. Preserve uncommitted work and do not reset, clean, or blindly pull.


## November 23, 2026 — Data access and model training discussion

**Baseline examined:** main at 0f46a0fb61dbcaf6e5b93df3005c5daebff33270. **Archive branch:** docs/data-access-vs-training-20261123. **Scope:** The current discussion and source review; not an audit of all historical conversations or physical-machine checkouts.

| Artifact | Repository path | Classification |
| --- | --- | --- |
| Data access is not model training | [Supporting note](notes/2026-11-23-data-access-is-not-training.md) | Source-vetted analysis and candidate teaching wording; not new canon approval |
| Discussion provenance and approval state | [Session record](notes/2026-11-23-data-access-is-not-training-session.md) | Scoped conversation record; user wording preserved, earlier assistant turns explicitly summarized |

The argument is consistent with existing Canon 01 distinctions between inference, training, model weights, and external retrieval. A separate technical Critic examined the claim and its material qualifications. The archive preserves primary sources, a test-time-training counterexample, system-boundary and retention qualifications, and the proposed teaching sentence: **Querying your data can inform the answer without training the model.**

No new canon or presentation approval is inferred. The three intended changed paths are this inventory and the two notes. Publication and readback must be verified separately after the commit; neither remote publication nor a cloud checkout proves Windows or Hugo-1 synchronization.

### November 23, 2026 — Explicit acceptance and retention of teaching hooks

Richard subsequently stated, **"The candidate is acceptable and correct,"** and directed that catchphrases be retained, followed by **"Let me explain why I say that."** This entry supersedes the pending-candidate classification above for this principle while preserving that earlier entry as history.

| Artifact | Repository path | Accepted state |
| --- | --- | --- |
| Catchphrase and explanation teaching convention | [Playbook README](ai-architecture-playbook-canon/README.md#teaching-convention-catchphrase-then-explanation) | Author-directed presentation and talk-track convention |
| Data access is not model training | [Canon 01, section 7](ai-architecture-playbook-canon/canon/01-ai-foundations.md#7-data-access-is-not-model-training--november-23-2026) | Accepted foundational clarification with retained hooks and precise explanation |
| Source-backed explanation and preserved phrasing | [Supporting note](notes/2026-11-23-data-access-is-not-training.md) | Accepted; original candidate remains traceable at e5531ffe36aabb32866eaa40dc6126374f3d6470 |
| Explicit acceptance and author direction | [Session record, sections 8-9](notes/2026-11-23-data-access-is-not-training-session.md) | User statement preserved; prior candidate state retained as historical provenance |

The separate editorial/technical review supported evaluating the hook and accepted explanation together. The teaching convention allows deliberate simplification and context-dependent language in the hook while preserving technical accuracy in the explanation. It adds no new approval gate. The current publication contains only these documentation updates and the earlier discussion archive; completion of a future deck or external publication is a separate activity.


## December 8, 2026 - Interactive chat and development methodology

| Artifact | Repository path | Classification |
| --- | --- | --- |
| Verified LinkedIn publication | [Published-post archive](linkedin/published/2026-12-08-interactive-chat-or-development/README.md) | Published externally; exact approved text, upload graphic and ALT, with browser-observed receipt |
| Decision rule, source boundaries and review questions | [Supporting note](notes/2026-12-08-interactive-chat-and-development-methodology.md) | Proposed supporting material for review; author proposals and acknowledged limitations retained; no canon promotion |

[Live post](https://www.linkedin.com/feed/update/urn:li:share:7536160933354598400/). The source revision was `974fe99b662c6db6d43f0a6fbbbd015aad7f44a5`. Publication and approval of the LinkedIn package do not approve new Playbook canon. The publication archive preserves original receipt fields and identifies the graphic as the upload original.

## December 15, 2026 — Agent memory research and gap assessment

[2026-12-15-agent-memory-gap-assessment.md](notes/2026-12-15-agent-memory-gap-assessment.md) records the session request, compares four agent memory functions with the canon and supporting corpus, and proposes tests for reuse of prior experience, revocation and changes to procedures. The research addresses syllabus questions 5 and 9. It awaits author review. Canon, curriculum and presentation materials remain unchanged.

## December 15, 2026 — Memory in the working canon

The [follow-up decision and review record](notes/2026-12-15-agent-memory-gap-assessment.md#canon-integration) supersedes the pending status above. Richard selected the pickup teaching unit and CoALA classification and directed completion of the identified gaps. The [canon index](ai-architecture-playbook-canon/README.md#canonical-papers) links to the new sections in Canon 01 (§8), Canon 02 (§12) and Canon 03 (§14). The tests describe expected behavior. No curriculum or presentation files changed.

## December 15, 2026 — Regulated information in task context

[Review and acceptance](notes/2026-12-15-agent-memory-gap-assessment.md#disposition-review-and-acceptance) records the author instruction, regulatory limits and stress tests. Canon 02 §13 adds the teaching unit and disposition requirements. Canon 03 §14 adds scenario 10 to the nine earlier memory scenarios. Execution remains unverified.

## December 15, 2026 — Approval by class of improvement

[Author decision and design review](notes/2026-12-15-authority-to-adapt.md#approval-by-class) records how governance rules can satisfy the approval step. Canon 02 connects business context to the Learn step. Canon 03 specifies how to verify an individual change and tests the limits of the grant.

## December 15, 2026 — Who is holding my cheese hostage?

[Canon 03](ai-architecture-playbook-canon/canon/03-agentic-architecture-governed-delegation.md#who-is-holding-my-cheese-hostage) pairs the hook and counterquestion with the principle of retaining the ability to replace a rented capability. The [decision and review](notes/2026-12-15-who-moved-my-cheese.md#canon-decision-and-review) records the author’s instruction, supporting sources and limits. The two exercises specify how to test loss of access and unaffordable pricing. No operational drill was run.

## December 16, 2026 — Four Levels of Enterprise Model Independence

[Framework candidate and session record](notes/2026-12-16-four-levels-of-enterprise-model-independence.md) preserves the author-requested four-level classification (Access, Substitution, Execution, Reproduction), discussion of closed versus open weights, relationship to the existing vendor-exit principle, and deferred vetting questions. Preservation requested; not yet approved canon. No canon, curriculum or presentation files changed.

## December 16, 2026 — Choice-based model independence and periodic canon requalification

The [author's promotion decision and review record](notes/2026-12-16-four-levels-of-enterprise-model-independence.md#canon-promotion-and-periodic-requalification) supersede the earlier candidate status. [Canon 03](ai-architecture-playbook-canon/canon/03-agentic-architecture-governed-delegation.md#the-four-choices-of-enterprise-model-independence) adopts the four choices with implications, counterexamples and evidence requirements. The [canon governance rule](ai-architecture-playbook-canon/README.md#periodic-canon-requalification) requires periodic whole-canon review for consistency, currency and evidence, with author disposition of changes. No full review or operational drill is claimed; curriculum and presentation files remain unchanged.

## December 16, 2026 — Rent the intelligence. Retain the process

The [author decision and initial exit qualification assessment](notes/2026-12-16-four-levels-of-enterprise-model-independence.md#initial-exit-qualification-assessment) record the approved hook, five exit questions and documentary evidence/gaps. [Canon 03](ai-architecture-playbook-canon/canon/03-agentic-architecture-governed-delegation.md#rent-the-intelligence-retain-the-process) adopts the teaching unit. The incumbent task instructions are retained as a reconstruction aid; no independent provider-exit execution was demonstrated. No curriculum or presentation changes.

## December 17, 2026 — Full model-independence and process-portability dialogue

[Conversation archive](notes/corpus/2026-12-16-model-independence-and-process-portability-conversation.md) preserves the substantive user/assistant exchange in chronological order from LLM families through model weights, the discarded hierarchy, the four choices, periodic requalification, provider-dependency challenge, the retained-process principle and the five-question self-assessment. Classified as supporting corpus, not canon; transcribed from available conversation text, with diagrams/UI converted to Markdown and routine progress/tool messages omitted. The [decision record](notes/2026-12-16-four-levels-of-enterprise-model-independence.md) and current canon remain the authoritative dispositions.

## December 17, 2026 — Who is holding my cheese hostage?

The [conversation transcript](notes/corpus/2026-12-15-who-moved-my-cheese-conversation.md) preserves Richard’s prompts, Oscar’s replies and progress updates from the December 15 discussion through the December 17 archive request. The [decision record](notes/2026-12-15-who-moved-my-cheese.md#canon-decision-and-review) identifies which ideas entered Canon 03. The transcript adds no new approvals.

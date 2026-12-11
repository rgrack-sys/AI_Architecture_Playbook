# When interactive chat is enough: published-post archive

Richard Grack published [this LinkedIn post](https://www.linkedin.com/feed/update/urn:li:share:7536160933354598400/) on December 8, 2026. The browser agent reloaded the live post and verified the complete approved text and ALT text at 20:14:44 UTC. The four-panel graphic was visibly inspected.

| Artifact | Identity and role |
| --- | --- |
| [final-linkedin.txt](final-linkedin.txt) | Exact published draft 4; 2,432 characters; SHA-256 `0d41151676e72417242ca72c0c379f4c3aed0f21697809eed9e7ec84f824c102` |
| [graphic.png](graphic.png) | Exact approved graphic 4 upload original; SHA-256 `d8fcef1cd2377dd2b3fab9f7b7c102c5c7136228d41a96166af541b61ab08517` |
| [alt-text.txt](alt-text.txt) | Exact saved ALT text; 804 characters; SHA-256 `78b59081cf926aab610e628e0c6e8b92b40d4c40603fd641e6cd1db6b64e8822` |
| [agent-publication-receipt.json](agent-publication-receipt.json) | Unchanged browser-observed receipt copied from the publishing agent |
| [live-verification.json](live-verification.json) | Original live readback result after reload |
| [source-provenance.json](source-provenance.json) | Source revision, exact original-record references, claim classifications, research-gap dispositions and acknowledged Critic findings |

The uploaded PNG is not a downloaded LinkedIn rendition. LinkedIn displayed a resized image; verification of the served image was visual, not a comparison of binary hashes. The exact server publication timestamp was not observed. The receipt records the verification time and real post identifier without inventing a server timestamp or retrospective author attestation.

LinkedIn initially compressed paragraph spacing. The agent edited the same post once to restore the approved blank lines, then reloaded and verified the exact final text. One post was created. Inspect the existing permalink before any publication retry.

The original receipt belongs to the publishing agent at commit `bf83a5590297665a6477d2df8b5189b133dccf55`, path `docs/decisions/interactive-chat-or-development/publication-v001/receipt.json`. Evidence filenames inside the original receipt refer to that agent-owned audit and archive, not to an assertion that every evidence file is copied here. The private agent repository retains the original authorization, formatting recovery, artifact-preservation proof and independent audit. Raw browser screenshots are omitted from this contribution because the surrounding screen contains unrelated account information.

The receipt's original `source_writeback_authorized=false` field remains unchanged as historical publication-stage evidence. Any later contribution approval belongs in a separate decision record. The publication is externally verified; integration of this archive and the [supporting note](../../../notes/2026-12-08-interactive-chat-and-development-methodology.md) into the Playbook remains subject to contribution review. The supporting note is proposed material, and the author-proposed boundary, checklist and calculation remain proposals. This archive grants no canon authority.

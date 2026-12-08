# STM/CTSC Investigation — Continuation Handoff

**Updated:** 8 December 2026  
**Current branch:** `investigation/stm-ctsc-oe-informed-audit`  
**Current experimental state:** CTSC paper-source primary run completed; independent reconstruction challenge pending.

## Repository purpose and instrument roles

This investigation tests whether STM and CTSC do what they claim, whether their outputs are sufficient for continued reasoning, whether explicit inference can augment insufficiency, and which productive tensions should remain unresolved.

- **CTSC** is the chunking strategy directly applied to flattened documents such as papers.
- **STM** is the conversation/session-terrain strategy, using the shared chunking capability while adding conversation-specific observation and reconstruction concerns. Do not apply STM to a paper as though it were a chat-session record.
- **OE-skills** supplies an observational discipline for examining application and result. It is not the chunking method, not a prior processing stage, and not an authority exempt from examination.

The two coupled objects of audit are always: (1) what the method actually does in operation, and (2) what structure its application produces.

## Design and exact pins

- Experiment design: [PAPER-APPLICATION-EXPERIMENT.md](PAPER-APPLICATION-EXPERIMENT.md)
- Primary CTSC paper application result: [PAPER-APPLICATION-RESULT.md](PAPER-APPLICATION-RESULT.md)
- Terrain: https://arxiv.org/html/2609.26891v3
- CTSC skill: `cross-terrain-structural-chunking/SKILL.md`, version `0.1.0`, blob `abc6de31408394f2ee33ac467dc04c2131a567ac`
- STM skill: `session-thread-mining/SKILL.md`, version `1.3.2`, policy revision `2.3`, blob `66b02dd870a9c8d73e7b39d386aba60791a41d96`
- OE-skills: commit `e0239454bebe16b5a6e95fb1f9010bec12b35a6d`

The primary CTSC run used one complete initial prompt, not a predetermined prompt sequence. It was conducted in a clean session without prior paper analysis. The full prompt was delivered in the prior working conversation but is not yet stored as a repository artifact; if exact prompt-level reproducibility is needed, recover and commit the exact text rather than reconstructing it from memory.

## Primary result in one view

The clean-session run produced eight analytical chunks (C1–C8), reconnecting the paper's research problem, `invoke` primitive, JAZ implementation, experimental controls, StuLife recall experiment, AppWorld self-improvement experiment, related work and conclusion scope.

It judged the reconstruction adequate for critical continuation, not for independent reproduction, complete implementation verification or universal validation. It retained seven observer-generated candidate completions (I1–I7) and several productive tensions.

Most significant CTSC application limitation: no sufficiently explicit relationship-level provenance register. The relationship map and chunk rationales do not consistently make each edge independently traceable and challengeable. The application trace was retrospective rather than a contemporaneous record. No independent reconstruction or chunk/edge-removal perturbation was performed.

Most significant epistemic qualification: "adequate for critical continuation" is currently the original observer's reasoned self-assessment, not an independently tested result.

## Immediate next step: independent reconstruction challenge

Run a separate, genuinely clean session. Give it only:

1. The original arXiv v3 paper.
2. The exact pinned CTSC skill.
3. The declared experimental objective and source boundary.

Do not provide the eight chunks, relationship diagram, I1–I7, current result report or this handoff before the independent reconstruction is complete. Do not prescribe chunk count, chunk schema, traversal order or the expected relationships. Ask it to preserve provenance, uncertainty, tensions and its actual application trace. Preserve the complete transcript and outputs before comparison.

After the independent result is complete, compare both reconstructions relationally, not by summary wording. Examine shared and divergent distinctions, dependencies, chunk boundaries, evidence links, inferences and unresolved matters. Explain differences against source material, observer position and assumptions. Agreement is not proof of correctness; disagreement is not automatically failure.

A later perturbation may remove selected chunks or relationships and test whether a fresh observer can still perform the declared continuation task. Treat this as a separately labelled experiment, not part of the independent reconstruction run.

## Verification issue to resolve before using the numerical results

The result record transcribes StuLife JAZ far-recall as **72.5% at $15.6**, while an earlier preliminary paper account in the investigation recorded **69.9% at $18.3**. Do not silently choose one. Reopen the exact v3 source tables and establish whether the difference is due to version, run, metric, table selection or transcription error. Verify the other numerical claims and whether uncertainty measures are actually preserved.

The report also initially states seven appendices A–G, then corrects itself to six appendices A–F. The corrected inventory is A–F, but retain this as an example of why source-level verification matters.

## Questions that remain open

- Does the independent observer recover the same load-bearing relationships?
- Is the current relationship register proposal a useful lightweight augmentation, or does it over-formalise CTSC?
- Is relationship-level provenance a CTSC specification gap or an execution gap in this application?
- Which CTSC responsibilities can be evidenced from the run, and which are only asserted retrospectively?
- What parts of OE transfer to paper terrain, and what lies outside its current observational vocabulary?
- How should a separate STM session-record experiment test conversation-specific extensions without confusing them with CTSC's shared capability?
- What evidence would establish reconstructive sufficiency beyond self-assessment?

## Guardrails

- Do not modify CTSC, STM or OE-skills based on the single paper run alone.
- Do not convert I1–I7 into source claims or author terminology.
- Do not treat all absences as defects or resolve productive tensions prematurely.
- Do not conflate the paper's empirical evidence with its broader design extrapolation.
- Do not claim cross-terrain validation from one paper application.
- Keep source-supported, reconstructed, inferred and unresolved material distinguishable.
- Preserve the complete primary transcript; the result summary is not a substitute.
- Keep STM and CTSC as distinct terrain-specific strategies sharing a chunking capability; keep OE as an observational discipline whose own adequacy remains open.

## Repository continuity

This investigation is documented under `investigations/stm-ctsc-oe-informed-audit/`. The original experiment design remains unchanged. The result and this handoff record the first completed CTSC external application; they do not amend the instrument specifications.

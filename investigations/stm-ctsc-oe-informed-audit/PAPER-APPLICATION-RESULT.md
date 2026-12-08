# CTSC Paper Application — Experimental Result

**Status:** Primary clean-session application completed; independent challenge not yet performed.  
**Date recorded:** 8 December 2026  
**Terrain:** “Harness as a Language: A Minimalist Agent Framework With Maximal Expressivity,” arXiv:2609.26891v3, https://arxiv.org/html/2609.26891v3  
**Chunking strategy:** CTSC  
**Observational instrument:** OE-skills at `e0239454bebe16b5a6e95fb1f9010bec12b35a6d`  
**CTSC skill blob:** `abc6de31408394f2ee33ac467dc04c2131a567ac`  
**Design:** [PAPER-APPLICATION-EXPERIMENT.md](PAPER-APPLICATION-EXPERIMENT.md)

This document records the result supplied from the primary clean session. It is a durable continuation record, not a claim that the report has been independently re-executed or fully source-verified. The clean-session report remains the primary evidence; retain its complete transcript and any generated artifacts separately.

## 1. Experimental objective and boundaries

The experiment examined whether CTSC could be applied to a flattened presentation paper to reconstruct its significant organisation sufficiently for continued reasoning. OE-skills was used as an observational discipline to examine both the application and its result. STM was not applied to the paper as though it were a chat-session record.

The two coupled objects were:

1. **Application:** source inspection, traversal, structural recognition, relationship reconstruction, chunk construction, provenance, inference and uncertainty handling.
2. **Result:** the redeveloped structure—what it preserved, exposed, changed, omitted or left unresolved, and whether it supported continued reasoning.

The run reported no skill modifications, no prior paper analysis supplied, no framework synthesis or adoption recommendation, and no mid-run experimenter steering. The CTSC and OE revisions were checked during the run; the report records an exact CTSC blob match and the pinned OE commit.

## 2. Source terrain and inspection

The source was the arXiv HTML v3 representation. The report found that it preserved section hierarchy, cross-references, tables, captions, appendices, experimental prompts and execution traces. It also noted that the source's editorial order could encourage a misleading linear reading: important evidential dependencies cross between the main text and appendices.

A correction was made within the report: the source has **six appendices, A–F**, not seven A–G. The report also notes that visual rendering of every embedded figure was not independently inspected; figure-specific details beyond textual descriptions remain unverified.

The external reference frame was to reconstruct the paper's publicly expressed intellectual development and evidential dependencies for later critical reasoning, without claiming to reconstruct the authors' private thought processes or attributing observer-generated completions to them.

## 3. Observed application

The traversal was not strictly section-by-section. It moved between:

- Abstract, contents and introduction to establish the research problem.
- §2 and Appendix A to distinguish and formalise `invoke`.
- §3 and Appendix B to distinguish the primitive from JAZ's implementation.
- §4 and Appendix C to establish experimental design and controls.
- §4.1, Table 1, Appendix C.2, Appendix E.1, Appendix F.1 and Table 3 for long-horizon recall.
- §4.2, Table 2, Appendix C.3, Appendix E.2, Appendix F.2 and Table 4 for continual self-improvement.
- §5 and §6 for positioning and conclusion scope.

Three material reconstruction changes were reported:

1. `invoke` and JAZ had to be separated: the former is the proposed language-level primitive; the latter is an implementation with serialization, scoping and hooks.
2. Experimental results had to be interpreted together with their controls and implementation-specific conditions.
3. Execution traces were treated as mechanism-level evidence, not decorative examples, because they help explain how the reported capabilities were used.

The application did not treat each section as a chunk, produce a paragraph summary, use the abstract as a proxy for evidential strength, apply STM to the paper, or use OE instruments as a predetermined paper-analysis schema.

**Trace limitation:** the report acknowledges that its application trace was partly reconstructed retrospectively. It is not a verbatim, contemporaneous record of every traversal decision and therefore cannot fully establish the session's actual cognitive trajectory.

## 4. Redeveloped structure

The report constructed eight purpose-bounded analytical chunks:

| ID | Chunk | Principal source units | Role |
|---|---|---|---|
| C1 | Research problem and design proposition | Abstract; §1; §2.3; §6 | Motivation to replace specialised harness components with an expressive agent-loop primitive |
| C2 | The `invoke` primitive | §2.1–2.3; Appendix A; Figures 1–2 | Functional invocation, generated function bodies, recursion and programmatic access to inputs/history |
| C3 | JAZ as an implementation | §3; Appendix B | Serialization, dynamic scoping, hooks, configuration and resource controls |
| C4 | Experimental comparison and controls | §4; Appendix C | Shared methodological conditions for interpreting both experiments |
| C5 | Long-horizon recall | §4.1; Table 1; Appendix C.2; Appendix E.1; Appendix F.1; Table 3 | StuLife, far recall, history preservation, retrieval, comparative performance and traces |
| C6 | Continual self-improvement | §4.2; Table 2; Appendix C.3; Appendix E.2; Appendix F.2; Table 4 | AppWorld sequence, meta-agent, solver agents, feedback, prompt/tool modification and costs |
| C7 | Position within existing work | §1; §5; references | Contribution in relation to ReAct, CodeAct, RLMs, minimal harnesses, multi-agent and memory systems |
| C8 | Scope of the conclusion | Abstract; §4; §6; Responsible Use Statement | Relationship between the two demonstrations and broader design extrapolation |

C1–C7 were marked source-supported; C8 was marked reconstructed because it represents an analytical relationship between evidence and conclusion scope. The report's relationship map distinguishes motivation, formalisation, implementation, experimental conditioning and evidential support. It deliberately does not represent a single execution sequence.

### Quantitative results retained by the clean-session report

The following values are transcribed from that report and **must be checked against the cited source tables before reuse as verified facts**.

**StuLife — Table 1, as reported:**

| Method | Far-recall pass | Cost |
|---|---:|---:|
| CodeAct, per-task | 24.8% | $4.4 |
| CodeAct + subagents | 38.5% | $13.8 |
| Letta/MemGPT, less search | 61.5% | $45.1 |
| Letta/MemGPT, more search | 66.6% | $93.8 |
| JAZ invoke | 72.5% | $15.6 |

The report also gives 74.1% for JAZ over all scored tasks, and describes a trace in which the relevant lecture was 291 tasks earlier. The trace reportedly shows the agent recovering the protocol and answering correctly in five of six runs.

**AppWorld — Table 2, as reported:**

| Method | TGC | SGC | Cost |
|---|---:|---:|---:|
| CodeAct, official baseline | 48.2% | 20.4% | $16.6 |
| CodeAct, JAZ implementation | 67.5% | 43.4% | $10.2 |
| CodeAct + subagents | 71.1% | 47.6% | $21.6 |
| ACE, 10% training | 69.9% | 47.1% | $30.6 |
| ACE, batched full training | 74.9% | 52.2% | $116.1 |
| JAZ invoke | 74.2% | 51.1% | $20.9 |

The report interprets JAZ as approaching the full-training ACE result at substantially lower cost, while not exceeding ACE on both metrics. It reports traces in which the meta-agent modified prompts in all six runs and created helper tools in five.

**Verification warning:** an earlier preliminary account of this paper in the surrounding investigation recorded different StuLife headline values (69.9% and $18.3). Do not silently reconcile the discrepancy. Reopen the exact v3 source tables and determine whether this reflects a version/run/metric distinction or an error in one of the accounts. Also check whether the claim that uncertainty measures are preserved is supported by the actual values carried into this record.

## 5. Productive tensions retained

The report identified seven tensions and corresponding candidate inferential augmentations. These are observer-generated aids, not author terminology or source claims.

| ID | Tension | Candidate augmentation |
|---|---|---|
| I1 | Minimality versus operational complexity | Distinguish semantic/primitive minimality from operational/system minimality |
| I2 | Generality versus experimental domain | Separate formal expressivity, operational implementation and empirical generality |
| I3 | Prompting versus architectural capability | Treat prompting as conditional on executable affordances, not as a stand-alone substitute for architecture |
| I4 | Recall preservation versus context reduction | Information availability does not establish retrieval and interpretation sufficiency |
| I5 | Self-improvement versus evaluation contamination | Separate sequence-specific adaptation from transferable improvement |
| I6 | Implementation confounds versus comparative fairness | Fairness depends on the comparison target; controlled within-implementation comparisons answer different questions from external framework comparisons |
| I7 | Expressivity versus controllability | Separate expressive capability, available controls and demonstrated safe/reliable behaviour |

The report also preserves the conclusion's extrapolation as a design direction rather than an experimental result. Absences—including cross-domain transfer, independent post-adaptation evaluation, full operational cost modelling, capability discovery, safety/failure evaluation and exhaustive serialization comparisons—are recorded as open matters, not automatically defects.

## 6. Sufficiency judgement

The clean-session report judged the reconstruction **adequate for critical continuation**, specifically:

- Reconstructing the principal argument.
- Interrogating the primitive and its implementation.
- Reconsidering experimental claims and controls.
- Challenging the scope of the conclusions.
- Continuing from identified unresolved questions.
- Revising the reconstruction with traceable provenance.

It judged the record insufficient for independent experiment reproduction, complete implementation verification or universal validation. It also noted that discoverability of source material is not equivalent to preserving it at full resolution: complete prompts, traces, raw data, formal derivations and implementation source were not reproduced in the reconstruction.

This is a task-relative, reasoned self-assessment. It is **not yet an independently tested sufficiency result**.

## 7. OE-informed observations of CTSC

The report found substantial correspondence with CTSC responsibilities:

- Source inspection before construction.
- Distinguishing source units, reconstructed structure and analytical chunks.
- Reconstructing distributed relationships.
- Recognising non-contiguous dependencies.
- Justifying chunk boundaries.
- Preserving provenance and uncertainty.
- Assessing task-relative sufficiency.

The most useful capability was reconnecting evidence that is editorially separated: quantitative tables, experimental conditions, prompts and behavioural traces. The report also found that inference could augment the reconstruction without being attributed to the authors, provided its assumptions and status remained visible.

Limitations observed:

- **O5:** structural observation was partly retrospective.
- **O6:** the relationship map was not exhaustive.
- **O7:** chunk selection was reasoned but not experimentally perturbed by chunk/edge removal.
- **O8:** provenance was not granular enough to identify every claim and relationship with stable source-unit identifiers.

A specific operational gap emerged between the reconstructed structure and analytical chunks: the application did not maintain a fully explicit relationship register showing which edges were observed during reconstruction, which were reconstructed from distributed source material, and which were added later for navigability. The report treats this as an application insufficiency to investigate, not yet proof that CTSC's specification is inadequate.

## 8. OE as observational instrument

OE contributed useful distinctions concerning observer position, external anchoring, reconstructability, alternative perspectives, adequacy/sufficiency, and the difference between an instrument's specification and demonstrated operation.

The report did not claim that all consulted instruments were operationally executed. It specifically noted:

- Some instruments encode codebase-specific procedures that do not transfer literally to a paper.
- OE's current vocabulary does not fully classify argumentative relationships, evidence dependencies and claim-status changes.
- Instrument specifications do not establish that the specified operations occurred or succeeded.
- No independent second-agent re-derivation or controlled observer-position perturbation was performed.
- No numerical calibration threshold was invented for paper reconstruction.

The report therefore supports the usefulness of parts of OE in this application, but does not establish the completeness or transferability of OE-skills as a whole.

## 9. Proposed augmentations and next evidence

The report proposes the following as possible experimental augmentations to the representation, not immediate changes to CTSC or OE:

1. Stable source-unit identifiers.
2. Explicit relationship register with endpoints, relationship type, epistemic status and supporting source evidence.
3. Claim-to-evidence mapping.
4. Chunk dependency index.
5. Alternative reconstruction records.
6. Independent re-derivation by a clean observer.
7. Chunk/relationship-removal perturbation to test load-bearing status.

The relationship register is the most immediate low-cost augmentation. It should make individual edges independently challengeable without imposing a universal CTSC schema.

### Recommended next experiment: independent reconstruction challenge

Give a clean observer:

- The original paper.
- The pinned CTSC specification.
- The experimental objective.

Do **not** give the observer the current eight chunks, relationship map, inferred completions or this report's interpretation before its independent reconstruction is complete.

Then compare the two reconstructions for:

- Shared distinctions and argumentative relationships.
- Different chunk boundaries.
- Missing evidence dependencies.
- Alternative interpretations.
- Differences in unresolved questions.
- Differences traceable to source material, observer position or interpretive assumptions.

Agreement does not automatically establish correctness; disagreement does not automatically establish failure. The evidence lies in whether differences can be explained and challenged against the source.

## 10. Findings and limits

The clean-session report's bounded findings are:

1. CTSC was applied to a flattened presentation paper without simply reproducing its editorial hierarchy.
2. The distinction between source units, reconstructed structure and analytical chunks produced a useful representation for continued reasoning.
3. The resulting representation was judged adequate for critical continuation, but that judgement has not yet been independently tested.
4. Relationship-level provenance and independent challenge remain the most concrete insufficiencies.
5. OE supplied useful observational distinctions, but some procedures were terrain-specific and its transferability remains open.
6. This single application does not validate CTSC across papers or terrains, establish that the current specification is complete, or establish that eight chunks is a general recipe.

The report's four tensions to keep active are:

- Minimality versus operational complexity.
- Expressivity versus demonstrated generality.
- Information preservation versus successful interpretation.
- Reconstructability versus reduction.

The decisive result is not the number of chunks. It is the recovered relationship between the paper's formal proposition, practical implementation and evidence. That relationship makes the reconstruction usable as an object of further investigation.

## 11. Primary-run integrity and preservation

The report states that the primary-run boundary was respected: no CTSC, STM or OE modifications; no adoption recommendation; no STM application to the paper; no synthesis of the paper's framework with the investigative instruments.

The full clean-session transcript and artifacts should be preserved independently. This summary does not replace them. The application trace is retrospective and should be treated as a reconstruction of the session's conduct, not a contemporaneous event log.

## 12. Open questions for the next session

1. Does source verification resolve the StuLife metric discrepancy noted above?
2. Can an independent observer reconstruct the principal relationships without seeing this result?
3. Which relationships survive independent reconstruction, and which depend on observer inference?
4. Can a lightweight relationship register distinguish observed, reconstructed and later-added edges without imposing a rigid schema?
5. Do chunk/edge-removal perturbations show that the selected chunks are genuinely load-bearing for the declared continuation task?
6. Does the current CTSC specification adequately require relationship-level provenance, or is the gap only in this application's execution?
7. Which OE observational distinctions transfer usefully to paper terrain, and what observations remain outside its current vocabulary?
8. What would a separate STM application to an appropriate chat-session record reveal about the shared chunking capability and its conversation-specific extensions?

**Do not modify CTSC, STM or OE-skills on the strength of this one run alone.** First preserve and challenge the result, distinguish application-level insufficiency from specification-level insufficiency, and retain the unresolved alternatives.

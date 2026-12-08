# OE-Informed External Application Audit: CTSC and STM

**Status:** Initial, single-observer audit record. The application and findings are provisional; no skill changes are made by this record.

A separate planned paper-source experiment is specified in [PAPER-APPLICATION-EXPERIMENT.md](PAPER-APPLICATION-EXPERIMENT.md). It applies CTSC to a flattened presentation paper and uses OE-skills to observe the method and its resulting structure. It is not a continuation of the RSS-source application recorded below, and it has not yet been run.

## Investigative purpose

Examine whether Cross-Terrain Structural Chunking (CTSC) and Session Thread Mining (STM) do what their specifications say they do, and identify improvement opportunities, by applying both to a flattened source document while observing the skills themselves from an OE-informed meta position.

This audit has two coupled levels:

1. **Application level:** apply CTSC and STM to the supplied source and inspect what each can preserve, reconstruct, and responsibly claim.
2. **Meta level:** examine the skills' stated responsibilities, structures, assumptions, overlap, and limits against the observed application.

The source application is evidence about these skills in this instance. It is not by itself proof of general reliability, cross-terrain transfer, repeatability, or superiority over another method.

## Scope and inspected revisions

Repository: incus-skills/skills-development

| Artifact | Inspected revision | Role in this audit |
|---|---|---|
| [CTSC SKILL.md](../../cross-terrain-structural-chunking/SKILL.md) | Blob abc6de31408394f2ee33ac467dc04c2131a567ac | Shared structural-chunking capability |
| [STM SKILL.md](../../session-thread-mining/SKILL.md) | Blob 66b02dd870a9c8d73e7b39d386aba60791a41d96 | Conversation-specific application |
| [STM CHUNKING-APPLICATION.md](../../session-thread-mining/CHUNKING-APPLICATION.md) | Blob 2abdacfda9accd59993e1ca0a6cdfb04ca09e73f | Explicit statement of shared/local boundary |

The inspected revisions are identified by content blob, not merely by a moving branch name.

### Supplied source

**File:** the-development-process_Recursive-Specification-Stabilization__RSS_chat.md  
**Location:** user's ChatGPT Library; 1,415 rendered lines at inspection  
**Representation:** Markdown document containing headings, prose, lists, quotations, and code blocks.

The source is flattened with respect to conversation/session structure, but it is not unstructured plain text. It retains editorial Markdown structure and explicit historical markers. It does not expose reliable original message IDs, speaker/role attribution, timestamps, parent/reply relationships, or branches.

The file was not copied into this repository. Its Library identity and inspected line count identify the input used for this pass, but do not provide an immutable source snapshot or checksum. Reproduction requires the same source artifact or a subsequently pinned copy.

## Source assessment

The most consequential source feature is the explicit marker:

> Older discusion below this point

It appears at line 764. The document therefore places an older formulation after a more developed formulation. File order cannot safely be treated as conversational chronology.

For this application, the document can be provisionally divided into four editorial regions:

| Region | Lines | What the region contains |
|---|---:|---|
| Initial request and developed RSS formulation | 1–555 | Initial request and developed methodological account |
| Development-partner prompt and additions | 556–763 | Operational prompt and subsequent additions |
| Explicitly older discussion | 764–1065 | Earlier formulation, retained after the newer material |
| Later refinement | 1066–1415 | Refinement of projection/terrain collapse and observational position |

These are **document regions**, not recovered conversation turns or verified chronological phases. The boundaries are useful for navigation and source reference; they do not establish original authorship or interactional structure.

The source supports examination of conceptual relationships, explicit editorial ordering, and the document's own retrospective distinctions. It does not support reliable reconstruction of the original conversation tree or participant-specific historical intention.

## CTSC application

**Purpose:** construct a representation sufficient to examine the development of RSS and its development-partner application while preserving the relationships necessary to reconstruct and challenge that account.

The four document regions are not four independent analytical chunks. Their relationships are load-bearing:

- The recursive cycle, upward recursion, downward analysis, and projection/terrain distinction describe related aspects of the methodology; separating them into unrelated summaries would lose their explanatory relationships.
- The preservation modes distinguish different preservation targets. The source explicitly says they overlap and none substitutes for the others.
- The development-partner prompt operationalises aspects of the methodology for an AI-facing role. It is a situated expression of the methodology, not the methodology itself.
- The older discussion provides antecedent formulations for the later account. Its placement after the developed formulation must not be mistaken for later historical development.
- The later refinement elevates projection/terrain collapse beyond downward analysis alone and describes recursive stabilisation of observational position, distinctions, preservation targets, and reconstruction capability together.

A task-sufficient representation therefore needs document-region references and cross-region relationships, not simply one summary per heading or region.

### CTSC observations

| Specification concern | Observation in this application |
|---|---|
| Separate source units, reconstructed structure, and analytical chunks | The Markdown regions are source navigation units; the conceptual relationships reconstructed across them are not identical to those regions. |
| Purpose-relative selection | The audit purpose makes the relationship between earlier formulations, later refinements, and the operational prompt load-bearing. |
| Non-contiguous relationships | The older material and later refinement must be related across document order. |
| Provenance and uncertainty | Claims about conceptual development can be linked to document passages; claims about original speaker, turn, or branch cannot. |
| Avoid universal terrain schema | The application uses the source's own editorial structure rather than imposing a conversation graph that is not present. |
| Adequacy and challengeability | A later observer can inspect the identified regions and challenge the reconstructed relationships, subject to the source's missing session metadata. |

**Finding:** this application is consistent with several central CTSC capabilities, especially the distinction between source units and analytical chunks, purpose-relative selection, and preservation of non-contiguous relationships. It is evidence of capability in this particular Markdown source, not a general conformance test or a cross-terrain validation.

### CTSC limits

- The source is a conversation-derived document, not an independent non-conversation terrain.
- The document already contains editorial hierarchy and retrospective markers; this is not a test of chunking completely unstructured text.
- No independent analyst replicated the chunk construction.
- No alternative chunk representation was compared for task-relative adequacy.

Cross-terrain generality therefore remains unresolved.

## STM application

**Purpose:** determine what can be responsibly reconstructed about the development represented by the flattened source, and where the source prevents the conversation-specific operations specified by STM.

### Reconstructive observer

A limited reconstruction of the document's conceptual development is supported:

- An explicitly marked older discussion is retained.
- A more developed RSS formulation is present before that older discussion in file order.
- A development-partner prompt expresses an operational application of RSS.
- Later refinement identifies projection/terrain collapse as a deeper concern than downward analysis alone.
- The later formulation emphasises observational position, distinctions, preservation targets, and reconstruction capability as jointly stabilised concerns.

This is a reconstruction of the development expressed in the document. It is not a verified reconstruction of the original session's chronology, turn sequence, or interactional ancestry.

### Intentional observer

The later formulation can be used as an end-definition anchor for examining which requirements the document expresses and how earlier material relates to them.

However, the source does not reliably identify who authored each passage or when it was contributed. The intentional observer therefore cannot safely attribute the inferred requirements to a particular participant's historical intention. It can identify intention expressed by the document and distinguish that from intention attributed retrospectively to a participant.

### Interactional and branch analysis

The initial request at line 9 and the following formulation suggest a possible contribution/response relationship. The source does not delimit the response as an original message or preserve speaker metadata. This is therefore a candidate interactional relationship, not a verified A–B pair.

The source does not expose reliable message boundaries, message IDs, parent/reply links, or branches. STM's branch traversal and full A–B–C interactional analysis cannot be exercised on this input. They must not be simulated by treating editorial sections as turns or by inferring conversational adjacency.

### STM observations

| Specification concern | Observation in this application |
|---|---|
| Inspect the source representation and its limitations | The loss of message and branch structure is identifiable and materially limits the analysis. |
| Select observation points and traversal | Document regions and the later formulation can be used as provisional observation anchors, but not as recovered message positions. |
| Apply CTSC rather than equating messages with chunks | The source supports cross-region analytical groupings, but original message-level chunking is unavailable. |
| Keep reconstructive and intentional observers distinct | The reconstructive account is supportable at document level; participant-specific intentional reconstruction is substantially constrained. |
| Preserve interactional provenance | Candidate A–B relation can be marked uncertain; a verified A/B/C record cannot be produced. |
| Preserve uncertainty and avoid retrospective projection | The explicit older-discussion marker prevents a naive reading of file order as chronology. |
| Validate coverage and reconstructability | The document can be revisited by line reference, but the original session cannot be reconstructed from this artifact alone. |

**Finding:** STM's source-limitation safeguards are relevant and useful here. The application demonstrates a bounded document-level reconstruction, while full session reconstruction remains indeterminate because the necessary source structure is unavailable.

This is not evidence that STM failed. It is evidence that the source cannot support all of STM's conversation-specific operations.

## OE-informed meta-observation

OE is used here as an observational discipline, not as a compliance rubric or a source of predetermined findings. Its positions help examine what becomes visible and what remains reconstructable without assuming that the framework validates its own interpretation.

### MFHIS: position and reconstructability

Different observer positions support different claims:

- A source observer can establish what the Markdown document contains.
- A reconstructive observer can identify conceptual relationships supported by the document.
- An intentional observer can examine the eventual formulation as an expression of requirements, but cannot confidently attribute those requirements to a historical participant without speaker and turn evidence.

The same artifact therefore supports different degrees and kinds of reconstruction. Coherence at the document level does not restore missing session provenance.

### The Tree: coupling and responsibility

The declared relationship is clear: CTSC owns the shared capability; STM owns the conversation-specific application.

STM nevertheless repeats substantial general chunking guidance, particularly around purpose-relative selection, reconstruction before chunking, boundary rationale, dependencies, provenance, and adequacy. This creates a possible maintenance and interpretive-drift concern.

The repetition may also serve local usability and make STM more independently readable. The current application does not establish that the duplication has caused drift or operational failure.

### Calendar: order, chronology, and re-entry

The source explicitly demonstrates that document order and developmental chronology can diverge. STM already supports backward and non-linear traversal, but the audit exposes a more specific distinction among:

- order in the supplied representation;
- editorial or assembly order;
- historical conversational chronology;
- reconstructed developmental relationships.

These must not be silently treated as equivalent.

## Review of the three STM improvement candidates

The following candidates were proposed after the first application assessment. They are reviewed against the inspected STM revision before any skill modification.

### Candidate 1 — Distinguish source order from reconstructed chronology

**Existing coverage**

STM already records source ordering and timestamps where available, distinguishes linear from tree-preserving representations, supports forward/backward/branch traversal, warns against treating chronological sequence as the only traversal, and prohibits retrospective projection of final outcomes into historical intention.

**Remaining gap**

The specification does not state as explicitly as it could that the order of a supplied *document* may be editorial or assembly order rather than historical conversational chronology. The test source makes this distinction concrete: an explicitly older discussion appears later in the file.

**Assessment:** worthwhile, narrowly scoped clarification.

**Candidate wording for later consideration:**

> Distinguish the order in which material appears in the supplied representation from any chronology reconstructed or established by source metadata. A document may combine, reorder, append, or retrospectively arrange material. Treat ordering as evidence about the representation unless the source independently supports a historical sequence. Preserve the evidence and uncertainty for any reconstructed chronology.

This should clarify existing source assessment and traversal guidance, not introduce a new chronology subsystem or require chronology reconstruction when the source cannot support it.

### Candidate 2 — Distinguish unavailable structure from unperformed analysis

**Existing coverage**

STM already:
- says to record parent/reply and branch relationships as unavailable unless explicit in a linear source;
- prohibits inferring missing relationships from textual adjacency;
- distinguishes a single-observer result from a completed dual-observer analysis;
- requires examined scope, exclusions, unavailable material, and limitations to be recorded;
- requires available relationships to be indexed.

**Remaining gap**

The distinction is distributed across source assessment, observer independence, coverage validation, and completion criteria. A reader must combine those provisions to understand the difference between:
- a capability that cannot be exercised because the source does not expose the necessary structure;
- an analysis that was in scope but not performed;
- an analysis that was performed and yielded an unresolved result.

**Assessment:** conceptually already covered; a concise cross-reference or clarification may improve legibility, but a new status taxonomy is not justified by this application.

Any clarification should preserve the distinction without introducing a mandatory state machine or additional artifact fields.

### Candidate 3 — Review duplication between CTSC and STM

**Existing coverage**

STM section 1.3 explicitly assigns shared chunking capability to CTSC and conversation-specific concerns to STM. Section 7 reiterates that STM applies CTSC and does not define a competing chunking method. The separate CHUNKING-APPLICATION.md also states the boundary.

**Observed overlap**

STM section 7.1–7.5 repeats several shared principles already present in CTSC: purpose-relative selection, reconstructing before selecting, load-bearing relationships, chunk boundaries, dependencies, provenance, and adequacy.

**Assessment:** maintenance risk identified, but not yet demonstrated as a defect.

The repetition may be justified as local application guidance. Removing it could make STM less usable or obscure how shared principles apply to conversation sources. Before editing, compare the duplicated passages at the level of responsibility and operational specificity, and look for an actual divergence or a maintenance burden. Do not deduplicate merely to reduce text.

## Consolidated findings

| ID | Finding | Status | Consequence |
|---|---|---|---|
| F-01 | CTSC's source/reconstruction/chunk distinction is useful for this flattened Markdown source | Supported in this application | Retain; no immediate change indicated |
| F-02 | Non-contiguous conceptual relationships carry the development represented by the source | Demonstrated in this application | Preserve cross-region links rather than independent section summaries |
| F-03 | CTSC cross-terrain generality is not tested by this conversation-derived Markdown source | Unresolved | Requires a genuinely different source terrain |
| F-04 | STM can support a bounded document-level reconstruction while reporting unavailable session structure | Supported in this application | Do not equate partial application with full session reconstruction |
| F-05 | Document order can diverge from historical development chronology | Directly exposed by source marker | Consider Candidate 1 clarification |
| F-06 | Participant-specific intentional reconstruction and A–B–C analysis are constrained by missing speaker/turn provenance | Source limitation | Keep candidate relationships uncertain; do not manufacture interaction records |
| F-07 | Unavailable structure and unperformed analysis are already substantially distinguished in STM | Existing coverage | No new taxonomy; consider only a legibility clarification |
| F-08 | General chunking guidance is repeated across CTSC and STM | Structural overlap | Review for drift before any deduplication |
| F-09 | The application has not been independently replicated | Audit limitation | No repeatability or inter-observer agreement claim |

## Improvement disposition

No changes to CTSC or STM are made by this audit record.

The current disposition is:

1. **Candidate 1:** retain as a proposed narrow clarification for STM; validate its placement and wording before editing.
2. **Candidate 2:** no substantive change indicated; existing safeguards cover the distinction. Consider a concise clarification only if it improves navigation without creating a new taxonomy.
3. **Candidate 3:** no deduplication yet. Examine for demonstrated semantic drift or maintenance cost before changing the shared/local boundary.

CTSC's current specification does not show a failure in this application that warrants modification. Its broader cross-terrain claim remains an empirical question.

## Audit limitations and continuation

This is a single application and a single observer's assessment. It is not an independent replication, parser test, comparative chunking experiment, or evaluation across model/session conditions.

The next useful investigations are distinct:

- **STM clarification review:** determine whether Candidate 1 can be incorporated without duplicating or conflicting with existing source-order and traversal provisions.
- **CTSC external terrain test:** apply CTSC to a genuinely non-conversation source, such as a scientific or technical document, selected on its own merits.
- **Independent re-application:** have another observer reconstruct the same supplied source from the preserved source references and compare what is recovered, disputed, or missed.

The source, application output, and OE-informed meta-observation must remain distinguishable. Any later revision should cite the finding that prompted it and retain the earlier specification revision as the comparison baseline.

The audit is complete only as this bounded first pass. The wider questions of skill reliability, cross-terrain transfer, and improvement remain open.

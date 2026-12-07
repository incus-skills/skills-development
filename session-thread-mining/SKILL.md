---
name: session-thread-mining
description: Extracts, chunks, and analyses AI conversation sessions while preserving source structure, observation position, traversal, independent observer analyses, provenance, and reconstructability.
version: "1.2.0"
metadata:
  version: "1.2.0"
  policy_revision: "2.3"
---

# Session Thread Mining

## Quick procedure

1. Identify the source representation and record the structure it actually preserves.
2. Select and record an observation point, the available context, and a traversal plan.
3. Establish the observer position or positions required for the analysis.
4. Apply [Cross-Terrain Structural Chunking](../cross-terrain-structural-chunking/SKILL.md) to construct purpose-bounded analytical chunks from reconstructed structure; do not equate message boundaries with chunk boundaries.
5. Analyse interactional relationships and accumulate observer interpretations without substituting them for source evidence.
6. Complete independent observer analyses before reconciliation.
7. Where further AI interpretation is in scope, make a scoped, provenance-bearing import available to C; carry unresolved insufficiencies as active interpretive structure where useful, not merely as passive missing-item notes.
8. Observe how the imported representation affects further interpretation; revise the representation, active tensions, and candidate supplementations as new distinctions emerge.
9. Check applicable collapse diagnostics, re-enter the observer discipline where a warning is detected, and record whether the warning changed; validate provenance, coverage, uncertainty, and reconstructability.
10. Publish the analysis artifacts with their limitations and unresolved matters.

Do not treat a linear export as a complete conversation tree, a chunk as a summary, or a final outcome as proof of historical intention.

## 1. Purpose and scope

This skill provides a repeatable method for extracting, chunking, and analysing AI conversation sessions without prematurely flattening their structure, compressing their meaning, or imposing a single interpretation.

It supports two independent analytical observer positions:

- **Reconstructive observer:** treats the session as evidence of how ideas, distinctions, decisions, corrections, and outcomes developed.
- **Intentional observer:** treats a selected eventual outcome as an expression of an intention that the session was progressively attempting to communicate to the AI. Earlier messages and subsequent corrections are examined as parts of a correction-design process.

These observers are complementary, not interchangeable. Their findings remain separately identifiable until an explicit reconciliation operation.

The skill also supports selection of an observation point within a conversation structure. Analysis need not begin at the first message. A later message, correction, branch, or stabilised formulation may provide a more productive starting position.

This is not a generic conversation summariser. Its preservation target is the evidence, distinctions, relationships, observer position, and uncertainty needed for another analyst to reconstruct or challenge the analysis.

### 1.1 Objectives

- Preserve source structure, provenance, and relationships.
- Establish meaningful chunk boundaries without losing necessary context.
- Support forward, backward, and branch-based traversal.
- Make observation-point selection explicit.
- Analyse the same evidence from distinct observer positions.
- Identify corrections, constraints, implicit requirements, and unresolved distinctions.
- Preserve contradictions and uncertainty rather than forcing coherence.
- Produce artifacts that another analyst can inspect and reconstruct without depending on the original analyst's undocumented assumptions.

### 1.2 Foundational principles

| Principle | Operational consequence |
|---|---|
| Observation precedes interpretation | Establish source structure before assigning meaning. |
| Distinction precedes classification | Record distinctions before categorising them. |
| Provenance precedes synthesis | Every material analytical claim must be traceable to source evidence. |
| Structure precedes flattening | Preserve message and branch relationships when available. |
| Observation position matters | Record where analysis begins and what it can see. |
| Reconstruction precedes reconciliation | Complete independent observer analyses before combining them. |
| Correction is evidence | Treat corrections as evidence of requirements, constraints, or interpretive failures, without assuming historical intent. |
| Uncertainty is preserved | Do not turn inference into historical fact. |
| Reconstructability is the preservation target | Preserve the information needed to repeat or challenge the analysis. |
| Interpretation does not rewrite the source | Keep source-supported reconstruction, AI-inferred supplementation, and unresolved insufficiency separately attributable. |
| Import preserves provenance | Make selected source references, relationships, observer findings, and limitations available together; do not turn an import package into new source evidence. |
| Inference remains challengeable | Link each candidate supplementation to the insufficiency it addresses, its reasoning, assumptions, and validation needs. |

### 1.3 Relationship to Cross-Terrain Structural Chunking

This skill applies the shared [Cross-Terrain Structural Chunking capability](../cross-terrain-structural-chunking/SKILL.md). The shared skill owns the reusable method for observing load-bearing structure, constructing purpose-relative analytical representations, preserving provenance and uncertainty, and assessing task-sufficiency.

Session Thread Mining owns the conversation-specific application: message and branch structures, observation-point selection, traversal, reconstructive and intentional observer positions, A–B–C relationships, and C import-and-inference concerns.

The shared skill is not a universal conversation parser, and this skill does not define a general chunking recipe for other terrains. Conversation-export parsing and other specialist extraction strategies remain local to this skill or its adapters. Cross-terrain reuse requires observing what is load-bearing in each terrain rather than transferring conversation-derived categories unchanged.

## 2. Source representations and terminology

### 2.1 Source representations

The skill accepts two principal source representations.

**Linear representation**

A plain-text or Markdown representation in which messages appear primarily in sequence. It may preserve message boundaries and speaker labels while omitting or flattening reply relationships, branch ancestry, and alternative continuations.

**Tree-preserving representation**

A representation that retains message identities and relationships, such as a conversation export that exposes message ancestry and alternative continuations. It may expose:

- message identity;
- parent and reply relationships;
- branch membership and alternative continuations;
- message ordering;
- available timestamps and metadata;
- relationships between a selected message and its ancestors or descendants.

Do not assume that every export preserves every relationship. Inspect the actual representation and record what is available.

A linear source is not invalid because it lacks tree information. Its limitations must remain visible.

### 2.2 Core terms

| Term | Definition |
|---|---|
| Source | Original session material supplied for analysis. |
| Message | An identifiable unit of conversational content. |
| Thread | A connected sequence or structure of related messages. |
| Branch | An alternative continuation from a shared conversational point. |
| Observation point | A selected message or structural position from which analysis begins. |
| Traversal | The direction and scope in which source relationships are examined. |
| Source unit | An identifiable unit supplied by the conversation source, such as a message, attachment, or metadata record. |
| Reconstructed structure | An evidence-bearing account of distinctions, relationships, dependencies, changes, provenance, and uncertainties observed in the source. |
| Analytical chunk | A purpose-bounded selection or representation of reconstructed structure, traceable to its supporting source units; it need not be contiguous or one-to-one with messages. |
| Observer position | The interpretive assumptions and questions applied to evidence. |
| Correction | A message that changes, constrains, rejects, clarifies, or redirects an interpretation or output. |
| Stabilised outcome | A formulation or artifact that represents a current resulting position. |
| End-definition anchor | A selected end formulation used as an initial reference for reconstruction and subsequent reinterpretation. |
| Reconstruction | An evidence-based account of relationships, development, and conditions. |
| Reconciliation | Comparison of independently produced analyses without erasing their differences. |

## 3. Source recognition and structural preservation

Before chunking, identify the source representation and establish its available structural information.

### 3.1 Source inspection

Record:

- source filename or identifier and format;
- available message boundaries and speaker/role information;
- message identifiers, if present;
- parent and reply relationships, if present;
- branch relationships, if present;
- ordering information and timestamps, if present;
- missing, ambiguous, or flattened structural information.

Do not infer missing parent relationships from textual proximity alone.

### 3.2 Representation handling

| Source property | Linear source | Tree-preserving source |
|---|---|---|
| Message boundaries | Extract where available | Extract and retain identifiers |
| Ordering | Preserve source order | Preserve available ordering metadata |
| Parent relationships | Record as unavailable unless explicit | Extract where available |
| Branch relationships | Record as unavailable unless explicit | Extract where available |
| Analytical chunk construction | Derived from task-relevant reconstructed structure; may link non-contiguous units | Derived from task-relevant reconstructed structure; may link non-contiguous units and branches |
| Traversal | Primarily forward and backward through sequence | Forward, backward, and branch traversal |
| Context recovery | Use explicit source references and observed dependencies; adjacency alone does not establish relevance | Use graph relationships and observed dependencies; adjacency alone does not establish relevance |

### 3.3 Structural integrity

When a tree-preserving source is available:

1. Retain original message identifiers.
2. Retain parent-child relationships.
3. Retain branch identity, or reconstruct it only when the source supports it.
4. Distinguish message order from reply relationships.
5. Preserve sibling branches rather than silently choosing one.
6. Record missing or ambiguous relationships.
7. Never silently convert a tree into a linear narrative.

The tree is source evidence, not merely a navigation convenience.

## 4. Observation-point selection

The analyst may begin from any useful point in the source. Record the observation point before traversal and interpretation.

### 4.1 Candidate observation points

| Candidate | Analytical value |
|---|---|
| Initial user request | Establishes the initial problem or instruction. |
| Assistant interpretation | Exposes how the AI understood the preceding contribution. |
| User correction | Exposes an interpretive deficiency, missing distinction, or constraint. |
| Branch point | Exposes a divergence in possible interpretations or approaches. |
| Rejected alternative | Helps identify excluded interpretations and boundaries. |
| Later formulation | Provides a potentially stabilised expression of the resulting position. |
| Final artifact or outcome | Provides a useful starting point for reverse interpretation. |

### 4.2 Observation-point record

For each selected point, record:

| Field | Description |
|---|---|
| Observation ID | Unique identifier for the analysis position. |
| Source reference | Original message identifier or source range. |
| Selection rationale | Why this point was selected. |
| Available ancestry | Parent messages and recoverable context. |
| Available descendants | Subsequent messages and continuations. |
| Available branches | Sibling or alternative paths. |
| Missing context | Relationships or material that cannot be recovered. |
| Observer position | Reconstructive, intentional, or both. |
| Traversal plan | Forward, backward, branch, or combined. |

A selected observation point is the beginning of a particular analysis, not necessarily the beginning of the conversation.

### 4.3 End-definition anchor

Where the analysis is organised around an end definition or eventual formulation:

1. Preserve the selected end definition verbatim or by a stable source reference.
2. Record why it was selected as an anchor and what source position it occupies.
3. Treat it as an **initial anchor**, not as an authoritative conclusion or a complete statement of historical intent.
4. Examine the interactional material from the selected observation position, accumulating independent observer interpretations.
5. Revisit and reinterpret the original anchor from the resulting observer position.
6. Preserve the difference between the anchor as it was initially read and what becomes visible when it is reconsidered.

The anchor remains identifiable throughout the analysis. Reinterpretation does not silently rewrite the original source or convert later understanding into evidence that the same understanding was explicit from the beginning.

This operation does not replace either observer position. It provides a reference against which their analyses can develop and be reconsidered.

## 5. Traversal modes

Traversal direction and observer position are independent choices.

### 5.1 Forward traversal — emergence

Start at an earlier observation point and follow subsequent material.

Questions include:

- What was introduced?
- What distinctions emerged?
- What relationships were established?
- What changed?
- What was corrected or constrained?
- What eventually stabilised?
- What remains unresolved?

Forward traversal supports reconstruction of the development of an idea, specification, or outcome.

### 5.2 Backward traversal — reconstruction

Start at a selected later point and work towards its ancestors or preceding source material.

Questions include:

- What conditions produced this formulation?
- Which earlier messages does it depend on?
- Which corrections or decisions led to it?
- What assumptions does it rely on?
- Which distinctions were previously absent?
- What evidence is needed to reconstruct the path to this point?

A later formulation may be more coherent or informative than the original request, but it does not establish that its full meaning was historically present from the beginning.

### 5.3 Branch traversal — alternatives

Start at a selected branch point and inspect alternative continuations.

Questions include:

- What alternative interpretations were explored?
- Which alternatives were retained, abandoned, or left unresolved?
- What distinguished the branches?
- Did a correction apply to one branch or to the shared conversation?
- Did an alternative expose a requirement not visible in the eventual path?
- Was an apparent decision actually made, or merely left unexplored?

A branch is not automatically a rejected direction. Do not infer rejection without evidence.

### 5.4 Combined traversal

A mining operation may combine directions:

- backward, to reconstruct the conditions of a selected formulation;
- forward, to examine what that formulation subsequently changes;
- across branches, to identify alternatives and divergent interpretations.

Record each traversal path so that findings can be traced to the path that produced them.

## 6. Observer positions

The two observer positions use different starting assumptions and analytical questions. Apply them independently.

### 6.1 Reconstructive observer

**Starting assumption:** The available session material is evidence from which the development of an outcome must be reconstructed.

Primary question:

> Given the available source material, what can be reconstructed about how the ideas, distinctions, decisions, and corrections developed?

Responsibilities:

1. Identify the expressed content of each relevant chunk.
2. Record distinctions and relationships.
3. Identify changes between relevant messages.
4. Distinguish proposals, decisions, corrections, and unresolved positions.
5. Identify what the source establishes and what it does not establish.
6. Reconstruct dependencies between messages and outcomes.
7. Preserve historical uncertainty.

Do not treat the final outcome as proof that all earlier material was deliberately directed towards it.

**Expected output:** An evidence-based reconstruction of development, including provenance, transitions, unresolved matters, and confidence limitations.

### 6.2 Intentional observer

**Starting assumption:** A selected eventual outcome is treated as an expression of an intention that the session was attempting to communicate more completely to the AI.

Primary question:

> If the eventual outcome expresses the intention being pursued, what does the session reveal about the corrections and specifications required to make that intention intelligible?

Interpret the session as a correction-design process.

Responsibilities:

1. Identify the intended outcome from the selected formulation or artifact.
2. Identify distinctions necessary to express that outcome.
3. Examine earlier messages as potentially incomplete expressions of the intention.
4. Interpret corrections as evidence of missing, misunderstood, or insufficiently constrained information.
5. Identify recurring interpretive failures.
6. Extract requirements for AI comprehension and behaviour.
7. Identify what the AI would need to preserve to avoid repeating those failures.
8. Distinguish explicit historical intention from intention inferred retrospectively.

Examples:

| Source event | Intentional interpretation |
|---|---|
| Repeated correction | May identify a persistent interpretive failure. |
| Rejected formulation | May reveal a boundary around the intended concept. |
| Clarification | May expose a distinction the original instruction did not communicate. |
| Methodological correction | May specify how the AI should interpret, not merely what it should conclude. |
| Later formulation | May make explicit an intention that earlier messages expressed incompletely. |
| Correction to a correction | May refine the requirements for communicating the intended meaning. |

### 6.3 Historical-intent safeguard

Intentional continuity is an interpretive hypothesis, not a historical fact.

The intentional observer may conclude:

> This correction reveals a constraint necessary to express the eventual intention.

It must not automatically conclude:

> The user explicitly intended this exact constraint from the beginning.

Record the difference between:

- explicitly expressed intention;
- intention inferred from the stabilised outcome;
- intention inferred from corrections;
- intention that remains uncertain.

This prevents retrospective interpretation from manufacturing historical certainty.

### 6.4 Observer independence and comparison

| Dimension | Reconstructive observer | Intentional observer |
|---|---|---|
| Starting position | Source evidence | Selected stabilised outcome |
| Primary question | How did this develop? | What was this trying to communicate? |
| Correction interpretation | Change in development | Refinement of specification |
| Earlier material | Evidence of its contemporary state | Potentially incomplete expression of intention |
| Primary output | Reconstructed development | Inferred intention and communication requirements |
| Main risk | Losing the intended whole through chronology | Projecting final understanding backwards as historical fact |

Neither observer may silently modify the other's findings. If only one observer is requested, do not invent the other observer's findings; record that the second analysis was not performed.

## 7. Structural chunking and interactional observation

Session Thread Mining applies the shared [Cross-Terrain Structural Chunking skill](../cross-terrain-structural-chunking/SKILL.md). That skill defines the reusable capability for observing load-bearing structure, constructing task-sufficient representations, preserving provenance and uncertainty, and assessing adequacy relative to a stated purpose.

This section defines the conversation-specific application. It does not establish a second, competing chunking method.

Keep three layers distinct:

1. **Conversation source units:** messages, branches, attachments, metadata, and structural links actually present in the supplied export.
2. **Reconstructed session structure:** distinctions, corrections, dependencies, interactional relationships, development, and uncertainties supported by observing those source units.
3. **Analytical chunks:** purpose-bounded selections or representations of reconstructed structure, with stable references to supporting source units and relationships.

A message is a source unit, not a default analytical chunk. An analytical chunk need not be one message, a contiguous message range, a branch, or a subtree. A distinction may be supported by an initial formulation, a later correction, a non-adjacent example, and a subsequent qualification. If those elements jointly carry the matter relevant to the investigative question, preserve their relationship in the representation rather than fragmenting them into unrelated turn-level chunks.

### 7.1 State the investigative purpose

Before constructing analytical chunks, state the question or intended use for which the representation is being prepared. Sufficiency is purpose-relative.

Record, as applicable:

- the investigative question and intended downstream use;
- the selected observation point and observer position;
- the traversal paths and source scope examined;
- the source properties and relationships actually available;
- known omissions, ambiguities, and limitations.

Do not claim that a chunk is complete or self-sufficient without identifying the purpose against which that judgement is made.

### 7.2 Reconstruct before selecting

Observe the relevant session structure before constructing chunks.

Conversation-specific observations may include:

- message identity, role, ordering, and timestamps;
- parent, reply, branch, and alternative-continuation relationships where exposed;
- A–B interactional relationships, including one-to-many or many-to-one relationships;
- corrections, qualifications, reversals, refinements, and unresolved disagreements;
- references to earlier or later messages;
- changes in the status or meaning of a distinction, proposal, or requirement;
- relationships between a stabilised formulation and the material that supports or qualifies it.

This is an observation aid, not a mandatory schema. Do not assume every export preserves these properties. Do not infer a parent, reply, dependency, or branch from textual adjacency alone.

Distinguish what the source explicitly exposes, what can be reconstructed from its relationships, what is an observer interpretation, and what remains unknown.

### 7.3 Construct analytical chunks from load-bearing structure

Identify which distinctions, relationships, and source elements are necessary for the stated purpose. A feature is potentially load-bearing when its omission could change the interpretation, conceal a dependency, erase a live alternative, or prevent another observer from reconstructing or challenging the finding.

An analytical chunk may comprise:

- one source unit;
- multiple related source units;
- selected portions of source units;
- non-contiguous units linked by a load-bearing relationship;
- a representation of a development or relationship that references, rather than duplicates, its supporting source units;
- a combination of these where the investigative purpose requires it.

A chunk boundary is justified by the structure and purpose it preserves, not by a default number of turns, messages, tokens, or a convenient source range. Chronological adjacency alone is not a sufficient boundary rationale. Equally, do not include every intervening message merely to maintain chronology if it contributes no necessary relationship to the stated purpose.

Reduction and sufficiency are concurrent constraints. Do not import every turn merely because it exists; do not fragment or compress a development so aggressively that its corrections, dependencies, qualifications, or provenance are lost. Minimum token count is not the objective.

### 7.4 Analytical chunk record and dependencies

Each analytical chunk should have a stable identifier and, where applicable, record:

| Field | Description |
|---|---|
| Chunk ID | Stable identifier for this analytical representation. |
| Purpose | Investigative question or use for which the chunk was constructed. |
| Source ID | Source artifact identifier. |
| Source-unit references | Message IDs, attachment IDs, line ranges, or equivalent source locations supporting the representation. |
| Reconstructed elements | Distinctions, developments, claims, or relationships represented. |
| Relationship references | Relevant parent/reply, branch, correction, dependency, or cross-chunk links supported by the source. |
| Boundary rationale | Why these elements belong together for the stated purpose. |
| Context dependencies | Necessary material outside the chunk, linked by stable references rather than silently copied. |
| Provenance status | Explicit source content, reconstructed relationship, observer interpretation, or unresolved. |
| Coverage and uncertainty | What was examined, excluded, unavailable, ambiguous, or disputed. |
| Adequacy assessment | Adequate, inadequate, or indeterminate for the stated purpose, with rationale. |

When a load-bearing relationship crosses chunk boundaries:

- retain an explicit reference to the related chunk or source unit;
- describe the relationship only to the extent supported by evidence;
- preserve direction, qualification, and conditionality where relevant;
- avoid duplicating large context ranges merely to make each chunk appear self-contained;
- do not present a chunk as independent when its interpretation depends on external context.

A chunk may be locally readable yet globally insufficient. Its dependencies must remain discoverable.

### 7.5 Chunk identity and observer context

Analytical chunk identity is distinct from observer interpretation. The same representation may be examined from different observation points, traversal paths, observer positions, and investigative questions. Those changes do not automatically require new source chunks.

Do not create separate chunks merely because reconstructive and intentional observers interpret the same evidence differently. Keep their analytical findings separately attributable and link them to the same source units and reconstructed relationships where appropriate.

Keep distinct:

- **Source-unit boundaries:** how the supplied conversation representation identifies messages and other source objects.
- **Analytical chunk boundaries:** how reconstructed structure is selected and represented for a stated purpose.
- **Observation boundaries:** which source relationships are relevant from a particular observation point and traversal.

These boundaries may interact, but they are not interchangeable.

### 7.6 Interactional A–B–C record

Where the material contains an identifiable contribution and response, preserve the relationship as an interactional unit:

- **A — external contribution or perturbation:** the source contribution being responded to.
- **B — external AI response:** the response associated with that contribution.
- **C — independent observer interpretation:** the observer's account of the relationship between A and B, including what the interaction makes visible from the current observer position.

C is not a paraphrase or summary of B. It is not an attempt to reproduce the external AI's internal reasoning. It is an independently authored interpretation, grounded in the source relationship between A and B.

Record source references for A and B, then record C separately with its observer position, rationale, evidence, and uncertainty. C may identify a distinction, relation, pressure, interpretive movement, or unresolved question that neither A nor B explicitly states. Such findings must be marked as observer interpretation rather than source fact.

Apply this interactional record within each selected observer position. Do not conflate the A–B–C relation with the two observer positions: the reconstructive and intentional observers may produce different C interpretations of the same A and B.

Not every source message has a neat one-to-one A/B pairing. Preserve the actual interactional relationships and record ambiguity rather than forcing a pairing.

C has two related but distinct aspects that must not be collapsed:

- **C interpretation record:** an attributable observer interpretation of the relationship between A and B, produced from a stated observer position and linked to evidence, rationale, and uncertainty.
- **C interpretive space:** the AI-facing context in which reconstructed source material, relevant relationships, observer interpretations, and identified insufficiencies can be considered together to support further interpretation.

The C interpretation record is not itself the entire interpretive space. Nor is the interpretive space a new source or an additional historical participant. The reconstructive and intentional observers may each produce distinct C records. Those records can be made available within an interpretive space without first reconciling them or erasing their separate provenance.

### 7.7 Accumulation and reinterpretation

C observations accumulate across the selected chunks and traversal paths. Later observations may expose relationships, tensions, or implications that require earlier C interpretations to be reconsidered.

Preserve earlier interpretations and their provenance when revising them. Record what changed, what later evidence prompted the change, and whether the earlier interpretation is superseded, qualified, or remains a viable alternative.

Where an end-definition anchor is used, revisit it from the accumulated observer position. Distinguish:

- what the anchor explicitly stated;
- what earlier source material explicitly stated;
- what became visible through the interactional observations;
- what is inferred only from the accumulated observer position.

Do not project the accumulated interpretation back into the source as if it had been explicit there.

### 7.8 Importing reconstructed material into C interpretive space

Where the requested work extends beyond source reconstruction, make a scoped import of the relevant reconstructed material available for further AI interpretation. This is an optional extension of the analysis, not a mandatory stage in every mining operation and not a replacement for the independent observer analyses.

The import should make the following available, by reference where possible:

- source identity and the source representation's known limitations;
- stable chunk identities and original source locations;
- relevant message, parent, reply, branch, and cross-chunk context relationships where available;
- the observation point, traversal path, and question that define the current scope;
- reconstructive and intentional observer findings, kept separately attributable;
- A–B–C records, with each C interpretation linked to its observer position;
- coverage information, ambiguity, provenance gaps, and known insufficiencies;
- any prior candidate supplementations and their current evidential status, without presenting them as source facts;
- material insufficiencies, including their structural position, continuing consequence, and any deliberate interpretive role they should retain.

The import is a selection for a stated interpretive purpose, not an assertion that the selected material is complete. Record what was included, excluded, or unavailable and why. Prefer references to stable source and analysis artifacts over detached copying. If content must be copied into the interpretive context, retain its source identity and location.

Do not assume a particular serialization, schema, context-window strategy, or tool interface at this stage. Determine what representation is adequate from the actual source and the interpretive task. A technically successful import does not establish that the relationships needed for interpretation have been preserved.

### 7.9 Identifying and recording insufficiency

C may expose a limitation that prevents the requested reconstruction or interpretation from being adequately supported. Record the insufficiency explicitly rather than silently filling it.

An insufficiency may concern a missing or ambiguous:

- distinction;
- relationship or branch connection;
- dependency or contextual condition;
- source location or provenance link;
- transition, decision, or rationale;
- coverage area or corroborating evidence.

An insufficiency is not necessarily inert. Once located in relation to the structure that remains, it may continue to matter even when it cannot be resolved. It may preserve a tension, invite candidate completion from the model's learned patterns, or redirect subsequent attention and reasoning. These effects are possible affordances, not guaranteed model behaviours and not evidence that a candidate completion is historically true.

For each material insufficiency, record:

| Field | Description |
|---|---|
| Insufficiency ID | Stable identifier for the specific gap or limitation. |
| Related question or claim | What the analysis is trying to establish. |
| Missing or ambiguous element | What the available representation does not establish. |
| Relevant source and chunk references | What was examined and where the limit appears. |
| Coverage and observer position | Which material and interpretive position expose the insufficiency. |
| Consequence | Why the gap matters to the requested reconstruction or interpretation. |
| Structural position | Which surviving distinctions, relationships, alternatives, or dependencies the insufficiency qualifies or interrupts. |
| Interpretive role, if any | Whether retaining the insufficiency should maintain a tension, invite candidate completion, redirect attention, or constrain premature closure. Do not assign a role merely because a gap exists. |
| Continuing prompt or constraint | What a later observer/model should continue to ask, consider, or avoid assuming while the insufficiency remains open. |
| Resolution evidence needed | Further source material, independent evidence, or investigation that could resolve or challenge it. |
| Status | Open, partially addressed, externally corroborated, contradicted, or otherwise explicitly qualified. Keep evidential status distinct from whether the insufficiency remains interpretively active. |

An unavailable relationship in an export is not proof that the relationship never existed. Distinguish a limitation of the available record from a demonstrated absence in the historical interaction. A finding that an insufficiency cannot presently be resolved is a valid result.

### 7.10 AI-inferred supplementation

When useful and within the requested scope, C interpretive activity may propose candidate explanations, relationships, conditions, or solutions that address an identified insufficiency. This is generative interpretation beyond what the source establishes. It is not required for every insufficiency, and no candidate need be produced where the evidence or reasoning does not support one.

For each candidate supplementation, record:

| Field | Description |
|---|---|
| Supplementation ID | Stable identifier for the candidate. |
| Addressed insufficiency | One or more insufficiency IDs the candidate is intended to address. |
| Candidate proposal | The proposed distinction, relationship, explanation, condition, or solution. |
| Reasoning and source basis | How the candidate was inferred and which imported material informed it. |
| Assumptions and alternatives | Assumptions, competing candidates, and unresolved dependencies. |
| Provenance and authoring position | The AI/observer context in which it was produced; never attribute it to the source without evidence. |
| Validation requirement | What source material, external evidence, experiment, or independent analysis would support or challenge it. |
| Evidential status | Unverified, provisionally supported, independently corroborated, contradicted, superseded, or unresolved, with rationale. |

Keep the candidate linked to the insufficiency it addresses. Do not silently insert it into the reconstructed source, rewrite a source-supported finding, or describe it as historical intent. Multiple candidates may remain in parallel. A candidate can be useful while unverified, provided its status and validation needs remain visible.

### 7.11 The reconstructed representation as an active interpretive structure

The representation made available to C is not merely a container of recovered content and a list of losses. It is an interpretive construction: a new arrangement of source-supported material, reconstructed relationships, observer interpretations, candidate supplementations, and unresolved insufficiencies. It is not the original conversation structure recovered intact. Its arrangement can itself affect what becomes available and salient in subsequent interpretation.

Where the source and investigative purpose support it, preserve an insufficiency in a form that allows it to continue doing work:

- **Tension:** retain competing or incomplete relationships so that later interpretation does not silently resolve them.
- **Completion prompt:** make a gap available for candidate explanations, distinctions, or relationships drawn from the model's learned patterns. Such candidates remain supplementation with separate provenance; they are not recovered source evidence.
- **Trajectory influence:** state what the gap should keep in view, what it should cause the next observer to examine, or which premature assumptions it should constrain, even if no completion is proposed.

These are coexisting possibilities, not mandatory stages or a universal gap taxonomy. A gap may be useful without prompting a completion. A prompt may produce no useful candidate. A changed reasoning trajectory must be observed rather than presumed.

When preparing or using an import:

1. Preserve the insufficiency and its relationship to the surviving structure, not just the fact that something is missing.
2. Carry forward its consequence, interpretive role (if one is warranted), and continuing prompt or constraint.
3. Allow the next interpretation to propose, reject, compare, or leave candidate completions unresolved.
4. Record which new distinctions, questions, candidate relationships, or constraints actually emerged in response.
5. Revisit the representation when those effects expose a new relationship or a different insufficiency.

This creates a recursive relationship between reconstruction and interpretation. The imported representation can influence subsequent reasoning; subsequent reasoning can expose changes needed in the representation. Do not confuse this induced interpretive topology with historical source structure, and do not claim a trajectory effect merely because the prompt was included.

A useful test is to compare two imports of the same source-supported material and investigative question: one that records an insufficiency only as missing information, and one that also carries its structural position and intended interpretive role. Observe whether the latter changes the distinctions, candidate completions, questions, alternatives, or premature closures in the resulting interpretation. Keep the comparison qualitative and inspect the actual outputs; do not assume a fixed score or that one treatment must always be superior.

If later evidence supports or contradicts a candidate, add that evidence with its own provenance and update the candidate's status. Do not retrospectively reclassify the original inference as source content. Preserve the history of the inference and the evidence that changed its status.

### 7.12 Collapse warnings and tensions as diagnostic control surfaces

An unresolved tension can do more than preserve alternatives or invite completion. Where an investigative terrain has identifiable collapse patterns, a tension can be retained as a **diagnostic control surface**: its relationship to a warning indicates what kind of interpretive degeneration may be occurring and where the observer can re-enter the discipline.

Do not assume that every tension is a warning, that every warning has a single cause, or that every terrain shares the same collapse profile. The skill must support terrain-specific diagnostic profiles rather than impose a universal list.

A diagnostic profile should make the following relationship explicit:

| Element | Function |
|---|---|
| Collapse warning | A recognizable pattern indicating that the interpretive movement may be degenerating |
| Observable signal | What in the current reasoning, representation, or interaction indicates that the warning may be active |
| Tension/control surface | The distinction, unresolved relation, or pressure whose preservation makes the degeneration detectable |
| Discipline re-entry point | The observer move to return to when the warning is detected |
| Re-entry action | What the observer should inspect, distinguish, reconstruct, or reorient |
| Feedback evidence | What changed after re-entry, including whether the warning was misdiagnosed or remains active |

The following diagnostic cascade is a terrain-specific profile supplied for the RSS/MFHIS observer discipline. Preserve its wording and mapping when applying that profile; do not generalize its six stages to every other terrain without observation.

| Collapse warning | Degeneration to detect | Observer-discipline re-entry |
|---|---|---|
| Premature Compression | Treating emerging structure as already understood | Observation |
| Semantic Gravitation | Treating terms by conventional definition rather than observed functional role | Relation |
| Representation Substitution | Treating a projection as the thing projected | Topology |
| Summary Collapse | Replacing reconstructable structure with compressed description | Reconstruction |
| Provenance Loss | Retaining conclusions while discarding emergence pathways | Reorientation |
| Position Drift | Losing the observational position while retaining the vocabulary | Recursive Loop |

The warnings are described as a cascade because one degeneration may enable or intensify another. Do not force them into a mandatory linear sequence or assume that all six must occur. Detect the warning that is actually visible and re-enter at its corresponding discipline point.

Operationally:

1. Preserve the relevant tension and its relation to the structure under interpretation.
2. Notice a possible warning through observable features of the current reasoning or representation; do not diagnose solely from a label.
3. Identify the corresponding re-entry point in the applicable diagnostic profile.
4. Re-enter the discipline there rather than reflexively restarting the entire analysis or resolving the tension.
5. Record what was inspected or changed and whether the warning diminished, persisted, or was reclassified.
6. Revisit the representation if the diagnostic exposes a missing distinction, lost dependency, or altered observer position.

The collapse itself is not automatically the failure. The failure is allowing a collapse pattern to remain undetected and therefore to govern the continuing interpretation without examination. Detection does not guarantee correction; the observer must test whether re-entry actually restores the relevant conditions.

This adds a control function to active insufficiency representation. A preserved tension may:
- maintain competing possibilities;
- invite candidate completion;
- shape subsequent attention;
- signal a specific collapse pattern and indicate where to re-enter the observer discipline.

These functions can coexist, but must not be presumed. Record which function is relevant and what was observed.

## 8. Independent analysis and reconciliation

Complete the selected observer analyses independently before comparing their findings.

### 8.1 Independent analysis

For each selected chunk or interactional unit:

1. Record source evidence and provenance.
2. Apply the reconstructive observer, if selected.
3. Apply the intentional observer, if selected.
4. Preserve their findings separately.
5. Record unresolved questions and confidence limitations.
6. Do not reconcile prematurely.

The A–B–C interactional record may be used by either observer, but each observer's C interpretation remains separately attributable.

### 8.2 Reconciliation categories

| Category | Meaning |
|---|---|
| Agreement | Both observers support the same finding. |
| Complementarity | Each observer contributes a different aspect of the same issue. |
| Tension | Their interpretations differ without being directly contradictory. |
| Contradiction | Their findings cannot both be accepted as stated. |
| Unresolved inference | Evidence is insufficient to decide between interpretations. |
| Observer limitation | A finding is visible only from a particular observation position. |
| Provenance gap | The source cannot establish the relationship required by the interpretation. |

Do not force all findings into agreement.

### 8.3 Reconciliation output

The combined analysis should preserve:

- reconstructed development;
- inferred intention;
- explicitly documented corrections;
- inferred communication requirements;
- stable distinctions and constraints;
- alternative or abandoned branches;
- unresolved conflicts;
- historical uncertainty;
- provenance, observer position, and traversal path.

The combined account is not a replacement for the independent analyses. It is an additional artifact that relates them.

## 9. Operational workflow

This diagram describes the operational procedure. The observer analyses and their reconciliation remain separate analytical records.

```mermaid
flowchart TD
    A["Receive session source"] --> B["Inspect linear or tree structure and record limitations"]
    B --> C["Select observation point and end anchor, if applicable"]
    C --> D["Select traversal and observer position"]
    D --> E["Analyse chunks and record A-B-C relationships"]
    E --> F{"Further traversal or reinterpretation needed?"}
    F -->|Yes| C
    F -->|No| G["Preserve observer findings separately"]
    G --> H{"Both observer positions completed?"}
    H -->|Yes| I["Reconcile without erasing differences"]
    H -->|No| J["Retain single-observer result"]
    I --> K["Validate provenance, coverage, and reconstructability"]
    J --> K
    K --> L{"Validation sufficient for claimed scope?"}
    L -->|No| C
    L -->|Yes| M["Publish artifacts and limitations"]
```

### 9.1 Analysis lifecycle

This state diagram describes analysis status, not execution order.

```mermaid
stateDiagram-v2
    [*] --> Uninspected
    Uninspected --> SourceInspected: source representation assessed
    SourceInspected --> ObservationSelected: observation point recorded
    ObservationSelected --> Analysing: traversal and observer position established
    Analysing --> Analysing: additional chunks or branches examined
    Analysing --> ObserverPassComplete: selected observer pass complete
    ObserverPassComplete --> ReconciliationPending: both observers requested
    ObserverPassComplete --> ValidationPending: one observer requested
    ReconciliationPending --> Reconciled: independent findings compared
    Reconciled --> ValidationPending: combined findings prepared
    ValidationPending --> Incomplete: material gaps remain
    Incomplete --> ObservationSelected: targeted analysis required
    ValidationPending --> Validated: validation sufficient
    Validated --> Published: artifacts and limitations recorded
    Published --> [*]
```

## 10. Analysis artifacts

Artifact names may be adapted to the project, but the logical separation should be retained.

| Artifact | Purpose |
|---|---|
| Source assessment | Records source representation, completeness, and limitations. |
| Structural index | Records messages, ranges, parent relationships, and branches. |
| Analytical chunk index | Defines purpose-bounded representations, their source references, boundary rationale, and dependencies. |
| Observation register | Records selected observation points, anchors, and rationale. |
| Traversal register | Records paths, directions, and branches examined. |
| Reconstructive analysis | Records the source-led reconstruction. |
| Intentional analysis | Records inferred intention and communication requirements. |
| Interactional observation register | Records A, B, and independent C interpretations with provenance. |
| Imported interpretive context | Records the scoped source and analysis references made available for further AI interpretation, including exclusions and limitations. |
| Insufficiency register | Records unsupported or indeterminate elements, why they matter, what evidence could resolve them, and any continuing interpretive role. |
| Collapse diagnostic profile | Where the terrain supplies one, records warning patterns, observable signals, associated tensions, discipline re-entry points, and feedback evidence. |
| Supplementation register | Records candidate AI-inferred responses linked to the insufficiencies they address, with reasoning and evidential status. |
| Corroboration record | Records independent evidence that supports, challenges, or changes the status of a candidate without rewriting its origin. |
| Cross-observer comparison | Records agreements, tensions, and contradictions. |
| Integrated reconstruction | Relates findings while preserving their provenance. |
| Coverage and validation report | Records what was examined, omitted, or left unresolved. |

### 10.1 Source assessment

State:

- what source material was supplied;
- which representation was used;
- whether the source is complete or partial;
- which structural relationships are available;
- which relationships have been lost or flattened;
- which assumptions are necessary for analysis.

### 10.2 Structural and chunk index

Make it possible to trace every analytical chunk to its supporting source units and reconstructed relationships. For tree-preserving sources, retain message identifiers and available structural relationships. For linear sources, retain line ranges and message boundaries where available. The source-unit index and analytical chunk index serve different purposes and must not be conflated.

### 10.3 Observer analysis artifacts

Do not merge the reconstructive and intentional analyses into a single document before their independent completion.

Each analysis should identify:

- observation point and anchor, if any;
- traversal path;
- observer position;
- chunks examined;
- A/B source references and C interpretations where applicable;
- evidence references;
- findings and inferences;
- unresolved matters;
- coverage limitations.

### 10.4 Integrated reconstruction

Distinguish:

1. what the source explicitly establishes;
2. what can be reconstructed from source relationships;
3. what is inferred about the intended outcome;
4. what corrections reveal about AI communication requirements;
5. what became visible through independent observer interpretation;
6. what remains uncertain or contradictory.

## 11. Quality and validation requirements

### 11.1 Provenance validation

For every material analytical claim, verify:

- Is there an identifiable source reference?
- Does the referenced source actually support the claim?
- Is the claim explicit, reconstructed, or inferred?
- Has a relationship been assumed that the source does not establish?
- Has context been copied or compressed without retaining its origin?
- Is C clearly distinguished from the external contribution and response?

### 11.2 Coverage validation

Verify:

- The examined scope, selected source units, exclusions, and unexamined ranges are recorded; exhaustive inclusion of every source unit is not required unless the investigative purpose calls for it.
- Excluded ranges have an explicit reason.
- Branches have not been silently discarded.
- The selected observation point and any end-definition anchor are recorded.
- Traversal paths are identifiable.
- Analytical chunk boundaries preserve the relationships necessary for the stated purpose, including non-contiguous and cross-chunk dependencies.
- The representation is assessed for task-relative sufficiency; source-unit coverage is reported without assuming every message must be imported.
- Both observer positions were applied independently when requested.
- Any single-observer scope is reported as such.

### 11.3 Interpretive validation

Check for:

- premature compression;
- semantic gravitation;
- representation substitution;
- summary collapse;
- provenance loss;
- position drift;
- whether an applicable collapse-warning profile was checked against observable signals;
- whether a detected warning was linked to a preserved tension and an appropriate discipline re-entry point;
- whether the effect of re-entry was observed rather than assumed;
- retrospective certainty;
- branch omission;
- confusion between correction and historical intent;
- confusion between source evidence and C interpretation;
- confusion between chunk boundaries and observation boundaries.

### 11.4 Import and inference validation

Where the optional C interpretive extension is used, verify:

- Does the imported context identify its source and preserve stable references to the relevant chunks and relationships?
- Are the observation point, traversal path, scope, and interpretive question explicit?
- Are reconstructive and intentional findings still separately attributable?
- Are C interpretation records distinguishable from the wider AI interpretive context?
- Is each material insufficiency linked to the source limitation and the consequence it creates?
- Is each candidate supplementation linked to the insufficiency it addresses?
- Are material insufficiencies represented with their structural position and consequences, rather than only as missing-item labels?
- Where an insufficiency is intended to remain active, is its interpretive role and continuing prompt or constraint preserved?
- Has any claimed effect on subsequent interpretation been observed in the resulting output, rather than inferred from the presence of a prompt?
- Are reasoning, assumptions, alternatives, and validation needs recorded?
- Can a reader distinguish unverified inference from independently corroborated evidence?
- Has any candidate been silently promoted into source reconstruction or historical intent?
- Are exclusions and import limitations visible?

Do not treat a plausible candidate as a resolved insufficiency merely because it is coherent. Resolution requires the evidence or independent check identified for that claim. Where no such evidence is available, retain the insufficiency as open or qualified.

### 11.5 Reconstructability test

A subsequent analyst should be able to use the produced artifacts to answer:

1. What source material was examined?
2. Where did each finding originate?
3. Which observation points and anchors were selected?
4. Which traversal paths were followed?
5. Which observer position produced each interpretation?
6. What was explicitly expressed?
7. What was inferred?
8. How were A, B, and C distinguished?
9. Which findings remain unresolved?
10. Could the analysis be repeated or challenged without the original analyst's undocumented assumptions?
11. If an interpretive import was made, what exactly was imported and what was excluded?
12. Which candidate supplementations were inferred, what insufficiencies do they address, and what evidence would validate them?

If not, the artifacts are not sufficiently reconstructable for the claimed scope.

## 12. Diagram policy and compatibility

All diagrams in this skill and its derivative artifacts must use Mermaid and comply with the canonical [diagram policy](../diagram-policy/POLICY.md).

This skill does not reproduce the policy as a second normative source. The canonical policy governs diagram type selection, explicit decisions and cycles, edge semantics, node labels, boundaries, semantic styling, source preservation, independent semantic validation, and meaning-preserving edits.

**Policy compatibility gate:** this skill declares diagram policy revision `2.3`. Before diagram work, inspect the governing policy and verify its revision. If the policy is missing or unreadable, stop the affected diagram operation and report compatibility as unverified. If the skill is behind the policy, stop until updated. If the skill declares a later revision than the available policy, verify the authoritative policy distribution. If policy and skill conflict, identify the provisions and impact, then stop the affected operation until an authorized resolution is recorded. Missing policy does not mean absence of constraints.

Successful Mermaid parsing or rendering is not semantic validation. Compare the diagrams with an independently established intended structure. Do not use the diagram being tested as the sole source of its own intended meaning.

## 13. Operating constraints and failure prevention

### 13.1 Do not

- Treat a plain-text source as if it retained conversation-tree structure.
- Assume chronological sequence is the only valid traversal.
- Assume the final outcome proves historical intention.
- Interpret every correction as evidence of a consciously held earlier specification.
- Treat every abandoned branch as rejected.
- Merge independent observer analyses prematurely.
- Convert an inference into an explicit source claim.
- Discard unresolved tensions for the sake of a coherent narrative.
- Change source material while extracting or chunking it.
- Silently repair missing or ambiguous relationships.
- Treat a summary as a substitute for source evidence.
- Treat C as a reproduction of the external AI response.
- Treat the end-definition anchor as immune to reinterpretation or as proof of historical intent.

### 13.2 Common failure modes

| Failure | Consequence | Prevention |
|---|---|---|
| Linearisation of a tree | Loss of branch and ancestry information | Preserve structural index |
| Chronological-only analysis | Missed reverse and branch insights | Select observation points deliberately |
| Premature summarisation | Loss of distinctions and corrections | Evidence-first chunking |
| Retrospective projection | False historical certainty | Intentional-observer safeguard |
| Observer contamination | One interpretation shapes the other | Independent analysis |
| Branch collapse | Alternative interpretations disappear | Explicit branch traversal |
| Provenance loss | Findings cannot be checked | Stable source references |
| Turn-by-turn fragmentation | Non-adjacent corrections, examples, and qualifications become disconnected while import overhead grows | Reconstruct load-bearing relationships first; form purpose-bounded analytical chunks and retain source references |
| False reconciliation | Contradictions become invisible | Preserve reconciliation categories |
| A/B/C collapse | Observer interpretation is mistaken for source content | Keep C separate and attributable |
| C/workspace collapse | An observer's C record is confused with the wider AI interpretive context | Distinguish attributable C interpretations from the context into which they are imported |
| Import flattening | Selected material loses source identity or relationships | Import stable references, context dependencies, observer position, and limitations |
| Inference promotion | A candidate solution is treated as recovered source evidence | Link supplementation to an insufficiency and retain evidential status and validation needs |
| Premature gap filling | A coherent proposal hides what the source cannot establish | Record insufficiency before, and separately from, any candidate response |
| Anchor fixation | Initial end formulation is treated as final authority | Reinterpret anchor from accumulated observer position |

## 14. Completion criteria

A session-mining operation is complete only when its requested scope has been examined and its limitations are explicit.

| Requirement | Completion condition |
|---|---|
| Source recognition | Representation and limitations recorded |
| Structural preservation | Available relationships indexed |
| Observation selection | Observation point and rationale recorded |
| Anchor handling | End-definition anchor recorded and reconsidered when applicable |
| Traversal | Selected directions and paths documented |
| Analytical chunking | Task-sufficient representations have stable identifiers, source references, boundary rationale, and dependencies |
| Interactional analysis | A/B source relationship and independent C interpretation retained where applicable |
| Interpretive import | Where requested, imported scope, references, exclusions, and limitations recorded; otherwise explicitly not performed |
| Insufficiency handling | Material gaps recorded with consequences and resolution evidence; where useful, their active interpretive role and continuing constraints are preserved, or explicitly not applicable |
| Collapse diagnostics | Where the terrain supplies a diagnostic profile, record observable warning signals, the tension/control surface, the selected discipline re-entry and action, and feedback on whether the warning diminished, persisted, or was reclassified; otherwise explicitly not applicable |
| Interpretive feedback | Where C interpretation is in scope, record what the imported representation actually changed or exposed and whether the reconstruction was revised in response |
| Supplementation | Candidate inferences remain separately attributable and evidentially qualified; no candidate is required |
| Corroboration | Independent supporting or challenging evidence is traceable and does not rewrite the origin of an inference |
| Reconstructive analysis | Completed when requested |
| Intentional analysis | Completed when requested |
| Independence | Observer findings remain separately identifiable |
| Reconciliation | Completed when both observers are requested |
| Provenance | Material claims traceable to source evidence |
| Coverage | Examined and omitted material accounted for |
| Validation | Reconstructability and uncertainty assessed |

A single-observer analysis can be complete within its requested scope. It must not be presented as a completed dual-observer analysis.

## 15. Core methodological statement

> Interpret a conversation both as a record from which the development of an outcome can be reconstructed and as a correction process through which an intended outcome may become more communicable to an AI.
>
> Preserve source structure, select observation points deliberately, and traverse the relationships that expose the relevant evidence. Maintain independent observer positions until reconciliation.
>
> Distinguish the external contribution, the AI response, and the independent observer's interpretation of their relationship. Where further AI interpretation is in scope, make the reconstructed representation available to C without collapsing the C interpretation record into the wider interpretive context.
>
> Allow C to expose insufficiencies and, where justified, infer candidate responses. Preserve those candidates as supplementation rather than source recovery, linked to the insufficiencies they address and to the evidence needed to support or challenge them. An unresolved insufficiency remains a legitimate result.
>
> Preserve not only what was concluded, but the evidence, distinctions, relationships, corrections, and uncertainties necessary to reconstruct why that conclusion became possible and to challenge what is inferred beyond it.

The preservation target is reconstructability, not merely the final summary or artifact.

## 16. Implementation boundary

The exact parser or adapter for any particular conversation export remains intentionally open. Develop it against an actual export and record the observed schema, rather than assuming field names or structural guarantees.

The analytical method must not depend on one parser. A parser may expose source structure; it does not establish the meaning of that structure or validate the subsequent interpretation.

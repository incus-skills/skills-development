---
name: cross-terrain-structural-chunking
description: Investigates and constructs task-sufficient representations of source material by identifying and preserving load-bearing structure, relationships, provenance, and uncertainty without assuming a universal terrain-specific schema or chunking strategy.
version: "0.1.0"
---

# Cross-Terrain Structural Chunking

## 1. Purpose and boundary

This skill investigates how source material can be represented in a form that is sufficiently reduced for a stated analytical purpose while preserving the structure and relationships necessary to reconstruct and reason about that material.

It separates three concerns:

1. **Source units:** the units and structure actually supplied by the source (for example, messages, paragraphs, figures, records, events, or linked objects).
2. **Reconstructed structure:** an evidence-bearing account of distinctions, relationships, dependencies, changes, provenance, and uncertainties that become visible through observation of the source.
3. **Analytical chunks:** purpose-bounded selections or representations of that reconstructed structure, assembled for a stated question or use.

These are not interchangeable layers. A source unit is not automatically an analytical chunk. An analytical chunk need not be a contiguous source range. A reconstructed relationship may connect source units that are distant, non-contiguous, or represented in different forms.

This skill does not prescribe a universal chunk size, boundary rule, schema, extraction algorithm, or context-window strategy. "Cross-terrain" describes the scope of investigation, not an assumption that different terrains share the same structure. What is load-bearing, how it is expressed, and how it can be preserved must be observed in each terrain.

## 2. Governing question

> What is the least material and structure that can be selected for this stated purpose without losing the relationships necessary to reconstruct, interpret, or challenge the matter under investigation?

"Least" is constrained by sufficiency. The objective is not minimum token count, maximum compression, or a fixed chunk count. It is task-sufficient representation.

A representation is inadequate if reduction removes a relationship, qualification, provenance link, alternative, or uncertainty whose absence could materially change the interpretation or prevent reconstruction. A representation is also inefficient when it imports material that has no demonstrated relevance to the stated purpose. Both conditions require observation; neither can be decided from size alone.

## 3. Separation of responsibilities

| Concern | Responsibility | Not its responsibility |
|---|---|---|
| Source inspection | Establish what units, identities, ordering, relationships, metadata, and omissions the source actually exposes | Infer unavailable structure as fact |
| Structural reconstruction | Observe distinctions, relationships, dependencies, changes, qualifications, and uncertainties supported by source evidence | Decide in advance which terrain-specific distinctions must exist |
| Analytical chunk construction | Select and package the reconstructed structure needed for a stated question | Reproduce the transcript or independently conduct the downstream analysis |
| Import/context provision | Make a selected representation available in another interpretive context while preserving its identity and limits | Rediscover the source structure or silently change the chunking |
| Downstream interpretation | Reason over the imported representation and identify findings, insufficiencies, or candidate inferences | Reclassify inference as source evidence |

Chunking and import are related but distinct. Chunking determines what structure is represented and selected. Import determines how that representation is made available elsewhere. Downstream interpretation determines what can be concluded or inferred from it.

## 4. Observation before construction

Before constructing analytical chunks, establish an evidence-based account of the source as supplied.

Record only the source properties that are present or can be responsibly reconstructed, such as:

- source identity, format, version, and scope;
- source-unit identities and boundaries, where available;
- ordering and explicit structural relationships;
- cross-references, links, dependencies, and attachment relationships;
- relevant changes, corrections, qualifications, alternatives, or contradictions;
- missing, ambiguous, flattened, or inaccessible information;
- the observer position and investigative question from which the source is being examined.

Do not assume that adjacency means dependency, that shared terminology means shared meaning, or that a missing link proves a historical absence. Distinguish an observed relationship from a candidate relationship and from an unresolved possibility.

## 5. Observing load-bearing structure

"Load-bearing" is purpose-relative and evidence-sensitive. A feature is potentially load-bearing when removing or obscuring it could change the answer to the stated question, conceal how a conclusion depends on evidence, collapse a meaningful alternative, or prevent another observer from reconstructing or challenging the result.

Possible forms include, but are not limited to:

- distinctions that constrain how a claim or object can be interpreted;
- relationships between non-adjacent source units;
- dependencies, preconditions, and contextual qualifications;
- corrections or changes that alter the status or meaning of earlier material;
- branch points, alternatives, contradictions, and unresolved positions;
- provenance and evidence lineage;
- boundary conditions, exceptions, or scope limitations;
- uncertainty about whether a relationship or interpretation is supported.

This list is an observation aid, not a universal schema or mandatory checklist. A terrain may expose other forms, render some of these irrelevant, or express them differently. Do not force the source into these categories merely because the vocabulary is available.

### 5.1 Purpose-relative load-bearing tests

For a candidate element or relationship, ask:

1. **Interpretive consequence:** Would its omission plausibly change the interpretation or answer to the stated question?
2. **Dependency:** Does another claim, distinction, or conclusion rely on it?
3. **Reconstructability:** Would its omission prevent another observer from recovering how the represented result was reached?
4. **Challengeability:** Would its omission prevent a future observer from testing, qualifying, or disputing the result?
5. **Provenance:** Is it needed to identify where a claim or relationship came from?
6. **Alternative preservation:** Would its omission erase a live alternative, contradiction, or uncertainty?

These questions are prompts for observation, not a scoring formula. Record the rationale and uncertainty rather than mechanically counting positive answers.

## 6. Constructing analytical chunks

Construct chunks from the observed structure in relation to a stated investigative purpose.

A chunk may comprise:

- one source unit;
- a group of related source units;
- selected portions of source units;
- a non-contiguous set of units linked by a load-bearing relationship;
- a representation of a relationship or development that references, rather than duplicates, its supporting source units;
- a combination of these where the purpose requires it.

A chunk boundary is justified by the structure and purpose it preserves, not by a default number of turns, paragraphs, tokens, pages, or seconds.

Do not assume one source unit equals one chunk, or one chunk equals one source range. Preserve the source-unit boundaries and identities separately so the analytical representation can be traced back to them.

### 6.1 Boundary rationale

For each chunk, record why the selected material belongs together for the stated purpose. A useful rationale identifies the relationship, dependency, development, or analytical question that the chunk preserves. "These turns are consecutive" or "this is under the token limit" is not, by itself, a structural rationale.

Where the boundary is uncertain, preserve that uncertainty. It may be appropriate to retain overlapping or alternative chunk constructions while their adequacy is investigated.

### 6.2 Cross-boundary relationships

When a load-bearing relationship crosses a chunk boundary:

- retain an explicit reference to the related chunk or source unit;
- describe the relationship only to the extent supported by evidence;
- preserve direction, qualification, or conditionality where relevant;
- do not duplicate large amounts of context merely to make each chunk appear self-contained;
- do not make a chunk appear independent when its interpretation depends on external context.

A chunk may be locally readable yet globally insufficient. Its dependencies must remain discoverable.

## 7. Task-sufficient representation

Each analytical representation must state the purpose for which it was constructed. Sufficiency is assessed against that purpose, not as an absolute property of the source or chunk.

A representation should preserve, as applicable:

- stable source and source-unit references;
- the selected reconstructed elements and their supporting evidence;
- load-bearing relationships and cross-chunk dependencies;
- the rationale for inclusion, exclusion, and boundary placement;
- provenance for source-supported claims;
- unresolved, ambiguous, or disputed relationships;
- the scope and coverage of the examination;
- the observer position and question that condition the selection;
- known limitations and conditions under which the representation should not be reused.

Do not claim completeness merely because a package is importable or fits within a context window.

## 8. Reduction and sufficiency

Reduction and sufficiency are concurrent constraints, not sequential stages.

- **Reduction:** exclude material that has no demonstrated bearing on the stated purpose, while retaining references where omitted material may be relevant to another purpose.
- **Sufficiency:** retain the material and relationships needed to answer, reconstruct, qualify, or challenge the stated question.

Avoid both transcript accumulation and aggressive compression. A compact representation that loses a correction, dependency, or qualification may be less useful than a larger representation that preserves it. A large representation that imports every source unit without selection may consume context while obscuring the relationships that matter.

Where the consequence of omission is unknown, mark the element or relationship as uncertain rather than silently discarding it.

## 9. Provenance and uncertainty

Every material source-supported element in an analytical chunk must be traceable to its source location or identity where the source permits this.

Keep distinct:

- what the source explicitly contains;
- what is reconstructed from explicit source relationships;
- what is an observer interpretation of those relationships;
- what is inferred beyond the source;
- what remains unknown or ambiguous.

A reconstructed relationship must retain its evidential basis. A candidate relationship must remain marked as candidate. An analytical chunk does not convert interpretation into source fact.

If a source cannot support a requested relationship, record the insufficiency, why it matters, and what evidence or investigation could resolve it. Do not fill a gap simply to make the chunk coherent.

## 10. Adequacy assessment

Assess the representation against the declared purpose. The assessment is a reasoned judgement, not a universal numeric score.

Ask:

1. Can another observer identify the source and recover the selected source units?
2. Can they understand why these elements were grouped or selected?
3. Are the relationships necessary to the stated question preserved, including those crossing boundaries?
4. Can they distinguish source evidence from reconstruction, interpretation, and inference?
5. Are qualifications, alternatives, contradictions, and uncertainties retained where they affect the question?
6. Can they identify what was excluded, unavailable, or not examined?
7. Could removing any included element or relationship change the answer or impair reconstruction?
8. Is any omitted material likely to be necessary for the stated purpose?
9. Can the representation be challenged or reconstructed without relying on undocumented assumptions of its author?

Record the result as adequate for the stated purpose, inadequate, or indeterminate, with reasons and limitations. Adequacy for one question does not establish adequacy for another.

## 11. Terrain-specific expression without strategy accumulation

This skill is a shared investigative capability, not a catalogue of specialist chunking recipes.

When applying it to a terrain:

1. Inspect that terrain's actual source forms and relationships.
2. Observe which features are load-bearing for the current purpose.
3. Develop only the local distinctions and procedures justified by that evidence.
4. Keep terrain-specific extraction rules, schemas, and examples in the terrain's own skill, adapter, or investigation record when they are needed operationally.
5. Refer to this skill for the shared concerns of structural observation, provenance, purpose-relative selection, and adequacy assessment.
6. Feed back only genuinely reusable observations, including counterexamples and limits; do not promote a local strategy into a universal rule merely because it worked once.

The shared skill should not grow by accumulating a separate recipe for every terrain. Its reusable content is the capability to investigate what matters and preserve it, not the sum of all local implementations.

A distinction observed in one terrain may be unnecessary, inadequate, or differently expressed in another. Cross-terrain reuse therefore requires renewed observation, not direct transfer of the source terrain's chunk schema.

## 12. Recursive challenge

The skill's own categories, tests, examples, and representations are also subject to investigation. They are provisional aids, not self-validating criteria.

When an application exposes a mismatch:

- preserve the source evidence and context that exposed it;
- identify whether the mismatch concerns the shared capability, the local terrain application, or the relationship between them;
- retain competing explanations where unresolved;
- revise shared guidance only when the observation supports a reusable change;
- preserve the provenance and limits of that change.

Do not use a representation's apparent coherence as proof that its categories are adequate. An external observer position and evidence independent of the framework's own output must remain available to challenge it.


### 12.1 Constraints on recursive re-entry

The recursive challenge described here applies to the **moves of the observational discipline**, wherever it is applied. It does not prescribe requirements that the terrain or flattened source representation must satisfy. A terrain is what is observed; a supplied representation may be partial, flattened, or disconnected from any known prior state space. The investigation need not assume that an original ecological state space is available to recover.

Reconstruction may identify distinctions, relationships, dependencies, constraints, and unresolved aspects needed to make the available representation an **operationalized ecological state space for continued investigation**. This is a reconstruction that enables further investigation, not a claim to have reconstructed the original ecological state space.

When a recursive move revises, extends, or reorganizes that operational reconstruction, the move must remain:

- **externally challengeable:** an observer position beyond the reconstruction being generated must be able to question its distinctions, relationships, assumptions, and consequences;
- **externally anchored:** the move must remain answerable to an anchor not constituted solely by the structure it has itself generated. The anchor may be situated, provisional, and specific to the investigation; its position and relation to the observer must be made available for scrutiny;
- **internally adequate:** the reconstruction must be examined for coherence, coverage, relevant dependencies, and whether its distinctions support the investigative work being undertaken;
- **sufficient for its stated continuation:** it must preserve enough of the relevant source support, uncertainty, dependencies, and unresolved matters for the next investigative move to proceed without treating omissions as settled.

These are constraints on recursive re-entry, not a universal evidence schema or a demand that every terrain expose the same kinds of anchors or support the same assessment procedure. An observer may be external to an AI-generated reconstruction while still situated within the wider investigative ecology; that position is a source of challenge, not a claim to omniscience or context-free independence.

In particular, do not allow a recursive move to validate itself by treating the coherence or novelty of its own generated structure as independent evidence. Distinctions, relationships, explanations, or newly visible consequences produced by a reconstruction may be useful findings about the interpretive operation. They do not, by that fact alone, establish that those features were present in the source or terrain, nor do they independently validate the reconstruction that produced them. The effects of an interpretive operation are evidence about that operation; claims about the source require their own support.

On re-entry, keep distinguishable, with provenance appropriate to the investigation:

- what is supported by the source or other external evidence;
- what the current reconstruction contributes or infers;
- what has become visible as an effect of the current interpretive operation;
- what external observation or challenge bears on the reconstruction;
- what remains unresolved about its internal adequacy or sufficiency.

This distinction need not become a mandatory record format. Preserve it in whatever form makes the recursive move inspectable and challengeable in the terrain at hand. The constraints govern the discipline's recursive moves; they do not turn the terrain, its flattened representation, or every application into instances of a shared schema.

## 13. Operational output

For a given application, produce only the artifacts warranted by the source and purpose. These may include:

- source assessment;
- structural observation or relationship index;
- purpose and observer-position statement;
- analytical chunks with source references and boundary rationale;
- cross-chunk dependency references;
- coverage, exclusion, and uncertainty records;
- task-sufficiency assessment;
- unresolved insufficiencies and evidence needed for resolution;
- terrain-specific implementation findings, maintained with the relevant terrain.

No fixed artifact bundle is mandatory. Absence of an artifact should not be disguised as completion; state what was not examined or was not needed.

## 14. Core position

> Do not divide a source merely because it has convenient units. Observe the structure that carries the matter under investigation, then construct a representation that is reduced for a stated purpose but sufficient to preserve the relationships needed for reconstruction and challenge.

The preservation target is not the smallest chunk. It is task-sufficient, provenance-bearing structure whose adequacy and limitations remain open to investigation.

---
name: session-thread-mining
description: Extracts, chunks, and analyses AI conversation sessions while preserving source structure, observation position, traversal, independent observer analyses, provenance, and reconstructability.
version: "1.0.0"
metadata:
  version: "1.0.0"
  policy_revision: "2.2"
---

# Session Thread Mining

## Quick procedure

1. Identify the source representation and record the structure it actually preserves.
2. Select and record an observation point, the available context, and a traversal plan.
3. Establish the observer position or positions required for the analysis.
4. Form stable, provenance-preserving chunks without confusing source boundaries with observation boundaries.
5. Analyse interactional relationships and accumulate observer interpretations without substituting them for source evidence.
6. Complete independent observer analyses before reconciliation.
7. Validate provenance, coverage, uncertainty, and reconstructability.
8. Publish the analysis artifacts with their limitations and unresolved matters.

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
| Chunk | A bounded, provenance-preserving unit of source material. |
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
| Chunk boundaries | Primarily message or range based | Message, range, branch, or subtree based |
| Traversal | Primarily forward and backward through sequence | Forward, backward, and branch traversal |
| Context recovery | Use neighbouring source ranges | Use graph relationships and relevant neighbouring context |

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

## 7. Chunk formation and interactional observation

A chunk is a bounded unit of source evidence, not a summary or interpretation.

### 7.1 Chunking objectives

Chunks must be:

- traceable to original source locations;
- large enough to preserve local meaning;
- small enough to support focused analysis;
- explicit about missing context;
- reusable across observer positions and traversal modes;
- stable enough to be referenced by subsequent analysis artifacts.

### 7.2 Boundary selection

Prefer boundaries based on:

- message boundaries;
- changes in subject or concern;
- introduction of a new distinction;
- a correction or response relationship;
- a branch point;
- a transition in the development of an artifact;
- a coherent local interaction.

Do not split a correction from the message or interpretation it addresses when doing so would destroy the relationship needed to understand it.

If a chunk requires context from outside its boundaries, record the required context references. Do not silently enlarge the chunk or copy context without recording its provenance.

### 7.3 Chunk record

Each chunk should have a stable identifier and include:

| Field | Description |
|---|---|
| Chunk ID | Stable identifier. |
| Source ID | Source artifact identifier. |
| Source range | Original line range, message IDs, or equivalent. |
| Message IDs | Included message identities, when available. |
| Parent references | Relevant parent messages. |
| Branch references | Relevant branch relationships. |
| Boundary rationale | Why the chunk begins and ends where it does. |
| Context dependencies | References to necessary material outside the chunk. |
| Coverage status | Complete, partial, unavailable, or ambiguous. |
| Analysis status | Not started, in progress, or complete. |

### 7.4 Chunk identity and observation context

Chunk identity belongs to the source, not to an observer. The same chunk may be examined under different observation points, traversal directions, observer positions, and analytical questions.

Do not create a new source chunk merely because its interpretation changes. Maintain separate analysis records linked to the same chunk identifier.

Keep distinct:

- **Chunk boundaries:** how source material is divided.
- **Observation boundaries:** which source relationships are relevant from a particular position.

These are related but not interchangeable.

### 7.5 Interactional A–B–C record

Where the material contains an identifiable contribution and response, preserve the relationship as an interactional unit:

- **A — external contribution or perturbation:** the source contribution being responded to.
- **B — external AI response:** the response associated with that contribution.
- **C — independent observer interpretation:** the observer's account of the relationship between A and B, including what the interaction makes visible from the current observer position.

C is not a paraphrase or summary of B. It is not an attempt to reproduce the external AI's internal reasoning. It is an independently authored interpretation, grounded in the source relationship between A and B.

Record source references for A and B, then record C separately with its observer position, rationale, evidence, and uncertainty. C may identify a distinction, relation, pressure, interpretive movement, or unresolved question that neither A nor B explicitly states. Such findings must be marked as observer interpretation rather than source fact.

Apply this interactional record within each selected observer position. Do not conflate the A–B–C relation with the two observer positions: the reconstructive and intentional observers may produce different C interpretations of the same A and B.

Not every source message has a neat one-to-one A/B pairing. Preserve the actual interactional relationships and record ambiguity rather than forcing a pairing.

### 7.6 Accumulation and reinterpretation

C observations accumulate across the selected chunks and traversal paths. Later observations may expose relationships, tensions, or implications that require earlier C interpretations to be reconsidered.

Preserve earlier interpretations and their provenance when revising them. Record what changed, what later evidence prompted the change, and whether the earlier interpretation is superseded, qualified, or remains a viable alternative.

Where an end-definition anchor is used, revisit it from the accumulated observer position. Distinguish:

- what the anchor explicitly stated;
- what earlier source material explicitly stated;
- what became visible through the interactional observations;
- what is inferred only from the accumulated observer position.

Do not project the accumulated interpretation back into the source as if it had been explicit there.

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
    A["Receive session source"] --> B["Inspect representation and available structure"]
    B --> C{"Tree relationships available?"}
    C -->|Yes| D["Index messages, ancestry, and branches"]
    C -->|No| E["Index linear messages and ordering"]
    D --> F["Record source limitations"]
    E --> F
    F --> G["Select observation point and anchor, if applicable"]
    G --> H["Select traversal scope and direction"]
    H --> I{"Which observer position is requested?"}
    I -->|Reconstructive| J["Perform reconstructive analysis"]
    I -->|Intentional| K["Perform intentional analysis"]
    I -->|Both| L["Perform both analyses independently"]
    J --> M["Record chunks, A-B-C relations, and provenance"]
    K --> M
    L --> M
    M --> N{"Further traversal or reinterpretation needed?"}
    N -->|Yes| G
    N -->|No| O["Preserve independent findings"]
    O --> P{"Both observers completed?"}
    P -->|Yes| Q["Reconcile without erasing differences"]
    P -->|No| R["Retain single-observer result"]
    Q --> S["Validate coverage and reconstructability"]
    R --> S
    S --> T{"Validation sufficient for claimed scope?"}
    T -->|No| U["Record gaps and target further analysis"]
    U --> G
    T -->|Yes| V["Publish artifacts and limitations"]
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
| Chunk index | Defines stable chunk boundaries and references. |
| Observation register | Records selected observation points, anchors, and rationale. |
| Traversal register | Records paths, directions, and branches examined. |
| Reconstructive analysis | Records the source-led reconstruction. |
| Intentional analysis | Records inferred intention and communication requirements. |
| Interactional observation register | Records A, B, and independent C interpretations with provenance. |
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

Make it possible to locate every chunk in the original source. For tree-preserving sources, retain message identifiers and relationships. For linear sources, retain line ranges and message boundaries where available.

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

- All supplied source ranges have been accounted for.
- Excluded ranges have an explicit reason.
- Branches have not been silently discarded.
- The selected observation point and any end-definition anchor are recorded.
- Traversal paths are identifiable.
- Chunk boundaries do not destroy essential relationships.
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
- retrospective certainty;
- branch omission;
- confusion between correction and historical intent;
- confusion between source evidence and C interpretation;
- confusion between chunk boundaries and observation boundaries.

### 11.4 Reconstructability test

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

If not, the artifacts are not sufficiently reconstructable for the claimed scope.

## 12. Diagram policy and compatibility

All diagrams in this skill and its derivative artifacts must use Mermaid and comply with the canonical [diagram policy](../diagram-policy/POLICY.md).

This skill does not reproduce the policy as a second normative source. The canonical policy governs diagram type selection, explicit decisions and cycles, edge semantics, node labels, boundaries, semantic styling, source preservation, independent semantic validation, and meaning-preserving edits.

**Policy compatibility gate:** this skill declares diagram policy revision `2.2`. Before diagram work, inspect the governing policy and verify its revision. If the policy is missing or unreadable, stop the affected diagram operation and report compatibility as unverified. If the skill is behind the policy, stop until updated. If the skill declares a later revision than the available policy, verify the authoritative policy distribution. If policy and skill conflict, identify the provisions and impact, then stop the affected operation until an authorized resolution is recorded. Missing policy does not mean absence of constraints.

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
| Chunk fragmentation | Context needed for interpretation is lost | Record context dependencies |
| False reconciliation | Contradictions become invisible | Preserve reconciliation categories |
| A/B/C collapse | Observer interpretation is mistaken for source content | Keep C separate and attributable |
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
| Chunking | Chunks have stable identifiers and source references |
| Interactional analysis | A/B source relationship and independent C interpretation retained where applicable |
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
> Distinguish the external contribution, the AI response, and the independent observer's interpretation of their relationship. Preserve not only what was concluded, but the evidence, distinctions, relationships, corrections, and uncertainties necessary to reconstruct why that conclusion became possible.

The preservation target is reconstructability, not merely the final summary or artifact.

## 16. Implementation boundary

The exact parser or adapter for any particular conversation export remains intentionally open. Develop it against an actual export and record the observed schema, rather than assuming field names or structural guarantees.

The analytical method must not depend on one parser. A parser may expose source structure; it does not establish the meaning of that structure or validate the subsequent interpretation.

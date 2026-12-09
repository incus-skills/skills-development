# Observer C — Sequential Structure Construction and Context-Persistence Addendum

**Status:** Revised investigation parameters; proposed operational model and next clean-session experiment.  
**Date:** 9 December 2026  
**Parent investigation:** [STM/CTSC OE-informed audit](README.md)  
**Related records:** [Paper application experiment](PAPER-APPLICATION-EXPERIMENT.md), [Paper application result](PAPER-APPLICATION-RESULT.md), [Continuation handoff](CONTINUATION.md)

## 1. Purpose of this revision

The preceding paper application and independent reconstruction records do not adequately expose the operation by which Observer C establishes the new structure. In particular, C must not be represented merely as an external auditor of a reconstruction, nor as a batch processor that receives all chunks together and then produces a structure.

The revised investigation makes the sequential, cumulative operation of C explicit. It also treats finite context-window capacity as an operational constraint motivating chunking and the external preservation of reconstructable structure.

This addendum revises the parameters for subsequent investigation. It does not retrospectively alter the evidence or claim that the earlier runs followed this protocol.

## 2. The source and the new structure are different things

For a conversation terrain:

- **A** is a prompt and **B** is its response in the original interaction.
- The flattened turn-by-turn A–B record is source material.
- Chunking divides or groups that flattened source history into units for successive processing.
- The collected chunks remain the flattened source history in chunked form. They are not, by themselves, the newly established structure.
- **Observer C** successively processes the chunks and responds to each from a third interpretive position.
- The collected C responses, including their relationships and revisions, constitute the newly established structure.

The same distinction applies when the source terrain is a flattened scientific paper. The paper's source units and authorial argument are not identical to the structure established by C while interpreting them. C may establish relationships that are distributed across the paper or not explicitly stated by the authors. Such relationships are C-established reconstructions or inferences, not automatically source facts.

## 3. C is a sequential, cumulative operation

C does not receive each chunk as an isolated input. Nor is the intended operation simply to provide all chunks at once and request a single analysis. C processes one successive chunk at a time, with accumulated prior material and prior C responses remaining part of the operative context to the extent the context strategy retains them.

The user's recurrence is the canonical informal description:

- chunk 1 == A + B
- chunk 2 == (chunk 1 + C1) + chunk 2
- chunk 3 == (chunk2 + C2) + chunk 3
- and so on.

A compact notation for the intended cumulative operation is:

`S_1 = Chunk_1`  
`C_i = f(S_i, Task, K)`  
`S_{i+1} = S_i + C_i + Chunk_{i+1}`

Here, `S_i` denotes the accumulated context available at step `i`; `C_i` is C's response to the current accumulated context and newly introduced chunk; `Task` is the declared investigative purpose; and `K` represents learned knowledge and other contextual resources available to the model.

This notation describes the experiment's operational arrangement. It is not a claim to expose or model hidden neural computation. The important point is observable: each C response is produced in a context that includes the preceding investigative state and is then carried forward, in some form, into the next step.

The recurrence above is intentionally informal. It should not be silently regularised into an assertion that the complete original source text is always retained verbatim. Exact retention, selective carry-forward, compression, summaries, external retrieval and omission are strategy variables that the experiment must record.

## 4. What C contributes

Each C response is a new interpretive operation from the third observer position. It can:

- establish distinctions and relationships across source material;
- connect non-contiguous portions of the source;
- identify dependencies, recurrences, tensions, qualifications and changes of argumentative position;
- form a provisional account of how the source develops its claims;
- identify evidence, insufficiency and unresolved matters;
- qualify or revise distinctions established in earlier C responses;
- generate candidate inferences, while preserving their provenance and uncertainty.

The accumulating C responses are not independent annotations that can simply be concatenated without consequence. Earlier responses influence the context in which later chunks are interpreted. An early distinction may prove productive, require qualification, or be overturned. The sequence and its revisions are therefore part of the structure and part of the evidence about how that structure was established.

C is the structure-establishing observer in this operation. External observation and challenge remain important, but they are distinct from C's constitutive role.

## 5. Context-window capacity is part of the problem

The cumulative recurrence reflects the actual operational problem of context-window consumption. As chunks and C responses accumulate, the available context is finite. The process must eventually make choices about what remains directly available, what is compressed, what is selectively retrieved, what is externalised, and what is no longer carried forward.

This is not incidental implementation detail. It is a reason chunking strategies are needed and a reason to investigate a persistent alternative substrate.

The investigation must therefore distinguish:

1. **Sequential construction:** how C establishes structure through successive chunk-conditioned responses.
2. **Context management:** what source material and prior C contributions remain available at each step, and by what mechanism.
3. **Structural preservation:** what must survive beyond the active context for the investigation to remain reconstructable.
4. **Context-independent continuation:** whether a fresh observer/session can recover sufficient state from the preserved structure without replaying the entire original session.

Do not equate a larger context window with a solution to persistence. A process that only remains coherent while its original context is still active has not demonstrated continuity across sessions.

## 6. External substrate as an experimental question

A suitably tailored persistent substrate—possibly an Obsidian environment, an LLM Wiki, or another system—is a candidate means of preserving and reactivating the structure. No platform, architecture, schema or product is selected by this addendum.

The substrate must not be treated as a passive store of summaries. The question is whether it can preserve independently addressable and navigable relationships sufficient for a new observer to recover the investigative state and continue the work.

Candidate preservation content includes, without prescribing a fixed schema:

- source records and source-chunk identity/provenance;
- each sequential C response and the context/step to which it belongs;
- relationships established between source units and C contributions;
- changes, qualifications and reversals in the C-response sequence;
- TLR-relevant developmental lineage and pressures;
- RSR-relevant distinctions, relationships, dependencies and conditions needed for reconstruction;
- source-supported reconstruction, AI-inferred supplementation and unresolved insufficiency as distinct states;
- current task, investigative position, outstanding questions and next operations.

TLR and RSR remain distinct preservation concerns. A record of how a structure emerged does not by itself establish that a future observer can reconstruct it; a representation that can be reconstructed does not necessarily preserve the lineage through which it emerged. Assess both rather than treating either as a proxy for the other.

Obsidian, LLM Wiki and other candidates are affordance examples only. Their existing metaphors, data models and workflows must not determine the preservation requirements in advance.

## 7. Candidate conclusion-first / conclusion-again probe

A candidate traversal strategy is to:

1. read the paper's conclusion before traversing the rest of the paper and record C0's initial interpretation;
2. process the paper through the sequential cumulative C operation, producing C1...Cn as successive chunks are introduced;
3. revisit the same conclusion from the new accumulated observer position and record Cn+1;
4. compare C0 with Cn+1.

The comparison may reveal stabilisation, elaboration, qualification, reorientation, contradiction or newly recognised relationships. It is not assumed that the later interpretation is necessarily better: accumulated C responses can introduce anchoring or recursive self-confirmation. Revisit the unchanged source passage and preserve the provenance of both interpretations.

This is a candidate strategy to investigate, not a mandatory CTSC rule. Compare it with other traversal orders where useful, while recording which variables are held constant. Do not claim that conclusion-first reading is generally superior from a single run.

## 8. Revised experimental questions

### A. Sequential structure construction
- Does C actually process chunks successively, with prior C responses and accumulated context carried into later steps?
- What new structure is established by the C-response sequence that is not simply the source chunks themselves?
- Which distinctions or relationships emerge early, and how are they qualified, revised or overturned later?
- Can each structural contribution be traced to the source material and the observer step that established it?

### B. Context-window consumption
- What is available to C at each step?
- Which source chunks and C responses are retained verbatim, compressed, selectively retrieved or omitted?
- At what point does context pressure change the operation?
- What information is lost or transformed through context management, and what consequences does that have for later interpretation?

### C. Reconstructive preservation
- What is the minimum useful external representation that preserves the relationships needed for the declared continuation task?
- Does it preserve source identity, C-response lineage, provenance, uncertainty and unresolved insufficiency?
- Are TLR and RSR both supported, and are their adequacy judgements independent?

### D. Fresh-session continuation
- Can a genuinely fresh observer/session reconstruct the current investigative position from the externalised structure?
- Can it continue the declared task without access to the original full context?
- What does it misunderstand, fail to recover, or reconstruct differently?
- Which insufficiencies are due to the source, C's construction, the preservation representation, or the fresh observer's interpretation?

### E. Traversal-order probe
- Does conclusion-first / conclusion-again produce a detectable change in observer position?
- What kind of change occurs, and is it supported by the intervening source traversal?
- Does the method expose order effects or merely reinforce the first interpretation?

## 9. Epistemic and methodological guardrails

- Do not conflate flattened source chunks with the structure established by C responses.
- Do not describe C solely as an auditor, validator or external observer of an independently produced structure.
- Do not model C as a batch reader of all chunks unless a separately labelled comparison experiment tests that alternative.
- Do not assume the complete original source remains in context at every step; record actual carry-forward and context-management choices.
- Do not treat the recurrence as a claim about hidden neural mechanisms.
- Do not attribute C-established relationships to the paper's authors unless the source supports that attribution.
- Keep source-supported, reconstructed, inferred and unresolved content distinguishable.
- Do not treat later C responses as inherently more accurate than earlier ones.
- Do not let a structure's internally generated coherence become its sole external validation.
- Do not select a substrate or impose a universal schema before its required affordances have been examined.
- Preserve the complete sequential record, not merely the final C output or a polished summary.
- Do not revise CTSC, STM or OE based on a single application without recording the evidence and scope of the proposed change.

## 10. Next experiment

Use the accompanying [clean-session prompt](CLEAN-SESSION-PROMPT.md) in a genuinely new session. It operationalises the sequential C process against the same paper terrain, includes the conclusion-first / conclusion-again probe as an explicit candidate, and asks the session to expose context consumption and produce a preservation candidate suitable for a later fresh-session continuation test.

The clean session must not be given prior paper reconstructions or the expected result. The experiment should preserve its exact prompt, source/skill revisions, each chunk as introduced, each C response, the context state/carry-forward strategy, the conclusion revisit, and the final preservation proposal. The substrate and fresh-session recovery test should be evaluated as separate stages; a proposed representation is not evidence that it works.

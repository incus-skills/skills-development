# Session Thread Mining

## What this investigation is about

Session Thread Mining investigates how an AI conversation session can be inspected and represented so that its **load-bearing structure, relationships, lineage, and developing interpretive trajectory remain available for reconstruction and further interpretation**.

A session is not merely a sequence of messages to summarise. Depending on the source representation, it may contain branches, corrections, alternative continuations, changing observer positions, and relationships whose significance is not apparent from a flattened transcript. A useful analysis must preserve enough of that structure for another observer to recover, challenge, or extend the interpretation.

The present investigation is grounded in conversation sessions. It does not assume that the same chunking strategy, source model, or distinctions will transfer unchanged to other terrains such as scientific papers, research records, or technical documents. Those applications require their own observation of what the terrain makes visible and what it requires.

## The expanded purpose

The work has two connected but distinct concerns:

1. **Reconstruct the source as far as its evidence permits.** Preserve source identity, structure, provenance, interactional relationships, and the distinctions needed to recover how a represented argument, decision, specification, or outcome developed.
2. **Make the reconstructed representation usable for further AI interpretation.** Import the results of structural analysis into AI interpretive space so that insufficiencies in the source can be identified and candidate ways of addressing them can be inferred.

The second concern means the work is not solely analytical or descriptive. Reconstruction can provide the basis for reasoning beyond what the source explicitly contains. The interpretive opportunity is valuable precisely because the source may be incomplete, flattened, ambiguous, or insufficient for the question being asked.

That generative use must not erase the boundary between recovery and inference. An inferred solution is not thereby evidence that the solution was present in the original source, formed part of its historical development, or was intended by its author.

## Source, reconstructed structure, and interpretation

Keep three things distinguishable:

- **The source:** the material and relationships actually preserved by the supplied session representation.
- **The reconstructed structure:** an evidence-bearing account of distinctions, relationships, dependencies, changes, provenance, and uncertainties made visible through observation of the source.
- **The AI interpretation:** reasoning performed over a selected representation of that reconstructed structure, including interpretations and candidate responses to gaps that the source itself does not resolve.

A linear export must not be treated as a complete conversation tree. Conversely, a source that lacks a relationship does not prove that the relationship never existed. A gap in the available record is evidence of a limit on reconstruction, not proof of a gap in the historical interaction.

The target is not an imagined reconstruction of private mental states. Conversation records may support reconstruction of the development of a represented argument, investigation, or communicative outcome; they do not automatically establish what a participant privately thought or intended.

## Observer positions and the A–B–C relationship

The current method retains two independent analytical observer positions:

- **Reconstructive observer:** examines the session as evidence of how distinctions, relationships, corrections, decisions, and outcomes became visible and developed.
- **Intentional observer:** examines how an eventual formulation or outcome may express an intention being progressively communicated to the AI, using corrections and reformulations as evidence while avoiding unsupported claims about historical intent.

These positions have different starting assumptions and questions. Neither is reducible to the other, and neither is equivalent to a traversal direction. Their findings remain separately identifiable until an explicit reconciliation.

Within an interaction, the method also preserves an **A–B–C relationship**:

- **A:** the source contribution or perturbation.
- **B:** the associated external AI response.
- **C:** an independent observer's interpretation of the relationship between A and B.

C is not a paraphrase of B, nor an attempt to reproduce the external AI's hidden reasoning. It is an interpretive position grounded in the source relationship. The reconstructive and intentional observers may therefore produce different C interpretations of the same A and B.

### C as an import into AI interpretive space

C has a further role beyond recording an analytical finding. It provides an opportunity to make a selected representation of reconstructed source structure available in AI interpretive space.

The imported representation may enable AI interpretation to:

- identify where the source does and does not support a requested reconstruction;
- expose missing distinctions, relationships, dependencies, or conditions;
- infer candidate explanations or solutions for identified insufficiencies;
- distinguish source-supported findings from interpretive supplementation;
- identify which proposals require external evidence, further source material, or validation.

This makes C potentially generative. It can move from identifying an insufficiency to exploring how that insufficiency might be addressed. But it must preserve the provenance boundary: a candidate solution remains an inference unless and until independently supported.

Import is not chunking. It consumes a selected representation and makes it available in another context; it must not silently rediscover, replace, or obscure the structural work that produced that representation.

## Structural chunking: shared capability and terrain application

The repository now separates the reusable capability from the conversation-specific application:

- [Cross-Terrain Structural Chunking](../cross-terrain-structural-chunking/SKILL.md) investigates how to identify load-bearing structure and construct task-sufficient representations across terrains without prescribing a universal chunk schema or accumulating specialist recipes.
- [Session Thread Mining structural chunking application](CHUNKING-APPLICATION.md) applies that capability to conversation sources, including message identities, reply and branch relationships, corrections, A–B interactions, observer positions, and C import.

The distinction is substantive. A **source unit** (such as a message) is not automatically an **analytical chunk**. A chunk need not be a contiguous range of turns. An evolving distinction may be supported by an initial formulation, a later correction, a non-adjacent example, and a subsequent qualification. If those relationships carry the matter under investigation, the representation must preserve them together or retain explicit links among them.

The shared capability separates source units, reconstructed structure, and analytical chunks. It assesses chunk adequacy against a stated investigative purpose. It does not equate smaller chunks with better reduction, or larger chunks with safer preservation. The target is task-sufficient structure: enough to reconstruct and challenge the matter, without importing unrelated material merely because it is adjacent.

Terrain-specific extraction rules, export adapters, schemas, and local strategies remain in the relevant terrain skill or investigation. The shared skill should not become an expanding catalogue of specialist chunking strategies. Cross-terrain reuse means re-observing what is load-bearing in each terrain, not transferring conversation-derived distinctions unchanged.

## Preservation concerns: AOR, TLR, RSR, and RSS

The investigation also considers what the source and its surrounding preservation ecology can support in relation to four distinct preservation records. These are **not four sequential processing stages or interchangeable analytical operators**. They have different preservation targets:

| Record | Preservation target | Central concern |
|---|---|---|
| **AOR — After-Observation Record** | Emergence pathways | What became visible, and how? |
| **TLR — Trace Lineage Record** | Lineage conditions | Which antecedents, pressures, tensions, mutations, and reorientations contributed to emergence or stabilisation? |
| **RSR — Reconstructive Sufficiency Record** | Reconstructability | Which distinctions, relationships, gradients, positions, dependencies, and conditions must remain available for a future observer to reconstruct the topology? |
| **RSS — Recursive Specification Stabilization** | Reconstruction ecology | What conditions allow observation, specification, preservation, and reconstruction to remain possible through continuing refinement? |

Applying these preservation concerns to a target source can reveal what is recoverable, what is only partially supported, and what is unavailable. In particular:

- lineage may be recoverable while the available record is not sufficient for future reconstruction;
- reconstructive sufficiency may be achieved without preserving the lineage by which the result emerged;
- both may be supported, or neither may be supported;
- an apparent source gap may be addressable through other material in the wider source ecology.

The distinction between **lineage preservation** and **reconstructive sufficiency** is foundational. Recoverable provenance is not automatically sufficient for reconstruction; a reconstructable result does not automatically preserve its emergence history. RSS adds the concern for the conditions that allow future observation and specification to continue.

The source itself must also be distinguished from its surrounding ecology. A session export may be insufficient on its own while related branches, attachments, earlier records, or other independently identifiable sources provide the missing evidence. Conversely, an inferred solution developed in AI interpretive space does not become part of that source ecology merely because it is useful.

For the definitions and preservation framing, see the [MFHIS glossary](https://github.com/incus-skills/MFHIS/blob/master/3-layer-handoff/GLOSSARY.md).

## What counts as a useful result

The result is not required to be a complete reconstruction. An explicit finding that the source cannot support a particular reconstruction may be equally or more important.

A useful outcome distinguishes:

1. **Source-supported reconstruction** — what the source and its available provenance establish.
2. **AI-inferred supplementation** — what can be proposed or reasoned from the imported representation but is not established by the source.
3. **Unresolved insufficiency** — what remains indeterminate or requires further evidence, source material, or investigation.

This prevents a generative interpretation from silently becoming a historical account. It also makes insufficiency actionable: the analysis can state what is missing, why it matters, what candidate resolution might address it, and what evidence would be needed to validate that resolution.

## Terrain transfer remains an open investigation

A distinction that is necessary in one terrain may be unnecessary, inadequate, or differently expressed in another. Cross-terrain work applies the shared investigative capability, then observes what distinctions, dependencies, and limits become visible in that terrain. It does not assume that the session-thread model is already a universal source-analysis method.

The current skill therefore remains named **Session Thread Mining**. That name identifies the terrain from which the investigation is proceeding; it does not claim that the broader concerns are exclusive to conversations or that a universal method has already been established.

## Implementation boundary

The operational procedure is in [SKILL.md](SKILL.md). Its chunking operation is now bounded by the shared capability and the conversation-specific application described above. The detailed application boundary is in [CHUNKING-APPLICATION.md](CHUNKING-APPLICATION.md).

The current repository position and next work are recorded in [CONTINUATION.md](CONTINUATION.md). Resume from that trace rather than assuming that a parser, import mechanism, or chunking implementation has been validated.

The parser or adapter for a particular export format remains open until an actual export is inspected. A parser can expose source structure; it cannot by itself establish the meaning of that structure, guarantee reconstructive sufficiency, or validate AI interpretation.

The governing diagram requirements are maintained separately in the repository's [canonical diagram policy](../diagram-policy/POLICY.md).

## Core position

> Preserve enough of the source and its relationships to make reconstruction possible; make the limits of that reconstruction visible; and use the reconstructed representation to support further AI interpretation without confusing inferred supplementation with source evidence.

The objective is not merely to recover what a session says. It is to preserve and expose the conditions under which its represented development can be reconstructed, challenged, and extended.

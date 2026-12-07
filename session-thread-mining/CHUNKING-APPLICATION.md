# Session Thread Mining — Structural Chunking Application

## 1. Relationship to the shared capability

Session Thread Mining applies the shared [Cross-Terrain Structural Chunking skill](../cross-terrain-structural-chunking/SKILL.md) to conversation-session sources.

The shared skill owns the reusable concerns:

- observing source structure and relationships;
- identifying load-bearing structure relative to a stated purpose;
- constructing analytical chunks from reconstructed structure rather than assuming source-unit boundaries;
- preserving provenance, dependencies, uncertainty, and exclusions;
- assessing task-relative sufficiency;
- keeping terrain-specific strategies local rather than accumulating them in shared guidance.

This document and the Session Thread Mining procedure own the conversation-terrain application: source message identities, parent/reply and branch relationships where available, observation-point selection, traversal, reconstructive and intentional observer positions, A–B–C relationships, and C import-and-inference concerns.

The shared skill does not replace these conversation-specific concerns. Conversely, Session Thread Mining does not define the general theory or reusable procedure for structural chunking.

## 2. Three representations, not one

Keep distinct:

1. **Conversation source units:** the messages, branches, attachments, metadata, and structural links actually present in the supplied export.
2. **Reconstructed session structure:** the distinctions, corrections, dependencies, interactional relationships, development, and uncertainties that can be supported by observing those source units.
3. **Analytical chunks:** purpose-bounded selections or representations of the reconstructed structure, with stable references to the source units and relationships that support them.

A message is not automatically a chunk. A chunk need not be one message, a contiguous message range, or a self-contained transcript excerpt. A distinction or relationship may become visible through several non-adjacent contributions, a correction, a later qualification, and an example. If those elements jointly carry the meaning needed for the investigative question, the representation must preserve their relationship rather than treating them as unrelated turn-level units.

Source-unit boundaries remain intact as provenance references even when analytical chunk boundaries cross them.

## 3. Conversation-specific structural observations

When inspecting a session, observe the structures actually exposed by its representation. These may include:

- message identity, speaker/role, ordering, and timestamps;
- parent, reply, branch, and alternative-continuation relationships;
- A–B interactional relationships, including cases where one contribution relates to several responses or vice versa;
- corrections, qualifications, reversals, refinements, and unresolved disagreements;
- references to earlier or later messages;
- changes in the status of a distinction or proposal;
- observer-position and traversal dependencies;
- relationships between a stabilised formulation and the material that supports or qualifies it.

This list is a conversation-terrain observation aid, not a universal chunk schema. Do not assume all exports preserve these structures, and do not infer missing links from textual adjacency alone.

## 4. Constructing a session representation

For a stated investigative question:

1. Inspect and index the source units and the relationships the export actually preserves.
2. Reconstruct the relevant development and interactional relationships with source references.
3. Identify which elements and relationships are load-bearing for the question. A turn is included because of what it contributes to that structure, not merely because it is the next turn.
4. Construct analytical chunks that preserve those relationships, including non-contiguous relationships where necessary.
5. Record cross-chunk dependencies instead of duplicating large context ranges or pretending each chunk is independent.
6. Retain the observer position, observation point, traversal path, coverage, and uncertainty that condition the selection.
7. Assess whether another observer can reconstruct and challenge the representation for the stated purpose.

Do not split an evolving distinction into independent turn-level chunks if doing so loses the relationship between its initial formulation, correction, subsequent example, and qualification. Equally, do not include every intervening message merely to preserve chronology when those messages do not carry a relevant relationship. Preserve chronology and source identity as metadata or references where available; do not confuse them with the analytical grouping.

## 5. Interaction with observer positions and C

Analytical chunk identity is independent of observer position. The reconstructive and intentional observers may inspect the same source-supported structure and produce different findings. Do not create separate source chunks merely because the observer's interpretation differs.

The representation made available to C should be selected for the interpretive question. It may include relevant chunks, source references, cross-chunk relationships, independent observer findings, A–B–C records, insufficiencies, and prior candidate supplementations. The import process consumes the selected representation; it does not perform chunk construction again.

A task-sufficient import is not necessarily a complete representation of the session. Record the purpose, included and excluded material, unresolved dependencies, and known limitations.

## 6. Keep specialist strategies local

Conversation-export parsing, message graph reconstruction, and any session-specific serialization or extraction rules belong in Session Thread Mining or its adapters. They should not be added to the shared Cross-Terrain Structural Chunking skill unless the underlying observation is genuinely reusable across terrains.

Likewise, the shared skill should not become a catalogue of recipes for conversation exports, scientific papers, research records, and other source types. Each terrain must be observed in its own terms. The reusable capability is the investigation of load-bearing structure and the construction and assessment of task-sufficient representations.

## 7. Current status

The operational Session Thread Mining skill has been harmonised with this application boundary (version 1.1.0). This remains a procedural specification, not evidence that an export parser or chunking implementation has been validated. The next empirical work must test the distinctions against an actual session export, including cases where the relevant structure spans non-adjacent turns. It should record where the shared capability is sufficient, where conversation-specific handling is required, and where either remains inadequate or uncertain.

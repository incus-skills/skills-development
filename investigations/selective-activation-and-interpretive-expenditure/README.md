# Selective Activation and Interpretive Expenditure

**Status:** Initial investigation record; conceptual position and candidate strategies, not an evaluated design or architecture.

## Investigative question

How can an evolving investigative ecology preserve more information and relational structure than any individual interpretive session needs to activate, while keeping the token and context expenditure of continuing investigation proportionate to the work being done?

This is distinct from the investigation of structural chunking. Chunking concerns how load-bearing structure is identified and represented. This investigation concerns the relationship between what is maintained, what is activated for a particular interaction, and the additional interpretive work required to use it.

It does not assume a particular retrieval architecture, context-window strategy, substrate, agent topology, or token-optimisation mechanism.

## The expenditure being considered

The relevant cost is not simply the token count of a stored record or the maximum size of an active context. It includes the cumulative expenditure involved in continuing equivalent investigative work:

\[
T_{total} =
T_{\text{initial context}} +
T_{\text{retrieval}} +
T_{\text{reconstruction}} +
T_{\text{correction}} +
T_{\text{continuation}}
\]

These terms are provisional analytical distinctions, not a prescribed measurement schema:

- **Initial context:** material and orientation needed to begin or resume the work.
- **Retrieval:** the cost of finding, selecting, and introducing maintained material.
- **Reconstruction:** interpretive work needed to recover relationships, dependencies, tensions, and implications from what was activated.
- **Correction:** work spent identifying and repairing loss, misattribution, premature closure, or interpretive collapse.
- **Continuation:** work required to carry the investigation forward while retaining unresolved matters and relevant provenance.

The distinction between maintained, activated, and reconstructed working context is important:

1. **Maintained information** is the accumulated source material, records, relationships, and unresolved matters. Its size need not determine the size of an active context.
2. **Activated information** is the subset made available to a particular interpretive interaction.
3. **Reconstructed working context** is what the model must additionally recover or generate while interpreting and relating the activated material.

A compact retrieval can still incur substantial reconstruction expenditure. Conversely, a comparatively rich maintained record need not be loaded in full for every interaction.

The objective is not minimum record size. It is proportionate total expenditure for equivalent investigative work, without sacrificing the structure needed for reconstructability.

## Why expenditure may rise

The current approach carries an upfront cost in making observer position, purpose, provenance, source/reconstruction/inference distinctions, unresolved matters, and recursive re-entry constraints available.

There is also a potential recursive overhead:

1. Investigation produces distinctions and relationships.
2. Their preservation introduces records and representations.
3. Those representations become available as objects of further investigation.
4. Further investigation produces additional distinctions and qualifications.
5. The maintained ecology grows, and may invite further activation and interpretation.

External challenge and anchoring, internal adequacy, and continuation sufficiency constrain recursive re-entry; they do not themselves impose a token budget or prevent unnecessary accumulation.

Preservation of reconstructability must therefore remain distinct from continuous activation of everything preserved. Nor does preserving an unresolved matter require reproducing its entire surrounding discussion: a sufficiently informative account of its tension, dependencies, provenance, and unresolved status may permit later reactivation.

## Candidate mitigation strategies

The following are candidate strategies raised for investigation. They are not selected architectures, validated solutions, or requirements.

### 1. Yield recovered structure to a persistent substrate

Recovered structure could be externalised to a substrate that can maintain linked records and relationships beyond the active context. Obsidian, LLMWiki, and Hermes have been raised as examples to examine, not as a preferred or selected platform.

The potential benefit is separation between persistent maintenance and session activation: an interpretive session could retrieve the relevant parts of a larger maintained ecology rather than carry the whole ecology in its context.

Questions and risks include:

- What structure can the substrate preserve, expose, revise, and relate without forcing the ecology into its native data model?
- Can provenance, uncertainty, competing interpretations, and unresolved tensions remain inspectable?
- How are changes attributed and challenged?
- What retrieval and translation overhead is introduced?
- Does externalisation genuinely reduce reconstruction work, or merely move it into queries, navigation, and reassembly?
- Can the maintained representation remain portable and reconstructable if the substrate changes?

The substrate is a possible support for maintaining and exposing structure; it must not be mistaken for the ecology itself.

### 2. Separate source interaction and structural collation across agents

A second candidate is a two-role arrangement with separate contexts:

- A **chunking agent** interacts with the flattened source document, identifies and reports source-grounded structure, and produces bounded contributions for collation.
- A **collating agent** maintains the evolving reconstructed structure, relationships, provenance, unresolved matters, and continuity across those contributions.

The chunking agent could be replaced or restarted as its context is consumed, while the collating role retains the accumulated structure in a separate context. This makes context renewal possible without requiring the source-facing agent to carry the whole developing reconstruction.

This is a division of investigative roles, not a claim that two agents are inherently necessary. It also does not change the distinction between chunking and importing: the source-facing role observes and proposes structural contributions; collation maintains and challenges the evolving reconstruction.

Questions and risks include:

- What must pass between the agents for a contribution to remain interpretable and attributable?
- How are source references, uncertainty, negative findings, and unresolved relationships retained across handoffs?
- How does the collating role detect omissions, distortion, duplication, or premature synthesis?
- Does the collating context itself become the new unbounded accumulation point?
- Can the collating role selectively yield maintained structure to an external substrate?
- What is the cost of handoff, reconciliation, and repeated orientation compared with a single-agent process?
- How can a replacement chunking agent resume without inheriting unnecessary context or silently changing the working interpretation?

Agent separation may bound the context consumed in source interaction, but does not by itself bound total expenditure or guarantee continuity.

### 3. Combine external maintenance and replaceable source-facing contexts

The two strategies may be complementary rather than alternatives. A collating role could maintain a working reconstruction and periodically yield stable or provisional structure to an external substrate. A renewed chunking agent could then work from the source with a bounded context, while the collating role retrieves only the maintained material needed to assess new contributions.

This combination is only a candidate to examine. It may add synchronization and consistency costs, and should not be assumed superior before comparison.

## Evaluation orientation

Any comparison should hold the investigative task and required outcome sufficiently constant to avoid rewarding a smaller representation that has lost load-bearing structure.

Potential observations include:

- cumulative input and output tokens across the work, not just peak context occupancy;
- tokens and turns needed to resume accurately;
- repeated reconstruction of already established distinctions;
- correction effort caused by lost provenance, collapsed distinctions, or handoff distortion;
- expenditure required to retain unresolved matters without prematurely resolving them;
- handoff, retrieval, collation, and synchronization costs;
- which maintained records are actually reactivated, and for what purpose;
- whether the resulting reconstruction remains externally challengeable and sufficient for the stated continuation.

No comparative measurements have yet been made. No net token saving, preferred agent arrangement, or substrate advantage is established.

## Relationship to other investigations

- [Investigative Ecology and Situated Projections](../investigative-ecology/README.md) examines how an evolving ecology can be maintained while multiple situated projections are produced and accumulated. Selective activation concerns how much of that maintained ecology is brought into a particular interaction.
- [Substrate Affordances](../substrate-affordances/README.md) examines systems that might support maintenance, retrieval, and representation. The examples named here are candidates for that investigation, not architectural decisions.
- [Session Thread Mining](../../session-thread-mining/README.md) provides a current terrain in which context expenditure can be observed. This investigation is not limited to conversation sources.
- [Cross-Terrain Structural Chunking](../../cross-terrain-structural-chunking/SKILL.md) concerns structural selection and task-sufficient representation. This investigation is independent of any particular chunking strategy.

## Open questions

- What is the minimum information needed to reactivate an unresolved relationship without recreating its full history?
- Which information should remain maintained externally, and which is useful only when activated for a particular purpose?
- What forms of handoff preserve enough provenance and uncertainty for another agent or session to continue?
- How can a collating role avoid becoming a new unbounded context?
- When does yielding structure to a substrate reduce interpretive expenditure, and when does it merely relocate it?
- How should cumulative expenditure be compared when approaches differ in the amount of reconstruction and correction they require?
- What evidence would show that an arrangement preserves reconstructability while reducing unnecessary activation?

These remain investigative questions. No universal retrieval procedure, agent protocol, substrate, or token budget is prescribed.

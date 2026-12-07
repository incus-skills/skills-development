# Investigative Ecology and Situated Projections

**Status:** Active conceptual and methodological investigation; not an implementation specification.

## Investigative question

How can an evolving investigative ecology be maintained while allowing multiple situated projections to be produced, revised, and accumulated without collapsing the ecology into any one of them?

This is an orientation for investigation, not yet an architectural requirement or a commitment to a particular data model, graph, repository, or software substrate.

## Working distinctions

### Investigative ecology

The **investigative ecology** is the evolving field being maintained: distinctions, relationships, tensions, dependencies, evidence, uncertainties, methodological conditions, and possible reorientations that become available through continuing investigation.

It is not equivalent to a particular database, graph, collection of notes, diagram, agent memory, or snapshot. Any such representation may preserve or expose aspects of the ecology, but must remain open to challenge and revision.

### Producing situated projections

A **projection** is a situated representation produced from some part of the ecology, from a particular observer position, for a particular purpose and at a particular time.

The production of a projection is an interpretive activity: it selects, emphasises, connects, qualifies, or omits features in relation to its observer position and purpose. Different projections need not have identical scope or form, and no projection should be treated as the ecology itself.

The activity that produces a projection need not itself be externalised, fixed, or prescribed merely because the ecology and its relationships are externally represented. The projection is an inspectable result; the process of producing it remains open to the observer and the circumstances of investigation.

Possible projection forms are open: explanatory records, relational diagrams, linked notes, structured data, or other representations may be useful in different circumstances. No form is currently mandatory.

### Aggregate reconstructive sufficiency

The projections are intended to provide **Reconstructive Sufficiency (RSR) in aggregate**.

This is a property of the accumulated representational body in relation to what a future observer needs to reconstruct and continue the investigation. It does not require every individual projection to be independently sufficient. A projection may add a missing relationship, preserve a particular observer position, qualify an earlier account, or expose an insufficiency in the accumulated record.

Accumulation is not simply the addition of documents. Relationships between projections, their provenance, the conditions under which they were produced, and subsequent revisions may all matter to aggregate sufficiency.

RSR must not be conflated with lineage preservation or with the ecology that enables continuing observation and reconstruction. The existing distinctions between AOR, TLR, RSR, and RSS remain relevant; this investigation does not turn them into sequential processing stages.

## Relationship between maintenance and projection

Maintenance of the ecology and production of projections are distinguishable concerns. They may inform one another recursively:

- an investigation may revise the maintained ecology;
- a projection may expose a relationship or omission not previously visible;
- comparing projections may reveal differences in observer position, purpose, or available evidence;
- a future observer may challenge a projection and revise the ecology or produce a further projection;
- accumulated projections may become more or less sufficient as the investigation changes.

This distinction does not require the projection-producing activity to become a separately maintained or prescribed system component.

These are possible relationships, not a fixed workflow. The investigation should observe how they operate rather than prescribe an order.

## Dual-audience representations

A representation may be designed to remain intelligible to human observers while also carrying semantic structure that an AI system can use productively. This does not mean maintaining separate human and machine versions by default.

The repository's [diagram policy](../../diagram-policy/POLICY.md) provides a local precedent: labels can carry semantic content for both audiences, while independent references and validation remain necessary. That precedent is informative, not a universal representation rule.

The important question is whether a representation preserves useful meaning, relationships, provenance, and uncertainty for its intended uses—and what it makes difficult to see.

## Open questions

- Which aspects of the ecology need persistent representation, and which remain situated interpretive activity?
- What does maintenance of the ecology involve, and how can changes remain attributable and challengeable?
- How are projections related when they differ in observer position, purpose, scope, or time?
- What makes the accumulated projections sufficient for a future observer to reconstruct and continue the investigation?
- How should an insufficiency in the accumulated record be represented without forcing it into a fixed gap taxonomy?
- What forms make relationships inspectable and useful to both human and AI observers without assuming that either audience will interpret them faithfully?
- What capacities would make future extension, reinterpretation, migration, or structural reorientation easier without prematurely fixing an architecture?

These questions remain open. They are not a checklist of required components or an implicit schema.

## Relation to substrate investigation

The investigation of possible substrates is maintained separately in [Substrate Affordances](../substrate-affordances/README.md). Substrate findings may inform or perturb this decomposition, but the current investigation does not assume Obsidian, LLMWiki, Hermes, or any other system as its target architecture.

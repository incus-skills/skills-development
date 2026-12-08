# Skills Development

A reusable framework for developing, extending, reviewing, and validating agent skills without losing the requirements, distinctions, evidence, and observer position that made them coherent.

This repository is independent of any one skills tree. In particular, it does not own or replace the Incus Swagger API skills tree in [incus-skills/incus-skills](https://github.com/incus-skills/incus-skills). That project may consume this framework; it remains a separate project with its own purpose and authority.

## What belongs here

- **Collection-level development model** — the distinct movements through which skills are formed, derived, and composed.
- **Project skill** — self-contained operational entry point for work in this repository, provisional and evidence-revisable.
- **Development framework** — criteria and method for creating and extending skills.
- **Canonical diagram policy** — normative rules for Mermaid diagrams.
- **Portable diagram-policy skill** — an operational procedure that applies the diagram policy.
- **Cross-terrain structural chunking skill** — a reusable capability for observing load-bearing structure and constructing task-sufficient representations without assuming a universal chunking schema or accumulating terrain-specific recipes.
- **Portable session-thread-mining skill** — a conversation-terrain investigation and procedure for preserving source structure, observer relationships, provenance, and reconstructability, applying the shared structural-chunking capability.
- **Investigative ecology, substrate-affordance, and selective-activation investigations** — distinct but related inquiries into maintaining an evolving investigative ecology, examining possible substrates, and understanding context activation and interpretive expenditure.
- **Domain-scoped policies** — reusable normative requirements with an explicit subject, applicability boundary, provenance, adoption conditions, and validation expectations.
- **Portable content-emission skill** — an operational procedure for applying the heredoc and content-emission policy.
- **Contribution and validation practice** — how changes are assessed and how uncertainty is recorded.

## Documents

| Path | Authority and purpose |
|---|---|
| [SKILL.md](SKILL.md) | Self-contained project skill for developing, reviewing, and validating skills; its structure may be revised when evidence justifies it |
| [DEVELOPMENT_MODEL.md](DEVELOPMENT_MODEL.md) | Provisional model of context-derived formation, specification-derived development, and third-party capability composition |
| [SKILL_DEVELOPMENT.md](SKILL_DEVELOPMENT.md) | Canonical development framework and preserved observer position |
| [diagram-policy/POLICY.md](diagram-policy/POLICY.md) | Normative Mermaid diagram requirements |
| [diagram-policy/SKILL.md](diagram-policy/SKILL.md) | Portable operational skill implementing the diagram policy |
| [cross-terrain-structural-chunking/SKILL.md](cross-terrain-structural-chunking/SKILL.md) | Shared capability for structural observation, purpose-relative chunk construction, provenance, and adequacy assessment across terrains |
| [cross-terrain-structural-chunking/TEST-LANDSCAPE.md](cross-terrain-structural-chunking/TEST-LANDSCAPE.md) | Candidate source representations and contrasting terrains for investigating structural chunking; records test scope and limits without prescribing format-specific recipes |
| [session-thread-mining/README.md](session-thread-mining/README.md) | Conceptual overview of the conversation-terrain investigation, observer model, C interpretive role, preservation concerns, and relationship to shared chunking |
| [session-thread-mining/SKILL.md](session-thread-mining/SKILL.md) | Portable procedure for conversation source inspection, observation-point selection, traversal, independent observer analysis, A–B–C interpretation, reconciliation, and validation |
| [session-thread-mining/CHUNKING-APPLICATION.md](session-thread-mining/CHUNKING-APPLICATION.md) | Conversation-specific application of the shared chunking capability; separates messages as source units from purpose-bounded analytical chunks |
| [session-thread-mining/CONTINUATION.md](session-thread-mining/CONTINUATION.md) | Dated continuation trace recording the conceptual position, repository history, next investigation, and unresolved questions |
| [investigations/README.md](investigations/README.md) | Separates the current investigative-ecology inquiry from the independent examination of possible substrates |\n| [PAPER-APPLICATION-EXPERIMENT.md](investigations/stm-ctsc-oe-informed-audit/PAPER-APPLICATION-EXPERIMENT.md) | Design for the clean-session CTSC application to a flattened research paper |\n| [PAPER-APPLICATION-RESULT.md](investigations/stm-ctsc-oe-informed-audit/PAPER-APPLICATION-RESULT.md) | Recorded result, reconstructed chunks, tensions, sufficiency judgement, limitations and next evidence |\n| [CONTINUATION.md](investigations/stm-ctsc-oe-informed-audit/CONTINUATION.md) | Handoff for the independent reconstruction challenge and continuation of the STM/CTSC audit |
| [investigations/investigative-ecology/README.md](investigations/investigative-ecology/README.md) | Working distinctions between the maintained ecology, situated interpretive activity, projections, and aggregate reconstructive sufficiency |
| [investigations/substrate-affordances/README.md](investigations/substrate-affordances/README.md) | Exploratory examination of substrate affordances without committing to a product metaphor, stack, or architecture |\n| [investigations/selective-activation-and-interpretive-expenditure/README.md](investigations/selective-activation-and-interpretive-expenditure/README.md) | Investigates maintained information, selective context activation, reconstruction work, and cumulative interpretive expenditure |
| [heredoc/POLICY.md](heredoc/POLICY.md) | Proposed general-purpose heredoc and content-emission requirements for adopting scripts and projects |
| [heredoc/SKILL.md](heredoc/SKILL.md) | Portable skill for filesystem emission, terminal reporting, and standalone `emit_*` scripts |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Contributor workflow and review expectations |

Policies define requirements within their declared authority and scope; skills and procedures operationalize them. A domain-scoped policy does not silently govern projects that have not adopted it. If an applicable policy and procedure conflict, surface the conflict rather than silently resolving it.

## Development path

~~~mermaid
flowchart TD
    A["Observe the task and its context"] --> B["Distinguish requirements, evidence, assumptions, and unknowns"]
    B --> C["Establish intended behaviour and authoritative references"]
    C --> D["Design the smallest coherent change"]
    D --> E["Validate structure and semantics against explicit criteria"]
    E --> F{"Evidence sufficient?"}
    F -->|Yes| G["Record result, limitations, and provenance"]
    F -->|No| H["Record uncertainty or gather missing evidence"]
    H --> C
~~~

This is an orientation diagram, not a substitute for the detailed procedure in [SKILL_DEVELOPMENT.md](SKILL_DEVELOPMENT.md).

## Current status

The repository's initial framework and policy documents are being established. The heredoc and content-emission policy is proposed and is normative only for projects that explicitly adopt it. A skill being present or discoverable does **not** mean it has been validated. Validation status must be reported from executed checks and recorded evidence, not inferred from registration.

## Core principle

Preserve reconstructability, not merely the final artifact. A future contributor should be able to recover what problem was being addressed, which distinctions mattered, what evidence supported the design, what remains uncertain, and how to validate the next change.

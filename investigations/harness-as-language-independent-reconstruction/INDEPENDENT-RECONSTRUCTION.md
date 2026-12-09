# CTSC Independent Reconstruction — Harness as a Language

**Record type:** Independent external application; TLR / RSR sufficiency challenge  
**Investigation date:** 2026-12-09  
**Paper:** Zhening Li et al., *Harness as a Language: A Minimalist Agent Framework With Maximal Expressivity*  
**Source:** https://arxiv.org/html/2609.26891v3  
**Source version:** arXiv v3, 2026-11-26  
**Repository:** `incus-skills/skills-development`  
**Branch:** `investigation/stm-ctsc-oe-informed-audit`

## 1. Investigation identity and verified instruments

### 1.1 CTSC

Retrieved `cross-terrain-structural-chunking/SKILL.md` from the named branch and verified the content blob SHA against the supplied identity.

| Property | Verified value |
|---|---|
| Version | `0.1.0` |
| Blob SHA | `abc6de31408394f2ee33ac467dc04c2131a567ac` |
| File size | 19,762 bytes |
| Repository path | `cross-terrain-structural-chunking/SKILL.md` |

The instrument distinguishes source units, reconstructed structure, and analytical chunks; treats chunk boundaries as purpose-relative; requires provenance and uncertainty; and makes its own categories recursively challengeable. No CTSC or OE files were modified during this investigation.

### 1.2 OE

The repository's `oe-skills` submodule is pinned to OE commit `f1c00d77071874b4fc8e076dc43a5ac793676c6d` (merge commit dated 2026-11-29). The submodule pointer and commit were inspected.

Relevant OE material inspected at that pinned revision:

- `INGRESS.md` — position of the developing pattern language, instruments, terrain and observational disciplines.
- `SELF-REFERENTIAL-APPLICATION.md` — observation-only audit model and external-application framing.
- `POLICY.md` — especially the concurrent-operations, reconstructability, convergence-evidence and projection-invariance provisions.
- `skills/anchor/SKILL.md` — external reference frame and falsification conditions.
- `skills/reconstruct/SKILL.md` — independent re-derivation and perturbation.
- `skills/adequate/SKILL.md` — adequacy through test-as-perturbation.
- `skills/observe-topology/SKILL.md` — multiple observation positions.
- `skills/calibrate/SKILL.md` — separation of adequacy/convergence calibration from pattern-recurrence calibration.

The OE collection describes itself as a developing language and set of provisional instruments, not an authority to be imposed on a new terrain. Its `reconstruct` and `adequate` instruments are code/diagram-oriented. Their principles are used here as observational challenges; no claim is made that their code-level procedure was literally executed against the paper.

### 1.3 Existing TLR and RSR definitions

The repository's `session-thread-mining/README.md` defines the records as distinct preservation targets, not sequential stages:

- **TLR — Trace Lineage Record:** preserves lineage conditions: antecedents, pressures, tensions, mutations, reorientations and stabilisation conditions contributing to emergence or stabilisation.
- **RSR — Reconstructive Sufficiency Record:** preserves reconstructability: distinctions, relationships, gradients, positions, dependencies and conditions that must remain available for a future observer to reconstruct the topology.

The linked MFHIS glossary further characterises TLR as answering “what made this possible?” and RSR as preserving the conditions for a future observer to recover the topology. The glossary explicitly warns that lineage preservation does not guarantee reconstruction, and reconstructive sufficiency does not guarantee lineage preservation.

These definitions are applied independently below. The conversation-specific procedures in Session Thread Mining are not applied to this paper.

## 2. Observer position, purpose and external anchor

**Investigative purpose:** determine whether the flattened paper representation supports construction of a TLR and an RSR sufficient for a subsequent investigator to continue critical reasoning about the paper without repeating the entire source reconstruction.

**Observer position:** an external documentary investigator examining the arXiv HTML and PDF as supplied representations. The paper's own section order, categories, claims and figures are evidence, not mandatory analytical boundaries. The observer is not a participant in the paper's research process and cannot claim access to the authors' private design history.

**External anchor:** the identified v3 paper itself, including its formal definition, implementation description, evaluation protocol, numerical results, appendices and disclosed limitations. The paper's own claims are not treated as independent validation of those claims. For empirical claims, the anchor includes the paper's reported protocols and results, but external replication would require additional materials.

**Internal adequacy question:** does the reconstructed representation preserve enough claim/evidence relationships, qualifications, competing interpretations and unresolved dependencies to support a meaningful next critique?

**Continuation threshold:** a future investigator should be able to distinguish the paper's language-level proposal from the JAZ implementation, reconstruct the two empirical arguments, identify the main methodological qualifications, and locate what remains to be independently checked. This is a qualitative task threshold, not a numeric score.

## 3. Source observations and actual inspection

### 3.1 Operations performed

1. Retrieved the specified arXiv HTML v3 page and inspected its document outline, abstract, main sections, tables, appendices, prompts, and trace excerpts.
2. Retrieved the linked PDF. It is 42 pages. Its extracted text exposes the title page, Figures 1 and 2, section text, equations, tables, and appendix material. Figure 1 and Figure 2 captions and internal labels were inspected in the PDF text representation.
3. Inspected the CTSC file from the specified branch and verified its blob SHA.
4. Inspected the pinned OE submodule pointer and relevant OE instruments and policy files.
5. Located and inspected the repository's existing TLR/RSR definitions in `session-thread-mining/README.md`, and the linked MFHIS glossary.
6. Inspected the repository tree to locate those definitions. The existing experimental-result files in the same named audit directory were not opened or used as analytical inputs. Their analytical content, chunks, relationship index, inferred completions and conclusions were not retrieved or consulted.
7. No paper code repository, evaluation repository, benchmark dataset, external benchmark implementation, raw full run logs, or independent execution was inspected or run.

### 3.2 Observable document structure

The HTML document exposes:

| Source unit | Content exposed | Analytical significance |
|---|---|---|
| Front matter and abstract | Title, authors, workshop context, v3 date, summary claims | Scope and headline propositions |
| §1 Introduction | Agent-loop background, ReAct/CodeAct/RLM antecedents, problem framing, contributions | Motivation and claimed novelty |
| §2.1 Functional invoke | Arbitrary named inputs; model-generated function body | Primitive definition |
| §2.2 Invoke agent loop | Recursive sub-invokes; all inputs and REPL history as variables; automatic tail-call optimization | Operational properties and transition from functional model to loop |
| §2.3 Minimality/generalisation | Derivation from language terms as inputs/outputs; lambda-calculus motivation | Formal design rationale |
| §3 JAZ | Serialization, dynamic scoping, hooks | Concrete runtime and control mechanisms |
| §4.1 StuLife | Long-horizon recall task, setup, results and qualitative task analysis | First empirical support stream |
| §4.2 AppWorld | Continual self-improvement, setup, results and qualitative analysis | Second empirical support stream |
| §5 Related work | Agent loops, minimal harnesses, frameworks, multi-agent systems, memory, self-improvement, program synthesis | Positioning and contrasts |
| §6 Conclusion | Minimal yet expressive harness thesis | Generalisation and design recommendation |
| Appendix A | Grammar and call-by-value operational semantics for invoke | Formal reconstruction of the primitive |
| Appendix B | JAZ configuration and hook event/effect semantics | Implementation details omitted from the main argument |
| Appendix C | Evaluation protocol and benchmark-specific implementation details | Comparability, controls and confounds |
| Appendix D | Expanded per-run tables | Variance and run-level evidence |
| Appendix E | Prompt descriptions, differences, rendered system prompt | Method/prompt dependence |
| Appendix F | StuLife and AppWorld trace excerpts | Mechanistic evidence behind qualitative explanations |

The PDF extraction confirms the two central diagrams: Figure 1 depicts JAZ's invoke call, generated body, inputs/history as variables and hooks; Figure 2 depicts functional invoke and recursive invocation. Tables 1–5 expose aggregate and per-run evidence. The paper's own section structure is retained as source provenance, but the analytical structure below is not simply a copy of that sequence.

### 3.3 Flattening and representation limits

The HTML preserves substantial text, tables, equation text, headings, cross-references and appendix material. The PDF provides a second representation and confirms the central diagrams and table content. This is materially richer than a prose-only abstract or extracted main body.

However:

- The HTML/PDF are presentation representations, not the complete research ecology.
- Some figure structure is only partially represented in text extraction; this investigation did not perform a pixel-level visual audit of every figure.
- Appendix E does not reproduce every baseline framework's built-in system prompt or tool schema. It states that raw prompts are in the evaluation repository.
- Appendix F supplies selected trace excerpts, not complete run histories.
- The paper points to the JAZ and evaluation repositories, but their code was not inspected.
- The benchmark datasets and complete underlying run outputs were not independently retrieved.
- The authors' private design discussions, discarded designs, and pre-publication development history are unavailable from this source.

The flattened source therefore supports a substantial reconstruction of the paper's public argument and reported evidence, but not a complete reconstruction of the authors' historical design process or independent reproduction of the experiments.

## 4. Reconstructed structure

### 4.1 The paper's central proposition

The paper argues that a sufficiently expressive, minimal agent-loop primitive can let an LLM construct workflows that are commonly assigned to specialised harnesses. Its proposed primitive, `invoke`, treats an LLM call as a function whose body is generated at runtime. The generated body is executable in the host language and may itself call `invoke`, enabling recursive subagents.

The defining properties of an invoke agent loop are:

1. The model can write arbitrary executable code in a language that includes recursive `invoke` calls.
2. All inputs to `invoke`, including instructions and tools, and the REPL interaction history are available as variables in the code environment.

The paper's central move is not merely “use subagents” or “give the model a REPL.” It is to make the model's entire visible interaction context programmatically addressable, while allowing the model to author the next executable step and recursively invoke further agents.

### 4.2 Reconstructed argument and dependency relations

**A. Existing agent-loop capability is expressive but context access is constrained.** ReAct provides action selection; CodeAct lets the model compose actions as executable code; RLM-style systems add recursive subagents and large-context manipulation. The paper identifies a remaining distinction: in existing CodeAct-like loops, user prompts and REPL history may be shown to the model without being available as variables the model can manipulate programmatically.

**B. Functional invoke supplies the missing language primitive.** Given arbitrary named inputs, the system serializes them into a prompt, asks the LLM to produce code, parses that output, and executes it with the inputs bound as variables. Appendix A formalizes this by adding one invoke syntax form and one evaluation rule to a lambda calculus with constants.

**C. Recursion supplies the agent loop.** Because generated code can itself call `invoke`, recursive subagents are available by default. A purely functional tail-recursive construction is possible, but the paper says this is inefficient in Python and disrupts prefix-based LLM caching. JAZ therefore appends the next loop call automatically and applies tail-call optimization.

**D. JAZ turns the primitive into an operational framework.** The framework supplies:
- input serialization, including a configurable default 50,000-character truncation;
- object-aware descriptions for functions, classes, modules and other objects;
- dynamically scoped variables shared with recursive sub-invokes;
- local or scoped configuration and hooks;
- observability, resumability, resource control and validation hooks;
- composable hook effects and lifecycle events.

This is an important dependency: the paper's “minimal primitive” is implemented within a nontrivial runtime that handles the REPL, serialization, tail-call behaviour, scoping and hooks.

**E. The long-horizon experiment tests history access under context pressure.** StuLife supplies a long ordered task sequence with dependencies extending beyond multiple context windows. JAZ's context-window warning prompts tail-recursive delegation, passing the accumulated history by reference and a progress summary/next-step state. The agent searches prior history for exact fictional protocols needed by a later exam task.

**F. The continual self-improvement experiment tests meta-agent control.** In AppWorld, the root invoke acts as a meta-agent. It launches solver subagents, inspects grading feedback and selected trajectories, revises prompts and sometimes creates helper tools, and changes batch size. The “self-improvement” evidenced here is adaptation of prompts and executable tools across tasks, not an update to model weights.

**G. The two experiments support a qualified design thesis.** The authors report that the expressive invoke loop achieves strong performance on both workflows at lower cost than the specialised systems used for comparison. They conclude that harness complexity may be shifted from manually engineered workflow systems into a minimal but expressive loop in which the model constructs the workflow.

### 4.3 Evidence streams and their dependencies

| Claim or conclusion | Supporting source units | Dependency / qualification |
|---|---|---|
| Invoke is a minimal language primitive | §2.1–2.3; Appendix A | Formal claim concerns added syntax and semantics; runtime implementation is separately supplied by JAZ |
| Recursive subagents are available by default | §2.2; Figure 1/2; Appendix A | Depends on generated code being able to call invoke recursively |
| Inputs and history are programmatically accessible | Abstract; §2.2; Appendix E.3 | Must be distinguished from unbounded prompt visibility or unlimited context; serializer and context limits remain |
| JAZ provides practical controls | §3; Appendix B | Hooks/configuration are framework machinery, not part of the minimal invoke syntax itself |
| Long-range recall improves | §4.1; Table 1; Appendix C.2; Appendix D/Table 3; Appendix F.1 | Depends on StuLife setup, prompt guidance, benchmark tools, six-run JAZ results and the chosen baselines |
| History access explains a representative recall success | §4.1 analysis; Appendix E.1.1; Appendix F.1 | One analysed task and trace excerpt illustrate a mechanism; they do not alone establish all-run causality |
| Invoke enables continual self-improvement | §4.2; Appendix C.3; Appendix E.2; Appendix F.2 | “Self-improvement” is prompt/tool adaptation under ordered task feedback; the root meta-agent is central |
| Invoke is more cost-efficient than specialised alternatives | Tables 1–2; Appendix C.1/C.3; Appendix D | Cost depends on models, prompts, batching, cache controls, modified ACE setup and reported run variation |
| Minimal expressive loops may replace specialised harnesses | §6 | Generalisation from two benchmarked workflow families; not universal evidence |

## 5. TLR — Trace Lineage Record

### 5.1 Reconstructed lineage

The TLR records the emergence path of the paper's present design and thesis as represented in the paper. It does not claim to recover the authors' private chronology.

| Lineage position | Antecedent / pressure | Mutation or reorientation | Stabilised consequence | Provenance |
|---|---|---|---|---|
| L1 | Conventional agent loop: model alternates actions and observations | ReAct gives action choice; CodeAct moves action composition into executable code | Agent loop as programmable workflow environment | §1; §5 |
| L2 | CodeAct/RLM-style recursive agents can manipulate data and delegate, but prompts/history are not necessarily REPL variables | Make all invoke inputs and the REPL history variables in the code environment | Programmatic access to what the model sees becomes a defining property | Abstract; §1; §2.2 |
| L3 | Ordinary string-in/string-out LLM primitive is not a general language-level construct, especially in languages without string types | Treat language terms as inputs and generate a term/function body in the same language | Functional invoke as a language primitive | §2.3; Appendix A |
| L4 | Naive tail-recursive delegation wastes Python memory and harms cache-prefix reuse | Harness automatically appends the next call and applies tail-call optimization | Practical REPL-based invoke agent loop | §2.2 |
| L5 | Primitive alone does not address runtime object representation, shared tools, observability or constraints | Add serializer, dynamic scoping, configuration and hook system | JAZ as a usable implementation of invoke | §3; Appendix B |
| L6 | Long tasks exceed context windows; exact prior details matter and decomposition is difficult | Pass accumulated history by reference across recursive handoffs; use context-window warning and history search | Long-horizon recall workflow without a separate memory product | §4.1; Appendix C.2; Appendix E.1; Appendix F.1 |
| L7 | Fixed specialised improvement loops can be costly and workflow-constrained | Let root invoke operate as meta-agent, adapt prompts/tools, inspect selected trajectories and batch tasks | Prompt/tool-level continual adaptation | §4.2; Appendix C.3; Appendix E.2; Appendix F.2 |
| L8 | Two benchmark workflows show promising performance/cost trade-offs | Reorient design emphasis from specialised harness engineering to minimal, expressive loops | Broad design recommendation in conclusion | §6 |

### 5.2 Pressures and tensions preserved

1. **Context-window pressure:** history required for later tasks may be many context windows old.
2. **Long-range dependency pressure:** some tasks are difficult to decompose cleanly because the optimal answer depends on distant earlier information.
3. **Prompt-transmission pressure:** instructions and guidance can degrade when they must be copied as literals across delegation boundaries.
4. **Retrieval pressure:** keyword/vector search can return noisy or misranked results when exact substring matching and exclusion of in-context material matter.
5. **Self-improvement cost pressure:** fixed reflection/curation loops may add substantial overhead.
6. **Workflow rigidity pressure:** a prescribed improvement loop may limit batch size, selective trajectory inspection and the set of optimisable inputs.
7. **Minimality/implementation tension:** the core language primitive is small, but JAZ's operational support includes serialization, scoping, hooks, loop machinery and validation.
8. **Access/visibility tension:** making an object available as a variable is not identical to rendering its full contents into the model's prompt.
9. **Freedom/control tension:** the agent authors workflows, while hooks and budgets are needed to observe, validate and constrain execution.
10. **Generality/evidence tension:** a general language-level proposal is supported empirically by two workflow families and specific benchmarks.

### 5.3 Stabilisation conditions

The paper's current configuration is stabilised by:
- a formal syntax and operational semantics for invoke;
- two defining properties of the invoke agent loop;
- a concrete JAZ implementation with documented serialization, scope and hooks;
- evaluation protocols intended to reduce prompt/method confounds;
- benchmark results and expanded per-run tables;
- representative traces used to explain observed mechanisms;
- explicit qualifications and implementation differences in Appendix C.

### 5.4 TLR insufficiency

The paper does **not** preserve:
- the authors' private design chronology or the sequence of internal alternatives considered;
- the full provenance of every design decision, including why specific serializer/hook choices were selected;
- complete raw experiment traces or all task-level outputs;
- the full prompt and runtime state for every run in a single self-contained source;
- a complete external history of how the paper's claims changed between versions.

The source therefore supports a **qualified lineage of the argument and publicly described design transitions**, not a complete historical TLR of the research process. The missing historical lineage must remain open; it cannot be filled by inventing a plausible development story.

**TLR assessment:** partial, source-supported, and qualified. It is sufficient to continue examining how the paper's public argument and design rationale develop. It is insufficient to claim a complete account of the authors' actual emergence history.

## 6. RSR — Reconstructive Sufficiency Record

### 6.1 Load-bearing distinctions

| Distinction | Meaning to preserve | Why omission matters | Source |
|---|---|---|---|
| Functional invoke vs. invoke agent loop | The primitive's model-generated function body is distinct from the practical loop that automatically appends calls | Otherwise the language abstraction and runtime loop are conflated | §2.1–2.2; Appendix A |
| Invoke vs. JAZ | Invoke is the primitive; JAZ is a framework implementing it and adding supporting systems | Otherwise JAZ features are incorrectly attributed to the primitive itself | §2–3; Appendix B |
| Input availability vs. prompt rendering | Variables are accessible in the REPL; serialized prompt descriptions may be compacted/truncated | Otherwise “everything visible” is misread as unlimited full-text context | §2.2; §3; Appendix E.3 |
| Recursive delegation vs. tail-call optimisation | Recursion is expressivity; automatic loop continuation is an implementation optimisation | Otherwise the implementation choice is treated as a logical necessity | §2.2 |
| Dynamic scope vs. local arguments/configuration | Scoped variables/configuration propagate to recursive calls; local items do not | Otherwise the availability and scope of tools/hooks are misrepresented | §3; Appendix B.1 |
| Hook observability vs. validation vs. resource control | Hooks serve distinct monitoring/control purposes | Otherwise “hooks” becomes an undifferentiated feature | §3; Appendix B.2 |
| Long-range recall vs. conventional memory system | JAZ accesses a programmatically available history object and searches it; Letta uses conversation search | Otherwise the mechanism and comparison are collapsed | §4.1; Appendix F.1 |
| Continual self-improvement vs. weight training | The meta-agent revises solver prompts/tools using task feedback | Otherwise the result is overstated as model-parameter learning | §4.2; Appendix C.3 |
| General agent loop vs. specialised harness | The study compares prompt-only general loops and domain-specific systems under a defined protocol | Otherwise the benchmark comparison loses its method boundary | §4; Appendix C.1 |
| Aggregate performance vs. per-run variation | Means, SEMs, medians and outliers all matter | Otherwise the result is represented as deterministic | Tables 1–4; Appendix D |

### 6.2 Relationships and dependencies

The following dependency chain is necessary for reconstructing the paper's argument:

`language-level invoke definition → generated executable body → recursive invoke capability → REPL-based loop → programmatic inputs/history → JAZ runtime support → workflow prompts and hooks → benchmark-specific orchestration → task outcomes → comparative claims → design recommendation`

The empirical branches are distinct:

- **StuLife branch:** long sequence of tasks → distant dependencies → context-window pressure → recursive delegation with history reference → history search → recall outcomes and cost comparison.
- **AppWorld branch:** ordered task sequence and grading feedback → meta-agent/solver-agent arrangement → prompt/tool adaptation and batching → solver outcomes and cost comparison.

Neither branch independently establishes the other. Together they support the paper's broader claim that the same invoke expressivity can support two different workflow families.

### 6.3 Empirical evidence required for continuation

**StuLife.** The paper reports 1,284 tasks, 939 graded tasks, and 207 far-recall tasks, where the relevant information is more than 50 tasks earlier. The main table reports six-run means for the multi-run methods and three-run means for per-task methods. JAZ invoke reports 74.1% pass rate over all scored tasks and 72.5% on far recall, at a mean cost of $15.6. JAZ CodeAct+subagents reports 38.5% far-recall pass at $13.8; Letta/MemGPT reports 61.5% at $45.1 in its less-search variant and 66.6% at $93.8 in its more-search variant. The paper's qualitative example is task #1244, where a protocol taught 291 tasks earlier must be recalled. JAZ answered correctly in 5/6 runs; the two CodeAct+subagents implementations combined answered correctly in 0/12 runs. The traces attribute the difference to preservation/search of full history and loss of prompt/history instructions across recursive delegation in CodeAct+subagents.

**AppWorld.** The paper reports 417 test-challenge tasks shuffled with seed 42. JAZ invoke uses a GPT-5.4 top-level meta-agent and GPT-5.4 nano solver agents, with recursion capped so solver agents do not spawn sub-subagents. The six-run mean is 74.2% TGC and 51.1% SGC at $20.9 total cost, with $9.9 meta-agent and $10.9 solver cost. CodeAct+subagents reports 71.1% TGC and 47.6% SGC at $21.6. ACE trained on 10% reports 69.9% / 47.1% at $30.6; batched ACE trained across all tasks reports 74.9% / 52.2% at $116.1. JAZ run 5 is a material outlier (64.5% TGC, 34.5% SGC, $38.4); the reported medians are 75.2% and 53.6%. The meta-agent revised prompts in all six runs and authored helper tools in five. Batch sizes were not prescribed by the prompt and varied across runs.

These figures preserve the reported evidence, not independent confirmation of it.

### 6.4 Conditions and qualifications necessary for reconstruction

- The long-horizon result depends on prompt guidance that teaches when and how to search `prev_history`, and on a context-window warning that teaches tail-recursive delegation.
- The history is passed by reference as an object; the model's prompt rendering of inputs is not the same thing as displaying every byte of that object. JAZ's serializer has a configurable truncation limit, 50,000 characters by default.
- JAZ's REPL output can be truncated when too large; the context window remains finite.
- The AppWorld result depends on the meta-agent inspecting grading feedback and selected portions of solver trajectories, and on its ability to adapt batch sizes, prompts and helper tools.
- The study's “prompt-only” definition permits benchmark-provided environment tools and monitoring such as budgets, step/recursion limits, completion guards and context-window warnings. It is not equivalent to “no runtime harness or controls.”
- The paper modifies comparison setups to reduce confounds. In particular, it adapts ACE prompts and models, reports a 10%-training variant and a batched all-task variant, and excludes trajectories from the batched ACE curator for cost/scale reasons.
- The official AppWorld baseline has a prompt ambiguity around task submission; the authors estimate that 14.9 ± 1.0% of tasks were failed for submitting an answer where none should be passed. This is a protocol caveat, not evidence that all baseline differences are artefacts.
- The authors state that smolagents underperformed their JAZ reimplementation of CodeAct+subagents due to prompting and REPL confounds; therefore the principal comparisons use the JAZ controlled ablation.
- “Self-improvement” in this paper is the adaptation of solver inputs (prompts and helper tools) across task feedback. It is not evidence of updating the underlying model weights.

### 6.5 RSR assessment

For the purpose of continuing critical reasoning about the paper, the source supports a reconstructable representation of:
- the invoke abstraction and its formal basis;
- the distinction between the primitive and JAZ runtime;
- the main mechanisms of the two workflows;
- the reported experimental comparisons and run variation;
- the controls, adaptations and caveats disclosed by the authors;
- the central design recommendation and the limits of its empirical support.

The source does not support a self-contained reproduction of the implementation or experiments. The RSR is therefore **sufficient for documentary and argumentative continuation, but not sufficient for independent experimental reproduction**.

A future investigator can continue by challenging the language/runtime boundary, inspecting the code and evaluation repositories, testing the history-access mechanism, or reproducing the benchmark protocols without first rebuilding the paper's argument from the beginning.

## 7. Relationship and provenance register

| ID | Relationship | Status | Evidence / provenance | Qualification |
|---|---|---|---|---|
| R1 | ReAct → CodeAct → recursive code-agent context | Source-supported historical positioning | §1; §5 | The paper's selective account, not a complete history of agent systems |
| R2 | Invoke's generated body → recursive sub-invokes | Source-supported formal relationship | §2.1–2.2; Appendix A | Depends on language including invoke in generated code |
| R3 | Inputs/history variables → programmatic inspection | Source-supported defining property | Abstract; §2.2 | Does not mean unlimited prompt rendering or context |
| R4 | Functional tail recursion → automatic loop continuation | Source-supported implementation transition | §2.2 | Authors' efficiency rationale is stated; no independent benchmark of the alternative is supplied |
| R5 | Invoke → JAZ serializer/scope/hooks | Source-supported implementation relation | §3; Appendix B | Framework features should not be collapsed into the primitive |
| R6 | History reference + context warning → StuLife recall workflow | Source-supported experimental mechanism | §4.1; Appendix C.2; Appendix E.1; Appendix F.1 | Mechanism illustrated with a selected task trace |
| R7 | Meta-agent + solver invoke → prompt/tool adaptation | Source-supported experimental mechanism | §4.2; Appendix C.3; Appendix F.2 | Prompt and helper-tool adaptation, not weight training |
| R8 | Reported benchmark results → conclusion about expressive loops | Reconstructed argumentative relation | Tables 1–4; §6 | Empirical support is bounded to tested conditions |
| R9 | Minimal primitive vs. substantial runtime support | Reconstructed tension | §2–3; Appendix B | “Minimal” has multiple possible referents |
| R10 | By-reference history vs. finite serialization/context | Reconstructed qualification | §3; §4.1; Appendix E.3 | Requires code-level inspection to determine exact object-access behaviour in all cases |

## 8. Inferential supplementation register

The following are explicit interpretive bridges. They are not silently promoted to source facts.

### I1 — Scope of “minimal harness”

- **Question addressed:** Does “minimal” mean that JAZ has no meaningful harness machinery?
- **Source basis:** Abstract and §1 describe a minimal harness; §3 and Appendix B describe serialization, dynamic scope, configurations, hook events, effects, validation and resource controls.
- **Proposed bridge:** “Minimal” is best read comparatively: the design seeks to avoid separately engineered, domain-specific memory and self-improvement systems by exposing a more expressive general loop. It does not mean that JAZ lacks runtime infrastructure.
- **Assumptions / alternative:** The authors may intend a stronger architectural claim about the minimality of the core abstraction rather than the whole JAZ stack. The distinction between primitive and framework must therefore remain explicit.
- **Validation:** Inspect JAZ implementation and identify the irreducible runtime required to execute invoke. Compare the minimal primitive separately from the complete framework.
- **Status:** Open, but strongly supported as a clarifying interpretation.

### I2 — Meaning of “lossless” history transfer

- **Question addressed:** Does by-reference handoff establish that the full history is always visible in the next model prompt?
- **Source basis:** §4.1 describes passing the full history by reference; §3 gives a 50,000-character default input serialization limit; Appendix E.3 describes prompt rendering and output truncation.
- **Proposed bridge:** Distinguish preservation/access of the underlying object in the REPL from literal rendering of its entire content in the model prompt. The paper's “lossless” claim is about the handoff representation/reference, not an assertion that the entire history is simultaneously token-visible.
- **Assumptions / alternative:** Exact object identity, copy/reference semantics and serializer behaviour require code inspection. A serializer limit may constrain discovery without necessarily deleting the underlying object.
- **Validation:** Inspect implementation and run tests where history exceeds the serialization threshold; verify object identity, accessible entries, truncation and recursive handoff.
- **Status:** Open pending implementation inspection.

### I3 — Meaning of “self-improvement”

- **Question addressed:** Does the paper demonstrate that the model itself learns or updates its parameters?
- **Source basis:** §4.2 and Appendix C.3 describe the root meta-agent revising prompts and creating helper tools based on grading feedback.
- **Proposed bridge:** The demonstrated improvement is system-level adaptation of solver inputs and orchestration across a task sequence, not model-weight training.
- **Assumptions / alternative:** “Self-improvement” is used broadly for changes in agent configuration and tools. The paper does not claim parameter updates in the described setup.
- **Validation:** Inspect experiment code for model training or parameter-update operations; none is reported in the paper.
- **Status:** The distinction is sufficiently supported by the documented method; code-level confirmation remains open.

### I4 — Generality of the conclusion

- **Question addressed:** Do two benchmark workflow families establish that specialised harnesses are generally unnecessary?
- **Source basis:** §4 tests StuLife long-horizon recall and AppWorld continual self-improvement; §6 gives a broader design recommendation.
- **Proposed bridge:** The experiments establish feasibility and comparative performance in two tested workflow families. They do not establish universal replacement of specialised systems across domains, safety regimes, reliability requirements or operational environments.
- **Assumptions / alternative:** The conclusion is a research direction or design hypothesis rather than a universal theorem.
- **Validation:** Replicate across additional tasks and domains, with varied models, tool environments, reliability requirements and failure costs.
- **Status:** The scope qualification is established; transfer remains open.

### I5 — Trace observability as preservation

- **Question addressed:** Does the presence of trajectory recorders and returned histories prove that the system preserves a complete, faithful, durable record?
- **Source basis:** §3 lists observability/resumability hooks; Appendix B describes lifecycle events; Appendix F shows examples of returned histories, including lossy CodeAct+subagent histories.
- **Proposed bridge:** Instrumentation makes trace capture possible, but does not by itself establish trace completeness, fidelity, retention duration or reconstructive sufficiency.
- **Assumptions / alternative:** JAZ's built-in `__history__` may be complete for a REPL session under the implementation's semantics, while external persistence and cross-run retention are separate concerns.
- **Validation:** Inspect recorder implementations and compare persisted traces against actual event streams, including aborts, retries, exceptions and nested invocations.
- **Status:** Open.

## 9. Insufficiency register

| ID | Insufficiency | Why it matters | What would resolve or reduce it | State |
|---|---|---|---|---|
| U1 | Authors' actual design chronology and rejected alternatives are not present | Prevents a complete historical TLR | Design notes, issue history, earlier drafts, author testimony | Unresolved |
| U2 | JAZ implementation not inspected | Cannot validate runtime semantics, object/reference behaviour or hook details | Inspect pinned JAZ source revision and tests | Unresolved |
| U3 | Evaluation repository not inspected | Full prompts, exact code, harness configuration and task adapters are not independently verified | Inspect pinned evaluation code and commit | Unresolved |
| U4 | Full benchmark data and all run outputs not inspected | Cannot independently reproduce reported aggregate results | Obtain benchmark versions, task data, raw logs and scoring code | Unresolved |
| U5 | Appendix F contains selected trace excerpts | Cannot establish whether the excerpts are representative of all runs | Full run traces and sampling rationale | Partially described; unresolved |
| U6 | Some baseline framework prompts/tool schemas are omitted from Appendix E | Limits full prompt-level comparison | Retrieve baseline versions and exact effective prompts | Unresolved |
| U7 | Figure visual layout not pixel-audited | Some visual relationships may not be represented fully by text extraction | Inspect original vector/raster figures at full resolution | Low-impact residual |
| U8 | Independent experimental replication not performed | Reported results remain author-reported evidence | Reproduce protocols and run comparisons | Unresolved |
| U9 | Cost and cache behaviour depend on external model-service conditions | Limits portability of exact cost estimates | Replicate with controlled model/provider conditions and cache telemetry | Unresolved |
| U10 | Generalisation beyond StuLife and AppWorld is not tested here | Limits scope of the broad design recommendation | Additional benchmark families and deployment studies | Unresolved |

## 10. Unresolved tensions and alternative interpretations

1. **Primitive minimality versus framework complexity.** The language primitive is small in formal terms, but its practical use relies on a runtime with serialization, scoping, hooks and loop management. The claim is coherent if these levels are separated; it is misleading if “minimal harness” is taken to mean “no harness infrastructure.”
2. **Everything visible is accessible versus finite context.** The paper's defining property is programmatic addressability, not unlimited token visibility. The exact operational boundary depends on object access and serialization.
3. **Lossless history reference versus selective context construction.** Passing history by reference enables selective retrieval; it does not mean every later invoke must consume the full history in its prompt.
4. **Prompt-only versus environment/tool dependence.** The study defines prompt-only setups with benchmark-provided tools and monitoring. The term is protocol-relative, not literal absence of runtime or environmental machinery.
5. **Freedom versus governance.** The model constructs workflows, but budgets, recursion limits, validation hooks and context warnings remain part of the system's operating conditions.
6. **Comparability versus necessary adaptation.** The authors disclose changes needed to make baselines comparable. Those changes are methodologically relevant and should be evaluated, not silently treated as either proof of unfairness or proof of perfect equivalence.
7. **Generality versus evidence breadth.** The language-level abstraction is general in formulation; the empirical evidence remains bounded to two benchmark workflow families.

## 11. OE-informed observations of the application

### 11.1 What CTSC made possible

- It prevented the paper's headings from automatically becoming the analytical chunk structure.
- It permitted relationships between distant sections, tables, prompts and traces to be preserved as dependencies.
- It made source support, reconstruction and supplementation distinguishable.
- It allowed TLR and RSR to be treated as different preservation targets rather than one blended “summary.”
- It supported a stopping decision based on task-relative sufficiency while retaining unresolved external validation needs.

### 11.2 What required interpretation beyond CTSC's explicit instructions

CTSC does not prescribe a TLR or RSR schema. The investigator had to operationalise the existing record definitions by deciding:
- which public argument transitions count as lineage;
- which distinctions and evidence relations are necessary for a future paper-level reconstruction;
- how to represent empirical branches separately;
- how to classify a methodological qualification as source-supported, reconstructed or inferred;
- how to assess continuation sufficiency independently from experimental reproducibility.

These are local decisions, not newly established universal CTSC rules.

### 11.3 Structural discovery that remained underdetermined

- The paper's argument is not reducible to one linear chain: the formal primitive, runtime framework and two empirical demonstrations are coupled but partially independent.
- The empirical sections share invoke but have different task pressures, prompts, baselines and outcome measures.
- It is not self-evident whether the central analytical unit should be a section, claim, mechanism, evidence stream or tension. This record uses relations among them rather than a single exclusive granularity.
- The historical development of the authors' thinking cannot be inferred from the order in which the paper presents its rationale.

### 11.4 Provenance and supplementation

Source locations are recorded by section, appendix, table and trace identifiers. This is adequate for locating the supporting material in the supplied HTML/PDF, but not a substitute for source-code line references or raw run identifiers.

Inferences I1–I5 retain the question, supporting source, bridge, assumptions, alternative, validation route and open/closed status. None is promoted to a source fact merely because it makes the account more coherent.

### 11.5 Observer effects

The reconstruction is affected by at least four interpretive choices:
- privileging the invoke primitive as the central explanatory object;
- treating JAZ runtime features as a distinct implementation layer;
- treating the two experiments as separate evidence branches;
- foregrounding the minimality/complexity and access/visibility tensions.

These choices are justified by the paper's stated contributions and disclosed methods, but another observer could select a different task-relative emphasis. The record preserves enough source references for that alternative to be challenged.

### 11.6 OE challenge

The OE external anchor is the paper's own explicit definition, reported protocol and numerical evidence—not the CTSC-generated structure. The `reconstruct` principle was applied by attempting to re-derive the main distinctions and dependencies from the source without relying on a pre-existing analytical chunk scheme. The `anchor` principle was applied by keeping the source and its disclosed evidence as an external challenge to the reconstruction. The `adequate` principle was applied as a continuation test: could a new investigator reconstruct the main claim/evidence relations and identify the remaining gaps?

The OE code-level red/green/refactor procedure was not literally run because the object is a research paper rather than a codebase. No numerical adequacy threshold or ε value was invented. This is a methodological adaptation and its limits remain explicit.

### 11.7 Instrument observations versus paper observations

**About the paper:** it provides a substantial public argument and evidence package, including formal semantics, implementation description, protocols, tables, prompts and selected traces. Its broad design recommendation exceeds what two benchmark families alone can establish universally.

**About CTSC:** the shared instrument supplies a useful separation of source units, reconstructed structure and analytical chunks, plus purpose-relative sufficiency and provenance requirements. It does not itself determine TLR/RSR granularity or define how to reconstruct the historical development of a research argument.

**About OE:** the inspected instruments support external anchoring, independent re-derivation and explicit adequacy challenges. Their code/diagram orientation requires careful adaptation; mechanically applying their procedures would import a codebase terrain into a paper terrain.

## 12. Reconstructive adequacy and sufficiency assessment

| Dimension | TLR | RSR |
|---|---|---|
| Structural adequacy | Adequate for the public argument's lineage | Adequate for the paper's principal distinctions and dependencies |
| Interpretive sufficiency | Partial: the paper's presented design rationale is recoverable, private historical development is not | Sufficient for critical continuation about claims, mechanisms, evidence and caveats |
| Source provenance | Section/appendix/table/trace references retained | Section/appendix/table/trace references retained |
| AI supplementation | Explicitly qualified in I1–I5 | Explicitly qualified in I1–I5 |
| External validation | Needs design history and code-level evidence for stronger historical claims | Needs code, evaluation assets and replication for operational/empirical claims |
| Continuation without full-source reread | Yes, for the paper's public argument lineage | Yes, for documentary and argumentative critique |
| Independent experimental reproduction | Not supported | Not supported |

**TLR conclusion:** a partial, qualified TLR can be constructed from the flattened source. It preserves the antecedents, pressures, tensions, public design mutations and stabilisation conditions expressed in the paper. It cannot preserve the full actual lineage of the research process.

**RSR conclusion:** an RSR can be constructed sufficiently for continued critical reasoning about the paper. It preserves the key distinctions, relations, evidence branches, qualifications and unresolved questions. It is not an experimental reproduction package.

Structural adequacy and interpretive sufficiency are not identical. The representation is structurally coherent and source-traceable, but its empirical claims remain dependent on external artefacts that were not inspected.

## 13. Stopping rationale

The investigation stops at documentary reconstruction because:
- the requested source version and its principal presentation forms were inspected;
- the formal definition, implementation description, main argument, both experimental branches, tables, protocol appendices, prompt descriptions and representative traces were examined;
- the TLR and RSR definitions and relevant OE instruments were retrieved and inspected;
- the remaining insufficiencies concern materials outside the supplied paper representation: code, full evaluation prompts/configuration, benchmark data, complete logs and private design history.

Continuing without those materials would risk converting plausible assumptions into claims of validation. The next useful investigation is not more paper summarisation; it is targeted inspection of the pinned JAZ/evaluation code and, if empirical validation is required, reproduction of the benchmark protocols.

## 14. Conclusions

1. **TLR and RSR are not interchangeable.** The paper representation supports a partial public-design lineage and a stronger paper-level reconstructive record.
2. **The flattened source is substantially informative.** It retains more than the main narrative: formal semantics, implementation details, experimental protocols, expanded tables, prompt descriptions and trace excerpts all contribute to reconstruction.
3. **The flattened source is not the complete research ecology.** It does not provide all code, raw data, full traces, all baseline prompts or the authors' private design history.
4. **CTSC was useful but not self-sufficient.** It enabled structural discovery and provenance discipline; record-specific operationalisation and the adequacy threshold required observer judgement.
5. **OE adds a meaningful challenge when applied carefully.** External anchoring, independent re-derivation and continuation testing expose where a coherent reconstruction outruns its evidence. Code-specific procedures should not be transplanted mechanically into a paper terrain.
6. **The central paper thesis is supported within the tested scope, not universally established.** The two experiments show that an expressive invoke loop can support long-horizon recall and prompt/tool-level continual adaptation under the reported conditions. Broader replacement of specialised harnesses remains a design hypothesis requiring further evidence.

**Answer to the closing question:** TLR can be constructed only partially from the flattened source, while RSR can be constructed sufficiently for continued critical reasoning at the documentary/argumentative level. Neither result warrants claims of complete historical lineage or independent experimental reproduction. The independent application indicates that CTSC can preserve cross-section relationships, provenance and uncertainty, but it does not determine record schemas or eliminate the need for external validation and observer challenge.

**Final principle:** Do not accept. Do not reject. Reconstruct.

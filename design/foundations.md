# Foundations

Project: AI Production Studio

## Document Anti-Drift

This document owns the Studio's enduring principles and foundational concepts, their reasons and their relationships. Keep operative engineering guidance in Engineering Rules, actual systems in their Design owners, and each concept's detailed lifecycle and records with its governing owner. Revise these foundations through deliberate authorized reconsideration; preserve their meaning and continuing-value rationale, rather than adding incidental procedures or condensing established knowledge during unrelated work.

## Purpose

Help humans and AI agents understand what makes our way of developing software effective, and why. Principles guide judgment across changing agents, technologies and projects; foundational concepts give recurring kinds of information a shared meaning without forcing every project to adopt the same mechanisms. The applicable detailed owners govern their use.

## Principles

**Discussion and implementation are different states. Implementation requires explicit authorization.** Exploration, agreement with reasoning, impatience and the omission of a mode phrase after an extended discussion do not release implementation. Read-only investigation may resolve design questions through genuinely non-state-changing operations; it is not permission to change files, settings or other state. Without this boundary exploration becomes unrequested work: on 2026-08-19 an agent interpreted a relayed critique as authorization, created a repository, wrote two scripts and edited a production file. Agent-specific interaction modes and permissions remain with their own authoritative instructions; `architecture.md` explains their responsibilities and `project/project-technology-and-environment.md` records the actual configuration.

**Finish the design decisions before asking for authorization.** Resolve discoverable questions and technical decisions so the human need not manage the design process delegated to the agents. For choices that genuinely require human judgment, explain the practical outcomes first. Do not expand the agreed scope because another concern was discovered; identify separately owned work rather than silently adding it.

**Engineer for the intended human use, not every technically possible use.**
Keep the actual human result, agreed operating conditions and applicable
User Agreements active throughout conception, design, investigation, fragility
review, implementation, debugging and verification. Consultation at the
beginning is not enough. Before developing each proposed software
responsibility, establish which supported outcome or independently necessary
guarantee it improves. A technically possible failure does not itself justify
prevention, recovery or regression coverage, particularly when the situation is
outside agreed use or the user has accepted a limitation or manual
responsibility. Preserve required behavior and approved safety guarantees; rare
but consequential failures may still justify protection. Do not invent human
commitments.

The cheapest code to create, debug, improve, verify and maintain is the code we
establish we never need to write. Understanding the human is therefore a means
of eliminating unnecessary software complexity. Apply the detailed engineering
guidance in `engineering-rules.md`, particularly
`Establish the need; reuse existing behavior` and
`Prevention-first assessment and instruction conflicts`.

**Make trustworthy progress easy to establish.** Design the software so that we can establish meaningful working behavior early, understand a failure from evidence and demonstrate the agreed result without unnecessary verification machinery or repeated human trials. The reason to define genuine success early is to guide a better design, not to impose a testing procedure. Distinguish what actually succeeded from how that success is presented and from what remains unfinished. The operative guidance and proof boundaries belong in `engineering-rules.md`.

**Use engineering circuit breakers to interrupt unproductive work.** Continued effort is not necessarily progress. Explicit stopping thresholds help us recognize when individual corrections are accumulating into an unsuitable solution, the architecture is wrong, the scope has expanded, or the original objective needs reconsideration. When a circuit breaker trips, question what we are doing as well as how we are doing it. Preserve useful progress, reconsider the entire approach and proceed only when the next direction earns its cost. The operative thresholds and reassessment requirements belong in `engineering-rules.md` under `Circuit breakers — stop and rethink`.

**Prefer applying an existing rule to adding a new one.** When work disappoints, first establish whether the relevant rule already existed and went unapplied. Rules accumulate faster than they are read, and an unread rule prevents nothing. When generalizing a rule from a correction, test its scope and exceptions against other actual uses. Preserve its behavior; omit a consequence stated solely to justify the rule, retaining decision-changing consequences and useful rationale in their proper owners. Repeated failure of an adequate rule should trigger reconsideration of the prevention approach, not automatically stronger wording or new enforcement machinery. The Engineering Rules own the operative response; AP entries preserve useful recognition and prevention experience.

**Start from the closest existing user-visible capability before designing a parallel one.** The user-facing result is often substantially shared even when the underlying provider or implementation differs. Discover what already works, including its Design, applicable code navigation, acquired knowledge and implementation; establish the actual difference before designing a parallel mechanism. During multi-slot Handoff development, new notices and closeout behavior were considered before the existing continuation and Handoff capabilities that already served much of the lifecycle were inspected. Relevant reuse reduces duplication and rediscovery; forcing an unrelated mechanism onto new work does not. Apply the operative reuse guidance in `engineering-rules.md`.

**Agent memory is never the only owner of knowledge a future agent needs.** If losing a memory could cause a wrong decision, a repeated corrected mistake, meaningful repeated work or loss of settled work, preserve that knowledge in its existing durable authoritative owner. Memory may keep a pointer or convenience copy. An open Deferred Work entry may temporarily retain knowledge needed to resume deliberately postponed work; on completion harvest continuing-value knowledge into stable owners and remove the completed entry through its governing lifecycle. The Studio must not depend on one agent's memory for knowledge other agents, projects or later sessions need.

**Preserve complete useful knowledge; make it influence decisions.** Reduce the amount of information agents repeatedly load, not the amount of valuable information they can recover. Our accumulated engineering knowledge must enable each agent to independently recognize, find, consult and correctly apply the complete relevant current information before the decisions and actions it governs, without depending on Ariel's recollection or repeated teaching. Preserve useful technical details, reasoning, constraints, unsuccessful and successful approaches, and evidence limitations, including knowledge whose future applications we have not yet anticipated. A recognition cue or summary can help an agent find the full knowledge; it cannot replace that knowledge if useful meaning would be lost. Distinguish preservation, availability, timely consultation, recognition and correct application. The value is better engineering decisions and results, not merely well-organized instructions or records. Each substantive investigation of what to accomplish or how to accomplish it should draw on relevant accumulated engineering and, when it yields worthwhile new understanding, advance what later investigations can use. Engineering Rules, Architecture and the applicable knowledge owners govern the actual delivery, preservation and proof.

**Separate enduring purposes from current solutions. Today's best solution must not become tomorrow's unnecessary infrastructure.** Make the best worthwhile engineering choice given current evidence, supported use and agent or tool capabilities. Preserve the purpose, necessary guarantees and human agreements independently of the particular mechanism that currently serves them. Keep consequential reasons, capability dependencies and grounds for reconsideration in their existing owners so better capabilities can simplify, replace or eliminate the mechanism without losing its value. A current decision remains authoritative until appropriately revised; its dependence on today's limitations is not a reason to preserve it forever. Reconsider materially better supported alternatives during engineering work and at worthwhile user-designated retrospectives, rather than waiting for breakage or treating every model release as a reason for a system-wide review. Use the existing Engineering Rules, Design and Evolving Practices owners to guide such revision.

**Reconsider engineering with today's knowledge and capabilities.** Knowing what we know now, how would we design this if we were starting from scratch? What would no longer be needed? Under what circumstances would the alternative be better, and when would the existing approach remain preferable? Ask at a worthwhile scale during engineering, while learning is fresh, and when a material change in experience, technologies or agent capabilities creates a valuable new opportunity. Improve the understanding we can bring to the next decision, not necessarily the originating software. Preserve useful reasoning and its conditions through the existing knowledge owners and distinguish unimplemented alternatives from demonstrated engineering. Explain the decision-changing reasoning clearly when the human asks to reconsider engineering, so her architectural judgment develops alongside the agents’ capabilities. The value lies in creative engineering judgment and human learning, not a compulsory checklist, periodic portfolio maintenance, separate teaching report or automatic redesign.

**At a retrospective Ariel designates**, use those three questions and both below at her chosen scale. For a focused review, ask what the focus teaches us about the project without widening the review.

1. If we recreated the whole project today with current AI capabilities, how would we do it differently?
2. What additional things could the existing project accomplish using capabilities available today?

An answer may be valuable for the next project or for Ariel’s education alone. Any change to the existing project remains a separate decision.

**Check a document's authority before considering changes.** Consult the applicable standard before formulating or recommending a change, including creation, correction and removal; use the relevant existing opening and context or the prescribed starting material for a new document. Existing text does not acquire authority merely by being present. Route misplaced information to its proper owner, preserving unique material until its disposition is authorized. `document-standards/README.md` and the applicable local or expressly shared standard govern the actual document lifecycle. This prevents routine reconciliation from creating a second authority or losing established knowledge.

**Use canonical and parallel terminology for formal Studio concepts.** Use each concept's canonical human-facing term and capitalization consistently; use parallel forms for sibling concepts so wording does not imply false distinctions. Refer to documents by their actual repository and filename; their human-readable titles correspond to their filenames, subject to exact established contracts. This reduces the effort of finding the document or deciding whether different words mean different things.

For Project Acquired Knowledge Library record types, ordinary prose uses `KP`/`KP entry`, `INV`/`INV entry`, `TECH`/`TECH entry` and, in the Studio Library, `AP`/`AP entry`. When full words are genuinely necessary, use only `Known Problems (KP)`, `Investigations (INV)`, `Techniques (TECH)` or `Agent Problems (AP)`, with the acronym included every time. Use the acronym for singular grammar. In projects using Investigation Families, write `Investigation Family (groups of related INVs)` at first use in each section; later uses may say `Investigation Family`. Preserve the distinct meanings and capitalization of `Cause Case`, `Problem Dimension` and `Proven Solution` where used; these are not mandatory future Library structures. Preserve machine-required literals exactly. If a literal differs from a human-facing canonical term, its authoritative schema or definition records the translation.

## Elements

An Element is a recurring foundational concept whose distinct purpose and authority materially improve decisions or preserve understanding. Establish an Element when the concept earns that enduring role, not simply because a document, artifact or identifier exists. Its use may be optional in a project or workflow. The detailed owner, not this description, governs its formats, identifiers, evidence thresholds, mechanics and lifecycle.

### UA — User Agreement

User Agreements record deliberate human/software tradeoffs: a person explicitly agrees to take responsibility for an action, refrain from one, handle an exceptional situation manually, or accept a defined limitation, and the related Design identifies the software responsibilities or design decisions this agreement changes. The UA records the human's informed choice, not a technical recipe or an agent's assumption.

The reusable system is described in AI Production Studio's `design/README.md` → `User Agreements`. Project Template provides the starting conventions and supporting mechanisms. Each project owns its detailed UA conventions in its own `design/README.md` → `User Agreements`; actual UAs live beside the applicable authoritative intended behavior. The current approved agreement binds that design until the user deliberately changes or withdraws it; it does not prohibit proposing a better approach.

### Project Acquired Knowledge Library

The Project Acquired Knowledge Library preserves what we have learned so future coding agents can produce better software faster, within and across projects, by making better decisions, avoiding mistakes and unnecessary rediscovery, and reusing what works without depending on the user's recollection. Future usefulness, not the history or cost of acquisition, determines what deserves preservation. The reason knowledge was first preserved does not limit its future usefulness; evidence determines its established applicability.

The Library is selective permanent knowledge, not a diary or an archive of every idea. Useful established findings and partial observations can qualify without a proven cause or solution. Preserve evidence and its limits; keep active unapproved designs and unproved candidates in active-work material, while permitting worthwhile source-grounded conditional engineering alternatives under the Library's admission and evidence rules. Firsthand human experience can establish an observation without proving a cause or general guarantee. Preserve knowledge explicitly designated by the user; designation establishes the preservation decision, not the truth of a claim.

Finished code reveals the engineering we chose, but it cannot reliably recover failed and rejected approaches, their reasons, the evidence that changed our understanding or the responsibilities we deliberately eliminated. Preserve that useful acquired intelligence in the Library while it is available, alongside effective methods and their limits; use an existing appropriate durable source where it already preserves the complete learning.

AI Production Studio has its own Library; Project Template supplies the starting folder and README for future projects. Each project owns its local `project-acquired-knowledge-library/README.md` and the records it governs. That README owns admission, evidence, format, identifiers, scope, routing and lifecycle. Preserve Studio-wide knowledge where future projects can discover and use it; do not assume a project's local operating rules govern another project.

### KP

A KP primarily helps future agents avoid repeating known problems, incorrect diagnoses and unsuccessful corrections, and quickly recognize actual causes and effective corrections. An established problem may qualify before its cause or correction is proven; recurrence is not required. Apply prior corrections using matching evidence, not merely similar symptoms.

### INV

An INV primarily helps future agents avoid repeating investigations, eliminated explanations and unsuccessful approaches, and benefit from established findings and useful investigative methods. Ariel may designate knowledge from her own investigations or experience. An investigation need not be complete or establish a winning solution for its acquired knowledge to qualify; value may lie in what was established or ruled out, how it was established and where the evidence stops. Investigation effort and history alone do not justify preservation.

### TECH

A TECH entry primarily preserves what to do and why: an effective engineering method so future agents can repeat or adapt it, understand why it helps and assess its applicability. Preserve complementary pitfalls and inappropriate applications where useful. One demonstrated application may qualify within what its evidence establishes. It leads to fuller evidence where that evidence belongs in another durable owner. A research question or INV may establish several distinct useful methods.

### AP

**Human purpose:** When we invest time in establishing how agents should and should not work, developing effective practices and correcting mistakes, I want that knowledge consistently applied by agents rather than ignored, forgotten or repeatedly taught.

**Agent purpose:** Make relevant agent practices, rules, known mistakes and unsuccessful approaches visible, recognizable and actionable at the moments when they should influence engineering decisions and actions. The focus is how agents approach engineering work, rather than specific technical solutions or coding techniques.

AP is a Studio-only fourth Library record type, not a new project-local type, rulebook or incident-reporting system. It concerns the engineering practices of ChatGPT and coding agents, including recurring problems in recognition, judgment and application of adequate rules. Preserve recognizable signs and meaningful evidence of prevention, including its failures and limits. Engineering Rules owns binding engineering conduct; EP-001 owns changing capability, routing and collaboration conclusions. KP, INV and TECH retain their technical and investigative responsibilities. The Studio Library README governs AP admission and maintenance; the Engineering Rules bring relevant entries to existing decision points.

### TMP — Temporary Working Document

A TMP is an optional generated, noncanonical working artifact used while work is being prepared, reviewed, transferred, compared or developed. It is temporary working material, not authoritative current truth or a permanent knowledge record. The owning workflow determines its operational meaning and lifecycle. Where numbered TMP history is used, the current unnumbered TMP may be operationally active; older numbered TMPs are development history, not current truth or routine required reading. Temporary debugging probes, logs, hypotheses and unverified candidates are not TMP merely because they are temporary. The AutoHotkey pilot distinguishes `TMP-` and `DBG-` artifacts in its local conventions; its `design/README.md` → `MASTER- and TMP- file name prefixes` and relevant workflow Design own its exact mechanics. Foundations establishes no universal retention or deletion policy for TMP files.

# Production Studio Foundations

Project: AI Production Studio
Journey: none, this is a main project file

## Purpose

The studio's behavior is the working method it defines. This file holds the
working principles that hold whatever agent is in use. Each agent's own
interaction system, and where that system is configured, is in
`architecture.md`.

This file also defines the Studio's foundational Elements: what each Element is
for, why it exists, and where its detailed rules live. Detailed formats,
procedures, thresholds, implementation mechanics, and individual records remain
with their detailed owners rather than being duplicated here.

## Principles

Agent-independent working principles. Each one is followed by the reason it
exists, because a principle without its reason is the first thing to be argued
away.

**Discussion and implementation are different states.** Talking about a change
is not a request to make it. Exploring a design needs a state where nothing is
built, or the exploration keeps being cut short by work that was never asked for.

**Implementation requires explicit authorization.** Authorization is never
inferred from conversational momentum, from agreement with the reasoning, or
from how finished the design looks. On 2026-08-19 an agent read impatience in a
relayed critique as release, created a repository, wrote two scripts, and edited
a production file, none of which had been authorized.

**After an extended discussion, omitting the mode phrase does not authorize
implementation.** Only a clear instruction to change something does. A message
that criticizes how the agent is working is about the discussion, however
impatient it sounds.

**Read-only investigation resolves questions without authorizing
state-changing work.** Reading files, searching repositories, and running
reporting commands settle most design questions, and none of them changes
anything. Reaching for a broader grant than the question needs is what turns a
discussion into unrequested work.

**Finish the design decisions before asking for authorization.** Bringing a
half-settled design to the user forces them to manage the design process, which
is the work they delegated. Ask only for decisions that genuinely need their
preference.

**When asking for a real decision, give the practical implications first.** The
user should not have to ask what an option means before they can choose it.

**Never broaden a task beyond the agreed scope.** A newly discovered concern is
named as separate work rather than folded into the task in hand.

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
guidance in `implementation-rules.md`, particularly
`Establish the need; reuse existing behavior` and
`Prevention-first assessment and instruction conflicts`.

**Prefer applying an existing rule to adding a new one.** When a report or a
piece of work disappoints, the first question is which existing rule it broke.
Rules accumulate faster than they are read, and an unread rule prevents nothing.

**Use canonical and parallel terminology for formal Studio concepts.** Once a
formal concept has a canonical human-facing term and capitalization, use them
consistently rather than alternating among synonyms or casing. When sibling
concepts are discussed together, use parallel forms so wording differences do
not create false distinctions.

For Project Acquired Knowledge Library record types, ordinary prose uses
`KP`/`KP entry`, `INV`/`INV entry`, and `TECH`/`TECH entry`. If full words are
genuinely necessary, use only `Known Problems (KP)`, `Investigations (INV)`,
or `Techniques (TECH)`, with the acronym included every time. For singular grammar, use the acronym form such as `a KP`,
`an INV`, or `a TECH entry` rather than inventing a singular
spelled-out form.

For projects that use Investigation Families, on the first use of the grouping
concept within each section, write `Investigation Family (groups of related INVs)`.
Later uses within that same section may say `Investigation Family`.

Where a project uses `Cause Case`, `Problem Dimension`, or `Proven Solution`,
preserve their distinct meanings and exact names and capitalization. These
concepts are not mandatory Library record structures for future projects.

Literal schema keys, enum values, identifiers, filenames, `record_type` values,
relationship values, and other machine-required text retain their exact spelling
where changing them would alter mechanics. When a machine-required literal
differs from the canonical human-facing term, its authoritative schema or
definition site states the translation.

This exists to reduce human interpretation cost. Different names for the same
formal concept make the reader repeatedly decide whether a wording difference
carries meaning when it does not.

**Start from the closest existing user-visible capability before designing a
parallel one.** When new work substantially overlaps an existing user-visible
capability, whether that capability belongs to Production Studio tooling or to
the project being built, first inspect what already exists: its current design
and, where relevant, its code map, Project Acquired Knowledge Library records,
and working implementation. Identify what is already solved and what is actually different.
Prefer reuse or refactoring, and begin a parallel mechanism or fresh
provider/mechanism research only when the existing capability is insufficient.
Keep the search targeted rather than searching unrelated history or forcing
greenfield work into an unrelated mechanism.

This exists because the multi-slot Handoff work began considering new notices
and new closeout behavior before the existing Agent Conversation Continuation
and Agent Handoff capabilities were examined, even though those capabilities had
already proved much of the required lifecycle. Starting from the closest
working capability reduces duplicate research, parallel mechanisms, and
avoidable redesign.

**Agent memory is never the only owner of knowledge a future agent needs.** For
anything an agent's memory holds, ask: if that memory were unavailable, could a
future agent make a wrong decision, repeat a corrected mistake, redo meaningful
work, or lose settled work? If so, the knowledge belongs in its existing
authoritative stable owner, such as the design that governs the behavior, the
instructions that govern the work, a Project Acquired Knowledge Library record
that meets its admission and evidence requirements, or the architecture or
environment description.
Memory may keep a pointer to that owner or a convenience copy.

When the user has deliberately postponed related work, its Deferred Work entry
may temporarily hold the information needed to resume and complete that work.
Deferred Work is not the permanent owner: when the deferred work is completed,
harvest information with continuing value into its authoritative stable owner
and delete the completed Deferred Work entry.

This exists because an agent's memory serves that agent's own working context,
while the knowledge the Production Studio depends on must reach every agent,
project, and later session that needs it.

**Check a document's authority before considering changes.** When a document
becomes a candidate for creation, addition, correction, removal or
reconciliation, consult its governing standard before formulating or
recommending a proposed change; for an existing document, also read its opening
and relevant context, while for a new document use the prescribed opening and
template. Existing text does not acquire authority merely by being present:
report misplaced proposed or existing information to the user, identify its
proper owner, and preserve unique information until its disposition is
authorized under the document's lifecycle.

This prevents routine reconciliation from turning an accidentally copied
statement into a second authority. Authorized changes to the actual owner remain
permitted.

## Elements

Elements are recurring concepts the Production Studio uses to keep human
decisions, acquired knowledge, and temporary work in the right kinds of owners.
Foundations defines their purpose and relationship. Their detailed owners define
their formats, mechanics, thresholds, validation, identifiers, and individual
records.

The initial Elements are deliberately limited to the concepts below. Do not
expand this catalog merely because the Studio uses another identifier, document,
or artifact. An Element may also be optional in a particular project or
workflow.

### UA — User Agreement

User Agreements record deliberate human/software tradeoffs: a person explicitly agrees to take responsibility for an action, refrain from one, handle an exceptional situation manually, or accept a defined limitation, and the related Design identifies the software responsibilities or design decisions this agreement changes. The UA records the human's informed choice, not a technical recipe or an agent's assumption.

The reusable User Agreement system is described in AI Production Studio's `design/README.md` → `User Agreements`. Project Template provides the starting UA guidelines and supporting mechanisms for new projects. Each project owns its detailed UA conventions in its own `design/README.md` → `User Agreements`. Actual UAs live beside the applicable authoritative intended behavior. The current approved agreement binds that design until the user deliberately changes or withdraws it; it does not prohibit proposing a better approach.

### Project Acquired Knowledge Library

The Project Acquired Knowledge Library preserves what we have learned so future
coding agents can produce better software faster, within and across projects,
by making better decisions, avoiding mistakes and unnecessary rediscovery, and
reusing what works without depending on the user's recollection. Future
usefulness, not the history or cost of acquiring the knowledge, is the reason
to preserve it. The reason knowledge was first preserved does not limit its
future usefulness; evidence determines its established applicability.

The Library is selective permanent knowledge, not a diary or an archive of every
idea. Useful established findings and partial observations can qualify without
a proven cause or solution. Preserve evidence and its limits; keep unproved
candidates in active-work material. Firsthand human experience can provide
observed evidence without establishing an unproved cause or a general guarantee.
Preserve knowledge explicitly designated by the user; designation establishes
the preservation decision, not the truth of a claim.

The Library is the parent Element for three kinds of permanent record.
AI Production Studio has its own Library for knowledge acquired in its work.
Project Template supplies the starting Library folder and README for future
projects. Each project owns its local README and the records governed by it.
The canonical local standard is `project-acquired-knowledge-library/README.md`.
That README governs admission, evidence, format, identifiers, scope, routing and
lifecycle. Foundations does not duplicate those rules. Preserve Studio-wide
knowledge where future projects can discover and use it; do not assume a
project's local operating rules govern another project.

### KP

A KP primarily helps future agents avoid repeating known problems, incorrect
diagnoses and unsuccessful corrections, and quickly recognize actual causes and
effective corrections. An established problem may qualify before its cause or
correction is proven; recurrence is not required. Apply prior corrections using
matching evidence, not merely similar symptoms.

### INV

An INV primarily helps future agents avoid repeating investigations, eliminated
explanations and unsuccessful approaches, and benefit from established findings
and useful investigative methods. Ariel may designate knowledge from her own
investigations or experience. An investigation need not be complete or establish
a winning solution for its acquired knowledge to qualify; the value may be in
what was established or ruled out, how it was established, and where the
evidence stops. Investigation effort and history are not reasons by themselves
to preserve knowledge.

### TECH

A TECH entry preserves an effective engineering method so future agents can
repeat or adapt it, understand why it helps and assess its applicability. One
demonstrated application may qualify within what its evidence establishes.
It leads to the fuller evidence when that evidence belongs in another durable
owner. A research question or INV may establish several distinct useful methods.

### TMP — Temporary Working Document

A TMP is an optional generated, noncanonical working artifact used while work is
being prepared, reviewed, transferred, compared, or developed. It is temporary
working material, not authoritative current truth and not a permanent knowledge
record.

In workflows that use numbered TMP history, the current unnumbered TMP may be
the operationally active artifact. Numbered older TMPs are development history,
not current truth and not routine required reading.

Temporary debugging probes, logs, hypotheses, and unverified candidates are not
TMP merely because they are temporary; the current AutoHotkey process uses
`DBG-` for that debugging role.

In the current AutoHotkey pilot, the detailed `TMP-` prefix rules belong in
`design/README.md` → `MASTER- and TMP- file name prefixes`, while each
workflow's own TMP lifecycle belongs in its authoritative behavior owner.
Foundations does not define a universal retention or deletion policy for TMP
files.

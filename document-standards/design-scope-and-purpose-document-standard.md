# Reusable Design Scope and Purpose Document Standard

Use this structure for project-level and journey-level `design-scope-and-purpose.md`
files. Keep the document short, human-readable, and stable over time. It should
explain what the project or journey is for, what excellent behavior looks like,
and what drift must be prevented. It helps the human clarify the enduring
intent and gives coding agents a stable basis for judging whether proposed
work belongs and whether its direction serves that intent.

## Creation

Create Scope and Purpose from the copy-ready template in this governing
standard. Formalize it toward the beginning of the project, when early
exploration has provided enough understanding to establish its enduring
purpose and boundaries. Apply the same approach to journeys as they emerge;
do not invent journeys or prematurely finalize their purpose to fill a template.
A preliminary document is not an established Scope and Purpose until the
human has deliberately established its contents. Create preliminary documents
only within authorized work; completing or modifying a specific file requires
the user's explicit request for that file. The later integrated New Project design will settle how initial
skeletons are prepared and when; this standard does not establish that process.

## Required Sections

Every `design-scope-and-purpose.md` contains exactly these four sections in
this order:

1. `## Document Anti-Drift`
2. `## Scope and Purpose`
3. `## North Star`
4. `## Anti-Drift`

It contains no other `##` sections. Title metadata identifies the project and,
where applicable, the journey; it must not be used to introduce other
information that the document does not own.

## Required Document Anti-Drift

In each document governed by this standard, place the following exact wording under `## Document Anti-Drift` as its first section, after the title and metadata where present. Copy the wording unchanged; any code-dependent placement exception must preserve the software's parsing contract.

```text
Apart from this fixed section, this document contains exactly three sections, in order: a one-paragraph `Scope and Purpose`, a one-sentence `North Star`, and an agent-facing `Anti-Drift` of one to three paragraphs (four when genuinely necessary), optionally followed by a short numbered list of feature tests. Metadata identifies the document's subject only. Detailed behavior and divisions of responsibility belong in Intended Behavior, implementation guidance in its appropriate Design or code owner, code navigation in its navigation owner, and process history in its established history or evidence owner; do not add these or additional sections here.

Consult `document-standards/design-scope-and-purpose-document-standard.md` before formulating, proposing, or making changes; modifications to this file are prohibited unless the user explicitly requests changes to this specific file. Preserve established information outside the expressly authorized change; do not incidentally remove or condense it, and preserve unique misplaced information until its relocation is authorized.
```

Do not add process history, prompt instructions, implementation checklists,
code navigation, debugging notes, or retrospective lessons here. Those belong in other document
types.

## 1. Scope and Purpose

Write one paragraph that explains:

- what this project or journey does;
- what user need it serves; and
- for a journey, its enduring role within the project, without enumerating
  sibling journeys or their responsibilities.

Keep this section stable. It should describe the enduring purpose, not the
current implementation stage, recent discoveries, or temporary limitations.

Prefer broad, positive wording that remains valid as implementations and
destinations change. Do not restrict the enduring purpose by listing every
current example, destination, mechanism, file operation, or menu step.

Preferred length:

- one paragraph

## 2. North Star

Write one sentence that describes the ideal target when this project or journey
is working well.

It should describe the desired end state from the user's point of view, not the
technical mechanism.

Include any defining quality whose absence would make the ideal result
incomplete. Keep the sentence concise rather than repeating the Purpose. The North Star
should help the human and agents judge competing directions against the ideal
result; express defining qualities precisely where natural, without imposing
measurements or technical mechanisms merely to make the sentence testable.

Preferred length:

- one sentence

## 3. Anti-Drift

Write one to three short paragraphs for coding agents; a fourth paragraph is
permitted when genuinely necessary to express a distinct conceptual boundary
clearly. Agent Anti-Drift states what the project or journey must not become,
particularly where an agent might plausibly misinterpret or expand its purpose.
It complements the positive direction of Scope and Purpose and North Star.

Identify the adjacent responsibilities, related systems, automation, or
substantive decisions that an agent might plausibly treat as part of this
project or journey. Distinguish the legitimate purpose from the tempting but
inappropriate direction so the agent can judge a new proposal without needing
an exhaustive list of prohibited features. State the boundary directly and
name actual excluded roles or kinds of responsibility where they sharpen the
conceptual boundary, but do not illustrate boundaries with examples, scenarios
or lists of instances. Do not enumerate sibling journeys or allocate detailed
responsibilities between them; Intended Behavior owns divisions of responsibility.
Do not describe technical mechanisms, implementation instructions, document
routing or process history here.

Preserve conceptual limits on what the software may decide, absorb or automate,
including decisions that must remain under human control when those limits
are part of the project's or journey's enduring purpose. Do not restate the
Purpose, describe the intended workflow again, or repeat its preservation
requirements. General engineering rules belong to their existing owners.
Document Anti-Drift protects the document's contents and revision permissions;
Agent Anti-Drift protects the conceptual direction of the software.

An optional short numbered list of feature tests may follow the paragraphs
when a particularly useful test gives agents additional decision-making
clarity. Do not require tests, repeat the preceding boundaries merely to make
a list, or attempt exhaustive coverage of possible features or violations.

Preferred length:

- one to three paragraphs; a fourth when genuinely necessary
- optional short numbered list of feature tests

## Stability

Once established, a Scope and Purpose document should very rarely change. Do
not modify a specific file unless the user explicitly requests changes to that
file. A requested change may correct the file against this standard or revise
its enduring Scope and Purpose, North Star, or Agent Anti-Drift boundary after
focused, deliberate consideration.

Even a discovered violation of this standard does not independently authorize
editing the file; report the issue instead. An authorized edit must still
follow this standard's exact structure, content restrictions, and ChatGPT
Project Source synchronization rule. An updated standard does not authorize
changes to existing files or removal of unique information. Existing Document
Anti-Drift copies remain protected; install the updated prescribed wording
only when the user expressly authorizes that change to the specific file.
Report other discrepancies when they materially affect the current work,
without editing them.

Routine implementation work, menu changes, design or architecture evolution,
discoveries, reconciliation, current status, temporary limitations, and unrelated
cleanup do not justify changing it.

## Canonical Location and Name

The canonical filename is `design-scope-and-purpose.md`.

The existing canonical location for the project-level document is:

```text
<repository>/design/project/design-scope-and-purpose.md
```

The existing canonical location for each journey-level document is:

```text
<repository>/design/journeys/<journey>/design-scope-and-purpose.md
```

These existing locations and the filename are the authoritative repository
convention for software and processes that need to find Scope and Purpose
documents. Documenting them here does not require moving or renaming existing
Scope and Purpose documents. Do not create another registry or duplicate path
convention merely for a consumer.

If this standard is later changed to establish a different canonical filename or
location, reconcile every known consumer that discovers Scope and Purpose
documents so they do not continue relying on the superseded convention.

Where code contains a lookup that depends on this convention, identify this
standard explicitly in a nearby comment rather than referring generically to a
"repository document standard." For example:

```text
Scope-and-Purpose paths follow document-standards/design-scope-and-purpose-document-standard.md; update this lookup if that standard changes.
```

## ChatGPT Project Source Synchronization

Whenever any project-level or journey-level Scope and Purpose document changes,
the report that finishes that change explicitly tells Ariel that the ChatGPT
Project source copies need refreshing. When the project has more than one Scope
and Purpose document, it tells her to refresh the ChatGPT Project sources from
the current repository versions of all of that project's Scope and Purpose
documents, so the repository and the source set stay synchronized.

Ariel performs the upload manually. Do not build synchronization automation.

## Writing Rules

- Write for the human first.
- Keep it shorter than `design-intended-behavior.md`.
- Prefer stable intent over current implementation detail.
- Do not duplicate detailed behavior already owned by `design-intended-behavior.md`.
- Do not duplicate project-type, code-quality, or workflow rules unless they are
  essential to the specific purpose of this project or journey.
- Use plain language and concrete outcomes.

## Project-Level vs Journey-Level Use

At the project level:

- describe the whole project's role and boundaries.

At the journey level:

- describe that journey's specific role within the project and how it should
  help the user, within the project's enduring purpose and conceptual boundaries.

If a proposed journey or behavior appears to conflict with the project's
Scope and Purpose or Agent Anti-Drift, identify the actual conflicting
meaning and ask the user to resolve it before proceeding with the conflicting
work. Do not resolve it by silently reinterpreting or editing either document.
Scope and Purpose does not grant implementation authorization or replace
Intended Behavior or applicable User Agreements.

Both levels still use the same four sections and the same short form. The
copy-ready template supplies starting material, not an approved purpose.
Replace placeholders during deliberate formalization; omit the Journey
metadata for project-level documents if not needed.

---

# Copy-Ready Template

````markdown
# design-scope-and-purpose.md

Project: [Project]
Journey: [Journey, if applicable]

## Document Anti-Drift

Apart from this fixed section, this document contains exactly three sections, in order: a one-paragraph `Scope and Purpose`, a one-sentence `North Star`, and an agent-facing `Anti-Drift` of one to three paragraphs (four when genuinely necessary), optionally followed by a short numbered list of feature tests. Metadata identifies the document's subject only. Detailed behavior and divisions of responsibility belong in Intended Behavior, implementation guidance in its appropriate Design or code owner, code navigation in its navigation owner, and process history in its established history or evidence owner; do not add these or additional sections here.

Consult `document-standards/design-scope-and-purpose-document-standard.md` before formulating, proposing, or making changes; modifications to this file are prohibited unless the user explicitly requests changes to this specific file. Preserve established information outside the expressly authorized change; do not incidentally remove or condense it, and preserve unique misplaced information until its relocation is authorized.

## Scope and Purpose

[One paragraph describing what this project or journey is for, what need it
serves, and what role it has.]

## North Star

[One sentence describing the ideal result when this project or journey is
working well.]

## Anti-Drift

[One to three short paragraphs, or a fourth when genuinely necessary,
stating the conceptual boundaries directly. Distinguish legitimate purpose
from tempting inappropriate directions. Do not enumerate sibling journeys,
detail implementation, or illustrate boundaries with examples, scenarios or
lists of instances.]

[Optional short numbered list of particularly useful feature tests; omit
when unnecessary.]
````

## Core Rule

If a future coding agent reads only this file, they should understand:

1. what this project or journey is for;
2. what excellent success looks like; and
3. what kinds of expansions or reinterpretations should be rejected.

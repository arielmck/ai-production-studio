# Reusable Agent Code Map Document Standard

Use this standard for these optional agent code maps:

- `journey-agent-code-map.md`
- `project-agent-code-map.md`
- `cross-journey-<subject>-agent-code-map.md`

The scope in the filename tells the reader whether the map covers one journey,
one shared subject used by multiple journeys, or the whole project. Place a
cross-journey map directly under `design/journeys/`, beside the journey
directories. The document type is the same in every case: an agent code map that
gives a coding agent the shortest reliable reading path into the relevant
implementation surface instead of making it read the whole codebase to figure
out what matters.

## Required Document Anti-Drift

In each document governed by this standard, place the following exact wording under `## Document Anti-Drift` as its first section, after the title and metadata where present. Copy the wording unchanged; any code-dependent placement exception must preserve the software's parsing contract.

```text
This optional document owns concise, reliable code navigation for its project, journey, or shared implementation surface: relevant files, handlers, dependencies, shared variables, fragile implementation facts, and narrowly justified verified sequences; intended behavior, general workflows, debugging and recovery records, retrospectives, implementation prompts, and temporary agent-to-agent continuation notes belong with their proper owners.

Consult `document-standards/optional-agent-code-map-document-standard.md` before formulating, proposing, or making changes; do not remove or condense still-useful navigation incidentally during unrelated work, and revise, consolidate, retire, or supersede the map only through authorized work, preserving uniquely valuable technical knowledge in its appropriate owner.
```

## Purpose

An agent code map is a navigation aid for coding agents, not a design document,
retrospective, debugging record, or human handoff note.

Its job is to help a coding agent quickly answer:

- which files matter;
- which handlers, functions, or subsystems matter;
- what order to read them in;
- which shared variables, dependencies, or boundaries are important; and
- which fragile implementation facts are easy to break.

Its purpose is speed and focus:

- save time;
- save tokens and cost;
- avoid reading the entire codebase when only a small part matters; and
- send the agent to the essential code first.

## When To Create One

Create an agent code map only when the implementation surface is large,
fragile, spread across enough files or functions, or token-costly enough that a
map materially saves time, tokens, or exploration.

Create a cross-journey agent code map when a second journey begins depending on
a substantial or fragile implementation surface already used by another
journey. The second journey is the trigger: create the map before implementation
so a third journey can consume proven code navigation instead of exposing
another round of rediscovery.

Two journeys merely mentioning the same application is not enough. They must
share implementation functions, dependencies, sequencing, identity rules, or
another code surface that is materially useful to locate and preserve.

Do not create one by default for every journey or project.

## Overlap Review When Creating a Cross-Journey Map

Creating a cross-journey map triggers a one-time review of every existing agent
code map that covers any part of the shared implementation surface.

For each overlapping map:

1. Move shared code navigation, shared-variable definitions, and shared fragile
   facts into the cross-journey map.
2. Keep journey-specific handlers, action order, usage, and boundaries in the
   journey map.
3. Add the cross-journey map to the journey map's context loading order.
4. Add one short `## Shared Implementation Surface` section that names what the
   cross-journey map owns and how this journey uses it.
5. Remove duplicated explanations and resolve every conflicting instruction.

A journey map may name a shared function where it participates in that
journey's sequence, but only the cross-journey map explains the shared function
or fragile rule. Do not scatter repeated links beside every affected handler or
step.

Keep the journey map when meaningful journey-specific navigation remains.
Remove it when the overlap review leaves only a pointer to the cross-journey
map. Do not automatically replace a complete journey map, and do not supplement
the new shared map by retaining two authoritative explanations of the same
implementation fact.

## What Belongs Inside

An agent code map may contain:

- context loading order;
- purpose of the map;
- implementation files;
- navigation index for important handlers, functions, or subsystems;
- important shared variables;
- fragile implementation facts; and
- narrowly justified verified call sequences when they would otherwise be
  expensive or risky to reconstruct.

## What Does Not Belong Inside

An agent code map must not become:

- a behavior specification;
- a workflow guide;
- a debugging strategy;
- a retrospective;
- an implementation prompt;
- a temporary agent-to-agent continuation package; or
- a general history file.

Those belong elsewhere.

## Required Sections

Begin with these sections in this order; authorized work may evolve the
structure within the map's purpose:

1. `## Document Anti-Drift`
2. `## Context Loading Order`
3. `## Purpose`
4. `## Shared Implementation Surface` when a journey map depends on a
   cross-journey map
5. `## Implementation Files`
6. `## Navigation Index`
7. `## Shared Variables` when needed
8. `## Fragile Implementation Facts` when needed
9. narrowly justified verified sequence sections only when they materially help
10. `## Scope Boundary` or `## Journey Boundary` when needed
11. `## Design Decisions` only for implementation-relevant decisions that affect
    safe code navigation

Use only the sections the scope actually needs. Keep the file lean.

## Writing Rules

- Optimize for quick code navigation.
- Keep it factual and implementation-focused.
- Prefer short bullets and compact tables.
- Point to authoritative design and process documents instead of restating them.
- Include only information that materially saves reading time or prevents a
  likely mistake.

## Lifecycle

### Creation

Create the map after the implementation surface is big enough that a coding
agent would otherwise waste time or tokens rediscovering it.

### Revision

Revise it when:

- the important file set changes;
- handler ownership moves;
- another journey begins using the mapped shared surface;
- a formerly fragile boundary is simplified;
- a new fragile dependency appears; or
- a saved sequence changes enough that the old map would mislead an agent.

### Removal

A map is optional, not a permanent obligation. Through authorized work it may be
revised, consolidated, retired, or superseded by a better navigation approach,
provided still-useful, uniquely valuable technical knowledge is preserved in its
appropriate owner. Do not remove or condense still-useful navigation merely as
a side effect of another task.

Remove the map when:

- the implementation surface becomes simple enough that the map no longer saves
  time;
- the code is reorganized enough that the map would need full replacement; or
- the relevant journey or project no longer needs separate code navigation help.

## Copy-Ready Template

````markdown
# [journey-agent-code-map.md, cross-journey-subject-agent-code-map.md, or project-agent-code-map.md]

Project: [Project]
Scope: [Journey, cross-journey subject, or project]

## Document Anti-Drift

This optional document owns concise, reliable code navigation for its project, journey, or shared implementation surface: relevant files, handlers, dependencies, shared variables, fragile implementation facts, and narrowly justified verified sequences; intended behavior, general workflows, debugging and recovery records, retrospectives, implementation prompts, and temporary agent-to-agent continuation notes belong with their proper owners.

Consult `document-standards/optional-agent-code-map-document-standard.md` before formulating, proposing, or making changes; do not remove or condense still-useful navigation incidentally during unrelated work, and revise, consolidate, retire, or supersede the map only through authorized work, preserving uniquely valuable technical knowledge in its appropriate owner.

## Context Loading Order

1. [First file or document to read]
2. [Next file or document to read]

## Purpose

[Short explanation of what this code map helps a coding agent find.]

## Shared Implementation Surface

[Journey maps only: name the cross-journey map, what it owns, and how this
journey uses it. Omit this section when there is no overlap.]

## Implementation Files

Primary implementations:
[File list]

Related implementations:
[File list]

## Navigation Index

| Handler or area | Purpose | Important dependencies |
| --- | --- | --- |
| [Name] | [What it owns] | [What it depends on] |

## Shared Variables

- [Variable and why it matters]

## Fragile Implementation Facts

- [Fact a coding agent should not rediscover the hard way]

## [Optional verified sequence section]

1. [Step]
2. [Step]

## Scope Boundary

[What this map covers and what it does not.]
````

## Core Rule

If a coding agent reads only this file and the authoritative design, they
should know where to start reading code, what code matters, and what fragile
facts they must not break.

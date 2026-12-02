# Project ERR-WARN Identifier Registry Document Standard

Use this standard for `design/project/err-warn-identifier-registry.md`. The filename is lowercase; identifiers retain their uppercase type prefix.

## Purpose and authority

**The registry exists primarily to make an identified report diagnosable.** A person can quote a short identifier, such as `ERR-DEV-07`, to an agent. The agent uses the registry to find the relevant diagnostic records and reporting point, reads the actual circumstances when a record is available, and investigates the cause. Identifiers name stable *reporting conditions*, not necessarily unique root causes. Human–agent communication and diagnostic retrieval are parts of the same system.

The registry provides lookup for correction and improvement; it is neither an occurrence archive nor a second work tracker. This standard does not override a project's established retention decisions or authorize changing recorded entries.

Production Studio's shared implementation rules own which user-facing errors and warnings receive identifiers, the duty and content of diagnostic recording, its best-effort and non-recursive behavior, the common record-collection name, and the requirement for each project to choose and document suitable diagnostic-record storage and retrieval. **This document standard does not restate those implementation obligations.** It governs what each project's registry records about its actual identifiers, reporting conditions, record destinations, authorized retrieval, historical mappings, and lifecycle. Project Design governs intended outcomes and presentation. Logs contain occurrences; KP, INV, provider evidence, incident histories, and recovery investigations remain with their established owners.

The registry standard is platform-independent: it does not require a menu, message box, pointer, keyboard, desktop environment, online connection, or particular programming language. A project's separate ordinary notice, activity, progress, and confirmation system is outside this ERR-WARN registry and is not changed or governed by this standard.

## Required Document Anti-Drift

Place the following exact two sentences under `## Document Anti-Drift` as the registry's first section after its title and metadata, except where an established software-read structure requires a different safe placement. Reproduce them unchanged in the copy-ready template and in every authorized installation.

```text
This registry records a project's user-facing `ERR-` and `WARN-` identifiers, their stable reporting conditions and source locations, and how authorized people or agents find its error-and-warning diagnostic records; it does not serve as an occurrence archive or contain incident histories, proposals for new logging fields or recovery-system designs, which remain with their established owners; shared identifier, recording and naming rules belong to Production Studio and intended behavior and presentation to project Design.

Consult `document-standards/project-err-warn-identifier-registry-document-standard.md` and the applicable shared implementation rules before formulating, proposing or making changes; revise this registry only alongside authorized reporting changes or specifically authorized registry corrections, preserving active and retired identifier meanings, historical spellings and search aliases, reserved IDs, diagnostic retrieval information and software-read structures against incidental deletion, renaming or condensation.
```

## Human–agent diagnostic lookup

The registry must make this workflow practicable without assuming the agent has direct access to every runtime:

1. **Person → agent.** The person supplies the displayed `ERR-` or `WARN-` identifier and, when known, the approximate time or activity. The identifier is a starting point, not a diagnosis.
2. **Agent → available occurrence.** The agent consults the registry to identify the actual record destination and authorized retrieval method for the relevant runtime or component. Search available records using the reported identifier, the relevant time, and any historical spelling or search alias the registry associates with that reporting condition. Do not assume that a historical code denotes a different current condition or that two conditions with similar numbers are equivalent.
3. **Agent → reporting point and cause.** The agent uses the registry's source or lookup mapping, the observed record, and relevant existing KP, INV or provider evidence to determine what happened. An occurrence's actual message, known reason, partial outcome and uncertainty—not the identifier alone—distinguish possible causes.

A missing record is missing evidence, not proof that no report occurred. Best-effort recording, retention limits, offline operation, and access restrictions can all leave records unavailable. Mobile app-private files, browser storage, and hosted logs may not be directly accessible to a remote agent. Document the feasible authorized retrieval or export route, or state the actual access limitation; this standard does not authorize uploading sensitive records or creating new diagnostics-export machinery merely to make every record remotely accessible.

## Registry contents and diagnostic access

**Document diagnostic-record configuration in one section**, identifying each actual destination used by a supported runtime or component, that runtime or component, and the authorized procedure for locating and retrieving its records. More than one destination may be necessary for a project with multiple reporting components; this does not require creating an additional store. For each destination, record the applicable path or service/store identity, relevant access and redaction restrictions, retention or rotation limits, and the timestamp basis if it is not already unambiguous from the records. Document how to search the available records by identifier and time.

The canonical collection name, recording requirements, and project-selected storage obligation are owned by Production Studio's shared implementation rules. Any storage-location examples in those rules are illustrative, not prescribed defaults. The registry records what the project *actually uses*, including any authorized alternative name or location. It does not assume that a configured destination proves recording succeeded. A backend can retain only reports that reach it; where offline or client-only reports may not be retained by the existing mechanism, state that limitation. Any additional client storage, permission, synchronization, or upload capability requires its own authorization, not an inference from this standard.

For every **active** identifier, record:

- **Exact identifier, uniqueness, and stable meaning.** An identifier denotes exactly one stable reporting condition and cannot be assigned to another meaning, including after retirement. Several reporting points may use the same identifier only when they report that same condition. Document the meaning of each identifier group and the group/number allocation convention in the lookup guidance; use a groups table where useful.
- **Reporting point.** The operation, handler, source location, or reliable lookup method; no particular source language or single literal occurrence is required.
- **Condition and actual outcome.** The error or warning, including material partial success, failed or unconfirmed steps, and uncertainty that affect diagnosis.
- **Optional evidence references.** Relevant existing KP, INV, trace, or provider diagnostic references, when useful. Do not repeat the common record destination in every identifier row or reproduce occurrence entries there.

A single identifier may represent several underlying causes if its reporting meaning remains stable and the available details distinguish them. Describe the condition at the level the identifier distinguishes, preserving partial success, uncertainty and other outcome boundaries needed for diagnosis. Leave exhaustive cause lists, implementation sequences and message variants with their appropriate source or Design owners; use precise references where useful. The registry is not a second Design, a general code map, a message-string inventory, or a log of individual incidents. Do not remove existing useful diagnostic information merely to shorten an entry; preserve it in its appropriate owner through authorized reconciliation.

Where applicable, also retain historical spellings or aliases of active identifiers and reserved retired identifiers, their historical meanings, and useful diagnostic references. Distinguish a former spelling of the *same reporting condition* from a retired code or a genuinely different condition. Preserve the software-read distinction between active entries and historical references; do not place retired identifiers where an existing consumer would interpret them as active. Preserve historical search terms and original log contents as history; never silently rewrite them to match current names.

## Maintenance, retirement, and existing registries

Create and populate the active registry when the project's first identified `ERR-` or `WARN-` report is introduced; a project with no identified reports does not need an empty registry. Update the relevant registry entries alongside each authorized addition, retirement, or change to an existing reporting condition's description or source mapping. A genuinely different reporting condition requires a new identifier; editing a registry entry must not change an identifier's established meaning. Update the destination and retrieval description when the actual recording or access arrangement changes; a new identifier does **not** by itself require reconfiguring an otherwise suitable existing logger. Production Studio's implementation and proof rules govern verification, not a separate mandatory live-run or regression procedure introduced by this standard.

A registry row or an identifier-enumeration check does not by itself establish that every intended reporting branch has an identifier or an attempted record. In particular, a failed or unconfirmed ancillary step can follow an otherwise successful operation. Neither this observation nor a document edit authorizes assigning new identifiers to unrelated ordinary notices, progress reports, confirmations, or successes.

Never reuse, repurpose, or reclassify an identifier for another reporting condition, whether or not the change is announced. Retire an identifier from the active mapping only after its reporting use has ended, and preserve its reservation and historical lookup information. Keep still-useful cross-references, meanings, aliases, and any software-consumed table headings or markers. Sections may evolve within the registry's purpose and authorized lifecycle; incidental condensation and reformatting are not permitted.

Existing equivalent registries may retain their established filenames and software-read structures. Adoption or migration in an existing project requires a separately authorized change; coordinate any authorized rename with current consumers, actual recording paths and preserved historical data. Never silently split an active log from its history or recast historical identifier spellings as current ones. Adoption alone authorizes no change to code, registry names, identifiers or historical records.

## Copy-ready project registry template

Replace the explanatory placeholders with actual project facts; do not invent active identifier rows or change software-read structures of an existing registry. The optional historical section may be omitted until applicable. Its Document Anti-Drift wording must match the required wording above exactly.

````markdown
# ERR-WARN Identifier Registry

## Document Anti-Drift

This registry records a project's user-facing `ERR-` and `WARN-` identifiers, their stable reporting conditions and source locations, and how authorized people or agents find its error-and-warning diagnostic records; it does not serve as an occurrence archive or contain incident histories, proposals for new logging fields or recovery-system designs, which remain with their established owners; shared identifier, recording and naming rules belong to Production Studio and intended behavior and presentation to project Design.

Consult `document-standards/project-err-warn-identifier-registry-document-standard.md` and the applicable shared implementation rules before formulating, proposing or making changes; revise this registry only alongside authorized reporting changes or specifically authorized registry corrections, preserving active and retired identifier meanings, historical spellings and search aliases, reserved IDs, diagnostic retrieval information and software-read structures against incidental deletion, renaming or condensation.

## Diagnostic record destinations and access

[For each actual runtime or component that emits identified reports, state its actual record destination, authorized retrieval/search or export method, access and redaction restrictions, retention limits, and timestamp basis where not evident in the records. Identify known offline/client-only or access limitations; do not invent a destination.]

## Lookup and numbering

[Explain how to locate reporting points, what each identifier group covers, how numbers are allocated, and how historical spellings are used. A groups table may be useful. Identifiers uniquely denote stable reporting conditions; multiple reporting points may share an identifier only for the same condition.]

## Active identifiers

| Identifier | Reporting point | Condition and actual outcome | Optional evidence references |
| --- | --- | --- | --- |

## Historical spellings and retired identifiers

[Include only when applicable: former spellings and search aliases of active codes, retired/reserved IDs, historical meanings, and existing evidence references. Distinguish aliases from different reporting conditions.]
````

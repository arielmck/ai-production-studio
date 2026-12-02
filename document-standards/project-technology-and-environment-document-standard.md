# Project Technology and Environment Document Standard

Every project has one project-level `design/project/project-technology-and-environment.md`. Do not create journey-level equivalents. This standard prescribes no particular technology, device, platform, service, agent or development tool.

## Purpose and Authority

The document helps coding agents make excellent engineering decisions by supplying established technical facts, their consequential engineering implications and necessary operating knowledge. Technology-selection and replacement discussions also help the user become increasingly knowledgeable about software engineering. Environment recreation is a secondary benefit, not the organizing purpose.

Include information that improves an engineering decision, enables correct development, operation or verification, or preserves consequential knowledge that would otherwise be lost. Record concise technical implications alongside facts when they materially help an agent; do not duplicate behavioral obligations or general engineering policy. Prefer references to existing authoritative configuration and evidence owners over copying their detailed contents, while retaining concise facts that materially improve orientation or decisions. Do not maintain exhaustive inventories or record routine implementation history. Intended Behavior owns product behavior and User Agreements; existing technical owners retain their responsibilities. The approved Design and executable readers remain authoritative for behavior and exact software-consumed values.

## Required Document Anti-Drift

Place the following exact wording under `## Document Anti-Drift` as the first section after title and metadata. Copy it unchanged; preserve any software-dependent placement exception.

```text
This document owns the project's established technologies and their roles, target and development environments, consequential technical implications, necessary operating and external configuration knowledge, and meaningful technology replacements with their engineering rationale. Keep general coding rules in their instruction owners, product behavior and User Agreements in Intended Behavior, implementation and navigation in code and code maps, and detailed investigation, troubleshooting and proof history in their evidence owners.

Consult `document-standards/project-technology-and-environment-document-standard.md` before formulating, proposing, or making changes; after initial setup, obtain the user's express approval of the specific document changes, including corrections, whether separately or as part of an approved technology or environment change. Verify relevant facts, preserve established information and exact software-read contracts, and do not add, remove, or condense material incidentally.
```

## Required Engineering Anti-Drift

Place the following exact wording under `## Engineering Anti-Drift` immediately after Document Anti-Drift. It governs engineering for the established targets described in the document, not the document's editing lifecycle.

```text
Develop and verify software for the established target environments. Do not introduce compatibility, portability, abstraction or testing solely to accommodate hypothetical devices, platforms or environments. Changes to the established targets require explicit discussion and user approval.

Preserve separately established future-compatibility obligations; they do not authorize implementing additional targets or future functionality.
```

## Sections and Permitted Content

Use all seven sections in the following order. Retain established sections even when they have no relevant content; use `None currently.` in an empty factual section. Use subheadings as useful. The two prescribed Anti-Drift sections are never empty. Preserve existing software-dependent placement requirements.

1. **Document Anti-Drift** — exact prescribed wording.
2. **Engineering Anti-Drift** — exact prescribed wording.
3. **Technology Stack** — established languages, libraries, frameworks, runtimes, interfaces and other technologies, their roles, and version or edition constraints that affect engineering. What technologies best serve the intended result? What existing capabilities can be reused? Which meaningful alternatives differ in complexity, limitations, maintainability, cost or ease of replacement?
4. **Target Environments** — the established devices, operating systems, platforms, services, applications the software relies on or drives, relevant equipment, intended usage, and environmental assumptions that define where the software must operate and be verified. What are the actual targets? Which characteristics affect engineering, and what may implementation safely assume? Identify support limits where consequential without enumerating hypothetical unsupported environments.
5. **Development Environment** — relevant development and verification tools, equipment, resources, installation requirements, consequential working preferences and defaults, including any software-read defaults. What does an agent need to build, run and verify the software correctly? Which facts differ from the target environments or cannot be established from source? When environments coincide, record shared facts once and refer to them rather than duplicating them.
6. **Configuration a Clone Does Not Carry** — necessary external settings, manual setup, startup arrangements and resources not supplied by obtaining the repository. What must be provided outside source control? Distinguish human setup from configuration generated or reconciled by software where that affects correct operation or recreation. Preserve complete still-useful commands, paths and explanations; reference code-owned details rather than maintaining another inventory.
7. **Technology Changes with Rationale** — meaningful subsequent technology replacements, identifying what was replaced, its replacement and the engineering reason for the change. What changed and why was the replacement preferable? Do not turn this into a chronology of routine updates, initial selection discussions or troubleshooting. A new project starts with `None currently.`

The questions above guide technology discovery and later discussions; adapt them to the project, use existing answers before asking, and do not require an exhaustive questionnaire or preserve the discussion as document content. Distinguish established choices from incidental dependencies and a technology's role from its installation requirements. Do not claim a recorded requirement or configuration is live merely because source documents it. Verify external facts before asserting current observations; preserve specific technical limitations and proof boundaries where they have continuing value.

## Lifecycle and Preservation

During initial project setup, recommend technologies on engineering merit and explain meaningful alternatives, advantages, limitations and trade-offs in language the user can understand. Record the approved technologies and their roles and the established environments as part of approved setup. A durable explanation of why each initial technology was selected is not required.

After setup, discuss proposed changes to established technologies or environments, including additions or replacements, before making them. Recommend the engineering choice and explain its implications and meaningful alternatives; for a replacement, explain why the existing technology should be replaced and why the proposed replacement is preferable. Obtain explicit user approval. Include the specific corresponding document changes, including any required replacement entry, in the proposal so approval of the complete proposal also authorizes those named edits. General authorization of other work does not authorize incidental document changes.

For corrections to recorded facts, defaults or external configuration instructions, present the specific proposed changes and supporting evidence for express user approval before editing. Verify relevant facts and preserve complete necessary operating knowledge, specific limitations and exact software-read contracts. Report misplaced material and its proper owner; preserve unique useful information until its transfer or retirement is authorized. Follow `document-standards/README.md` for shared preservation and routing rules. Do not backfill historical selection discussions or replacement histories merely to populate a new section.

## Software-Read Contracts

Preserve every exact software-consumed heading, label, value line, path or marker, including uniqueness, position and format requirements. Do not replace a consumed text line with a table or introduce examples that a parser could mistake for live values. Before changing a reader-sensitive contract, renaming, relocating or retiring an existing document, check real readers, their callers, applicable regressions, failure behavior and references; preserve factual and reader contracts through any separately authorized migration. Do not silently create another active copy or change ownership while consumers depend on the existing owner. Project-specific literals and mandatory values belong to the project's authoritative Design, code and governed document, not this reusable standard.

## Copy-Ready Template

Populate the following during approved project setup. The factual sections start empty; do not invent technologies, environments or defaults. Keep the prescribed wording unchanged.

```markdown
# Project Technology and Environment

Project: [Project name]

## Document Anti-Drift

This document owns the project's established technologies and their roles, target and development environments, consequential technical implications, necessary operating and external configuration knowledge, and meaningful technology replacements with their engineering rationale. Keep general coding rules in their instruction owners, product behavior and User Agreements in Intended Behavior, implementation and navigation in code and code maps, and detailed investigation, troubleshooting and proof history in their evidence owners.

Consult `document-standards/project-technology-and-environment-document-standard.md` before formulating, proposing, or making changes; after initial setup, obtain the user's express approval of the specific document changes, including corrections, whether separately or as part of an approved technology or environment change. Verify relevant facts, preserve established information and exact software-read contracts, and do not add, remove, or condense material incidentally.

## Engineering Anti-Drift

Develop and verify software for the established target environments. Do not introduce compatibility, portability, abstraction or testing solely to accommodate hypothetical devices, platforms or environments. Changes to the established targets require explicit discussion and user approval.

Preserve separately established future-compatibility obligations; they do not authorize implementing additional targets or future functionality.

## Technology Stack

None currently.

## Target Environments

None currently.

## Development Environment

None currently.

## Configuration a Clone Does Not Carry

None currently.

## Technology Changes with Rationale

None currently.
```

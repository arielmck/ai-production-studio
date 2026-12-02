# Design Intended Behavior Document Standard

Use this standard for each project or journey `design-intended-behavior.md`. Intended Behavior is a living Design document for both the human and coding agents. It develops the project's purposes and intended functionality from rough ideas through increasingly precise Design, implementation, verification and later improvement. **Usefulness governs its content, detail and organization.**

Human-facing purposes and intended behavior remain in the document throughout its life, subject to deliberate revision. Brainstorming, questions, alternatives, technical details and evidence expand, evolve or retire as their usefulness changes. There is no prescribed number, name or order of Design passes, and no numbered journey-extension system. New functionality becomes part of the current Design.

Consult `design/README.md` for project workflow, authorization, completion and the complete User Agreement rules. This standard does not change any human agreement or authorize edits to existing documents. Consult `document-standards/README.md` for shared preservation and permission rules.

## Required Document Anti-Drift

Use the following exact wording as the first section after the title and metadata. Preserve software-dependent placement and literal contracts.

```text
This document owns intended human-visible behavior, approved design decisions and active questions, current-design User Agreements and their Design consequences, and technical guidance for implementation and verification; consult `document-standards/design-intended-behavior-document-standard.md` before formulating, proposing or making changes, and keep detailed history, debugging and recovery records, lessons, general process rules and code navigation with their proper owners.

Do not remove or condense established content except through an explicitly authorized change or the standard's defined lifecycle, and never shorten technical detail still needed for planned or active design, implementation, verification or revision. Current User Agreements govern the existing approved design, but do not restrict alternatives proposed or considered when revising that design; they remain in force for the existing design until the user changes or withdraws them. Earlier techniques and architectures do not bind later revisions. Reconcile Design after each verified layer, but retain useful technical and investigative material until the affected behavior demonstrably works; subsequent authorized reconciliation may remove redundant mechanics reliably shown by code and tests while preserving intended behavior, approved constraints and knowledge they cannot recover.
```

## Document structure

Begin with the title, project identity, journey identity when applicable, and Document Anti-Drift. Follow with a concise Human Summary describing the intended functionality and its purposes. Do not repeat general instructions about writing the document in that summary.

Give each distinct behavior or genuinely related family its own recognizable section. Begin with the human-understandable intent and expected result; place supporting technical detail alongside it. Organize shared behavior and shared technical guidance once, in a clearly scoped location. Each behavior identifies the shared sections that govern it, without repeating their requirements. Use prose, lists, tables, scenarios, diagrams or other forms that actually help; no prescribed behavior fields or coding-agent appendix are required.

Describe the initiation or trigger, human purpose, observable result, preservation and failure boundaries to the extent relevant. Triggers may be human actions, scheduled conditions, other features or events. Results may be seen, heard, felt or otherwise perceived. For menu-driven behavior, record the exact current target menu hierarchy, labels, accelerator keys, separators and dynamic placeholders. For other interfaces, describe the actual controls and actions with equivalent relevant specificity. Identify drafts as drafts. Do not invent an interface for shared or automatic behavior.

Maintain a permanent `## Open Questions` section even when empty. Use `None currently.` when no unresolved question needs listing. This does not imply readiness, approval or completion. Keep detailed questions and brainstorming with the behavior they concern; the document-wide section may briefly identify and point to those questions rather than duplicate their reasoning. Record answers in their authoritative behavior sections and remove resolved questions from the list.

The Human Summary and Open Questions are permanent sections. Other behavior and shared sections develop according to the project. Keep any established permanent section when empty, stating `None currently.`, `None yet.` or `Not applicable.` as appropriate. Do not manufacture sections or content merely to fill an example. Current Status belongs with individual behaviors when useful; no document-wide status display is required. Use established project status meanings when recording status, and distinguish decisions from implementation and verification.

## Developing and reviewing Design

Develop Design through as many passes as useful, across the entire document, a behavior or related behaviors. Different parts may be at different levels of detail. Rough ideas may coexist with implemented behavior; return to any part whenever refinement is worthwhile. Working checklists may be derived from Design for a pass or a bounded implementation, normally in a separate working artifact or prompt rather than as permanent document administration. Keep them only while useful; reconcile changed requirements in the authoritative Design.

Clearly distinguish approved behavior, current implementation, tentative proposals, unresolved decisions, prototype evidence and deliberately deferred possibilities. Use `BRAINSTORM` in headings or local labels when it helps preserve exploratory thinking; such material does not become authority through detail or confidence. Use `REVIEW NOW` where it usefully identifies the current review scope. Neither marker grants approval or implementation authorization. Reassess brainstorms when their behavior receives deliberate Design attention, preserving useful alternatives and changing their designation as appropriate. Existing explicit authority boundaries remain in force until reconciled through authorized work.

Human descriptions and technical Design may evolve together; technical instructions must not invent a missing human decision. Before authorizing bounded implementation, settle the human decisions on which that work depends and make its intended result, constraints and required proof sufficiently precise for a coding agent to implement from the document and its explicit authoritative references without guessing or relying on conversation memory. Unrelated unfinished topics need not block it. An expressly authorized prototype may precede settled Design but remains evidence, not approval of finished behavior. Do not turn an intentional conditional requirement into an unconditional one merely to remove tentative wording.

Keep the technical guidance that is useful for current or planned work: implementation sequence and stopping boundaries, existing behavior and proven mechanisms to reuse, constraints, assumptions, evidence and its limits, verification, allowed scope and prohibited adjacent changes. Use the applicable project engineering rules rather than repeating them. Keep code navigation with its existing code map or other owner, and general procedures with their governing owners. A separate implementation prompt is optional; when used, it derives from the current authoritative Design.

## Authority, preservation and reconciliation lifecycle

Approved intended human-observable behavior, continuing approved decisions and constraints, and effective User Agreements govern current implementation. Follow the complete User Agreement rules in `design/README.md`, including individual approval, placement, entry boundaries and reconciliation. The UA contains the human agreement; the owning Design records the related software responsibilities and remaining protections. Current UAs remain binding on the existing design until changed or withdrawn by the user, but do not restrict alternatives considered for a revision. Considering an alternative does not authorize violating an effective agreement.

An earlier technique, architecture or technical instruction is not permanently binding merely because it appears in Design. Preserve all detail still needed for planned or active Design, implementation, verification or revision. Do not condense or remove established information incidentally or for brevity alone.

After each verified layer of work, reconcile the affected Design through its authorized lifecycle. Correct conflicting or stale statements about the affected behavior, resolve material human decisions with the user, and record the actual approved result and truthful proof scope. Distinguish current authoritative Design from retained investigations and alternatives. Follow the existing project completion and verification requirements in `design/README.md` and its routed owners.

Retain useful technical detail, investigative material and alternative approaches until the affected behavior has been implemented and demonstrated to work as intended. Selecting an approach or verifying an intermediate layer does not by itself make this material obsolete. When the affected behavior demonstrably works, follow the historical-material evaluation and user-approval requirements in `document-standards/README.md`.

Through authorized reconciliation, retire superseded proposals while preserving continuing-value knowledge and consequential reasons for their rejection or replacement. Remove redundant descriptions of mechanics only when current code and tests reliably supply the information (including relevant comments in the code) and no continuing guarantee or valuable knowledge is lost. Preserve enduring purposes, intended behavior, approved constraints, effective UAs, consequential rationale, rejected approaches and why, non-obvious hazards, tradeoffs, proof limits and technical guidance still needed. Preserve unique information until authorized relocation or removal; put reusable knowledge in its appropriate durable owner. Repeat this lifecycle after later revisions, without pruning unrelated sections.

Detailed implementation history, conversation transcripts, debugging and recovery records, and general lessons belong with Git or their appropriate evidence and knowledge owners, not in a permanent Design archive. Where historical material still needs review to recover useful knowledge, explicitly designate it `TEMPORARY — Harvest Useful Knowledge, Then Delete`. Such material has no current Design authority merely because it is retained. Through one or more authorized reviews, harvest continuing-value knowledge into its proper owner before deleting the remainder. Do not interpret this designation as automatic deletion permission or as authorization to reorganize an existing document. Where readers are instructed to stop at a particular heading, keep current Design and Open Questions before that heading and retained historical material awaiting harvesting after it.

Apply the full structure when creating a document. An ordinary authorized behavior revision applies the standard to the affected sections only; it does not authorize document-wide adoption or reformatting. Bring existing documents into the permanent Human Summary and Open Questions structure through their own authorized document reconciliation. Designate existing historical material for harvesting only through an authorized historical-material review. Do not reformat unrelated completed work solely to match a newer document shape. Preserve exact software-read text, paths, headings and markers; reconcile affected readers and references when an authorized change alters their contracts.

## Copy-Ready Template

```markdown
# design-intended-behavior.md

Project: [Project]
Journey: [Journey, when applicable]

## Document Anti-Drift

This document owns intended human-visible behavior, approved design decisions and active questions, current-design User Agreements and their Design consequences, and technical guidance for implementation and verification; consult `document-standards/design-intended-behavior-document-standard.md` before formulating, proposing or making changes, and keep detailed history, debugging and recovery records, lessons, general process rules and code navigation with their proper owners.

Do not remove or condense established content except through an explicitly authorized change or the standard's defined lifecycle, and never shorten technical detail still needed for planned or active design, implementation, verification or revision. Current User Agreements govern the existing approved design, but do not restrict alternatives proposed or considered when revising that design; they remain in force for the existing design until the user changes or withdraws them. Earlier techniques and architectures do not bind later revisions. Reconcile Design after each verified layer, but retain useful technical and investigative material until the affected behavior demonstrably works; subsequent authorized reconciliation may remove redundant mechanics reliably shown by code and tests while preserving intended behavior, approved constraints and knowledge they cannot recover.

## Human Summary

[Human-facing purposes and intended functionality.]

## [Behavior or related behavior group]

[Human-readable intent, followed by the evolving Design needed for this behavior. Add behavior sections as needed.]

## Open Questions

None currently.
```

The example behavior heading is illustrative, not a permanent placeholder: omit it until an actual behavior is identified. Omit the Journey metadata for a project-level document. Add shared sections or local review labels when useful.

# README — Design

## Document Anti-Drift

This guide describes the reusable Design systems and conventions established for Production Studio projects and identifies their project-local owners and supporting mechanisms; it also routes Design workflow and completion for Studio’s own governed documents. It does not contain individual User Agreements or project-specific Design decisions. Descriptions of reviewed project-local conventions explain the system; the applicable project-local owners govern its operation. Extend it through authorized work, preserving established guidance and distinguishing reviewed starting material from proposed improvements.

## Purpose

Make the Studio's Design systems and their authority intelligible, so humans and agents can find the applicable local conventions, develop and reconcile Design correctly, and reuse useful project foundations without duplicating governing decisions. The repository-root `README.md` identifies the Studio's main documents and when to consult them.

## User Agreements

User Agreements exist only when the user has explicitly agreed to do something, refrain from doing something, handle something manually, or accept a software limitation, and that agreement materially changes how the software should be designed or what it must handle. If the software would be designed the same way without the agreement, it does not qualify as a User Agreement.

An agreement may enable a simpler or different design, reduce necessary safeguards or automation, or remove unnecessary detection, retries, recovery or other machinery. An accepted limitation may concern an event the user did not cause; what matters is what the user knowingly accepts, not who caused the event.

### Responsibilities and organization

AI Production Studio's `design/foundations.md` → `UA — User Agreement` defines the foundational concept. The complete project-local conventions are established in Project Template (`project-template/design/README.md` → `User Agreements`) and inherited by each new project. Each project's own `design/README.md` → `User Agreements` governs its use of UAs; projects may deliberately adapt their local conventions without automatically changing other projects or Project Template.

Actual UAs live beside their governed behavior in `design/project/design-intended-behavior.md` or `design/journeys/<journey>/design-intended-behavior.md`. The UA entry contains only the human agreement. The owning behavior Design records the related behavioral boundary: what the software need not do because of the agreement and what it must still do. Each distinct Design decision that relies on a UA cites its identifier at the owning boundary.

The established identifier format is `UA-<repository>-<owner>-<three-digit-number>`. Each project records its own repository number and stable owner-to-file mappings in its Design README. This is not a registry of individual agreements. Project Template supplies the initial conventions; it does not supply actual human agreements.

### Lifecycle and safeguards

- **Discover and propose:** Identify a possible human commitment or accepted limitation that materially changes software responsibilities. Consult the relevant Design, complete applicable UAs and local conventions before proposing or relying on an agreement. Explain the proposed human responsibility or accepted outcome and its practical Design consequence.
- **Approve and record:** Obtain deliberate approval for each individual agreement, then record it in the user's first person beside the behavior it governs. Record the software consequence separately in the owning Design.
- **Consult and apply:** All coding agents consult the relevant current authoritative Design and complete applicable User Agreements before dependent conclusions, including substantive investigations, Design assessments, Advisory work and proposed decisions. Each investigator, including subagents and forks, establishes these sources independently under the shared Engineering Rules consultation requirements. An agreement remains in force for the existing approved Design until the user changes or withdraws it; it does not prevent exploring a better approach.
- **Verify and reconcile:** Preserve effective agreements and their Design consequences during verified Design reconciliation. Maintain current references when an agreement is moved, renumbered or removed. Where installed, the project's Intended Behavior document standard governs its document lifecycle and preservation obligations. The project-local UA conventions govern preservation of effective agreements and their Design consequences regardless of whether that standard has been installed.
- **Commit checking:** The project-local `.githooks/commit-msg` checks applicable `UA impact:` records when an Intended Behavior owner file is staged or an existing Design reconciliation trigger applies. It checks record presence, form, identifier shape and staged owner files; it does not establish informed approval, semantic correctness or complete and truthful reconciliation. Those remain human and agent review responsibilities. The hook must be enabled in each clone using `git config core.hooksPath .githooks`.

### Project-local implementation

Project Template supplies the reviewed starting guidelines, relevant agent instructions, matching Design paths and applicable commit-check mechanism. Each new project owns its copies and its own configuration and verification. Validation runners, including `Run-Checks.ps1` where used, and support scripts belong to the project whose needs they serve. The UA commit check is a Git shell hook, not a separate PowerShell validator. Do not introduce an ongoing script dependency on AutoHotkey, AI Production Studio or another project merely to inherit this system.

AutoHotkey is the mature pilot evidence for this system. Its working guidelines, agreements, instructions and checks remain local. The Pilot-to-Portfolio Review and Promotion Ledger (`../ledgers/pilot-to-portfolio-review-and-promotion-ledger.md`) records review coverage, promotion decisions and verification evidence; BI-014 in `../ledgers/best-ideas-ledger.md` preserves the accepted idea and its value.

## Document Standards and Document Anti-Drift

Document standards define the purpose, contents, useful structure, authority, preservation and lifecycle of recurring documents. Document Anti-Drift puts the document's content and change boundaries at its point of consultation. Agent Anti-Drift in Scope and Purpose protects conceptual direction; Engineering Anti-Drift in Project Technology and Environment protects engineering for established targets. These responsibilities are distinct. Installed wording and observed consultation alone do not prove reliable compliance or reduced drift.

Project Template supplies the reviewed `document-standards/` folder: seven standards, shared README and writing guide. New projects inherit and own their local copies; AI Production Studio also has its own local standards for its governed documents. `ai-production-studio/design/engineering-rules.md` remains the Studio-wide engineering authority; local standards govern their project. Consult the applicable local standard, shared document rules and destination permission before proposing or making a change. Use the copy-ready template to create a governed document; it is not itself approved project-specific Design. No automatic synchronization or operational dependency on AutoHotkey is introduced.

The standards cover Scope and Purpose, Intended Behavior, Project Technology and Environment, optional Agent Code Maps, the ERR-WARN Identifier Registry, Design Retrospective and Project Retrospective Reuse Considerations. Their applicable creation and review lifecycles remain authoritative. AI Production Studio's own `project-acquired-knowledge-library/README.md` governs its KP, INV, TECH and Studio-only AP entries; other projects use their own local Library README for their KP, INV and TECH entries. Consult pertinent Studio APs at the engineering decisions governed by Engineering Rules. Project Template's `design/README.md` supplies the local Design workflow and completion routing, including the established User Agreement conventions. The later integrated New Project design will settle the actual creation sequence and starter contents. The Promotion Ledger records installed components, evidence and provisional ideas for that design.

## Design workflow for Studio's own documents

Use the applicable local standards for Studio Design. Discussion is read-only until a bounded change is authorized; destination permissions still apply. Identify relevant Scope and Purpose, authoritative behavior and owners before choosing a direction. Settle decisions needed for bounded work, obtain applicable implementation authorization, verify the actual result, reconcile affected Design under its standard and checkpoint verified work. Follow `engineering-rules.md` → `Preserve requirements through design and completion` at material revisions and completion. Review complete applicable Intended Behavior, shared and adjacent requirements and actual proof before declaring a journey or independently completable feature finished. Unresolved required behavior remains unfinished. Retrospective and reuse reviews occur only as the applicable standard and the user's designation authorize; ordinary work does not initiate them. Keep rules, evidence and postponed work with their existing owners. This does not establish the future New Project workflow.

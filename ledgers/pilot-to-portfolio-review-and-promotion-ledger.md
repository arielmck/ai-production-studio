# Pilot-to-Portfolio Review and Promotion Ledger

## Document Anti-Drift

This ledger records the coverage, decisions, results and evidence of deliberately selected Pilot-to-Portfolio reviews, from improving the AutoHotkey pilot through discovery and promotion into AI Production Studio and Project Template, and provides a temporary Working Considerations space for active topics. It does not own operative guidelines, individual User Agreements, technical implementation instructions, or the broader project-end retrospective; keep those with their respective authoritative owners. Preserve established review coverage and verified results, distinguish proposals and outstanding work from completed promotion, and update entries through authorized work on the applicable topic.

## Purpose

Know which parts of the AutoHotkey pilot have been deliberately reviewed and improved, which documents and mechanisms have been examined, what has been promoted for future projects, and what has not yet been covered. Use this record to avoid repeating completed reviews and to inform later reviews, including the separate project-end review.

## Review and promotion stages

Record each deliberately selected topic under the following three stages, with an optional temporary Working Considerations section. Identify specific files, sections, mechanisms and dependencies where they establish meaningful coverage; record decisions and evidence rather than reproducing the operative material or a conversation transcript.

1. **Perfect the pilot:** Record the original purpose, reviewed scope, significant improvements, settled decisions and evidence that the pilot work is complete.
2. **Discover the completed system:** Record the lifecycle, relevant owners, agent consultation paths, mechanisms, checks, dependencies and limits established through source investigation. Distinguish what was actually examined from what remains unverified or outside scope.
3. **Promote and improve:** Record approved destinations, project-local adaptations, worthwhile improvements, completed installations and verification, and any remaining scope or blockers. Preserve the working pilot unless a change independently earns its place there. Mark promotion complete only when the agreed result has been installed, verified and reconciled.

Each active topic may contain a temporary `Working Considerations` section after its three stages. This is a flexible working space for important thoughts that emerge during pilot refinement, discovery and promotion.

Include whichever categories are useful: Settled Decisions, Open Questions, Outstanding Considerations, Discovered Ideas and Discovered Process Improvements. Distinguish established decisions from possibilities still being explored. Do not turn every consideration into an implementation requirement or duplicate an established authoritative decision.

Incorporate agreed process improvements into their appropriate owners as soon as they are recognized and accepted. Record deliberately postponed work in AutoHotkey's Deferred Work Ledger when it is postponed.

Before completing the topic, resolve its remaining considerations, preserve continuing-value conclusions through the appropriate owners and their existing permissions, and record what was accomplished. Remove Working Considerations when every item has been appropriately resolved.

The Best Ideas Ledger owns accepted fundamental ideas and their enduring value; the Deferred Work Ledger owns deliberately postponed work. This ledger records review and promotion coverage and holds temporary considerations within active topics, not a second permanent work queue or rulebook. Topic-by-topic promotion does not activate the separate project-end retrospective or unrelated deferred reviews.

## User Agreements (UAs)

**Status as of 2026-11-30:** First Pilot-to-Portfolio topic. Pilot refinement, discovery and promotion complete for the current Windows development environment. The transferred Git enforcement was verified in a disposable representative project; agent consultation and other-platform execution limits are recorded below.

### 1. Perfect the pilot — complete

**Purpose:** Enable simpler, more reliable software by explicitly agreeing on human responsibilities, non-actions, manual correction or accepted limitations that materially affect Design.

**Reviewed and refined:** Qualification, individual approval, first-person wording, scope and exceptions, location and identifiers, the distinction between human agreements and software Design consequences, preservation, maintenance, movement, renumbering and commit reconciliation. Existing AutoHotkey agreements and their governing Design were reconciled with the Design README and Intended Behavior standard. Mandatory UA categories and the separate `Design consequence` field were eliminated; software consequences remain in the applicable behavior Design.

**Completion evidence:** The former D-121 reconciliation was reported completed and its Deferred Work entry deleted. The current AutoHotkey `design/README.md` → `User Agreements` and `document-standards/design-intended-behavior-document-standard.md` contain the resulting conventions and lifecycle protections. CBI-014 was accepted as BI-014 in AI Production Studio; the AutoHotkey candidate ledger retains the promotion reference. The accepted concept is already recorded; the detailed system has been promoted through stage 3.

### 2. Discover the completed system — complete for the selected transfer

Claude and Codex independently examined the current UA lifecycle and reported the following coverage on 2026-11-30. These are source-inspection findings, not a fresh execution of every check.

| Reviewed owner or mechanism | Established responsibility / coverage |
| --- | --- |
| AutoHotkey `design/README.md` → `User Agreements` | Detailed project-local rules from qualification and approval through identifiers, maintenance and commit records. |
| AutoHotkey project and journey `design-intended-behavior.md` files | Actual human agreements and separately recorded Design consequences; project and journey ownership. Individual agreements stay with AutoHotkey. |
| AutoHotkey `document-standards/design-intended-behavior-document-standard.md` | Consultation routing, binding authority, preservation and verified Design reconciliation. Broader standard review and promotion remain separate. |
| AutoHotkey `CLAUDE.md`, `AGENTS.md`; AI Production Studio `design/implementation-rules.md` | Existing agent consultation and decision-grounding paths. Claude has a specific project-local UA grounding instruction; equivalent early Codex consultation has not been established. |
| AutoHotkey `.githooks/commit-msg` | Shell-based commit checkpoint checks required `UA impact:` records, format, identifier shape and staged owner paths, including both owners of a move. It does not prove human consent, semantic accuracy or complete reference reconciliation. Its UA trigger also depends on existing Design reconciliation triggers. |
| AutoHotkey `test-regressions/Run-Checks.ps1` and `test-regressions/journey-handoff/Test-Regression-Handoff-Git-State.ps1` | PowerShell runner warns about missing hook configuration; existing regression exercises refusal for missing required records and acceptance with both reconciliation records. No separate UA PowerShell validator was identified. Full coverage of every UA record form was not established by that regression. |
| AutoHotkey Handoff generator, code and regression citations | Existing consumers of UA identifiers and commit-record labels; no transfer of AutoHotkey-specific product behavior is required. |
| AI Production Studio Foundations, Best Ideas Ledger, implementation rules, Scope and Purpose, and related architecture | Concept, rationale, current authority routing and shared-versus-local ownership wording examined. |
| Project Template tracked files, README, setup guidance, behavior documents and agent instructions | At initial discovery, the template lacked UA rules, hook and standard; behavior filenames did not match the working UA owner paths, and Claude instructions lacked AutoHotkey's UA grounding section. Subsequent installation and remaining differences are recorded in stage 3. |

**Subsequent discovery:** Codex source-checked the existing shell hook and its reusable reconciliation core, confirmed shell syntax, and found no need for new permanent PowerShell specifically for UA operation or verification. Claude examined the directly affected template and AI Production Studio documentation, naming, routing and permissions. Behavioral proof of the transferred hook was subsequently established in stage 3.

**Coverage limits:** Global Codex instructions and other product project repositories were not inspected in the bounded investigation. No general PowerShell suite, support-code architecture, Design reconciliation system or document-standard system was reviewed for promotion beyond its relationship to UAs.

### 3. Promote and improve — complete

**Settled direction:** AutoHotkey retains its complete local UA system. AI Production Studio describes the reusable system; Project Template supplies independently owned starting guidelines and mechanisms. The new project initializes its repository number, inherits the `project` owner name, and establishes a journey owner when its first UA is created. No individual AutoHotkey agreements or ongoing cross-repository script dependencies are inherited.

| Destination / component | Completed transfer |
| --- | --- |
| AI Production Studio Design README and Foundations | Description installed (`9d52e92`); Foundations UA routing reconciled (`89095c9`). BI-014 and its originating CBI pointer remain accurate and unchanged. |
| Project Template Design README | Complete pilot UA conventions installed (`0eb92d9`), with repository-number placeholder and initial project owner mapping; permanent per-clone activation and production-path instructions added in `7c893ee`. |
| Project Template setup and navigation | `getting-started.md`, root README and `journey-agent-code-map.md` reconciled; project behavior file moved to `design/project/design-intended-behavior.md`; protected sample journey Scope and Purpose reference corrected. The obsolete journey behavior file was deliberately deleted, not recreated. The promotion criteria permit evidence-supported agent-specific instructions. |
| Project Template `CLAUDE.md` | Exact pilot Claude-only Design/UA grounding installed, preserving `@AGENTS.md` first. No `AGENTS.md` change. |
| Project Template `.githooks/commit-msg` | Source-compared 180-line shell hook installed (`7c893ee`); SHA-256 `06b4e1d3d926150e23d05e0211df6daa9a888eadfeaeb1e7f712517a162e3462`. Preserves separate Design and UA records, applicable code-only triggers, Intended Behavior owner checks and Deferred Work entry-removal detection. Project-specific behavior paths are configured directly in the hook; no new framework or permanent PowerShell. |
| Intended Behavior standard | Existing UA consultation, authority and preservation requirements remain in the pilot and are to be carried forward during D-122. No interim standard or redundant pointer lines were added. |
| AutoHotkey | Existing UA guidelines, individual agreements, instructions, checks and mechanisms retained unchanged. |

**Verification:** Claude reported 12 of 12 actual Git commit attempts passed in a disposable repository built from the installed template files, with Git for Windows and locally configured hook activation. The first Intended Behavior commit without a UA record was refused and accepted with a valid creation record; root-file commits required each record independently; a directory-file commit required both records and accepted a named-file Design record; a UA move refused an unstaged destination and accepted both owners staged; Deferred Work entry removal required both records; an unrelated README commit required neither. Refusals preserved HEAD and staged work; accepted commits retained the records. The fixture was removed. Installed wording and script hash were verified, shell syntax passed, and navigation was checked. The default `support-code/` trigger was not separately exercised. The hook provides structural enforcement, not proof of consent or semantic reconciliation.

The final independent completeness review identified a missing verification requirement for project-specific production-path configuration. The permanent UA guidelines and project setup instructions now require this verification before relying on the configuration.

**Proof boundaries:** Execution was verified on Windows only, not macOS or Linux. The Claude grounding instruction was installed and source-compared, not empirically tested in a fresh agent session. Equivalent early Codex consultation remains unestablished; broader instruction-delivery assessment remains with D-080. No broader PowerShell, code-map, Deferred Work or document-standard system was promoted by this topic.

**Remaining matters outside this promotion:** D-059 retains the project-end evaluation, including reconciliation of the retrospective's agent-neutral-only promotion gate; D-085 retains Deferred Work promotion and its hook-path dependency; D-122 retains document-standard promotion and the starter-document decision; D-123 retains broader reference review, including the protected AI Production Studio Scope and Purpose contradiction when that document is separately reviewed. Continuing process improvements were incorporated into the human working charter (through version 8), including integrated lifecycle discovery, transfer-specific review and reliable delivery of scripts. No temporary Working Considerations remain for the completed topic.

## Document Standards

**Status:** Pilot refinement underway under D-122. Portfolio promotion has not begun.

### 1. Perfect the pilot — underway

**Purpose:** Establish a coherent, useful document-standard system that helps coding agents develop and maintain excellent software while preserving valuable knowledge and minimizing unnecessary documentation administration.

**Completed:** Scope and Purpose and Intended Behavior standards have been revised and installed. The five Scope and Purpose documents have been reconciled. The established UA protections remain unchanged.

**Underway:** Technology and Environment reconciliation, adoption of the revised Intended Behavior standard in existing documents, and assessment of remaining standards.

### 2. Discover the completed system — not complete

Complete the integrated discovery of the resulting document-standard system after pilot refinement. Reuse established D-103 and D-122 evidence rather than repeating completed investigations.

### 3. Promote and improve — not started

**Settled destination:** After D-122 is complete, the user intends to promote the document-standards folder into AI Production Studio and Project Template.

Preserve the established UA protections and adapt project-specific content appropriately.

Document Standards and Document Anti-Drift are carryforward candidates for deliberate Best Ideas acceptance during promotion.

Actual promotion requires separate authorization.

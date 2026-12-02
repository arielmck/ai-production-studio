# Pilot-to-Portfolio Review and Promotion Ledger

## Document Anti-Drift

This ledger records the coverage, decisions, results and evidence of deliberately selected Pilot-to-Portfolio reviews, from improving the AutoHotkey pilot through discovery and promotion into AI Production Studio and Project Template, and provides a temporary Working Considerations space for active topics and clearly provisional component-specific brainstorming for later integrated Studio design. It does not own operative guidelines, individual User Agreements, technical implementation instructions, or the broader project-end retrospective; keep those with their respective authoritative owners. Preserve established review coverage and verified results, distinguish proposals and outstanding work from completed promotion, and update entries through authorized work on the applicable topic.

## Purpose

Know which parts of the AutoHotkey pilot have been deliberately reviewed and improved, which documents and mechanisms have been examined, what has been promoted for future projects, and what has not yet been covered. Use this record to avoid repeating completed reviews and to inform later reviews, including the separate project-end review.

## Review and promotion stages

Record each deliberately selected topic under the following three stages, with an optional temporary Working Considerations section. Identify specific files, sections, mechanisms and dependencies where they establish meaningful coverage; record decisions and evidence rather than reproducing the operative material or a conversation transcript.

1. **Perfect the pilot:** Record the original purpose, reviewed scope, significant improvements, settled decisions and evidence that the pilot work is complete.
2. **Discover the completed system:** Record the lifecycle, relevant owners, agent consultation paths, mechanisms, checks, dependencies and limits established through source investigation. Distinguish what was actually examined from what remains unverified or outside scope.
3. **Promote and improve:** Record approved destinations, project-local adaptations, worthwhile improvements, completed installations and verification, and any remaining scope or blockers. Preserve the working pilot unless a change independently earns its place there. Mark promotion complete only when the agreed result has been installed, verified and reconciled.

During Pilot-to-Portfolio, use the topic records together as the inventory of completed building blocks for later integrated Studio and New Project design: what was promoted, where, why, evidence and limitations. A topic may retain a `BRAINSTORM — Later integrated new-project design` section with promising ideas, current intentions, alternatives and questions for later reconsideration. These are provisional thinking at that point in the pilot, not fixed decisions, operative rules, a final or exhaustive checklist, or authorization to implement. Use the existing topic records, not a second checklist or ledger. The Deferred Work entry for the later integrated design points to these records and owns the postponed work. At that later review reconsider the ideas against current evidence and the entire system, preserve approved decisions in their owners and retire superseded brainstorming.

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

**Status:** Pilot refinement and integrated discovery complete; component promotion approved in direction and prepared for review. Installation, verification and final completeness confirmation are not yet recorded. Full Studio and New Project design remains separately deferred.

### 1. Perfect the pilot — complete

**Purpose:** Establish a coherent, useful document-standard system that helps coding agents develop and maintain excellent software while preserving valuable knowledge and minimizing unnecessary documentation administration.

| Component | Disposition and evidence |
| --- | --- |
| Scope and Purpose | Revised standard `4f1932c`; five documents reconciled `548c9fa`; stable purpose, precise boundaries, file-specific permission and manual Project Source refresh retained. |
| Intended Behavior | `50e39ee`, `a40cc79`, `b6e9a66`; four documents reconciled `080a4aa` retaining all 73 UAs and Anti-Drift copies, current menus, Human Summary and Open Questions, and useful technical detail. Obsolete baseline, extension, checklist and review-stop structures retired. INV-013B (`4adaa18`) preserves evidence, not effectiveness claims. |
| Project Technology and Environment | `38bc66d`: seven sections, Engineering Anti-Drift, established facts and reader contracts; speculative compatibility section retired. TECH-017 retains credential-handling knowledge and limits. |
| Project ERR-WARN Identifier Registry | `51604d5`: platform-neutral reporting-condition and diagnostic-access registry; first identified report creation trigger; existing logging, privacy, identifiers and retention unchanged. Registry/code regression remains pilot-local evidence. |
| Agent Code Map | Retained conditional standard and filename; no new maps, rename or redesign. Wider discovery and reuse review stays separate. |
| Design Retrospective | `87b7da5`, `9b0ebdb`: project/journey scope, Human Summary, flexible evidence-backed contents and designated review; prescribed Anti-Drift copies verified identical. Preliminary findings not evaluated; substantive project-end review remains deferred. |
| Project Retrospective Reuse Considerations | Rename `64f1f45`, Template references `b7bb8b2`; revised standard `5b3aada`, no predetermined candidate categories or running reuse log; designated near-end review after relevant work works. |
| Shared README and writing guide | `a51efa9`, `b6e9a66`, `6015047`: retired filename-based applicability; preserve useful investigation until affected behavior demonstrably works, proactively recommend dispositions for user approval, distinguish shared application rules from prescribed Anti-Drift derivation; consult before proposing edits and check destination permissions. INV-013A, INV-013B and INV-014 preserve evidence and limits. |
| Library interface | KP, INV and TECH; RECIPE retired from active conventions; AutoHotkey `551edbd`, Studio `78a3561`, Template `21aee20`. The local Library README already owns the record formats and admission rules. |

**Evidence limits:** Pilot revisions and reconciliations were reported installed and committed. Bounded Claude consultation was observed. The truncation measurement (905 of 1,599 examined Codex whole-file shell reads) does not establish Claude native Read truncation or reliance on delivered material. Installation and observed consultation do not prove dependable compliance, reduced drift, cross-project effectiveness or measured savings. Substantive retrospective evaluation and further authorized historical-material dispositions remain separate.

### 2. Discover the completed system — complete for the selected component

Independent Claude and Codex reports dated 2026-12-01 inspected the current standards, complete D-122, applicable Design/UA rules, destination inventories, affected instructions and candidate ledgers. ChatGPT reconciled the findings with the supplied current documents. A small non-menu project can use concise Design without premature maps, registry or retrospectives; a larger project can retain detailed shared and journey Design. This was a source-supported lifecycle assessment, not a newly executed future project. The investigations identified missing standards and Design workflow in Template, competing starters, duplicate profile routing, nonexistent checklist references, stale ERR-WARN acquisition guidance, a circular promotion prerequisite and distinct Codex delivery and Deferred Work dependencies. No new validator, universal boilerplate, synchronization or cross-project automation is justified.

**Component boundary:** Collect the document-system building block without finalizing the New Project process. AutoHotkey keeps local owners; Studio owns shared engineering guidance and explanations plus its local standards; Template supplies reviewed local copies for new projects, which may deliberately evolve independently. Present creation conditions and editing permissions remain in force until expressly reconsidered. Earlier project-end promotion criteria do not reopen already promoted components; the substantive D-059 retrospective review remains separate. The protected Studio Scope and Purpose conflict remains D-123's work.

### 3. Promote and improve — installation pending

**Approved direction:** Install all nine `document-standards/` files in Studio and Template from AutoHotkey `6015047`, with reviewed creation/checklist corrections and neutralized AutoHotkey-only Intended Behavior and reuse references. Preserve shared historical-material rules, exact prescribed Anti-Drift, existing UA protections and project-local ownership. Reconcile directly conflicting Template root and Design READMEs, interim `getting-started.md`, questionnaire routing and the expressly authorized narrow AGENTS.md profile correction. Remove the two protected Scope and Purpose starters, obsolete project Intended Behavior starter and sample code map. Supplied starters contain placeholders, not actual behavior, UAs or unique approved project facts; their useful concepts remain in standards and existing profile/assumption owners. Do not finalize replacement starters. Explain the system in Studio's Design README and correct shared ERR-WARN standard acquisition and log example. Preserve the Template UA section, Claude grounding, hook, Library README and configuration contracts. No product code or additional machinery.

**Transfer verification and dependencies:** Compare installed files with reviewed package and exact source; verify prescribed Anti-Drift and unchanged UA guidance, deletion and routing effects, hook identity/activation, applicable existing checks and the component lifecycle. Future projects retain per-clone hook activation and verification of locally adapted production-path patterns. Inherited hook execution evidence is Windows-only and does not prove early consultation. D-080 owns outstanding early Codex Design/UA consultation and shared ERR-WARN delivery/synchronization, including the reported 110-byte headroom and stale NOTICE- rule. D-085 owns the missing Template Deferred Work system and existing hook-path dependency. D-123, D-097, D-059 and D-125 retain their independent scopes. D-127 owns the integrated New Project design. Component completion is not whole-system readiness.

**Best Ideas:** Deliberately accept the three distinct concepts as BI-002, BI-003 and BI-017 with accurate maturity claims. Replace corresponding AutoHotkey CBI entries with references only after the Studio entries exist. Preserve other candidates, BI-014 and its CBI reference.

**Installation evidence:** Not yet established. Record actual repository checkpoints, verified scope, outcomes, remaining check failures and proof limits, the installing agent's completeness self-check and independent confirmation when obtained. Do not mark the component complete until the required installation, proof and confirmation are established.

### BRAINSTORM — Later integrated new-project design

These are our best ideas at this point in the AutoHotkey pilot-to-portfolio stage, not fixed intentions, final answers, the only questions to ask, or a creation checklist. Revisit them with all the collected building blocks and actual experience when the user deliberately turns to the integrated Studio and Project Template design. Component rules presently approved remain in force unless deliberately changed through their owners; the ideas below do not establish new rules.

- New Project journey: establish the appropriate checklist, questions, discussions, sequence and responsibilities for creating a new project from Project Template. Consider the future ownership and contents of `project-creation-questions.md` and `getting-started.md`. Design these together when the collected building blocks are available, not during individual component promotion.
- Setup: the user wants both establishment of a usable project/development environment and consideration of the product user's first-use setup where relevant. Consider the previously envisaged Setup Journey and at least one accomplishment journey; decide the appropriate allocation and sequence later rather than assuming a fixed journey structure.
- Document standards: inherit the complete current `document-standards/` folder, including the shared README and Document Anti-Drift writing guide, regardless of when the individual governed documents are created. Each project owns its inherited local standards and may deliberately evolve them; no automatic synchronization. This is an established component direction, not a new requirement to finalize the creation process now.
- Scope and Purpose: consider creating preliminary skeletons for the project and each journey at the appropriate creation stage. Intended Behavior: consider preliminary outlines for the project and each journey. Decide what can be populated initially, when each document is created, how preliminary wording becomes approved Design, and how Scope and Purpose Project Sources are established and refreshed. Preserve creation from the governing standards rather than maintaining competing starter specifications, unless that settled decision is expressly reconsidered. The skeleton and outline ideas do not themselves authorize empty starters or relax editing permissions.
- Project Technology and Environment and applicable READMEs: the user envisages these in every project. Determine how technology and environment discussions establish their initial contents and how the necessary human and agent routing is supplied without duplicating standards or facts already owned elsewhere.
- ERR-WARN registry: the user envisages every project having a registry. Decide whether initial creation or later creation best serves actual needs. This idea does not change the existing standard's first-identified-report creation condition; any change to that condition requires deliberate reconsideration.
- Agent Code Map: do not create a map automatically for new projects merely because the standard is available. Its applicability remains conditional; the separate engineering-knowledge discovery and reuse review will determine the future of code maps.
- Design Retrospective and Project Retrospective Reuse Considerations: retain their established user-designated review lifecycles, including explicitly authorized earlier Design Retrospective creation or additions. Do not create empty retrospective starters as part of ordinary project creation.
- Code Quality Profile: the eventual ownership and selection process remain undecided. The current Template selection in `AGENTS.md` and definitions in `project-creation-questions.md` are starting evidence. Do not restore a profile section in a Scope and Purpose document contrary to its standard.

Other questions worth exploring:

- Which questions genuinely require human judgment, and which facts, recommendations and comparisons can agents establish independently before asking? How can we confer about important choices, finish setup and begin productive work with less repeated effort?
- How should questionnaires, checklists and preliminary outlines evolve from small tools to larger projects? What should be inherited or created, what can wait until needed, and how can initial Design become established without duplicating specifications?
- How should product first-use and development-environment setup fit together? How can promoted UA, document, Deferred Work, knowledge and other capabilities compose without needless duplication or administration?

Use this and other topic records as a starting point when D-127 is deliberately activated, alongside the actual then-current Studio and Template. No automatic creation, mandatory questionnaire, fixed starter set or new integration machinery is authorized by recording these possibilities.

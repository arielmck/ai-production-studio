# Pilot-to-Portfolio Review and Promotion Ledger

## Document Anti-Drift

This ledger records the coverage, decisions, results and evidence of deliberately selected Pilot-to-Portfolio topics: conceiving excellent future engineering practices, evaluating them against relevant evidence, and instituting the approved practices in AI Production Studio and Project Template. It provides a temporary Working Considerations space for active topics and clearly provisional component-specific brainstorming for later integrated Studio design. It does not own operative guidelines, individual User Agreements, technical implementation instructions, or the broader project-end retrospective; keep those with their respective authoritative owners. Preserve established review coverage and verified results, distinguish proposals and outstanding work from completed promotion, and update entries through authorized work on the applicable topic.

## Purpose

Know which engineering topics have been deliberately examined, what worthwhile future practices have been established, where they have been instituted, and the evidence and limitations of their promotion. Use this record to avoid repeating completed reviews and to inform later reviews, including the separate project-end review.

AutoHotkey is a working pilot and source of engineering experience, not a specification for future projects. Promotion means instituting the best worthwhile future practice, whether or not it resembles an existing AutoHotkey approach. Improving AutoHotkey is not a requirement of promotion.

## Review and promotion stages

Record each deliberately selected topic under the following three stages, with an optional temporary Working Considerations section. Identify specific files, sections, mechanisms and dependencies where they establish meaningful coverage; record decisions and evidence rather than reproducing the operative material or a conversation transcript.

1. **Conceive excellent future practices and challenge them with evidence:** Record the future human purpose, selected scope, worthwhile alternatives, settled decisions and supporting or contrary evidence. Use relevant pilot experience and external engineering knowledge to challenge the proposed future practice. Apply the principle “Engineer for the intended human use, not every technically possible use” in `design/foundations.md` when assessing usefulness and necessary responsibilities. Record any separately agreed pilot refinement where it materially contributes to the result; do not require pilot adaptation merely to promote a topic.
2. **Establish the selected design and installation requirements:** Record the selected future practice, relevant owners, applicability, agent consultation paths, mechanisms, checks, dependencies, representative future use and evidence limits. Distinguish established facts and proof from conceptual coverage, expected benefits and unresolved questions.
3. **Institute, verify and reconcile:** Record approved destinations, applicable project-local adaptations, completed installations and verification, and any remaining scope or blockers. Mark promotion complete only when the agreed future result has been installed, verified and reconciled within its approved boundaries. Preserve the working pilot unless a change independently earns its place there.

During Pilot-to-Portfolio, use the topic records together as the inventory of completed building blocks for later integrated Studio and New Project design: what was promoted, where, why, evidence and limitations. A topic may retain a `BRAINSTORM — Later integrated new-project design` section with promising ideas, current intentions, alternatives and questions for later reconsideration. These are provisional thinking at that point in the pilot, not fixed decisions, operative rules, a final or exhaustive checklist, or authorization to implement. Use the existing topic records, not a second checklist or ledger. The Deferred Work entry for the later integrated design points to these records and owns the postponed work. At that later review reconsider the ideas against current evidence and the entire system, preserve approved decisions in their owners and retire superseded brainstorming.

Each active topic may contain a temporary `Working Considerations` section after its three stages. This is a flexible working space for important thoughts that emerge during conception, investigation and promotion.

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
| AutoHotkey `document-standards/design-intended-behavior-document-standard.md` | Consultation routing, binding authority, preservation and verified Design reconciliation. The broader standard review and promotion was a separate topic; see Document Standards below. |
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
| Intended Behavior standard | Existing UA consultation, authority and preservation requirements remained in the pilot during UA promotion. They were subsequently transferred unchanged through the completed Document Standards promotion (`ea30b2f`, `f5b0a6c`). No interim standard or redundant pointer lines were added during UA promotion. |
| AutoHotkey | Existing UA guidelines, individual agreements, instructions, checks and mechanisms retained unchanged. |

**Verification:** Claude reported 12 of 12 actual Git commit attempts passed in a disposable repository built from the installed template files, with Git for Windows and locally configured hook activation. The first Intended Behavior commit without a UA record was refused and accepted with a valid creation record; root-file commits required each record independently; a directory-file commit required both records and accepted a named-file Design record; a UA move refused an unstaged destination and accepted both owners staged; Deferred Work entry removal required both records; an unrelated README commit required neither. Refusals preserved HEAD and staged work; accepted commits retained the records. The fixture was removed. Installed wording and script hash were verified, shell syntax passed, and navigation was checked. The default `support-code/` trigger was not separately exercised. The hook provides structural enforcement, not proof of consent or semantic reconciliation.

The final independent completeness review identified a missing verification requirement for project-specific production-path configuration. The permanent UA guidelines and project setup instructions now require this verification before relying on the configuration.

**Proof boundaries:** Execution was verified on Windows only, not macOS or Linux. The Claude grounding instruction was installed and source-compared, not empirically tested in a fresh agent session. Equivalent early Codex consultation remains unestablished; broader instruction-delivery assessment remains with D-080. No broader PowerShell, code-map, Deferred Work or document-standard system was promoted by this topic.

**Remaining matters outside this promotion:** D-059 retains the project-end evaluation, including reconciliation of the retrospective's agent-neutral-only promotion gate; the Deferred Work topic records the completed promotion and reconciled hook paths; the subsequent Document Standards topic records completed promotion and retirement of competing starters; D-123 retains the broader reference review. The protected AI Production Studio Scope and Purpose wording contradiction was resolved by the authorized organization revision (6a559b3); D-123's other obligations remain unchanged. Continuing process improvements were incorporated into the human working charter (through version 8), including integrated lifecycle discovery, transfer-specific review and reliable delivery of scripts. No temporary Working Considerations remain for the completed topic.

## Document Standards

**Status:** Pilot refinement, integrated discovery, component installation, verification and final completeness reconciliation complete. The component was installed on 2026-12-01; the final independent confirmation and resulting record reconciliation are recorded below. Full Studio and New Project design remains separately deferred.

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

### 3. Promote and improve — complete

**Approved direction:** Install all nine `document-standards/` files in Studio and Template from AutoHotkey `6015047`, with reviewed creation/checklist corrections and neutralized AutoHotkey-only Intended Behavior and reuse references. Preserve shared historical-material rules, exact prescribed Anti-Drift, existing UA protections and project-local ownership. Reconcile directly conflicting Template root and Design READMEs, interim `getting-started.md`, questionnaire routing and the expressly authorized narrow AGENTS.md profile correction. Remove the two protected Scope and Purpose starters, obsolete project Intended Behavior starter and sample code map. Supplied starters contain placeholders, not actual behavior, UAs or unique approved project facts; their useful concepts remain in standards and existing profile/assumption owners. Do not finalize replacement starters. Explain the system in Studio's Design README and correct shared ERR-WARN standard acquisition and log example. Preserve the Template UA section, Claude grounding, hook, Library README and configuration contracts. No product code or additional machinery.

**Transfer verification and dependencies:** Compare installed files with reviewed package and exact source; verify prescribed Anti-Drift and unchanged UA guidance, deletion and routing effects, hook identity/activation, applicable existing checks and the component lifecycle. Future projects retain per-clone hook activation and verification of locally adapted production-path patterns. Inherited hook execution evidence is Windows-only and does not prove early consultation. D-080 owns outstanding early Codex Design/UA consultation and shared ERR-WARN delivery/synchronization, including the reported 110-byte headroom and stale NOTICE- rule. The completed Deferred Work topic records the installed local systems and reconciled hook paths. D-123, D-097, D-059 and D-125 retain their independent scopes. D-127 owns the integrated New Project design. Component completion is not whole-system readiness.

**Best Ideas:** Deliberately accept the three distinct concepts as BI-002, BI-003 and BI-017 with accurate maturity claims. Replace corresponding AutoHotkey CBI entries with references only after the Studio entries exist. Preserve other candidates, BI-014 and its CBI reference.

**Installation evidence:** Installed on 2026-12-01 by Claude from the Codex-reviewed v2 package (manifest SHA-256 `fa288ea381657d4f21bfe149ef8fe99a8919442f5ba2e6f51bb75431643950b7`): AI Production Studio `ea30b2f` (13 files), Project Template `f5b0a6c` (18 files, including the four deletions) and AutoHotkey `a5fb6c0` (5 files). All 38 manifest operations matched their reviewed baselines before writing and their reviewed results afterward, and the three unchanged AutoHotkey source files matched. In every installed standard the prescribed Document Anti-Drift matches its copy-ready template, and the five AutoHotkey Scope and Purpose documents still match their prescribed wording. Project Template's User Agreements section, commit hook (SHA-256 `06b4e1d3d926150e23d05e0211df6daa9a888eadfeaeb1e7f712517a162e3462`), `CLAUDE.md` and Library README are unchanged; the hook was not re-executed. The existing project-conventions check gave the same result before and after installation: checks 1–7, 8a and 8b pass; check 8c fails because Codex's synchronized copy of the shared implementation rules (8,596 bytes) lacks the current ERR-WARN and agent-evolution rules (AI Production Studio's synchronized text: 18,806 bytes before and 18,828 after the reviewed ERR-WARN routing change). D-080 owns that gap; remaining Codex standing-instruction capacity is 110 bytes. Proof is source, file and hash comparison; no new project was created or executed. The installing agent's completeness self-check found nothing material missing. The Studio ledger's installation record was checkpointed at `4d5db64`. The installer observed that Studio's root `README.md` lacked document-standards navigation and its two Scope and Purpose documents did not yet match the now-local standard. Root README navigation is addressed in the final reconciliation below. Existing Scope and Purpose documents retain their file-specific modification permissions; the protected project-level ownership conflict remains reserved to D-123. Installation of a standard does not authorize rewriting either governed document.

**Independent final completeness confirmation (2026-12-02):** Codex examined AutoHotkey `a5fb6c0`, AI Production Studio `4d5db64` and Project Template `f5b0a6c` following installation, verification and the installer's completeness self-check. It found no missing standard or transferred mechanism. It confirmed all nine standards-folder files in each destination, 37 exact manifest results plus the permitted installation-evidence addition to this ledger, all 21 delivered artifact transport hashes, and 37 historical baselines. The former pending CBI working-tree baseline could not be independently reconstructed after installation; Claude's before-write comparison and Codex's earlier exact-version review provide the existing evidence for it. Codex confirmed the prescribed Anti-Drift/template matches in all three repositories, unchanged Template UA guidance, hook, Claude grounding and Library README, retirement of the four competing starters, preserved lifecycle requirements and prerequisites, all three BI/CBI relationships, and D-080 and D-127 dependency ownership. The reviewed v2 archive SHA-256 was `38cddc4165ee3edaeda6ef11ee4ddeafb3a608cc8c3942d949e4901efcf4ab81`. Local `main` and `origin/main` agreed in all three repositories; Codex could not reach live remotes because network access was unavailable. It evaluated the existing pre/post project-conventions results and hook source without accessing global instructions or rerunning the check.

**Final reconciliation:** Codex identified three current-record corrections, not missing building blocks: INV-013B's earlier journey-allocation statement needed the subsequent provisional-design qualification; INV-013A's CBI-003 relationship needed to reflect acceptance as BI-003; and the UA topic and BI-003/BI-017 needed durable current promotion references. These have been reconciled in their existing owners, preserving the investigation evidence, Best Ideas, UA requirements and provisional brainstorming. Studio's root README also now points to its local standards. No new code, enforcement, tracking or New Project process was introduced. The existing D-080 delivery limitations and independently owned deferred reviews remain; the completed component does not establish reliable agent consultation, measured reduction in drift, cross-project savings or whole-system creation readiness. The final confirmation is reconciled without a repeated pilot test or a new fundamental review.

### BRAINSTORM — Later integrated new-project design

These are our best ideas at this point in the AutoHotkey pilot-to-portfolio stage, not fixed intentions, final answers, the only questions to ask, or a creation checklist. Revisit them with all the collected building blocks and actual experience when the user deliberately turns to the integrated Studio and Project Template design. Component rules presently approved remain in force unless deliberately changed through their owners; the ideas below do not establish new rules.

- New Project journey: establish the appropriate checklist, questions, discussions, sequence and responsibilities for creating a new project from Project Template. Consider the future ownership and contents of `project-creation-questions.md` and `getting-started.md`. Design these together when the collected building blocks are available, not during individual component promotion.
- Setup: the user wants both establishment of a usable project/development environment and consideration of the product user's first-use setup where relevant. Consider the previously envisaged Setup Journey and at least one accomplishment journey; decide the appropriate allocation and sequence later rather than assuming a fixed journey structure.
- Document standards: inherit the complete current `document-standards/` folder, including the shared README and Document Anti-Drift writing guide, regardless of when the individual governed documents are created. Each project owns its inherited local standards and may deliberately evolve them; no automatic synchronization. This is an established component direction, not a new requirement to finalize the creation process now.
- Scope and Purpose: consider creating preliminary skeletons for the project and each journey at the appropriate creation stage. Intended Behavior: consider preliminary outlines for the project and each journey. Decide what can be populated initially, when each document is created, how preliminary wording becomes approved Design, and how a new project's repository becomes accessible to ChatGPT, and how its authoritative documents are supplied when direct access is unavailable. Preserve creation from the governing standards rather than maintaining competing starter specifications, unless that settled decision is expressly reconsidered. The skeleton and outline ideas do not themselves authorize empty starters or relax editing permissions.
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

## Deferred Work

**Status:** Pilot refinement, installation, verification and independent completeness confirmation complete.

### 1. Perfect the pilot

Human and agent usefulness inquiries and creative alternatives established that Deferred Work protects concentration and preserves useful return context. The user approved faithful designated capture, natural accumulation, exploration before defining completion, and complete resolution. Existing pilot entries and binding restrictions remain intact; the pilot ledger was relocated and its capture rule and Document Anti-Drift reconciled.

### 2. Discover the completed system

Independent investigations established useful capture and continuity, premature interpretation at capture, knowledge harvesting before deletion, and the distinction between preserving a constraint and delivering it when needed. Existing entry-heading recognition, commit-hook guarantees and local ownership were preserved. No routine historical-entry conversion or new management mechanism was justified.

### 3. Promote and improve

The initially empty local ledgers, applicable navigation and instructions are installed in AI Production Studio and Project Template. AutoHotkey's ledger and both existing hook paths are reconciled. BI-016 and its originating CBI reference record the promoted idea. The transfer does not establish the integrated New Project workflow or resolve D-080.

**Revisions:** AutoHotkey `b37489a`; Project Template `4a26ab9`; AI Production Studio, the checkpoint that adds this topic.

**Verification:** Both new ledgers contain the approved document, byte-identical to each other, with no entries. AutoHotkey's ledger moved to `ledgers/deferred-work-ledger.md` with all 27 entry headings unchanged; its only content changes are the Document Anti-Drift, identical to the new ledgers, a `## Guidelines` heading separating it from the retained pilot guidelines, the designated-capture paragraph, D-085's settled direction, `Started:` line and `Done when`, and D-080's exception sentence. Both hooks watch `ledgers/deferred-work-ledger.md`. In disposable Git repositories using each edited hook with locally configured activation, a capture commit was accepted without records; an entry deletion was refused without records, with only the Design reconciliation record and with only the UA impact record, each time leaving HEAD and the staged deletion unchanged; it was accepted with both records, which remained in the message. The fixtures were removed. Active tracked routing was reconciled. The then-open D-085 retained an earlier path reference, and a superseded archive README retains a historical reference; neither constitutes operative routing. Codex standing instructions measured 24,435 of 24,576 bytes; Project Conventions checks 1–7 passed, and the known D-080 synchronization failure in check 8 is unchanged.

**Limitations:** Execution was verified on Windows only. AI Production Studio has no commit hook, so its ledger has no deletion enforcement. AutoHotkey's retained pilot guidelines still ask for an initial `Done when` on new AutoHotkey entries. The 2026-08-09 capture incident cited by BI-016 was removed from AutoHotkey's ledger with the replaced capture paragraph; its text remains at `how-we-work/deferred-work-ledger.md` in AutoHotkey `a06e14b`.

**Independent final completeness confirmation (2026-12-02):** Codex inspected AutoHotkey b37489a through f3d81d2, AI Production Studio 38aac29 through a1a8a2a, and Project Template 4a26ab9. It found no material installation omission. Its full-closeout verdict was UNVERIFIED because affected memory-pointer reconciliation could not be established from repository evidence. The subsequent bounded local memory verification resolved that remaining requirement without repeating the repository review.

### BRAINSTORM — Later integrated new-project design

Whether useful initial Deferred Work entries should accompany new projects remains open. Reconsider this when D-127 is deliberately activated. The promoted ledgers remain initially empty; this possibility does not authorize populating them now.

## Project Acquired Knowledge Library

### 1. Develop an excellent future system using the pilot

The Library preserves acquired engineering knowledge to improve future decisions, avoid repeated mistakes and investigations, and reuse effective methods without depending on human recollection.

The refined standard prioritizes continuing usefulness, trustworthy evidence, negative knowledge, flexible organization and preservation of established detail. Recurrence, completed investigations and repeated success are not universal admission requirements.

AutoHotkey's existing records were refined in 026eec1, f135944 and 987ce71. The renamed Library and revised README were installed in fae5fcf, preserving established knowledge, identities and necessary local safeguards without compulsory legacy conversion.

### 2. Discover the completed system

Each project owns its Library, records and governing README. AI Production Studio's design/foundations.md describes the shared concepts and their purpose.

AutoHotkey retains its local TECH synchronization and Reproducible commit and Handoff requirements. These are not future-project requirements. The obsolete interactive-check hook branch was removed without deleting an actual regression.

Earlier pilot investigations established actual Library use and reuse of prior findings, including INV-008. Collection-wide retrieval reliability, quantified savings and cross-project reuse effectiveness remain unestablished.

### 3. Promote and improve

All three repositories have project-acquired-knowledge-library/README.md. AutoHotkey retains its records and compatibility section. AI Production Studio and Project Template start with empty Libraries containing the identical approved general standard, including Document Anti-Drift.

The Studio's shared conceptual descriptions, both destination Design navigation files and both retrospective document standards are reconciled.

Installation evidence: AutoHotkey fae5fcf; AI Production Studio 6310fdb; Project Template 303359b.

ChatGPT independently verified the committed Library paths, matching general READMEs, terminology, navigation and affected document standards. Claude reported successful byte comparisons and Git validation.

Future projects inherit the Library without additional schema, migration or validation machinery.

The existing Design README routes establish navigation, not demonstrated agent consultation. Project Template lacks a direct Library instruction in AGENTS.md, and AI Production Studio has no repository-level agent instruction file. Reliable delivery remains within D-080; broader discovery and reuse architecture remains within D-097.

BI-013 records the accepted idea. AutoHotkey retains CBI-013 as its promotion reference.

## Proof and Debugging

### 1. Conceive excellent future practices and challenge them with evidence

The purpose is to produce better and better software, faster and faster, by eliminating avoidable debugging, making necessary debugging increasingly efficient, and establishing trustworthy completion at the lowest worthwhile engineering cost. The selected direction combines human-centered and simpler design, inexpensive meaningful feedback before dependent work, evidence-directed correction of the owning cause, credible proof of the actual result and affected interactions, valid prior evidence, and proportionate human and regression effort. Independent Claude and Codex conceptual reports, ChatGPT's independent synthesis and the subsequent independent technical investigations challenged this direction against actual AutoHotkey experience and representative future projects. The pilot supplied evidence of false success at partial boundaries, stale-runtime evidence, speculative patch chains, unnecessary human trials and disproportionate verification costs; it did not establish universal attempt counts, fixed diagnostic stages or mandatory all-check commands as the best future practices.

### 2. Establish the selected design and installation requirements

The shared operative authority is AI Production Studio's `design/engineering-rules.md`; `design/foundations.md` explains the enduring principles and rationale. Project Template routes agents to that authority, preserves the immediate decision cues and local profile, and uses proportionate verification guidance in `AGENTS.md`, `README.md`, `getting-started.md` and `project-creation-questions.md`. The coordinated organization separates logical architecture, actual technology/environment facts and inactive bounded-delivery brainstorming. General proof guidance replaces the Template's fixed debugging ladder, attempt and human-run quotas, forced removal timer, unconditional frozen boundaries, universal restart, mandatory all-check command and default calibration line without discarding their useful purposes or the project's required safeguards. AutoHotkey's existing local mechanisms and agreements remain intact. BI-005 recognizes the combined genuine-success, valid-proof and human-attention idea from CBI-005, CBI-010 and CBI-011; CBI-008's root-cause correction is retained in the existing operative authority rather than duplicated as a separate Best Idea.

The approved installation reconciles the renamed canonical files, the Claude import, Codex authority and synchronized-copy identities, the existing Project Conventions reader and affected live references. No new proof framework or delivery subsystem is introduced. The known incomplete Codex synchronized copy and broader reliable delivery/discovery work remain separate dependencies; the explicit current-authority consultation route is not proof of consultation. A small personal application may use ordinary direct verification of a meaningful working increment; a larger or consequential behavior may require more focused proof of its actual guarantees. Neither conceptual coverage nor these illustrative cases establish realized savings or cross-project use.

### 3. Institute, verify and reconcile

**Status as of 2026-12-03:** Installed and reconciled; the fresh-session instruction-presence check is outstanding, so promotion is not yet marked complete.

**Installation evidence:** Installed by Claude from the independently reviewed and corrected package (corrected manifest of 2026-12-03) in AI Production Studio `6a559b3` (12 files), AutoHotkey `2437fdf` (6 files) and Project Template `3bc40b2` (5 files). Outside the repositories, the Claude rules carrier (existing filename retained) now imports `design/engineering-rules.md`, the global `CLAUDE.md` names `design/foundations.md`, and the Codex global authority line, synchronized-block markers and copy title were updated after a byte-identical pre-edit backup; these global edits were verified before the old canonical paths were removed. The directly affected agent memories were reconciled.

**Verification:** All eleven replacement and new documents are byte-identical to the reviewed package. The brainstorm moved 458 baseline lines, unchanged apart from its four authorized transformations. The prescribed Scope and Purpose and Technology and Environment Anti-Drift blocks and section structures, the five profile definitions and the `DELETE-SOON` block match their sources. `design/engineering-rules.md` (SHA-256 `beb6b84548ed972372c8a13ee4c709908eb55e8562cba84df7cc0ceb5444a7fa`) satisfies the Project Conventions marked-section contract, with a 21,834-byte synchronized portion. The Codex global file equals its deterministically expected identity (SHA-256 `24eeff8885fbdef69148c563a1474b667292300683b08017a6092afae1539fbe`, 14,836 bytes), and the counted Codex standing chain is 24,476 of 24,576 bytes. The Authorization Contract regression passed. The Project Conventions check failed only at its final synchronized-copy comparison with both renewed recorded hashes matching, and AutoHotkey `2437fdf` was committed under its renewed standing exception. Remaining old filenames are confined to preserved historical records and the deliberately retained carrier filename.

**Limitations:** The Codex synchronized copy is renamed but still carries the older rules body; D-080 records its content gap. Neither agent's fresh-session instruction presence has been observed: no new Claude Code or Codex session has started since the global edits, and neither CLI was available to start one; the first new session record of each agent can establish it. Installation, structural checks and presence do not establish consultation or correct application, which remain D-080 obligations. Execution was on Windows only, and no future project has yet used the guidance. While the fresh-session instruction-presence check remains open, the verified pre-edit Codex global instructions backup is retained at `%USERPROFILE%\.codex\AGENTS.md.pre-engineering-rules-migration.bak` (SHA-256 `6b0190021c87978ee8e73474d52449c49bcdd2c820636d609c6c331014f36674`). Remove this non-operational backup when the agreed fresh-session presence checks have both succeeded.

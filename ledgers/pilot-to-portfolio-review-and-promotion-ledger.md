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

**Status as of 2026-11-30:** First Pilot-to-Portfolio topic. Pilot refinement complete; discovery substantially complete; promotion underway. The two Design README documentation checkpoints are committed and pushed; remaining integration and new-project verification are outstanding.

### 1. Perfect the pilot — complete

**Purpose:** Enable simpler, more reliable software by explicitly agreeing on human responsibilities, non-actions, manual correction or accepted limitations that materially affect Design.

**Reviewed and refined:** Qualification, individual approval, first-person wording, scope and exceptions, location and identifiers, the distinction between human agreements and software Design consequences, preservation, maintenance, movement, renumbering and commit reconciliation. Existing AutoHotkey agreements and their governing Design were reconciled with the Design README and Intended Behavior standard. Mandatory UA categories and the separate `Design consequence` field were eliminated; software consequences remain in the applicable behavior Design.

**Completion evidence:** The former D-121 reconciliation was reported completed and its Deferred Work entry deleted. The current AutoHotkey `design/README.md` → `User Agreements` and `document-standards/design-intended-behavior-document-standard.md` contain the resulting conventions and lifecycle protections. CBI-014 was accepted as BI-014 in AI Production Studio; the AutoHotkey candidate ledger retains the promotion reference. The accepted concept is already recorded; the detailed system is being promoted through stage 3.

### 2. Discover the completed system — substantially complete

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

**Subsequent discovery:** Codex source-checked the existing shell hook and its reusable reconciliation core, confirmed shell syntax, and found no need for new permanent PowerShell specifically for UA operation or verification. Claude examined the directly affected template and AI Production Studio documentation, naming, routing and permissions. Neither report establishes behavioral proof of the transferred hook.

**Coverage limits:** Global Codex instructions and other product project repositories were not inspected in the bounded investigation. No general PowerShell suite, support-code architecture, Design reconciliation system or document-standard system was reviewed for promotion beyond its relationship to UAs.

### 3. Promote and improve — underway

**Settled direction:** Preserve AutoHotkey's complete working local UA system. AI Production Studio `design/README.md` describes the reusable system and its responsibilities; Project Template `design/README.md` supplies the complete project-local UA guidelines, with the new project's number and owner names to be established during setup. Future projects inherit starting instructions and mechanisms and own their subsequent revisions. No ongoing script dependency on AutoHotkey, AI Production Studio or another project is intended. Promotion may improve the system where evidence supports a worthwhile change; no redesign of settled UA conventions is required.

**Reviewed transfer scope and current disposition:**

| Destination / component | Current disposition |
| --- | --- |
| AI Production Studio Design README, Foundations and BI-014 | Design README installed and pushed (`9d52e92`). Foundations replacement wording accepted and source-reviewed; install with or after template mechanism integration. BI-014 remains accurate and unchanged. |
| Project Template Design README | Installed and pushed (`0eb92d9`); complete UA conventions compared against the pilot with only repository-number placeholder and owner-map adaptations. No inherited individual agreements. |
| Project Template behavior files and setup guidance | Align the existing project behavior file with the canonical Intended Behavior path, respect the deliberate deletion of the obsolete sample journey behavior file, and reconcile navigation and setup. Repository-number initialization and hook enablement remain pending. |
| Project Template `CLAUDE.md` and reading routes | Carry forward existing early Design/UA grounding and establish usable discovery paths without changing any `AGENTS.md`. Pending. |
| Project Template `.githooks/commit-msg` and relevant validation | Preserve the existing shell parser and connected Design reconciliation and UA enforcement, including applicable code-only commits. Use direct project-local behavior-path configuration rather than a new framework. Exact transferable script and verification remain pending. |
| PowerShell runners and checks | Source review found no new permanent PowerShell necessary for UA operation or verification. Retain AutoHotkey checks; prove the transferred hook through bounded disposable Git commits. Broader PowerShell organization remains outside scope. |
| Intended Behavior document standard | Preserve the established UA consultation, authority and verified-reconciliation protections during the separate D-122 promotion. Do not install or redesign the entire standard during UA transfer. The project-local UA README and Claude grounding are the selected interim consultation route; do not add redundant temporary pointer lines. |
| AutoHotkey | Retain all working UA rules, agreements, instructions and checks; promotion alone is not grounds for removal. |

**Outstanding completion evidence:** Finalize the complete transfer and directly affected wording, resolve the commit-check dependency and agent discovery path, obtain applicable protected-file and ledger permissions, review the proposed changes and verify representative new-project operation (including hook configuration, applicable accepted/refused commits and agent consultation). Record actual installed destinations, relevant Git checkpoints and remaining proof limits here after completion.

D-059 remains a separate end-of-project review and is not activated by this promotion. D-122 remains the broader document-standard review, not a reason to reopen settled UA substance. D-080 and D-123 retain their separate scopes; no `AGENTS.md` changes are authorized.

### Working Considerations

#### Settled Decisions

- Fundamental review for functionality, elegance, simplicity, reliability and maintainability occurs in the pilot; transfer the completed system as simply as possible. Promotion is complete when the new-project starting material and applicable AI Production Studio guidance are in place and the transferred functionality is verified.
- Rename the inherited sample journey `handoff-code-map.md` to the established generic `journey-agent-code-map.md`; this is a naming correction, not the deferred code-map redesign. Respect the protected Scope and Purpose file's specific editing permission when correcting its reference.
- The user's deletion of the outdated sample journey `design-behavior.md` was deliberate. Do not restore it merely to rename it; create its successor through actual journey work or the later document-standard promotion.
- The user accepts the necessary transfer overhead, currently estimated as Moderate, but additions must still earn their place. Avoid unnecessary recovery, patches, new mechanisms and opportunistic edits.

#### Open Questions

- Exact reusable hook script, project-local trigger setup and minimum sufficient Git proof are being prepared. Equivalent early Codex UA consultation remains unestablished; preserve that limitation without reopening the separately deferred instruction-delivery system.

#### Outstanding Considerations

- Complete the accepted Project Template README promotion-criteria correction, behavior-file and code-map navigation, repository-number and hook setup, Claude grounding, and Foundations wording. Verify the installed system and reconcile the promotion record.
- Preserve the UA-related routing, binding authority, individual agreement preservation and Design consequences during D-122; the current Intended Behavior standard and existing Deferred Work boundaries already preserve this dependency.
- At the separate project-end review, reconcile AutoHotkey's project retrospective promotion gate (currently restricts promotion to agent-neutral practices) with the accepted template criteria so it cannot undo useful agent-specific instructions. D-059 remains the owner of that review; do not edit the retrospective now.
- AI Production Studio's North Star and Anti-Drift contain wording inconsistent with the settled local-copy ownership principle. The user has reserved the protected Scope and Purpose document for a separate future review; do not revise it during UA promotion.

#### Discovered Process Improvements

- Discover the complete transferable system, including exact reusable code where practical, affected wording, dependencies, permissions and verification requirements, in the original discovery packet rather than requiring predictable follow-up investigations.
- Use parallel specialization where it adds value, preserve required independent reviews, and distinguish transfer adaptations from unrelated cleanup.
- Check whether originating-project promotion criteria could later reject or remove an approved transfer. Apply agreed improvements immediately rather than waiting for the promotion to finish. These process improvements have been incorporated into the human working charter (version 6); this ledger is not a second process rulebook.

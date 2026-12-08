# Project Technology and Environment

Project: AI Production Studio

## Document Anti-Drift

This document owns the project's established technologies and their roles, target and development environments, consequential technical implications, necessary operating and external configuration knowledge, and meaningful technology replacements with their engineering rationale. Keep general coding rules in their instruction owners, product behavior and User Agreements in Intended Behavior, implementation and navigation in code and code maps, and detailed investigation, troubleshooting and proof history in their evidence owners.

Consult `document-standards/project-technology-and-environment-document-standard.md` before formulating, proposing, or making changes; after initial setup, obtain the user's express approval of the specific document changes, including corrections, whether separately or as part of an approved technology or environment change. Verify relevant facts, preserve established information and exact software-read contracts, and do not add, remove, or condense material incidentally.

## Engineering Anti-Drift

Develop and verify software for the established target environments. Do not introduce compatibility, portability, abstraction or testing solely to accommodate hypothetical devices, platforms or environments. Changes to the established targets require explicit discussion and user approval.

Preserve separately established future-compatibility obligations; they do not authorize implementing additional targets or future functionality.

## Technology Stack

This repository contains Markdown documentation, not product code. Git and the GitHub remote `arielmck/ai-production-studio` on `main` maintain its versioned authority. `.gitattributes` contains `* text=auto eol=lf` for normalized repository text in the Windows development environment, including use with `core.autocrlf true`; `.gitignore` ignores `/DELETE-SOON/`. The Studio has no repository commit hook. The known cross-repository executable reader is AutoHotkey's Project Conventions check, which reads the shared engineering authority and its delivery configuration. Other projects' stacks and environment facts belong in their own applicable Technology and Environment documents.

## Target Environments

The current consumers are the human, ChatGPT, Claude Code and Codex. Claude Code receives the native current-engineering-guidance entry through its user-scope rules carrier; Codex receives the corresponding entry in its global instructions. Both consult `design/engineering-rules.md` and other current authorities at the applicable engineering decisions rather than automatically load the full shared rulebook. `../architecture.md` owns the delivery and authority contract. Text presence, structural checks and route availability do not demonstrate reliable consultation or compliance. The future-foundation and AutoHotkey adoption installations are complete; D-128 in AutoHotkey's `ledgers/deferred-work-ledger.md` retains their complete outstanding actual-use verification, including applicable future-project arrangements and the installed fragile-protection commentary rule. Claude Cowork is outside the established Claude Code delivery path.

ChatGPT repository retrieval has been demonstrated against committed pushed revisions of `arielmck/autohotkey-menu`, `arielmck/ai-production-studio` and `arielmck/project-template`. It does not establish unpushed files, local configuration or access to additional repositories; establish actual authorized access when needed. ChatGPT's own interaction modes and Project Sources are configured within ChatGPT, outside the repositories.

`INV-010A` records the then-current Codex documentation of `project_doc_max_bytes` with a 32 KiB default; whether the limit applies per file or to a combined chain is unverified. The existing 24,576-byte Studio budget is a policy, not that provider limit. Its enforcing AutoHotkey check totals global Codex `AGENTS.md` and AutoHotkey `AGENTS.md`. The authority and native-route checks establish structural availability, not consultation or application. See `../architecture.md` for the logical contract. Claude's delivered context is measured separately.

## Development Environment

Current development is on Windows 11 Pro, using VS Code with Claude Code and Codex, Git for Windows, Windows PowerShell 5.1 and Git Bash. ChatGPT can review authorized pushed repositories remotely. Local repository roots include `ai-production-studio`, `project-template` and `1AutoHotkey` (GitHub `arielmck/autohotkey-menu`); the Projects Registry supplies participation and ports. The AutoHotkey project owns its actual software-read defaults and other local operating facts; do not relocate or duplicate those values merely because Studio workflows use them.

AutoHotkey's existing `test-regressions/cross-journey/Test-Regression-Project-Conventions.ps1` checks the existing project conventions, standing capacity, shared authority availability and native consultation route locations. The Codex route assertion and its standing-byte contribution are conditional on the global Codex file existing; establish the expected file's actual presence before relying on those assertions. Use the owning validation when its contracts change. No synchronized-copy comparison or temporary synchronization checkpoint exception remains. The test does not establish semantic consultation or application.

## Configuration a Clone Does Not Carry

### Agent configuration

Claude Code's global configuration is under `C:\Users\ariel\.claude`:

- `CLAUDE.md` owns working modes and authorization boundaries, including `just talk`, `read only` and how `just talk` ends.
- `output-styles\decision-first-plain-english.md` owns writing guidance. `settings.json` selects it through `outputStyle: Decision-first plain English`. Preserve the frontmatter line `keep-coding-instructions: true`; without it the style can drop the agent's own software-engineering instructions. `communication-examples.md` holds paired examples and dated corrections for on-demand consultation, not automatic session loading.
- `rules\production-studio-implementation-rules.md` contains the native current-engineering-guidance entry pointing to `C:\Users\ariel\Projects\ai-production-studio\design\engineering-rules.md`, not an automatic full-rule import. Preserve its native carrier location and consult the current authority according to the entry and its reader contract.
- `settings.json` includes the Stop hook invoking `node "C:\Users\ariel\.claude\check-plain-text.js"`. Its actual contribution and possible disposition remain separately deferred under D-052. The UserPromptSubmit conversation naming hook's actual naming configuration is recorded in AutoHotkey's local Project Technology and Environment document. Do not infer that hook presence proves useful behavior.
- Claude Code retains Auto mode and its existing additionalDirectories configuration. The permissions.blockReadsOutsideWorkingDirectories setting is no longer enabled. The AutoHotkey local Python and obsolete Library-command allow entries remain removed. Directory declarations enable technical access; they are not participation records or task authorization. The Projects Registry remains the single participation authority. INV-001 preserves the former restriction's demonstrated behavior, interruption cost and retirement rationale.
- Claude's memory is working context, not an alternative authoritative owner.

Codex's global `C:\Users\ariel\.codex\AGENTS.md` contains the native current-engineering-guidance route and Codex-specific instructions, including authorization, access, profile, reporting and checkpoint protections. The existing native file is outside repository source control; preserve its actual content and obtain the required verified pre-edit backup and permission before modifying it. Its contents are not supplied by cloning a project repository. The elevated Windows sandbox configuration is unchanged. Do not claim native named-root isolation: the examined profiles use persistent Windows permissions and did not provide a read-only descendant exemption. No profile or human-only-folder ACL has been adopted; the named-root and registry restrictions remain binding instructions. `ai-production-studio/project-acquired-knowledge-library/INV-001-bounded-knowledge-delivery-and-repository-access.md` retains the December surrogate evidence and its limits.

### Configuration recovery

The private `arielmck/backup-files-needed-in-case-of-new-computer` repository is locally `C:\Users\ariel\Projects\Backup-Files-Needed-In-Case-Of-New-Computer`. Its README owns the actual selected files and recovery paths. The manual command produces `Current/`, permanent `Original-YYYY-MM-DD/` and permanent `Monthly-YYYY-MM-DD/` sets, each with `Files-Backed-Up.md` identifying the selection and original `%USERPROFILE%` locations. Payloads use non-operational `.snapshot.txt` filenames and must preserve bytes on fresh checkout. Review machine-specific paths and settings before restoring live files. `../architecture.md` owns the operational and publication boundaries.

The old `Claude-Global-File-History` Stop hook was reported absent from current Claude settings in the 2026-12-03 local inspection. The established transition required the replacement to be ready before removal of the old hook and that removal to precede the first permanent Original capture. Completion of the old archive's full migration and retirement was not established: deletion of the old local-only repository, obsolete script and copies was contingent on verified complete private publication of the replacement, independent clone and restoration verification; its commits are not to be migrated. Preserve that protection and do not delete or restore anything on the basis of this record. The recovery repository was not inspected during this review.

## Technology Changes with Rationale

None currently.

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

The current consumers are the human, ChatGPT, Claude Code and Codex. Claude Code receives the shared `design/engineering-rules.md` through its global rules import; other Studio documents are consulted when the task requires them. The Codex global instructions contain a marked synchronized excerpt and an authority instruction to consult the marked on-demand section. The synchronized excerpt is behind the authority because synchronization was deferred under the established capacity constraint; the authority instruction explicitly warns that the excerpt may lag and requires consultation of applicable current authority text before governed decisions. See D-080 in AutoHotkey's `ledgers/deferred-work-ledger.md` for the outstanding obligations and `test-regressions/README.md` for the exact temporary checkpoint exception. Text presence and structural checks do not demonstrate reliable consultation or compliance. Claude Cowork's external user-scope import limitation is outside the established Claude Code delivery path.

ChatGPT repository retrieval has been demonstrated against committed pushed revisions of `arielmck/autohotkey-menu`, `arielmck/ai-production-studio` and `arielmck/project-template`. It does not establish unpushed files, local configuration or access to additional repositories; establish actual authorized access when needed. ChatGPT's own interaction modes and Project Sources are configured within ChatGPT, outside the repositories.

`INV-010A` records the then-current Codex documentation of `project_doc_max_bytes` with a 32 KiB default; whether the limit applies per file or to a combined chain is unverified. The existing 24,576-byte Studio budget is a policy, not that provider limit. Its enforcing AutoHotkey check totals the global Codex `AGENTS.md`, AutoHotkey `AGENTS.md` and `how-we-work/work-block-instructions.md` and preserves the exact marked-section structure, path and synchronized-copy comparison. See `../architecture.md` for the logical contract. Claude's delivered context is measured separately.

## Development Environment

Current development is on Windows 11 Pro, using VS Code with Claude Code and Codex, Git for Windows, Windows PowerShell 5.1 and Git Bash. ChatGPT can review authorized pushed repositories remotely. Local repository roots include `ai-production-studio`, `project-template` and `1AutoHotkey` (GitHub `arielmck/autohotkey-menu`); the Projects Registry supplies participation and ports. The AutoHotkey project owns its actual software-read defaults and other local operating facts; do not relocate or duplicate those values merely because Studio workflows use them.

AutoHotkey's existing `test-regressions/cross-journey/Test-Regression-Project-Conventions.ps1` checks shared instruction delivery structure and the current budget. Its full current requirements and exception are documented in AutoHotkey's `test-regressions/README.md`. Use the owning validation when its contracts change; its synchronization comparison is conditional on the global Codex file existing, so verify that the expected file is present when relying on that comparison.

## Configuration a Clone Does Not Carry

### Agent configuration

Claude Code's global configuration is under `C:\Users\ariel\.claude`:

- `CLAUDE.md` owns working modes and authorization boundaries, including `just talk`, `read only` and how `just talk` ends.
- `output-styles\decision-first-plain-english.md` owns writing guidance. `settings.json` selects it through `outputStyle: Decision-first plain English`. Preserve the frontmatter line `keep-coding-instructions: true`; without it the style can drop the agent's own software-engineering instructions. `communication-examples.md` holds paired examples and dated corrections for on-demand consultation, not automatic session loading.
- `rules\production-studio-implementation-rules.md` contains only `@C:/Users/ariel/Projects/ai-production-studio/design/engineering-rules.md`.
- `settings.json` includes the Stop hook invoking `node "C:\Users\ariel\.claude\check-plain-text.js"`. Its actual contribution and possible disposition remain separately deferred under D-052. The UserPromptSubmit conversation naming hook's actual naming configuration is recorded in AutoHotkey's local Project Technology and Environment document. Do not infer that hook presence proves useful behavior.
- Claude's memory is working context, not an alternative authoritative owner.

Codex's global `C:\Users\ariel\.codex\AGENTS.md` contains the authority instruction and the synchronized block, plus its own Codex-specific instructions. The authority instruction names the canonical shared Engineering Rules path, warns that the copy may lag and requires consultation of applicable current authority text before governed decisions, and retains the marked on-demand section requirement. The owning regression verifies the exact authority instruction and `<!-- BEGIN SYNCHRONIZED engineering-rules.md -->` / `<!-- END SYNCHRONIZED engineering-rules.md -->` markers. Preserve the Codex-only text and obtain the required backup and permission before modifying the file. Its contents are not supplied by cloning a project repository. The temporary synchronization exception records the authoritative comparison identities; do not maintain another current hash list here.

### Configuration recovery

The private `arielmck/backup-files-needed-in-case-of-new-computer` repository is locally `C:\Users\ariel\Projects\Backup-Files-Needed-In-Case-Of-New-Computer`. Its README owns the actual selected files and recovery paths. The manual command produces `Current/`, permanent `Original-YYYY-MM-DD/` and permanent `Monthly-YYYY-MM-DD/` sets, each with `Files-Backed-Up.md` identifying the selection and original `%USERPROFILE%` locations. Payloads use non-operational `.snapshot.txt` filenames and must preserve bytes on fresh checkout. Review machine-specific paths and settings before restoring live files. `../architecture.md` owns the operational and publication boundaries.

The old `Claude-Global-File-History` Stop hook was reported absent from current Claude settings in the 2026-12-03 local inspection. The established transition required the replacement to be ready before removal of the old hook and that removal to precede the first permanent Original capture. Completion of the old archive's full migration and retirement was not established: deletion of the old local-only repository, obsolete script and copies was contingent on verified complete private publication of the replacement, independent clone and restoration verification; its commits are not to be migrated. Preserve that protection and do not delete or restore anything on the basis of this record. The recovery repository was not inspected during this review.

## Technology Changes with Rationale

None currently.

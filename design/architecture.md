# Architecture

Project: AI Production Studio

## Document Anti-Drift

This document owns the Studio's system architecture: component responsibilities, relationships, interfaces, authoritative ownership, integration contracts and their consequential rationale. Keep established physical technology and configuration facts in Project Technology and Environment, shared engineering guidance in Engineering Rules, and unapproved alternatives and investigation evidence in their proper working or knowledge owners. Change architecture through authorized Design, preserving applicable contracts and settled requirements and reconciling affected consumers; do not turn a possibility, a factual observation or a description of an existing mechanism into an approved architectural decision.

## Purpose

Make the Studio's systems understandable and adaptable by establishing which components are responsible for what, how they work together and which guarantees must survive improvements. Use this architecture to make decisions about the Studio as a system, not as a second operating manual or a collection of project-specific technology facts.

## Component responsibilities

AI Production Studio owns the shared methodology and engineering guidance. Project Template supplies reusable starting material. Participating projects consume shared authority and own their inherited local standards, conventions and mechanisms, as well as their own product and Design. AutoHotkey automates the development environment and is the working pilot and source of evidence; it is not the specification for future projects.

The human-maintained `../production-studio-projects-registry.md` owns project names, Standards Participation and port assignments. Local and GitHub names can differ; establish repository identity from authorized repository information. Consult the registry to select relevant authorized repositories rather than enumerate a parent directory. Participation is eligibility, not access permission. The special-purpose configuration-backup repository is a human-recovery component, excluded from ordinary portfolio investigations.

### Permanent project ports

Every project deliberately occupying a normal Development Environment position has one permanent unique localhost port, even when it runs no development server. An unnumbered utility used only through a separate command needs no port until it is deliberately put into a Station. Once assigned, a port is never reassigned. Ariel assigns and reviews ports in the registry; agents ask her for an unsupplied assignment rather than choose one. The registry owns the reserved and ordinary ranges. Each participating project with an assigned port records only that number in its root `Port-Durable-Unique-Never-Reused.txt`, the agent-visible durable assignment.

## Agent working and communication systems

Agent-independent principles are in `foundations.md`. Each agent owns its own interaction instructions and configuration. Preserve the distinction between universal principles and agent-specific mechanisms; a new agent's working or communication system is not established until actual use justifies one.

ChatGPT's discussion and engineering modes are configured within ChatGPT. Claude Code's working modes and authorization boundaries belong to its global instructions, writing behavior to its selected output style, and concrete examples and corrections to its separate communication examples. Working permissions and writing style are distinct responsibilities: do not make repeated writing instructions carry authorization rules. The examples are consulted when needed rather than delivered in every session. Agent memory is working context, not durable authority; preserve important lessons with their actual owners. Actual paths, selectors, settings and operating facts are in `project/project-technology-and-environment.md`.

Centralize genuinely shared authority instead of maintaining divergent copies in every project. This principle applies to agent-specific global configuration as well as shared engineering guidance. It does not prohibit project-local ownership of inherited reusable starting material or justified local exceptions.

## Shared Engineering Rules and their delivery

`engineering-rules.md` is the single authoritative shared Engineering Rules document. Claude Code receives it through the user-scope import. Codex uses a marked synchronized copy of the canonical text outside its marked on-demand section. Its authority instruction warns that the synchronized copy may lag, requires reading and applying applicable text from the current authority before governed decisions, and retains the requirement to read and apply the marked section before material Design change or journey/part completion. Project-local standing cards hold local constraints and justified exceptions, not independent copies of the shared rules. The Project Template card routes agents to the current applicable authority and preserves concise immediate proof cues where the earlier standing instructions carried those safeguards. Those cues are not a second rulebook; the route and cues do not prove consultation or application.

The canonical document has exactly one marked on-demand section beginning with `Preserve requirements through design and completion`. Its markers, boundary and heading are executable contracts with the owning Project Conventions check. That check also verifies the import, authority instruction and synchronized text outside the section. It permits more than one rule within the marked section. These checks establish their structural assertions and text equality, not that agents consult or obey the guidance. The physical configuration and exact current identities are in Project Technology and Environment.

Change the canonical rules, reconcile the synchronized copy in the same work unless the changes are wholly within the marked section, and run the owning validation. Verify that new standing instructions actually reach affected fresh sessions before relying on delivery. The global Codex file contains both reconstructible shared content and Codex-specific material requiring recovery protection; the manual backup component preserves its selected configuration. Project-specific exceptions remain with their authorized owners.

The Studio has deliberately postponed the capacity and synchronization problem. D-080 in AutoHotkey's `ledgers/deferred-work-ledger.md` owns the unresolved delivery requirements, and D-082 separately owns the possible pilot. The current Project Conventions exception in AutoHotkey's `test-regressions/README.md` permits only its exact recorded failure and identities; it is not a successful synchronization result or permission to weaken requirements or change global instructions. The current rules may differ from what Codex receives automatically. Do not claim full delivery. `bounded-knowledge-delivery-brainstorm.md` preserves the inactive alternative design; it does not govern current operations.

### Standing-context capacity

The Studio's existing 24,576-byte Codex standing-instruction budget is a hard project-conventions ceiling, not a target or a verified universal provider limit. Its current enforcing check and counted AutoHotkey chain are documented in Project Technology and Environment. Preserve headroom, establish the actual required chain and measure affected instruction budgets before proposing changes; inspect protected literals, counts and placement. Do not weaken technical obligations to fit. Claude's automatically delivered context is measured separately; no Claude ceiling is established, and measured load is a baseline to improve, not an allowance to fill. The future bounded delivery architecture is deliberately unsettled.

## Configuration backup and human recovery

The special-purpose configuration-backup repository owns the selected global Claude Code and Codex configuration backup and publication operation. Its README is the single authority for the as-of-dated source-file selection, restoration paths and backup Anti-Drift. AutoHotkey supplies only the manual menu entry that launches the backup command; it does not own copying, publication or scheduling.

The backup produces a current set, a permanent original dated set and a permanent monthly dated set on the first manual backup in each subsequent month. Each set records the exact captured selection and original locations; Git preserves intervening changes and selection evolution. Live global files remain authoritative. Changes between manual captures are knowingly accepted exposure. There is no automatic archive, watcher, routine fallback or automated restoration. Completion requires a verified complete copy and confirmed private GitHub publication, not merely a local copy or unconfirmed push. Unexpected source or repository material is reported for investigation, not silently skipped or automatically repaired, cleaned or published. Credentials, memories, sessions, runtime state and secrets are excluded. Recovery is human-directed, with review of machine-specific paths and settings before restoration.

Payloads remain non-operational and must survive a fresh checkout byte-for-byte. The exact repository identity, physical set names and pending transition facts are in Project Technology and Environment; its own README retains the actual recovery procedure. While the utility has no Development Environment position it needs neither a permanent port nor `Latest-Implementing-Agent.txt`. AutoHotkey's project Design governs its chooser and numbered repository discovery, without prohibiting deliberate future Station use of special repositories.

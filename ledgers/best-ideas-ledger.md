# Best Ideas Ledger

## Document Anti-Drift

This ledger preserves accepted Best Ideas, their enduring value and supporting evidence; it does not own operative engineering rules, detailed implementation requirements, reusable code, technical knowledge records or unreviewed project-level candidates.

Preserve established ideas and their identifiers. Add, revise, combine or remove entries only with Ariel's explicit authorization, following the governing rules below.

## Purpose

The Best Ideas Ledger preserves the most valuable ideas that emerge through the development of Production Studio projects. These are ideas that materially improve what we create, how we design software or how we work.

The ledger develops across successive projects, allowing our best ideas to be refined, strengthened, reconsidered and enriched through experience.

## What Belongs Here

Record significant ideas that Ariel has deliberately accepted as Best Ideas with lasting value across Production Studio projects, rather than individual implementation solutions, ordinary engineering instructions, unfinished work or every useful discovery.

An accepted Best Idea may be supported by experience in one project or established through use across several projects. Describe its maturity accurately without requiring a formal classification system. Unreviewed candidates remain with their originating projects until deliberately accepted.

The ledger explains the ideas and why they matter. Detailed rules, implementation requirements, reusable code and technical knowledge remain in their appropriate authoritative owners. A Best Idea entry does not itself establish an operative requirement or authorize implementation.

## Entry Format

Use `BI-NNN` identifiers with three-digit zero-padded numbers and short descriptive titles. Identifiers must be unique within this ledger and remain stable once assigned. Numbers identify ideas, not their ranking or chronological order. Gaps are acceptable.

When promoting a candidate, identify its originating project and CBI identifier in the Best Idea's source/evidence. When another project contributes to an existing Best Idea, refine that entry rather than creating a duplicate.

For the AutoHotkey pilot, retain the originating CBI number when assigning the corresponding BI identifier, provided that number is available. Numbering conventions for candidates from subsequent projects will be established when needed; do not establish them prematurely.

Each entry contains:

**Idea:** Describe the idea clearly, emphasizing what makes it particularly valuable.

**Value:** Explain how the idea improves our software or how we develop software.

**Source/evidence:** Identify the experience, observations or authoritative records supporting the idea.

When the Studio’s Engineering Rules cover an insight in full, add a separate line beginning `**Recognition — Already incorporated into Engineering Rules:**`. For partial coverage, use `**Recognition — Partially incorporated into Engineering Rules:**` and say which part the rules cover. In either case, name the relevant sections on that line. Omit the line if neither applies.

Include additional information, such as a possible destination, only when it adds meaningful value.

## Evolution and Review

Retain valuable ideas after their adoption into Production Studio practices. Refine existing entries as subsequent projects provide meaningful new insights or evidence.

Review ideas when Ariel deliberately chooses to do so, rather than requiring review only at project completion. Combine overlapping ideas when appropriate, and remove ideas that no longer deserve inclusion. Preserve useful knowledge and reconcile current references before removing an entry.

Do not turn the ledger into a historical archive, implementation rulebook, reuse catalog or collection of project-specific lessons.

## Authorization

Create, revise, combine or remove entries only when Ariel explicitly requests or authorizes the ledger change. Authorization to change the ledger does not authorize changes to its referenced documents, projects or governing rules.

## Best Ideas

### BI-002 — Establish stable Scope and Purpose documents early

**Idea:** Establish short, human-readable Scope and Purpose documents for the project and its journeys early enough to guide subsequent Design. A stable purpose, North Star and Agent Anti-Drift give humans and agents a clear basis for judging what belongs and what would be drift. Formalize them deliberately from the governing standard rather than treating a preliminary skeleton as approved intent. Keep the repository authoritative; retrieve its current documents directly when accessible rather than maintaining duplicate ChatGPT Project Source copies.

**Value:** Stable intent helps successive conversations and agents avoid repeatedly rediscovering the mission or drifting into adjacent responsibilities. It provides durable direction without freezing implementation choices.

**Source/evidence:** AutoHotkey CBI-002; the five pilot Scope and Purpose documents, their governing standard (`4f1932c`), reconciliation (`548c9fa`) and use as ChatGPT Project Sources. The practice is established in the pilot; attributable development-efficiency gains have not been measured.

### BI-003 — Document Anti-Drift

**Idea:** Give governed project documents short, purpose-specific opening guidance identifying what belongs in the document, what belongs elsewhere, when and by whom it may change, and what must be preserved. Reproduce the governing standard's prescribed wording exactly where applicable. Respect editing permissions, software-read formats and equivalent established protections for documents without a dedicated standard; do not impose universal boilerplate on generated or working records.

**Value:** Putting ownership and preservation guidance with the document can help agents prevent misplaced content, unauthorized changes and incidental loss of valuable knowledge without expanding every standing instruction. It complements, rather than replaces, authoritative rules, actual consultation and review.

**Source/evidence:** AutoHotkey CBI-003, the D-103 investigation and `INV-013A`, installed Anti-Drift sections and bounded fresh-Claude consultation observations. The reviewed standards, `document-standards/README.md` and `0-how-to-write-document-anti-drift-sections.md` are installed in AutoHotkey, AI Production Studio and Project Template. The `Document Standards` topic in `ledgers/pilot-to-portfolio-review-and-promotion-ledger.md` records their promotion, evidence and limitations. Installation and observed consultation are evidence; dependable consultation, universal compliance and measured reduction in drift remain unestablished.

### BI-005 — Make trustworthy progress easy to establish

**Idea:** Design software and its development so that meaningful working behavior is easy to establish, failures can be understood from useful evidence, and the agreed result can be proved without unnecessary machinery or human trial-and-error. Establish genuine success before building, distinguish consequential success from its presentation and cleanup, use the actual relevant running software, and reuse prior evidence only within its still-valid assumptions. Keep permanent regression protection where its value earns its continuing cost; accepted human judgment or manual responsibilities remain legitimate.

Give AI room to exercise judgment. Where a mistake would matter, first ask whether the job can be divided so the mistake cannot harm the result. For example, AI could propose several imaginative ways to arrange a photo album while the application keeps the originals and my selections safe. For consequential claims that can be checked, use evidence independent of the answer. The application can show which photos were left out. I decide whether the album tells the story I wanted.

**Value:** Early trustworthy feedback reduces avoidable development and debugging work, prevents false completion or unnecessary repetition of completed actions, and protects human attention while preserving the intended result and necessary guarantees.

**Source/evidence:** Originated in AutoHotkey CBI-005, CBI-010 and CBI-011. D-083 transfer and visible-opening evidence distinguished successful consequential work from secondary results; the pilot's stale-runtime and wrong-desktop investigations exposed invalid proof; the human-testing experience and accepted manual boundaries informed the attention tradeoff. The future guidance was selected through the Proof and Debugging promotion's independent conceptual and technical assessments. See the Pilot-to-Portfolio Review and Promotion Ledger topic for the installed owners and evidence limits. These observations support the design direction; cross-project effectiveness and measured savings remain unestablished.

AutoHotkey's Pause checks the agent's account against Git. It can catch a change made during closeout that the agent failed to report. It cannot establish that the work deserved to be called complete. On October 10, 2026, an automatic memory replacement lost two still-valid details. Checking the saved bytes cannot establish that the meaning survived. See Handoff Design, `Pause consequence` and `Memory Persistence During Claude Code Closeout`, and the Handoff Git State helper, `PauseAccount`. The album is a possible application. This refinement adds no operative rule or claim of adoption.

**Recognition — Already incorporated into Engineering Rules:** Current Studio Engineering Rules, particularly `Proof and implementation speed`, own the operative requirements.

### BI-006 — Evaluate the full lifetime cost of engineering choices

**Idea:** Compare alternative ways of achieving the intended result by their complete lifetime cost and value, including implementation, debugging, verification, documentation, maintenance, human attention and adaptation as technologies evolve. Consider eliminating responsibilities, reusing existing capabilities and accepting reasonable human involvement rather than automatically building software.

**Value:** This enables us to choose fundamentally better designs before investing in unnecessary machinery. The objective is excellent software produced economically, not merely fewer lines of code.

**Source/evidence:** AutoHotkey CBI-006; the D-083 manual VS Code Open-button decision; the engineering-economics and disproportionate-growth cases preserved in Studio AP-001 and EP-001, including the November 18, 2026 ERR-DEV-08/18 implementation reassessment. BI-018 separately preserves the principle of engineering circuit breakers. Reliable application and measured cross-project savings remain unestablished.

**Recognition — Already incorporated into Engineering Rules:** Current Studio Engineering Rules, particularly Engineering economics, own the operative requirements. AutoHotkey and Project Template already route agents to this shared authority.

### BI-007 — Timely Engineering Discovery and Reuse

**Idea:** Make worthwhile engineering from current and earlier projects independently recognizable and discoverable while it can improve a decision. Preserve the complete useful learning, refinements, reasons, unsuccessful approaches, evidence and applicability limits in their appropriate owners. Maintain economical project-level discovery cues that expose meaningful advances and routes to the deeper intelligence. Use them to broaden early conception and recognize relevant engineering when actual decisions arise, without needing to know the earlier accomplishment in advance. Capitalize on earlier engineering and newly conceived improvements without requiring redevelopment of the originating application or synchronized backward maintenance of earlier projects. Reuse, adapt, combine, retain, decline or surpass earlier engineering according to actual need and evidence, rather than aiming to reuse as much code as possible. Make justified avoided and eliminated engineering discoverable as a positive accomplishment, with the reasons and conditions that make it worthwhile, so an unnecessary mechanism is not repeatedly designed and built. BI-019 separately preserves the three creative questions for advancing engineering understanding itself, subject to its own promotion.

**Value:** Each application can begin with the benefit of the engineering intelligence accumulated in earlier applications. We avoid unnecessary reinvention, repeated debugging and lost refinements while continuing to discover better and simpler designs, including entire responsibilities and code we need never create or maintain. The benefit reaches even unrelated small applications, without relying on Ariel's recollection or obliging her to continually rebuild working software.

**Source/evidence:** Originated as AutoHotkey CBI-007 (renamed and clarified at `14e59c3`), whose original reuse-before-new-machinery principle drew on AutoHotkey code maps, proven-solutions records and the former Debugging and Proof Protocol. The September preparation-completion case (AutoHotkey INV-010A → INV-010-P03 → `Preparation completion notice`; INV-009A → `What the Existing Preparation Lifecycle Already Solved`), the November Codex continuation result-window addition and removal (`01f90b2`, `4c6b983`; current Handoff Design → `Close Out and Prepare Prompt`), the sibling Start reporting comparison, and the pilot's ordinary engineering and full Library discovery illustrate both missed discovery and the risk of selecting a superficially appropriate precedent. Independent Claude and Codex investigations, ChatGPT's source checks and comparative architectural synthesis, and Ariel's future-facing knowledge and retrospective direction inform the selected practice. See the Timely Engineering Discovery and Reuse topic in `ledgers/pilot-to-portfolio-review-and-promotion-ledger.md` for the installed owners, adoption scope and actual verification when established. Independent future-project discovery, correct application and measured savings remain unestablished.

**Recognition — Already incorporated into Engineering Rules:** The original reuse-before-new-machinery principle is now governed by Studio `design/engineering-rules.md` → `Establish the need; reuse existing behavior`: start from supported operations, existing helpers and proven mechanisms and establish the actual missing responsibility before adding machinery.

### BI-013 — Project Acquired Knowledge Library

**Idea:** Preserve acquired engineering knowledge in three complementary record types: KP to avoid repeating known problems, incorrect diagnoses and unsuccessful corrections; INV to avoid repeating investigations and benefit from established discoveries; and TECH to repeat or adapt effective engineering methods. Preserve useful learning, reasoning, evidence and applicability limits without requiring every investigation to reach a proven solution. Each project owns its Library and acquired knowledge.

**Value:** Successive agents and projects benefit from accumulated engineering experience without repeating valuable work or depending on the user's recollection. This supports progressively better software and faster development.

**Source/evidence:** Originated as AutoHotkey CBI-013. The refined Library is installed in AutoHotkey, AI Production Studio and Project Template. See the Project Acquired Knowledge Library topic in ledgers/pilot-to-portfolio-review-and-promotion-ledger.md for evidence and limitations.

### BI-014 — User Agreements (UAs)

**Idea:** User Agreements are one of our best ideas because explicitly agreeing on what the human will do, will not do, or is willing to accept can significantly improve the design of the software. Instead of building complex automation, safeguards and recovery mechanisms to handle every possible situation, we can identify situations where a simple human commitment, an occasional manual action or an accepted limitation allows for a simpler, more reliable and more maintainable design without compromising the intended result.

**Value:** User Agreements expand the design possibilities available to us. Recording these agreements independently of their technical implementation preserves their value as technologies, architectures and implementations evolve. This makes User Agreements a fundamental design concept of the Production Studio.

**Source/evidence:** Originated as AutoHotkey CBI-014. AutoHotkey's extensive development, practical use and refinement of User Agreements established the detailed conventions in `1AutoHotkey/design/README.md` under `User Agreements`. Those conventions govern deliberate human approval, qualification, wording, scope and preservation of actual agreements. Production Studio Foundations, `ai-production-studio/design/foundations.md` → `UA — User Agreement`, defines the foundational concept.

### BI-016 — Preserve postponed thoughts and work through Deferred Work

**Idea:** Protect concentration by capturing deliberately postponed thoughts faithfully, allowing understanding and evidence to accumulate naturally, exploring the real objective upon activation, and preserving what is needed for complete resolution. Harvest continuing-value knowledge before deleting completed or deliberately retired entries.

**Value:** Humans can remain focused without losing emerging ideas. Agents can recover useful context, evidence and decisions without unnecessary rediscovery, premature interpretation or repeated work.

**Source/evidence:** AutoHotkey CBI-016; the recorded August 9 capture incident; D-083 knowledge harvesting; independent Deferred Work usefulness investigations. See the Deferred Work topic in the Pilot-to-Portfolio Review and Promotion Ledger for the reviewed improvements and verification boundaries.

### BI-017 — Document Standards

**Idea:** Establish a coherent set of document standards defining the purpose, ownership, useful structure, editing authority, preservation and lifecycle of recurring documents. Give each its applicable prescribed Anti-Drift and copy-ready starting template. Let structure follow purpose: stable sections where valuable, flexible evolving Design where needed. New projects inherit and may deliberately adapt reviewed local standards without an ongoing dependency on the pilot. Keep authority local where the contract is local; a genuinely shared cross-project contract may warrant a single shared standard instead of inherited copies.

**Value:** Useful standards can help successive agents create and maintain documentation without repeatedly inventing structures, competing for authority or losing knowledge. Improvements learned in one project can benefit subsequent projects while leaving project-specific decisions with local owners.

**Source/evidence:** AutoHotkey CBI-017 and D-103; the seven reviewed standards, shared README and writing guide installed in `document-standards/` in AutoHotkey, AI Production Studio and Project Template, including the Scope and Purpose, Intended Behavior and Technology and Environment revisions. The `Document Standards` topic in `ledgers/pilot-to-portfolio-review-and-promotion-ledger.md` records the dispositions, source checkpoints, promotion and proof. AutoHotkey `INV-013A`, `INV-013B` and `INV-014` preserve investigation evidence and its limits. Cross-project effectiveness and savings remain expected benefits; the substantive Design Retrospective evaluation remains separate. The subsequent BI-007 practice retains retrospective activity but retires the separate mandatory Design Retrospective document type, and uses one shared Timely Engineering standard; see the Timely Engineering Discovery and Reuse promotion topic for its distinct installation and adoption evidence. The original seven-standard count describes that earlier installation.

### BI-018 — Engineering circuit breakers: stop and rethink

**Idea:** Establish explicit, observable thresholds and early recognition signs that interrupt investigation, recommendations, coding, debugging and verification when continued effort or added responsibilities may no longer be worthwhile. When a breaker fires, reconsider not only the latest correction but also the original objective, supported human use, architectural approach, assumptions, responsibilities, complete cost and verification strategy. Repeated failures of an adequate rule also warrant reassessing the actual preventive approach. The purpose is to recognize and change an unsuitable direction intelligently when evidence warrants it, not to prescribe another rigid procedure or create another control system.

**Value:** Circuit breakers counter the tendency to persist with an unsuitable approach through successive individually plausible corrections, even when several agents agree. They help prevent unnecessary complexity, repeated debugging, misleading proof, disproportionate effort and waste of human attention. Earlier breakers can interrupt a proposal before unnecessary machinery is built. They create an opportunity to discover that a fundamentally different solution, or no additional software machinery, is preferable. A breakpoint is evidence for reassessment, not a quota that justifies weakening required behavior or proof.

One particularly valuable purpose of a trigger is to reveal a discrepancy between what I think is happening and what is actually happening. I may have described my intentions incorrectly, an agent may have expanded the scope, or we may have gradually headed in an unexpected direction. A good trigger gives me something concrete that prompts me to stop and reevaluate my understanding while I can still influence the outcome. I would welcome the discovery of other triggers that serve this purpose.

Code size is one example. If I believe we are accomplishing a small task and discover that hundreds of lines of code are being proposed, I have a reason to ask, “What are we actually accomplishing?” During the AutoHotkey ERR-WARN investigation, proposed additions of 180–350 lines prompted me to question what unresolved problem required the additional information. That question redirected the work toward narrower corrections using existing evidence and prevented the proposed replacement diagnostic system from being built.

**Source/evidence:** AutoHotkey CBI-018, `AGENTS.md`, and the earlier `how-we-work/debugging-and-proof-protocol.md` (historical blob `f301a3a72c9f07975aec5715aba0ffc30aebad69`). Ariel reported the exceptional usefulness of these stopping boundaries on 2026-12-03, including identifying wrong directions, unsuitable architectures, scope drift, disproportionate code and overengineering. Studio `design/foundations.md` explains the enduring principle, and Project Template `AGENTS.md` explicitly routes future agents to the operative thresholds. AP-001 preserves qualifying evidence about recognition and intervention for overengineering; EP-001 preserves collaboration evidence. The ERR-WARN proposed expansion and ERR-DEV-08/18 actual implementation growth are different cases; neither shows that every rejected line was unnecessary or that any resulting implementation was optimally small. Cross-project effectiveness and measured savings remain unestablished.

**Recognition — Already incorporated into Engineering Rules:** `design/engineering-rules.md` establishes the operative thresholds under `Circuit breakers — stop and rethink`.

### BI-019 — Reconsider engineering from scratch using today’s knowledge and capabilities

**Idea:** Ask three creative questions at worthwhile engineering decisions and reconsiderations: Knowing what we know now, how would we design this if we were starting from scratch? What would no longer be needed? Under what circumstances would the alternative be better, and when would the existing approach remain preferable? Apply them at whatever scale offers useful insight, from an individual refinement to an entire architecture or our development practices. Reconsider while the knowledge is fresh and when subsequent experience or changing agent and technology capabilities make further thought valuable. Separate improving engineering understanding from rewriting software; preserve worthwhile new reasoning with its conditions and evidence limits.

**Value:** These questions can reveal fundamentally better engineering instead of smaller patches to today's solution, eliminate unnecessary responsibilities and avoid discarding valuable earlier reasoning under inappropriate assumptions. They help each future project start from better understanding without continual redevelopment or maintenance of completed applications. They also develop the human’s architectural judgment. When Ariel asks them and reads the reasoning, she learns why a design is better under today’s conditions, which entire responsibilities may disappear, and how changing agent and technology capabilities affect engineering choices. The questions continuously improve both our engineering and our ability to think about engineering. Their value does not depend on any particular discovery document, retrospective artifact, tool or implementation decision.

**Source/evidence:** Originated as AutoHotkey CBI-019, recorded at `a5f4654ab128013cff019e69d2d5d34560351acb`. Ariel's December 10, 2026 discussions of CBI-007 extended the earlier two questions to conditional applicability, fresh-knowledge enrichment and later reconsideration as agents and technologies evolve. The AutoHotkey pilot and EP-001's existing implementation-level and fundamental-architecture questions illustrate the value of challenging existing responsibilities. Foundations and the applicable engineering/knowledge owners establish the approved guidance when installed. Ariel expressly values the answers as a firsthand learning experience; she reports learning from them each time she asks. Portfolio-wide effectiveness, future redesigned solutions, measured educational benefit and measured savings remain unestablished.

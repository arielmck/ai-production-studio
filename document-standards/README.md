# Document standards: protect detail and scope

A document's title is not permission to expand its purpose, and updating a document is not permission to discard its established information. Each maintained document standard prescribes a short `## Document Anti-Drift` section to protect against both mistakes; documents without such a standard, including working records, may carry one defined by their authoritative owner.

## Reusable standards, project-specific decisions

A document standard defines what its documents must describe and their rules for structure, authority, lifecycle, authorization, and preservation. It must not turn choices made for one project into requirements for other projects.

For example, a standard may require a document to identify its relevant devices, operating systems, and environments; how behaviors are started and used; or visual choices where relevant. The project's document supplies the actual answers, whether they involve one device, several specific devices, supported device categories, menus with keyboard shortcuts, on-screen buttons, other triggers, or particular colors.

A standard must not assume computers, Windows, menus, keyboard shortcuts, or green merely because a project uses them. Examples illustrate possible answers, not restrictions. A requirement applies across projects only when the user has established it as a shared requirement; it cannot be inferred from one project's design.

## Preserve established information

Detailed working records, such as unfinished-task inventories and Pause or Ongoing return notes, may contain decisions, rationale, alternatives, evidence, and unfinished implementation details that cannot be reconstructed easily. Do not summarize, condense, or replace those details as a side effect of another task, even if the change is announced. Length alone is not a reason to shorten a record.

**Adaptable Changes sentence:**

> When updating or using this document, do not summarize, condense, remove, or rewrite established information as a side effect of another task, whether or not the change is disclosed; preserve detail still needed for planned or active work, and make only user-authorized changes or changes permitted by the document's defined lifecycle.

For lifecycle records, specify any permitted exception precisely, such as changing only the first-line Pause status/date during preparation, successful Pause, or Reactivate. Moving a complete record to `DELETE-SOON` does not authorize altering its contents. A separate summary for a conversation is allowed; it does not replace the original record.

## Keep documents within their intended purpose

A file with an inviting name can attract implementation details, history, procedures, or unrelated information that belong elsewhere. State its intended contents and limits up front. Do not treat the mere existence or name of a document as permission to add material.

**Adaptable Contents sentence:**

> This document owns [specific purpose and contents]; do not add [likely out-of-scope information] merely because the subject or filename appears related, but put that information in [its authoritative owner] instead.

For `design-scope-and-purpose.md`, use the **exact** Document Anti-Drift prescribed by `design-scope-and-purpose-document-standard.md`, not this generic example. Some document standards, including Scope and Purpose, prescribe a fixed set and order of sections; others allow sections to be added, removed, or reorganized during authorized work. Each standard defines its own structural rules and permissions; this README creates no additional approval gate.

## Do not accumulate historical material

Do not design document standards with sections intended to accumulate superseded requirements, obsolete implementation instructions, or historical Design material.

Retain useful investigative material and alternative approaches until the affected part of the project or journey has been implemented and demonstrated to work as intended. Selecting a Design or verifying an intermediate implementation layer does not by itself make earlier investigative material obsolete. Keep non-operative material clearly separate from current authoritative Design. Preserve established findings and worthwhile qualified future-facing engineering reasoning in an appropriate knowledge owner when they meet its admission and evidence requirements; retain active unapproved designs, other unproven alternatives and unresolved implementation questions in appropriate working material.

When the affected part demonstrably works as intended, coding agents proactively evaluate retained investigative material. Present recommendations to the user identifying what should be retained, what established knowledge should be transferred to an appropriate permanent owner, and what material should be removed, explaining the reasons. Obtain the user's approval before substantively removing or relocating that material. Do not require the user to initiate this evaluation. Complete approved dispositions through the applicable authorized reconciliation, preserving continuing-value knowledge and respecting existing document editing permissions.

Moving obsolete material to the end of a document is not a reliable protection against its use. AutoHotkey session evidence established that 905 of 1,599 Codex whole-file shell reads of the examined Intended Behavior documents were truncated. Some delivered historical material from the end while omitting current Design in the middle. This measurement does not establish Claude native Read truncation or reliance on the delivered material.

When historical material must temporarily remain pending review, explicitly identify it as non-authoritative material awaiting the harvesting of useful knowledge and eventual deletion. Do not allow this temporary arrangement to become a permanent historical section.

This does not prohibit purpose-specific investigation, evidence, retrospective, or other records whose legitimate responsibility includes historical information.

## Applying Document Anti-Drift

Document standards define their documents' purpose, contents, structure, authority, lifecycle and preservation requirements. Create governed documents from their applicable standards, following their authorization and development-time creation conditions. The Timely Engineering Approaches to Reuse or Beat document uses the single shared `ai-production-studio/document-standards/timely-engineering-approaches-to-reuse-or-beat-document-standard.md`; other document standards retain their established local ownership. Do not duplicate the shared standard in each project. The later integrated AI Production Studio New Project design will settle which material is inherited from Project Template, which documents are created, and when. Do not treat provisional setup guidance or a copy-ready example as an approved creation sequence.

Aim for one or two sentences, with **Contents** first (what belongs in the document and what belongs elsewhere), followed by **Changes** (what may change and what must be preserved). Use additional sentences when needed to make these boundaries clear and complete. Do not copy generic examples indiscriminately across standards or treat a `To do` placeholder as a completed standard.

For broader guidance on deciding whether and how to create or organize documents, see [`project-document-design-guidelines.md`](../document-creation/project-document-design-guidelines.md). [`0-how-to-write-document-anti-drift-sections.md`](../document-creation/0-how-to-write-document-anti-drift-sections.md) explains how to write the section for a particular document standard; it does not prescribe that standard's actual wording. These guides complement, rather than replace, the applicable rules and standards in this folder.

In a document standard, put the exact prescribed wording under `## Required Document Anti-Drift` and reproduce it in the standard's copy-ready template. In a document governed by that standard, `## Document Anti-Drift` is ordinarily the first section after the title and metadata and contains exactly that wording, without local additions. If software depends on a document's lines, headings, or markers, preserve those parsing requirements and follow the placement prescribed by its standard or authoritative producer. For generated documents, change the authoritative producer, not an individual generated copy.

An updated document standard does not itself authorize editing existing documents. Install its updated wording only through each document's authorized lifecycle and any file-specific permission rule.

Before formulating, proposing, or making a document change—even a small correction to existing text—consult its governing standard, where one exists; otherwise consult the document's authoritative owner and defined lifecycle. Verify that the information belongs in that document. Existing text gains no authority merely by being present. If proposed or existing information belongs elsewhere, report it to the user with its proper owner; do not maintain a misplaced copy, and preserve unique information until removal or relocation is authorized. An existing authorization expressly covering the document's defined lifecycle remains valid, but does not authorize unrelated corrections or loss of established content.

A direction in this or another document to add, update, or record information elsewhere grants no permission that the destination document's governing standard, defined lifecycle, or the user's authorization withholds. Before introducing or following such a direction, consult the destination's owner and editing conditions; if they conflict with the proposed routing, report the conflict rather than adding the instruction or writing the material.

Document Anti-Drift is a local reminder, not proof that an agent has read or followed the governing rules. Review the actual change against the applicable standard or authoritative owner, without treating authorized revision, cleanup, or reconciliation as prohibited.

A Scope and Purpose document also has an `## Anti-Drift` section, called **Agent Anti-Drift**, which states what the project or journey must not become. A Project Technology and Environment document has an `## Engineering Anti-Drift` section governing development and verification for established target environments. **Document Anti-Drift** instead states what the document itself may contain and how it may change. Each governing standard prescribes its applicable sections and exact wording.

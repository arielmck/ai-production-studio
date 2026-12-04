# How to Write the Document Anti-Drift Section for a Document Standard

## Document Anti-Drift

This guide explains how to write the Document Anti-Drift section contained in each document standard. That section is then copied verbatim from the standard into every document created using it. Change this guide only at the user's request, and do not add project-specific incidents, identifiers, or rules to it.

## What a Document Anti-Drift is

A Document Anti-Drift tells someone about to change a document what belongs in it, how it may change, and what must not be lost. It is intended to address two opposite mistakes:

- **Adding what belongs elsewhere.** A document with an inviting name attracts material because its subject seems related, such as implementation instructions in a Scope and Purpose document.
- **Losing what is already there.** While doing another task, an agent shortens, summarizes, or removes established information that the work still needs.

Agents may make either mistake while correcting existing text. Existing text gains no authority merely by being present.

Consult `document-standards/README.md` for the shared application and preservation rules, including the distinction between Document, Agent and Engineering Anti-Drift, exact-copy and placement requirements, document permissions, and the limits of the protection. This guide explains how to derive the wording from the governing standard; it does not replace that standard or the README.

## The two parts

Write the Contents part first, then the Changes part. Follow the README's brevity guidance without sacrificing necessary boundaries:

1. **Contents:** What the document owns, which tempting additions belong elsewhere, and where those additions should go.
2. **Changes:** Who may change the document and through which lifecycle, and what must be protected against unauthorized removal or condensation.

## What to put in

1. **What the document owns, stated concretely.** Name the information it is authoritative for. An exact section list is appropriate when the standard prescribes a fixed structure; it is not a blanket rule.
2. **Tempting additions and their owners.** For Intended Behavior, distinguish detailed history, debugging and recovery records, lessons, general process rules, and code navigation from the information the document owns. The actual approved result and its truthful proof scope legitimately remain in Intended Behavior. Do not confuse superseded history with investigative material still needed for development or verification; follow the README's retention and authorized-disposition rules. Naming the proper owner does not grant permission to edit it.
3. **The document's actual structural freedom.** State whether sections are fixed or may evolve within the standard's purpose and authorized lifecycle. Do not introduce an extra approval gate merely because a permitted section is new.
4. **Who may change it and when.** Identify the document's actual creation and editing triggers, the person or activity that authorizes them, and any separately authorized exceptions. Distinguish activities that permit authorized reconciliation from ordinary work that does not initiate a designated review. Name a file-specific permission where the standard requires one.
5. **What must not be lost.** Identify the established information the document must preserve, including technical detail still needed for planned or active design, implementation, verification, or revision. Follow the standard's authorized reconciliation and the README's preservation rules; announcing a summary does not authorize otherwise prohibited condensation.
6. **A pointer to the governing standard.** Require consultation before formulating or proposing a change, not only immediately before editing. Include a pointer to an applicable shared rule owner where the governing standard requires one.
7. **Where the document describes evolving software, what binds and what guides.** Distinguish approved behavior and continuing decisions that govern the current implementation from earlier techniques and architectures that inform, but do not automatically bind, later revisions. For Intended Behavior, use its governing standard's current distinction between effective User Agreements, their binding authority, and the alternatives that may be considered for a revision. Do not create another independently maintained statement of the User Agreement rules.

## What to keep out

- **Rules absent from the governing standard.** Document Anti-Drift summarizes the standard; it does not independently create policy.
- **Incident history and justification.** "Because an agent once added…" belongs in an investigation, retrospective, or work record, not the reusable opening.
- **Temporary or project-specific identifiers.** Avoid work-item numbers, dates, and current tool or product versions. The document standard's own path is appropriate.
- **Vague boundaries on their own,** such as "keep unrelated material elsewhere". Name the kinds of content that are easily misplaced, and identify their owners. Necessary technical detail may still require a contextual judgment about whether it is needed.
- **Wording copied indiscriminately from another document standard.** Different standards govern documents with different purposes and lifecycles.
- **Absolute prohibitions that defeat an authorized lifecycle.** For example, "never relocate" would wrongly prevent authorized transfer to a proper evidence owner.
- **Machine-readable labels that software parses.** The Anti-Drift must not imitate a software-read default, record marker, or other code-dependent line.

## Make it checkable

State a boundary concretely enough that an editor can compare a proposed change with it. The examples below illustrate writing choices, not new rules for other document types.

| Needs judgment | More checkable |
| --- | --- |
| Keep unrelated material elsewhere. | Keep detailed history, debugging and recovery records, lessons, general process rules and code navigation with their proper owners. |
| Keep this document focused. | A Scope and Purpose file contains exactly the four sections named by its standard, in order, and no others. |
| Don't lose useful detail. | Do not remove or condense established content except through an explicitly authorized change or the standard's defined lifecycle; never shorten technical detail still needed for planned or active work. |
| Change this document carefully. | Modifications to a Scope and Purpose file are prohibited unless the user explicitly requests changes to that specific file. |

## Steps for a new or revised document standard

1. **Settle the standard first:** what its documents own, when they are applicable, how their structure may evolve, and their authorized lifecycle. The Document Anti-Drift summarizes those rules. The later integrated New Project design will establish the Studio project-creation checklist; do not presume that checklist already exists. Conditions arising during project development may belong in the applicable document standard.
2. **Choose the right strictness,** using the patterns below as examples; follow the actual governing standard rather than applying another document type's restrictions.
3. **Name tempting additions and check routing.** Ask what an agent might put in the document just because an existing paragraph or the title seems related. Check directly affected instructions that route information into or out of documents of this type against the applicable owners' scope, lifecycle and authorization. Correct conflicting routing at its source through authorized work, or report the conflict when the necessary authorization is absent. The Anti-Drift does not remove a conflicting instruction elsewhere.
4. **Draft the Contents part, then the Changes part.** Keep the detail necessary to express the specific boundaries without reproducing the full standard.
5. **Run the incident test.** Consider a concrete misplaced or lossy edit the wording is meant to address. Check whether the relevant boundary can be identified from the wording, and tighten a vague boundary rather than merely repeating "be careful".
6. **Match the text exactly:** the prescribed wording in `## Required Document Anti-Drift`, the standard's copy-ready template, and every document copy installed under the applicable authorization. Follow the README for placement and software-dependent exceptions.
7. **Review against this guide and the governing standard** before adopting or installing the wording. Follow the README's actual-change review requirements; drafting or installing the heading does not establish dependable consultation or a reduction in drift.

## How strict, by governing document standard

These examples illustrate different writing patterns. The applicable standard owns each document's actual structure, applicability, permissions and lifecycle.

| Standard's structure and lifecycle | Example governing standards | Pattern |
| --- | --- | --- |
| Restricted structure | Scope and Purpose | Exactly four sections in order: `Document Anti-Drift`, `Scope and Purpose`, `North Star`, `Anti-Drift` (Agent Anti-Drift). Changes only at the user's explicit request for that file. |
| Fixed factual structure | Project Technology and Environment | Seven prescribed sections in order, including both prescribed Anti-Drift sections; preserve verified facts and exact reader contracts; after initial setup, specific changes require the user's express approval. |
| User-designated retrospective | Design Retrospective | Name owned findings and exclusions; normally create and populate at project completion, with earlier creation or additions only at the user's explicit authorization. Agents do not initiate retrospective work during ordinary development, including journey completion. Preserve established findings and follow the standard's authorized correction and structural rules. |
| User-designated reuse review | Project Retrospective Reuse Considerations | Name owned reuse candidates and exclusions; create for a user-designated review near project completion after the relevant work demonstrably works. Do not add or evaluate candidates during ordinary work or journey completion. Preserve evidence, limitations and decisions; follow the standard's separately authorized correction and structural rules. |
| Change-coupled registry | Project ERR-WARN Identifier Registry | Tie revision to the authorized change the registry records or a specifically authorized correction; preserve identifier meanings and the historical spellings and reader-sensitive structures required by the standard. |
| Living design and navigation | Intended Behavior, Agent Code Map (optional) | Name content and exclusions, allow the defined lifecycle, protect needed technical detail, and distinguish lasting requirements from guidance that may change. |

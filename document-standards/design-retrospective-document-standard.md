# Reusable Design Retrospective Document Standard

Use this standard for project-level and journey-level `design-retrospective.md` documents. Preserve the most valuable lessons from completed work that can improve the quality of future applications and the efficiency of creating and completing them. A retrospective is a forward-looking improvement record, not a chronology, implementation checklist, debug or recovery log, or duplicate Design.

## Required Document Anti-Drift

In each document governed by this standard, place the following exact wording under `## Document Anti-Drift` as its first section, after the title and metadata where present. Copy the wording unchanged; any code-dependent placement exception must preserve the software's parsing contract.

```text
This document owns concise, evidence-backed lessons, improvements, and reuse opportunities that can benefit the current project, later journeys, or future projects; detailed chronology, debugging and recovery records, verification logs, authoritative behavior specifications, and implementation instructions belong with their proper owners.

Consult `document-standards/design-retrospective-document-standard.md` before formulating, proposing, or making changes. Add or revise content only during a retrospective review explicitly designated by the user, or through a separately authorized correction; do not add findings during ordinary work, including journey completion, however relevant this document seems. Distinguish approved improvements from unproven trials and reuse candidates, and preserve established lessons without incidental removal or condensation.
```

## Authorized Retrospective Review

Design Retrospective documents are normally created and populated at project completion, when the user explicitly designates the review. The user may explicitly authorize earlier creation or additions, but agents must not initiate them independently during ordinary project work. The existence of a retrospective file, journey completion, a discovery or improvement, and a conversation closeout do not authorize adding or evaluating retrospective material. A separately authorized narrow correction may be made without opening the review or assessing the other contents. During ordinary work, follow the established information owners and routing in `design/README.md`; do not create a substitute lesson log or write speculative retrospective entries. Evaluate existing preliminary entries against the completed work rather than assuming they have been validated.

## Project and Journey Scope

Use `design/project/design-retrospective.md` for overall project conclusions, supported cross-journey lessons, and relevant Production Studio improvement decisions. At the designated review, also create a `design-retrospective.md` in each journey's directory for that journey's lessons; do not split one journey into files for individual retrospective subjects. Keep journey-specific findings with the applicable journey and synthesize their implications at project level without duplicating the findings. Evaluate existing journey retrospectives at the designated review before deciding whether to retain or revise them. Respect their editing permissions and preserve continuing-value information when making an authorized disposition.

## Structure and Content

Begin with `## Document Anti-Drift` followed by `## Human Summary`: one short plain-language paragraph highlighting the most valuable forward-looking findings. Organize the remaining content around what the completed work actually taught us. No fixed number of findings, mandatory content categories, or additional sections are required. Use meaningful headings when they help; retain existing useful organization where appropriate. If there is nothing useful to report, say so rather than inventing findings or actions. `None.` is acceptable where a retained section has no relevant content.

Lead with the highest-value, non-obvious lessons. Explain enough of the observed circumstances and results to make each finding understandable and actionable. Distinguish observations from inferred explanations and expected benefits that remain untested; reference existing evidence where useful rather than copying detailed evidence. Distinguish the finding's applicability, evidence and approval status: a trial may be approved but remain unproven, and a local improvement need not be a recommendation for every future project. Do not claim proven transferability from success in one project. Prefer concise wording without losing distinctions or evidence needed for later decisions.

For an outstanding improvement, proposed trial, or unresolved evaluation, identify the intended change or question, its owner or destination, the next useful action, and whether it is approved or proposed. For a trial, identify what to try and a practical result by which its effect on efficiency and app quality could be judged. Do not turn vague possibilities into obligatory work. For a completed improvement worth preserving, state what was improved, where it was made, and its demonstrated value or limits; do not invent a further action. Recording a finding, proposal, trial or candidate does not authorize its implementation, standardization or promotion.

Keep actual current rules and behavior in their established authoritative owners, engineering findings and recovery evidence in the Project Acquired Knowledge Library under its own admission rules, and deliberately postponed work in Deferred Work. Identify a useful retrospective implication without copying those owners or turning the retrospective into a work tracker. The separate Project Retrospective Reuse Considerations standard governs evaluation of existing artifacts for cross-project reuse; refer to that review's findings where relevant rather than duplicating candidate evaluations or starting the reuse review from this document. Follow the existing authorization and promotion workflow in `design/README.md`.

## Copy-Ready Template

Use the applicable project or journey name in the title. Add only headings and findings that serve the actual retrospective.

```markdown
# [Project or Journey Name] - Design Retrospective

## Document Anti-Drift

This document owns concise, evidence-backed lessons, improvements, and reuse opportunities that can benefit the current project, later journeys, or future projects; detailed chronology, debugging and recovery records, verification logs, authoritative behavior specifications, and implementation instructions belong with their proper owners.

Consult `document-standards/design-retrospective-document-standard.md` before formulating, proposing, or making changes. Add or revise content only during a retrospective review explicitly designated by the user, or through a separately authorized correction; do not add findings during ordinary work, including journey completion, however relevant this document seems. Distinguish approved improvements from unproven trials and reuse candidates, and preserve established lessons without incidental removal or condensation.

## Human Summary

[One short paragraph on the most valuable forward-looking findings, or state that there are none.]
```

# Project Retrospective Reuse Considerations Document Standard

Use this standard for `design/project/project-retrospective-reuse-considerations.md`, a project-level record for possible reuse of completed or sufficiently stable project artifacts in other projects. Its purpose is to evaluate whether existing artifacts deserve cross-project reuse; it is not a place for rules the current project must follow, an implementation plan, a running idea log, or an archive of work.

## Required Document Anti-Drift

Place the following exact two paragraphs under `## Document Anti-Drift` as the document's first section, after its title and any existing metadata. Reproduce them unchanged in the template and in the document.

```text
This document owns evidence-backed candidates for possible cross-project reuse from completed or sufficiently stable project artifacts; current operating rules, intended behavior, implementation instructions, speculative future features, detailed recovery evidence, and history belong in their existing authoritative owners.

Consult `document-standards/project-retrospective-reuse-considerations-document-standard.md` before formulating, proposing, or making changes. Add or evaluate reuse candidates only during a reuse review explicitly designated by the user, normally near project completion after the relevant implementation is finished, or through a separately authorized correction; do not accumulate ideas here during ordinary design, implementation, testing, continuation, or journey closeout. Preserve existing candidate evidence, limitations, and decisions without incidental removal, condensation, or promotion.
```

## Creation and Review Lifecycle

Create this document when the user first designates a reuse review; do not create an empty candidate file merely because a project starts. An existing file is not an invitation to keep adding material. The user may designate a reuse review near project completion, separately from or during a designated retrospective review. Neither the end of a journey nor a normal implementation checkpoint automatically starts either review.

Before a designated review, record current behavior and operational constraints in the governing Design, established knowledge in the appropriate KP, INV, TECH or Studio AP owner under the Library's admission and evidence rules, and specifically deferred work in Deferred Work when the user deliberately postpones it. Do not create a new holding log or write an unproven reuse idea to this document. Unrecorded possibilities may be reconsidered later from finished code, prompts, Git and established source records.

A specifically authorized factual, ownership, or reference correction is allowed outside a reuse review. Such a correction is not authorization to review, promote, condense, or expand the other candidates. Material that was placed here incorrectly must retain its still-useful obligations and evidence when moved to its proper owner.

## Candidate Contents and Boundaries

During the designated review near project completion, decide which completed or sufficiently stable project artifacts deserve consideration for cross-project reuse, based on what the project has demonstrated. Do not predetermine candidate categories or how selective the review should be. For each candidate, state what exists, its owner, evidence and limitations, why it might help a different project, and what remains to establish transferability. Keep questions and unproven cross-project applicability visibly provisional. No fixed candidate-heading structure is required; do not reformat older candidates just to adopt this standard.

Current project behavior belongs in its Intended Behavior Design. Project-wide documentation and naming conventions belong in `design/README.md` or another existing current owner. Recovery evidence belongs in the Project Acquired Knowledge Library under its own admission rules. Do not copy those rules into a candidate merely to keep the idea self-contained: point to the live owner and assess only its possible use elsewhere.

This document is distinct from any user-authorized record of fundamental Best Ideas for possible cross-project adoption and from a retrospective, which is a separately designated improvement review. Selection of artifacts for cross-project evaluation and their transfer destination belong to the applicable designated promotion review and its authorized owners; this document does not establish a cross-project discovery or reuse architecture. No review or promotion automatically begins from the existence of this document.

## Copy-Ready Template

```markdown
# Project Retrospective Reuse Considerations

## Document Anti-Drift

This document owns evidence-backed candidates for possible cross-project reuse from completed or sufficiently stable project artifacts; current operating rules, intended behavior, implementation instructions, speculative future features, detailed recovery evidence, and history belong in their existing authoritative owners.

Consult `document-standards/project-retrospective-reuse-considerations-document-standard.md` before formulating, proposing, or making changes. Add or evaluate reuse candidates only during a reuse review explicitly designated by the user, normally near project completion after the relevant implementation is finished, or through a separately authorized correction; do not accumulate ideas here during ordinary design, implementation, testing, continuation, or journey closeout. Preserve existing candidate evidence, limitations, and decisions without incidental removal, condensation, or promotion.
```

# design-scope-and-purpose.md

Project: AI Production Studio

## Document Anti-Drift

Apart from this fixed section, this document contains exactly three sections, in order: a one-paragraph `Scope and Purpose`, a one-sentence `North Star`, and an agent-facing `Anti-Drift` of one to three paragraphs (four when genuinely necessary), optionally followed by a short numbered list of feature tests. Metadata identifies the document's subject only. Detailed behavior and divisions of responsibility belong in Intended Behavior, implementation guidance in its appropriate Design or code owner, code navigation in its navigation owner, and process history in its established history or evidence owner; do not add these or additional sections here.

Consult `document-standards/design-scope-and-purpose-document-standard.md` before formulating, proposing, or making changes; modifications to this file are prohibited unless the user explicitly requests changes to this specific file. Preserve established information outside the expressly authorized change; do not incidentally remove or condense it, and preserve unique misplaced information until its relocation is authorized.

## Scope and Purpose

AI Production Studio enables us to conceive, develop, verify and maintain increasingly excellent software with AI agents across a growing portfolio anticipated to comprise roughly 20 to 50 projects, primarily personal web applications. It establishes shared engineering practices, useful tooling and reusable project foundations so each project benefits from what we have learned, while retaining its own product decisions and appropriate local ownership. Effective human-agent communication is part of the engineering system: humans should understand the real choices and results without repeated interpretation or unnecessary effort.

## North Star

I can create better and better software, faster and faster, with agents that make excellent engineering decisions, learn from previous work and communicate so I can understand and act without unnecessary effort.

## Anti-Drift

Do not turn one project's choices or one agent's interaction system into universal requirements merely because they worked there. Shared authority is maintained once; reusable starting material and local decisions may belong to the projects that inherit and use them. Preserve the distinction between shared engineering principles and agent-specific or project-specific mechanisms.

Do not absorb the substantive responsibilities of the human or the products being developed. The Studio improves how we create software; it does not dictate unnecessary uniformity in the software we create or make human decisions on the user's behalf.

Do not accumulate process, rules or infrastructure for their own sake. Prefer applying or improving an existing owner to adding another; judge new responsibilities by the actual improvement they bring to engineering quality and the complete cost of developing and using software.

# Project Document Design Guidelines

## Document Anti-Drift

This guide owns practical guidance for deciding whether to create, name, organize and develop project documents and groups of files. Keep binding engineering rules, document standards, approved Design, technical facts and setup procedures with their respective authoritative owners; revise this guide deliberately, preserving its useful principles without turning it into a competing rulebook or mandatory project-creation procedure.

## Purpose

Help the human directing a project, with the assistance of AI agents, establish useful, well-named and well-organized documents from the start, so they are easy to find, understand, use and maintain as the project develops. Reduce avoidable future renaming, reorganization, conflicting guidance and loss of information by making the important ownership and usage decisions before creating substantial content or dependencies.

These are practical design guidelines, not a requirement to produce a particular set of files. Follow existing authoritative rules and applicable document standards. Improve the organization when real experience warrants it; the objective is to prevent avoidable rework, not to freeze the first design forever.

## 1. Establish the purpose before creating a file

Start with what the information needs to accomplish, not a proposed filename or directory structure.

- Who needs it, at what point in their work, and what decision or action will it improve?
- Is there an existing authoritative owner that already serves this purpose? Would an addition to that owner or a reference be sufficient?
- Does an applicable document standard already establish the document's purpose, name, location, structure and lifecycle?
- Does the proposed document earn its continuing reading, retrieval and maintenance cost?

State the document's principal responsibility in a single clear sentence if possible. If the sentence combines unrelated responsibilities, reconsider the division. Several related subjects can legitimately belong together when they serve one coherent purpose.

Create what will be useful, not everything that could conceivably be documented. Consider expected future use without building an elaborate structure for speculative needs.

## 2. Decide what belongs where

Design the organization of a group of documents before drafting them. Identify each document's responsibility and authority, its natural neighbors, and the information that should remain elsewhere. There should be a clear answer to: **Where does this information belong, and which document is authoritative for it?**

The following Studio examples illustrate different responsibilities, not a mandatory taxonomy or a required set of documents for every project.

| Responsibility | Natural home or example |
| --- | --- |
| Why the project or journey exists, its desired result and conceptual boundaries | `design-scope-and-purpose.md` |
| Enduring principles, foundational concepts and their reasons | `foundations.md` |
| Operative shared engineering rules | `engineering-rules.md` |
| Logical component relationships, responsibilities, interfaces and contracts | `architecture.md` |
| Actual technologies, environments, configuration and consequential operating facts | `project-technology-and-environment.md` |
| Approved product behavior, requirements and applicable User Agreements | `design-intended-behavior.md` and its governing Design owners |
| Orientation and routes to authoritative information | `README.md` |
| Instructions that must reach coding agents | The applicable agent instruction owner, such as `AGENTS.md` |
| Decisions to consider during conception versus practical establishment instructions | `project-creation-questions.md` versus `getting-started.md` |
| Reusable problems, investigations, techniques and established knowledge | The applicable Project Acquired Knowledge Library owners, including KP, INV and TECH |
| Deliberately postponed work, review coverage or promotion status | The applicable ledger |
| Unapproved alternatives and temporary thinking | Clearly identified working material, separate from operative authority |

Keep genuinely shared guidance in AI Production Studio. Keep project-specific behavior, decisions, configuration and local conventions with the project that uses them. Project Template provides reusable starting material. Legitimate project-local copies govern their own projects; they are not necessarily competing copies of a shared rule. Do not remove useful local ownership merely to centralize information.

## 3. Choose the right level of organization

**A section** is appropriate when the material belongs to an existing document's purpose, authority and change lifecycle.

**A separate file** is appropriate when the material has a distinct continuing responsibility, audience, consultation point or lifecycle that would be obscured inside another document. Split substantial material when doing so makes necessary information easier to find and use, not merely to reduce file length.

**A folder** is appropriate when several related files form a meaningful area that benefits from being grouped. Establish the purpose of the group and each file before writing their contents. Make the group discoverable through an appropriate existing README; add a folder README when its own navigation or explanation would be useful.

Do not create empty folders, placeholder documents or unused sections for possible future content. Follow required template placeholders at their prescribed development stage. Prefer a structure that can grow naturally without scattering information that readers need together.

## 4. Choose names that reveal responsibility

A good filename tells someone unfamiliar with the project's history what the file is about and why they might consult it.

- Use short, specific, enduring names and consistent terminology. Let the folder provide context rather than repeating it in every filename. Make neighboring filenames distinguishable, including in a narrow File Explorer column.
- Match the document's title directly to its filename, allowing normal capitalization, spacing and punctuation. Use established naming conventions; for example, `engineering-rules.md` and `Engineering Rules`. Conventional entry points, such as `README.md` and `AGENTS.md`, may have identifying titles. An established sorting prefix such as `0-` can help when a guide genuinely belongs first.
- Avoid vague authoritative filenames such as `miscellaneous.md`, `details.md` or `notes.md`. Use terms such as rules, guidelines, questions, architecture, brainstorm and ledger accurately. Use `current`, `latest` or `status` only when the file actually owns that kind of information.
- Settle names and locations before introducing links, imports, checks, scripts or other dependencies. Preserve prescribed filenames and exact machine-readable identities; do not rename configuration or operational files merely for visual uniformity.

The recent Studio reorganization illustrates the distinction: `foundations.md` describes enduring principles more accurately than the former `design-behavior-details.md`, and `engineering-rules.md` describes the broader engineering responsibility more accurately than `implementation-rules.md`. Separating logical Architecture, physical Technology and Environment facts, and provisional brainstorming clarified three different responsibilities that had shared one file. Those choices would have been cheaper before other instructions and checks depended on the old names.

## 5. Establish the opening before writing substantial content

### Document Anti-Drift

For a substantial maintained document, establish the appropriate Document Anti-Drift at creation. Ordinarily it is the first section after the title and metadata, followed by Purpose. Respect the applicable standard or software-dependent placement requirements.

Document Anti-Drift protects against two opposite problems: adding information that belongs elsewhere and losing established information while making a change. Write the Contents part first, then the Changes part:

- **Contents:** What the document owns, what tempting additions belong elsewhere, and their proper owners.
- **Changes:** The applicable authority and lifecycle for changing the document, and the established information or contracts that must be preserved.

Prefer a short statement of enduring responsibilities and meaningful boundaries, rather than an exhaustive list of today's headings. For a document without a prescribed Anti-Drift, a useful starting pattern is:

> This document owns [specific continuing responsibility]. Keep [likely misplaced information] with [its appropriate owners]. Revise it through [the applicable authorized lifecycle], preserving [necessary information, decisions and contracts].

Adapt the wording to the actual document. Do not invent restrictions or permissions. Where a document standard prescribes exact wording, use that wording without local additions. Consult the applicable local [`document-standards/README.md`](../document-standards/README.md) and individual standard. For developing a new or revised standard's prescribed wording, use [`0-how-to-write-document-anti-drift-sections.md`](0-how-to-write-document-anti-drift-sections.md).

Document Anti-Drift governs the document. Agent Anti-Drift protects the project's or journey's conceptual direction; Engineering Anti-Drift protects engineering for the established target environments. These are distinct responsibilities. A statement of protection does not by itself establish that an agent consults or follows it.

### Purpose

Explain why the document exists, who benefits, when it is useful and what result it helps them achieve. One focused paragraph is usually sufficient. A purpose should not simply repeat the title or list the sections.

For example, Architecture's purpose is to make the Studio's systems understandable and adaptable by establishing which components are responsible for what, how they work together and which guarantees must survive improvements.

Distinguish the purpose of the document from the purpose of the project or feature it describes. Do not add redundant Purpose, Goal and North Star sections when the applicable standard or the document's actual needs do not call for them.

## 6. Organize the contents for their actual use

Choose headings around the reader's questions and the document's responsibilities, rather than the chronology in which material was discovered. Put the important entry points early. Use a consistent heading hierarchy and direct references to authoritative files. Follow prescribed sections and their order where applicable; otherwise allow the organization to evolve within the document's purpose.

Keep operative rules and approved Design distinguishable from proposals, evidence and historical material. Substantial or long-lived brainstorming may need separate working material so unapproved alternatives cannot be mistaken for current requirements. Give temporary material a clear status, intended use and retirement condition. Retain useful investigative detail until it has served its purpose; preserve continuing-value knowledge in its proper owner and retire obsolete working material through authorized disposition. Do not turn an authoritative document into an accumulation of superseded instructions and unrelated history.

A navigation document should identify where to go, why and when, not reproduce the contents of every file it names. Add or update useful navigation when creating, moving or retiring a document.

## 7. Establish how the document will actually be used

A well-designed document is valuable only if the intended reader can find and use it when needed.

**For humans and agents:** Decide who needs the document and at which decision or action point. Prefer existing navigation, applicable standards, instruction references and on-demand consultation where sufficient. Reserve always-loaded context for guidance that genuinely needs to be present there. Do not assume that a pointer, import or installed file proves consultation or correct application. Establish necessary delivery within the applicable authorized design; do not create extra instruction machinery merely because a new document exists.

**For software readers:** Identify exact paths, filenames, headings, field formats, markers, encoding or other properties that a program depends on before introducing the dependency. Keep the contract with its appropriate authoritative owner and make the document's preservation boundary clear where relevant. Respect existing machine-readable requirements and the authoritative producer of generated files. Do not insert Markdown opening sections into configuration, code or other machine-readable files indiscriminately.

Before creating or moving files, consider the directly affected references, readers and permissions. Verify the actual changed paths and necessary contracts using proportionate existing checks or direct inspection. Preserve accurate historical references; correct live ones that would otherwise become misleading or broken.

## 8. Apply these guidelines at the beginning of the work

For a new project, first establish the intended human result and relevant supported use. Use Project Template and the applicable document standards to establish the necessary starting foundation. Create documents when their applicability and contents are established; do not treat an illustrative folder structure or list of document kinds as a final creation sequence.

For a new area of an existing project, understand its current owners before adding files. Recommend the smallest coherent organization that serves the new work well, including any worthwhile improvement to existing ownership. Do not make an unrelated reorganization a prerequisite for a narrow addition.

The same necessity, responsibility and naming principles apply to code, tests, configuration and generated files. Their structure and preservation must respect the applicable technical conventions and actual readers rather than imposing document formatting on them.

### A useful way to ask ChatGPT for help

> Before creating the files for this work, establish what they need to accomplish. Check existing owners and applicable standards, then recommend the best complete organization: the actual filenames and locations, each document's purpose and appropriate Document Anti-Drift, and how its intended readers will find and use it. Consider a simpler arrangement and reasonable future growth. Explain the meaningful human choices; establish technical suitability and dependencies through proportionate source-based review before asking me to authorize the result.

Use this as a discussion starter, not a mandatory questionnaire or an executable agent assignment. For a small addition, the useful reasoning may take only a few sentences. For a substantial group of documents, settle the coherent arrangement before drafting and installing it. Keep reviews focused on that proposed result and its consequential dependencies, not the entire project.

## The final test

Could a human or coding agent unfamiliar with the project's history determine where information belongs, what authority it has, when to consult it and how it may change without damaging another responsibility?

**Create useful owners, give them revealing names, establish their purposes and protect their boundaries from the start.**

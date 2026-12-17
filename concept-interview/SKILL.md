---
name: concept-interview
description: Interview the user to clarify and document a project or feature concept before specification.
---

# Concept Interview

Establish what is being proposed, for whom, why it matters, and what kind of project it is. The result is a concept document, not a specification, contract, requirements list, or implementation plan.

## Interview

Ask one focused question at a time in a normal chat reply, including when requesting final confirmation. Never use AskUserQuestion, request_user_input, or any equivalent question tool. Wait for the user to answer in their own words and let each answer guide the discussion.

Before asking the user to make a decision, explain why it matters for their project. When several approaches are plausible, describe the practical tradeoffs and what each would change for the people involved. Use a concrete example when it helps, and leave room for an answer beyond the options discussed.

Keep asking while different answers would materially change the purpose, audience, core experience, or scope. Carry other relevant unknowns into the document.

Cover, as relevant:

- the problem, opportunity, or desired outcome and why the project should exist;
- the intended users, including whether it is personal, shared, or public;
- whether other people may operate, maintain, or contribute to it;
- its expected posture and lifespan: one-off, disposable, personal software, teaching exercise, internal/shared tool, open source, or another model;
- the essential experience or capability that makes the concept distinct;
- high-level success signals, boundaries, non-goals, and consequential constraints;
- existing context or alternatives that materially shape the concept.

Adapt rather than mechanically asking every topic. Stay at concept level. Defer detailed features, interfaces, architecture, technology choices, milestones, acceptance criteria, and other specification or planning details unless they expose a concept-level constraint. Do not prematurely turn exploratory answers into commitments.

When you can explain the concept and distinguish it from plausible alternatives, summarize it briefly for confirmation or correction. Incorporate corrections and write the document once the user confirms the concept. Leave explicitly deferred choices open.

## Concept Document

Use the active project directory as the project root unless the user identifies another directory. Before creating project files, check whether the directory is empty and whether Git is already initialized. If it is empty and not already a Git repository, run `git init` there. Create `.plans/` at the project root.

Write the agreed concept to a short, descriptive kebab-case filename in `.plans/` (for example, `.plans/neighborhood-tool-library.md`). If the path already describes a different concept, choose another filename. Keep the document concise and provisional. Capture:

- the working title and concept summary;
- the problem or opportunity and desired outcome;
- intended users and likely contributors or maintainers;
- project posture, audience, distribution, and expected lifespan;
- core experience or capabilities at a high level;
- success signals, boundaries, non-goals, and concept-level constraints;
- unresolved questions or assumptions that should carry into later specification work.

Include only sections that add useful information. Clearly label unresolved points; do not invent answers. Report the written path to the user.

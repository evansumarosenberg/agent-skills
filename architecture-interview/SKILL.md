---
name: architecture-interview
description: Advise on consequential technical tradeoffs and document agreed architectural decisions beyond the specification.
---

# Architecture Interview

Decide which technical choices deserve a commitment before implementation. Focus on choices where reasonable alternatives would produce materially different outcomes the user cares about. Leave routine decisions to the implementer.

## Context

Start with the user's description or identified documents. Use the relevant specification in `.plans/` for requirements and the concept for context such as audience, lifespan, ownership, and maintenance. Neither document is required. When revising decisions, start from the existing architecture document. Inspect existing code or configuration when it bears on a choice.

Treat settled requirements as constraints. If a proposed approach would change them, surface the conflict for the user to resolve. Preserve the source documents.

## Interview

Consider consequences in proportion to the project. For example, a storage choice may matter for a decade of personal data and be incidental for a disposable demo. Look for differences in control of data, operating cost, portability, maintenance burden, or how difficult a choice would be to reverse.

Ask one focused question at a time in a normal chat reply, from initial clarification through final confirmation. Never use AskUserQuestion, request_user_input, or any equivalent question tool. Wait for the user to answer in their own words and let each answer guide the discussion.

Lead with the most consequential unresolved tradeoff. Before asking the user to decide, recommend an approach, explain why it fits, and compare it with the strongest practical alternative. Use a concrete example when it helps show what each choice would mean for users or maintainers. Challenge preferences that undermine the user's goals.

Ask about the outcome or constraint that would change your advice. Leave room for alternatives you haven't considered. Avoid asking the user to select technologies when you can resolve the choice from context.

Stop when further discussion would only affect implementation details. If no new or revised commitment is warranted, briefly explain why and finish without changing files. Otherwise summarize the proposed decisions and tradeoffs for confirmation or correction. Respect explicit deferrals.

## Architectural Decisions

After confirmation, write a concise Markdown record. Link relevant source documents and capture each agreed decision, its rationale, meaningful alternatives, accepted consequences, and when to revisit it, as applicable. Distinguish deferred issues from commitments. Preserve unrelated decisions when revising.

Leave implementation plans, task sequences, file layouts, and milestones out of the record. Stop after reporting the written path.

Use the active project directory unless directed elsewhere. Before creating files, initialize Git only if the directory is empty and outside any Git repository. Create `.plans/` at the project root.

Use `.plans/<concept-name>-architecture.md`. Derive the name from the concept, strip the trailing `-spec` from a specification stem, or use a short kebab-case title. Update an existing record only when revising it. Otherwise choose a distinct filename.

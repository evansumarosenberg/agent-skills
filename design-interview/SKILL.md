---
name: design-interview
description: Interview the user to turn a concept document or an idea described in chat into a functional specification.
---

# Design Interview

Establish what the project or feature must do, for whom, and how users can tell it works. Produce a specification in `.plans/`. Stop before implementation planning.

## Starting Point

For a new specification, use the identified concept document, the relevant concept in `.plans/`, or the user's standalone description. When revising, start from the existing specification and preserve unrelated decisions.

If the intended proposal is unclear, ask which one to use. Build on settled decisions. Treat tentative ideas and open questions as such. Follow explicit changes from the user and clarify consequential conflicts.

## Interview

Ask one focused question at a time in a normal chat reply, from initial clarification through final confirmation. Never use AskUserQuestion, request_user_input, or any equivalent question tool. Wait for the user to answer in their own words and let each answer guide the discussion.

Start with the unresolved decision that most affects scope or behavior. Before asking the user to decide, explain why it matters. When several behaviors are plausible, walk through the same concrete scenario for each so the user can compare what people would experience and weigh the tradeoffs. Leave room for other approaches.

Explore what matters for this project, including:

- who can do what and under which conditions;
- the main workflows, inputs, outputs, and changes users can observe;
- rules, limits, exceptions, and recovery when something goes wrong;
- relevant quality requirements, compatibility constraints, and non-goals;
- examples or acceptance criteria that distinguish correct behavior from a failure.

Keep asking while different answers would materially change the requirements or how to judge success. Respect explicit deferrals. Once the main workflows and boundaries are clear, summarize the consequential decisions and remaining questions for confirmation or correction.

## Specification

After confirmation, write a self-contained Markdown specification. Briefly establish purpose and scope, link the source concept when available, and organize requirements around the user's goals. Make expected behavior specific enough to evaluate. Separate assumptions and open questions from agreed requirements. Do not invent thresholds or promote suggestions into commitments. If multiple observable behaviors fit the agreement, specify only what they share or label the additional choice as an assumption. Apply this to acceptance examples too.

Include mandated technical constraints as requirements. Leave architecture choices, implementation techniques, task breakdowns, sequencing, estimates, and milestones to later planning.

Use the active project directory unless the user specifies another. Before creating files, initialize Git only if the directory is empty and outside any Git repository. Create `.plans/` at the project root.

Use `.plans/<concept-name>-spec.md`, taking the name from the concept filename or a short kebab-case title. Preserve the source concept. If the destination exists, update it only when revising that specification. Otherwise choose a distinct filename. Report the written path.

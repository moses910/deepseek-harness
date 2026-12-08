# Planning and Slicing

Read this before the Align, Spec, or Slice phase.

## Grilling

Map the plan as a **design tree**: every decision branches into the decisions that hang off it. Work the tree in rounds.

A question belongs to this round only when its prerequisites are settled. That set is the **frontier**: the questions you can ask now without guessing at answers you have not heard. Ask the whole frontier in one round, numbered, each with your recommended answer.

```
❓ **Q1** - **<question title>**: <body, with options where they exist>

➡️ <your recommended answer>
```

Word each question so "yes" accepts the recommendation.

Each round's answers push the frontier outward. Recompute it and ask the next round. A question that depends on an open question in this round waits.

Facts are your job: read the code, run the command, dispatch a sub-agent. Never ask the user for something you can look up. Decisions are the user's: put each one to them and wait.

Done when the frontier is empty and the user confirms shared understanding. Do not act before that confirmation.

## Domain language

A shared language pays back every session: shorter prompts, consistent names, a codebase the agent can navigate.

- **Challenge conflicts.** If the user's term disagrees with `GLOSSARY.md`, say so and ask which meaning is right.
- **Sharpen fuzzy terms.** "Account" might mean Customer or User; make the user pick.
- **Stress-test with scenarios.** Invent edge cases that force precision about where one concept ends and the next begins.
- **Cross-check the code.** If the stated behaviour and the code disagree, surface the contradiction.
- **Write terms down inline.** Create or update `GLOSSARY.md` the moment a term is resolved. Keep it a glossary: no implementation detail, no spec, no scratch pad.
- **Offer ADRs sparingly.** All three must hold: hard to reverse, surprising without context, and the result of a real trade-off.

## Prototype

A prototype is throwaway code that answers one question. The question picks the shape:

- **Logic or state model** → one shareable HTML file with free-play buttons and tabbed walkthroughs of hard cases.
- **UI** → several radically different variations on one route, switchable from a floating bar.

Rules: mark it as a prototype, make it trivial to run, keep state in memory, skip polish, and surface the full relevant state after every action.

When the answer lands, fold the validated decision into the real code and keep the prototype as a primary source on a throwaway branch. Record the verdict and the question it settled next to the work.

## Spec

Synthesize; do not interview again. Use the project's domain vocabulary, respect local ADRs, and agree the seams with the user before writing.

```
## Problem Statement
The problem from the user's perspective.

## Solution
The solution from the user's perspective.

## User Stories
1. As an <actor>, I want a <feature>, so that <benefit>
(A long, exhaustive list.)

## Implementation Decisions
Modules built or modified, interfaces changed, architectural decisions,
schema and API contracts, specific interactions.
No file paths and no code snippets.

## Testing Decisions
What makes a good test here, which modules are tested, and prior art.

## Out of Scope
What this spec deliberately does not cover.

## Further Notes
Anything else.
```

Exception: a prototype snippet that encodes a decision (a state machine, reducer, schema, or type) may be inlined, trimmed to the decision-rich part.

## Tickets

Break the spec into tracer bullets:

- Each ticket cuts a narrow but complete path through every layer.
- A completed ticket is demoable or verifiable on its own.
- Each fits one fresh context window.
- Prefactoring comes first: make the change easy, then make the easy change.

Each ticket declares its **blocking edges**: the tickets that must finish before it starts. A ticket with no blockers can start now.

Wide refactors are the exception. One mechanical change whose blast radius spans the codebase cannot land green as a slice. Expand (new form beside old), migrate in batches sized by blast radius, contract (delete the old form). If batches cannot stay green alone, share an integration branch that they all block and verify green there.

Quiz the user on the breakdown before publishing: granularity, correctness of the edges, and whether any ticket should be merged or split.

Local ticket:

```
# <NN>: <Title>

**What to build:** the end-to-end behaviour, from the user's perspective.

**Blocked by:** <ticket numbers/titles>, or "None (can start immediately)".

**Status:** ready-for-agent

- [ ] Acceptance criterion
```

Tracker ticket:

```
## Parent
<parent issue, when the source was an existing issue>

## What to build
<end-to-end behaviour>

## Acceptance criteria
- [ ] Criterion

## Blocked by
<ticket references, or "None">
```

Publish in dependency order, blockers first.

## Research

When a decision needs external facts, dispatch a background agent against primary sources and have it leave a cited Markdown file in the repository. Keep working while it reads, then take the file into Align.

---
name: dev-skills
description: "Use when planning, building, debugging, reviewing, or shipping a code change, or when deciding which engineering step comes next: align, spec, slice, test-first build, two-axis review, ship. Distilled from mattpocock/skills."
---

# Dev Skills

A compact, tool-agnostic practice for building software with an agent, distilled from the engineering bucket of [mattpocock/skills](https://github.com/mattpocock/skills). The premise is small, composable steps with a fast, honest feedback signal at each one.

**Local rules win.** A repository's own `AGENTS.md`, `CONTRIBUTING.md`, coding-standards docs, and local skills define its standards; this skill supplies the flow around them. When they conflict, follow the repository.

## Pick the branch

| Situation | Start at |
| --- | --- |
| An idea, or a change whose shape is unclear | Align |
| Work spanning more than one session | Align, then Spec, then Slice |
| A concrete behaviour with agreed seams | Build |
| Something broken, slow, or flaky | Debug |
| A diff, branch, or PR to judge | Review |
| A codebase that is hard to change | Design survey |

## The main flow

### 1. Align: grill before building

Interview the user until the design tree is empty. Work in rounds: ask the whole **frontier** (every decision whose prerequisites are settled), number each question, give your recommended answer, and wait for the answers before the next round.

Facts are yours to find; decisions are the user's. When a question needs a runnable answer rather than a description, build a throwaway prototype.

**Done when** every branch is resolved and the user confirms shared understanding. Do not build before this.

### 2. Spec: synthesize, do not re-interview

Turn the settled conversation into a spec: problem, solution, user stories, implementation decisions, testing decisions, out of scope.

Agree the **seams** first: the public boundaries where behaviour will be tested. Prefer an existing seam, and the highest one that reaches the behaviour. Fewer seams is better.

**Done when** the user has confirmed the seams and the spec names no file paths or code.

### 3. Slice: tracer bullets with blocking edges

Break the spec into vertical slices. Each **tracer-bullet ticket** cuts every layer, is demoable alone, fits one fresh context, and declares the tickets that **block** it. Work the **frontier**: tickets whose blockers are all done.

A wide mechanical refactor is the exception to vertical slicing. Sequence it as expand, migrate, contract: add the new form beside the old, move call sites in green batches, then delete the old form.

**Done when** every ticket has a blocking-edge list and acceptance criteria.

### 4. Build: red, green, repeat

One test at a pre-agreed seam, then the minimal implementation that passes it, then repeat. Never write a batch of tests first.

A good test exercises behaviour through a public interface, and its expected value comes from an independent source: a literal, a worked example, or the spec. A test that recomputes the answer the way the code does passes by construction and proves nothing.

Refactoring belongs to review, not to the red-green loop.

### 5. Review: two axes, two sub-agents

Review the same diff twice, in parallel so neither pollutes the other:

- **Standards**: the repository's documented rules plus a fixed smell baseline.
- **Spec**: does the diff faithfully implement the originating issue or spec?

Report the two under separate headings, and do not rerank findings across axes: the separation is the point. End with the finding count and the worst issue within each axis.

### 6. Ship: smallest visual, real evidence, merge danger

The PR body carries three things: a summary as the smallest diagram, tree, or diff that makes the change clear; before/after evidence that it works; and the merge-danger call, a one-way or two-way door plus its blast radius.

### 7. Improve: fix the environment, not just the code

Run a retro after a build, especially one that went sideways: turn mechanical mistakes into automated checks, judgement calls into coding standards, slow navigation into pointers, and information gaps into tooling.

Every few days, survey the codebase for **deepening** opportunities and feed the strongest one back into Align.

## Debug loop

No theory before a tight loop: one command, already run, that goes red on this bug, deterministically, in seconds.

Then reproduce and minimise the case, rank three to five falsifiable hypotheses, instrument one variable at a time, write the regression test at a real seam, fix, and remove the tagged probes.

If no seam can lock the bug down, that is the finding: the design is the problem, not the fix.

## Design vocabulary

A **module** is anything with an interface and an implementation. The **interface** is everything a caller must know. A **seam** is where the interface lives.

**Depth** is leverage at the interface: how much behaviour a caller gets per unit of interface learned, not lines of implementation per line of interface. The **deletion test** decides: if deleting the module concentrates complexity across callers, it earns its keep.

The interface is the test surface. One adapter is a hypothetical seam; two make it real.

## Cross-cutting rules

- Slice vertically: one thin path end to end, then the next.
- Tests describe behaviour and survive refactors.
- One home per fact in docs and code; point at it rather than copying it.
- Prefer a small step that goes red over a large step that might be right.

## References

- [plan-and-slice.md](references/plan-and-slice.md): grilling rounds, domain language, prototypes, spec and ticket templates.
- [build-and-review.md](references/build-and-review.md): TDD rules, smell baseline, review prompts, PR shape.
- [debug-and-design.md](references/debug-and-design.md): diagnosis phases, deep-module design, retro categories.
- [source-map.md](references/source-map.md): every original engineering skill, what it is for, and where to read it.

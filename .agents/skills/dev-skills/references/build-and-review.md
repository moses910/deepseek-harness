# Building and Reviewing

Read this before the Build and Review phases.

## Test-driven development

The loop is red, green, repeat: write the failing test, then only enough code to pass it. One seam, one test, one minimal implementation per cycle.

### What makes a test worth keeping

A test verifies behaviour through a public interface. It reads like a specification ("user can check out with a valid cart"), and it survives a rewrite of the implementation.

The expected value must come from an independent source of truth: a known-good literal, a worked example, or the spec. If the assertion recomputes the value the way the code does, it is tautological and passes by construction.

### Seams

A seam is the public boundary where you observe behaviour without reaching inside. Tests live at seams, never against internals.

Agree the seams before writing any test. For each, note in one line what it catches and what it misses.

### Anti-patterns

- **Implementation-coupled**: mocks internal collaborators, tests private methods, or verifies through a side channel. The tell is a test that breaks on refactor while behaviour is unchanged.
- **Tautological**: the expected value is derived the same way as the implementation.
- **Horizontal slicing**: all tests first, then all code. Bulk tests verify imagined behaviour; work in vertical slices instead.

### Rules

- Red before green.
- One slice at a time; no speculative features.
- Refactoring is review work, not part of the loop.

## Two-axis review

### Pin the fixed point

Take the commit, tag, branch, or SHA the user names. Then:

```sh
git diff <fixed-point>...HEAD
git log <fixed-point>..HEAD --oneline
```

Three dots compare against the merge base. Fail early on an unresolvable ref or an empty diff, before spawning anything.

### Find the spec

In order:

1. Issue references in commit messages.
2. A path the user supplied.
3. A spec under `docs/`, `specs/`, or `.scratch/` matching the branch or feature.
4. Ask. If there is none, the Spec axis reports "no spec available" and skips.

### Find the standards

Search for every file that documents how code should be written: `CODING_STANDARDS.md`, `CONTRIBUTING.md`, `AGENTS.md`, package READMEs, docs. Skip anything tooling already enforces.

The repository overrides the baseline: where a documented rule endorses something the baseline would flag, suppress the smell.

### Smell baseline

Apply these as labelled heuristics, never hard violations:

- **Mysterious Name**: the name does not reveal what it does or holds. Rename; if no honest name exists, the design is murky.
- **Duplicated Code**: the same logic appears in more than one place. Extract the shared shape.
- **Feature Envy**: a method reaches into another object's data more than its own. Move it to the data.
- **Data Clumps**: the same fields keep travelling together. Bundle them into a type.
- **Primitive Obsession**: a primitive stands in for a domain concept. Give the concept a type.
- **Repeated Switches**: the same switch on the same type recurs. Replace it with polymorphism or one shared map.
- **Shotgun Surgery**: one change forces scattered edits. Gather what changes together.
- **Divergent Change**: one module changes for unrelated reasons. Split it.
- **Speculative Generality**: abstraction for needs the spec does not have. Delete it.
- **Message Chains**: long navigation the caller should not depend on. Hide it behind one method.
- **Middle Man**: a thing that mostly delegates. Cut it.
- **Refused Bequest**: an implementer that ignores most of what it inherits. Use composition.

### Run the axes in parallel

Spawn two sub-agents together and aggregate their reports.

Standards prompt: the diff command, commit list, standards sources, and the full smell baseline. Ask for violations with the rule cited, smells named and quoted, hard violations separated from judgement calls, and under 400 words.

Spec prompt: the diff and the spec contents. Ask for missing or partial requirements, scope creep, and implementations that look wrong, each quoting the spec line. Under 400 words.

### Aggregate

Present the reports under `## Standards` and `## Spec`, verbatim or lightly cleaned. Do not merge or rerank across axes. Finish with:

- the total findings per axis
- the worst issue within each axis

A change can pass one axis and fail the other, and that is exactly what the separation is for.

## Pull request

```md
## Summary

<the smallest diagram, tree, or diff that makes the change clear>

## Evidence

- **Before:** <screenshot, output, or failing test run>
  **After:** <screenshot, output, or passing test run>

## Merge Danger

**Door:** <one-way or two-way>

**Blast Radius:** <one word, plus consequences when they are not obvious>
```

Keep prose brief and use the project's vocabulary.

Summary visuals, pick the smallest that works: pseudocode for logic, a call tree for control flow, a component tree for UI structure, a file tree for layout, a `diff` when the shape already exists, Mermaid for graph-shaped relationships.

Evidence: screenshots first, then execution output. Show the exact test that failed before and passes after.

Merge danger: a two-way door is cheap to roll back; a one-way door is not. Blast radius is the scope of impact if it goes wrong: layout shift, consumer breakage, mobile behaviour, data loss.

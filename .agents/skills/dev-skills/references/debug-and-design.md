# Debugging and Designing

Read this when something is broken, or when the shape of a module is the question.

## Diagnosis loop

Skip a phase only with a stated reason.

### 1. Build a feedback loop

This is the phase that matters. A tight loop goes red on this bug, deterministically, in seconds, and runs unattended. Every later phase consumes it.

Ways to build one, roughly in order:

1. A failing test at whatever seam reaches the bug.
2. An HTTP script against a running dev server.
3. A CLI invocation with a fixture, diffed against a known-good snapshot.
4. A headless browser script that drives the UI and asserts on DOM, console, or network.
5. A captured trace replayed through the code path.
6. A throwaway harness with a single call into the bug.
7. A property or fuzz loop for "sometimes wrong" output.
8. A bisection harness (`git bisect run`).
9. A differential loop: same input, old versus new, diff the outputs.
10. A human-in-the-loop script when a person must click.

Then tighten it: faster, sharper assertion, more deterministic. A 30-second flaky loop is barely better than none.

For a non-deterministic bug, raise the reproduction rate: loop the trigger, parallelise, add stress, narrow timing windows. A 50% flake is debuggable; 1% is not.

Done when you can name one command you have already run, with its redacted output, that goes red on this bug.

If you cannot build a loop, stop and say so. List what you tried, then ask for an environment, a captured artifact, or permission to instrument production. Do not move to hypotheses without it.

### 2. Reproduce and minimise

Confirm the loop shows the user's failure, not a neighbour. Then shrink the case one cut at a time, rerunning after each cut, until every remaining element is load-bearing.

### 3. Hypothesise

Write three to five ranked hypotheses, each falsifiable: "If X is the cause, changing Y makes the bug disappear." Show the ranking to the user before testing; domain knowledge often re-ranks it instantly.

### 4. Instrument

Each probe maps to one prediction. Change one variable at a time. Prefer a debugger or REPL over logs; if you log, tag each line with a unique prefix such as `[DEBUG-a4f2]` so cleanup is one grep.

For performance regressions, measure first: baseline, profiler, query plan, then bisect. Logs are usually the wrong tool.

### 5. Fix and regression-test

Write the regression test before the fix, at a seam that exercises the real bug pattern. If the only available seam is too shallow, that is the finding: note it, because the architecture is preventing the bug from being locked down.

Then watch the test fail, apply the fix, watch it pass, and rerun the original loop.

### 6. Clean up

- The original repro no longer reproduces.
- The regression test passes, or the missing seam is documented.
- Every tagged probe is gone.
- Throwaway prototypes are deleted or moved to a marked location.
- The commit or PR message states the hypothesis that proved correct.

Redact secrets in everything you show: commands, outputs, captured artifacts.

## Deep modules

Use these terms exactly; do not substitute component, service, API, or boundary.

- **Module**: anything with an interface and an implementation. A function, class, package, or a slice across tiers.
- **Interface**: everything a caller must know: signature, invariants, ordering, error modes, configuration, performance.
- **Implementation**: the body of code. **Adapter** is the role a concrete thing plays at a seam.
- **Seam**: the location where the interface lives and where behaviour can change without editing in place.
- **Depth**: leverage at the interface: behaviour per unit of interface learned.
- **Leverage**: what callers get from depth. **Locality**: what maintainers get: change and knowledge in one place.

A module is deep when a lot of behaviour sits behind a small interface, and shallow when the interface is nearly as complex as the implementation.

Design questions: fewer methods, simpler parameters, more hidden complexity.

Principles:

- Depth is a property of the interface, not the implementation.
- The deletion test: if deleting the module concentrates complexity across callers, it earns its keep.
- The interface is the test surface; callers and tests cross the same seam.
- One adapter means a hypothetical seam; two mean a real one.

Testing follows from the shape: accept dependencies instead of creating them, return results instead of mutating, and keep the surface small.

Rejected: depth as a ratio of implementation lines to interface lines, "interface" as the TypeScript keyword, and "boundary" as a synonym for seam.

## Retro

Run it in the session it reviews, before clearing, or point it at that session's log.

Look for environment fixes, most severe first:

- **Navigation**: did finding the right file take too long? Add a pointer.
- **Automated checks**: could a lint, type, or test have caught the mistake? Build the check. Read the repository's existing commands first; an existing but unwired check is the finding.
- **Coding standards**: classify the violation. Mechanical (banned API, import shape, file location) gets a deterministic check. Judgement calls go in the standards file the reviewer reads.
- **Steering files**: move rules out of `AGENTS.md` into checks or standards, and delete no-ops.
- **Tool economy**: replace expensive or token-inefficient tool calls.
- **Information access**: tee the logs, or grant read-only access to the service that knows the answer.

The reviewer has less context pressure than the implementer, so standards belong to the reviewer, not the implementer.

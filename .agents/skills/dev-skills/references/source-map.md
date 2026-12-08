# Source Map

The originals are the engineering bucket of [mattpocock/skills](https://github.com/mattpocock/skills), MIT licensed, Copyright (c) 2026 Matt Pocock. This skill is a condensation; read the source when you want the full treatment or the examples.

Raw file URL pattern: `https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/<name>/SKILL.md`.

## The flow

```text
idea ──▶ grill ──▶ spec ──▶ tickets ──▶ implement ──▶ review ──▶ PR
                     │                        ▲
                     └────── prototype ───────┘

bugs ──▶ triage ──▶ implement
broken ──▶ diagnosing-bugs ──▶ (no seam) ──▶ improve-codebase-architecture
after a build ──▶ retro
```

## User-invoked skills

The originals set `disable-model-invocation: true`, so only a human can start them. They orchestrate; they do not carry reusable reference.

| Skill | What it does | Reach for it when |
| --- | --- | --- |
| [`ask-matt`](https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/ask-matt/SKILL.md) | Router over the user-invoked skills and the flows between them | You are unsure where to start |
| [`grill-with-docs`](https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/grill-with-docs/SKILL.md) | Grilling that also builds the domain model, updating `GLOSSARY.md` and ADRs inline | Aligning on a change inside a repository |
| [`triage`](https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/triage/SKILL.md) | Moves issues through a state machine of triage roles into agent-ready issues | Bug reports and requests are piling up |
| [`improve-codebase-architecture`](https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/improve-codebase-architecture/SKILL.md) | Surveys for deepening opportunities, presents a visual HTML report, then grills the chosen one | Every few days, or when the codebase fights you |
| [`setup-matt-pocock-skills`](https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/setup-matt-pocock-skills/SKILL.md) | Configures the issue tracker, triage labels, and doc layout | Once per repository, before the other skills |
| [`to-spec`](https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/to-spec/SKILL.md) | Synthesizes the conversation into a published spec, no new interview | After grilling and before tickets |
| [`to-tickets`](https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/to-tickets/SKILL.md) | Breaks a plan into tracer-bullet tickets with blocking edges | Work will span more than one session |
| [`implement`](https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/implement/SKILL.md) | Builds one spec or ticket, driving TDD at agreed seams, closing with review | Working one ticket at a time |
| [`implement-spec`](https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/implement-spec/SKILL.md) | Builds a whole spec on one integration branch, running implementer sub-agents across the ready frontier | Orchestrating a full spec |
| [`wayfinder`](https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/wayfinder/SKILL.md) | Maps a huge, foggy effort as decision tickets on the tracker, resolved one at a time | The work is too big for one session |
| [`retro`](https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/retro/SKILL.md) | Suggests changes to the agent's environment after a session, most severe first | After a build, especially a rough one |

## Model-invoked skills

The originals keep a description, so the agent can reach them on its own or another skill can invoke them. This is where the reusable discipline lives.

| Skill | What it does | Reach for it when |
| --- | --- | --- |
| [`prototype`](https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/prototype/SKILL.md) | Throwaway code that answers one design question, logic or UI | A question needs a runnable answer |
| [`diagnosing-bugs`](https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/diagnosing-bugs/SKILL.md) | Gated diagnosis loop for hard bugs and performance regressions | Something is broken, slow, or flaky |
| [`research`](https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/research/SKILL.md) | Investigates a question against primary sources and leaves a cited Markdown file, run as a background agent | You need external facts |
| [`tdd`](https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/tdd/SKILL.md) | Red-green-refactor reference, one vertical slice at a time | Building behaviour test-first |
| [`domain-modeling`](https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/domain-modeling/SKILL.md) | Sharpens glossary terms, stress-tests scenarios, records ADRs | The words are the problem |
| [`codebase-design`](https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/codebase-design/SKILL.md) | Deep-module vocabulary and principles | Designing an interface or placing a seam |
| [`code-review`](https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/code-review/SKILL.md) | Two-axis review in parallel sub-agents | Reviewing a branch, PR, or work in progress |
| [`pr`](https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/pr/SKILL.md) | The shape of a PR body | Writing a PR |
| [`wizard`](https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/wizard/SKILL.md) | Generates an interactive bash wizard for steps only a human can take | Credentials, infrastructure, a third-party dashboard |

## Vocabulary underneath

Two references run beneath the flow, and both are worth reading on their own:

- [`domain-modeling`](https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/domain-modeling/SKILL.md) owns the project's domain language: the glossary, term challenges, and the three tests for an ADR.
- [`codebase-design`](https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/codebase-design/SKILL.md) owns the architecture language: module, interface, depth, seam, adapter, leverage, locality.

## Where to start learning

1. Read `tdd` and `code-review` first: they carry the most transferable discipline.
2. Read `codebase-design` next: it is the vocabulary the rest assumes.
3. Read `diagnosing-bugs` before your next hard bug. The feedback-loop phase is the part most agents skip.
4. Read `ask-matt` when you want the whole map in the author's own words.

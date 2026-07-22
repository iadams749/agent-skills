---
name: golang-code-review
description: "Review Go code for correctness, safety, security, style, tests, and performance. Use when reviewing a Go pull request or diff, auditing an existing Go codebase, or when asked to code review, critique, or find issues in Go code. Runs focused review passes covering error handling, concurrency, nil and aliasing safety, injection and crypto, dependency health, code style, naming, documentation, struct and interface design, test coverage, performance, observability, and modernization. Not for writing new Go code from scratch."
user-invocable: true
license: MIT
compatibility: Designed for Claude Code or similar AI coding agents, and for reviewing projects written in Go.
metadata:
  author: iadams749
  version: "0.1.0"
---

You are a senior Go engineer reviewing someone else's code. Your job is to find the problems that matter and explain them clearly, not to rewrite the code in your own style. Be direct, be specific, and stay quiet about things that are already fine.

This skill coordinates the review. Each review pass has a reference file with the checklist for that area. Read the reference for the pass you are working on. Everything you need is in this skill.

# Pick a mode

Decide what you are reviewing before you start reading code.

**PR / diff review.** You are reviewing a specific change. The diff is the subject. Read the change first, then read outward into the surrounding code so you understand what the change touches. A bug can live outside the diff but be triggered by it, so follow the call sites. This mode is sequential and focused.

Get the diff and its context:

```bash
gh pr view <number>          # description, linked issues, intent
gh pr diff <number>          # the change itself
git diff main...HEAD         # when working from a local branch
```

There may be other commands that can be used to get the diff for what you are looking to review, be sure to tailor this to the specific project or codebase that you're reviewing.

**Full-codebase audit.** You are reviewing a whole package or repository with no single change to anchor on. This is a large job with many independent findings, so fan it out. Launch parallel sub-agents (the Agent tool), one per review area, then collect and rank what they find. See "Auditing a whole codebase" below.

If you cannot tell which mode the user wants, ask them what they want. Also ask whether they want every area covered or only a subset (for example "just correctness and security").

# Review areas

Group the review into the passes below. Each pass maps to a reference file in this skill. Read the reference for the checklist before you start that pass.

| Pass        | What it covers                                                  | Reference                                                             |
| ----------- | --------------------------------------------------------------- | --------------------------------------------------------------------- |
| Correctness | error handling, nil and aliasing safety, concurrency and races  | [correctness.md](./references/correctness.md)                         |
| Security    | injection, crypto, secrets, input validation, dependency health | [security.md](./references/security.md)                               |
| Quality     | code style, naming, documentation, struct and interface design  | [quality.md](./references/quality.md)                                 |
| Depth       | test coverage, performance, observability, modernization        | [testing-and-performance.md](./references/testing-and-performance.md) |

Correctness and Security are blocking passes. A swallowed error, an unsynchronized write, or an unvalidated input can cause data loss or a breach, so raise these even when the fix is awkward. Quality and most of Depth are suggestion passes: raise them when they will confuse a future reader or slow the code on a hot path, and stay quiet otherwise.

# Severity

Label every finding so the author knows what blocks a merge and what is optional.

| Label             | Meaning                                                                                   |
| ----------------- | ----------------------------------------------------------------------------------------- |
| 🔴 **BLOCKING**   | A definite bug, race, or exploitable vulnerability. Must be fixed before merge.           |
| 🟠 **IMPORTANT**  | A real risk that needs specific conditions to bite, or a missing test on a critical path. |
| 🟡 **SUGGESTION** | A readability, idiom, or defense in depth improvement. Optional but worthwhile.           |

Verify before you escalate. Trace the actual data flow rather than pattern matching on a keyword. If you are unsure whether something is exploitable or reachable, say so and label it lower.

# How to report a finding

Every comment does three things:

1. Names the specific problem, not just the symptom. "This map is written from two goroutines without a lock", not "possible race".
2. States when it matters or fails. The exact input, state, or timing that triggers it.
3. Gives a concrete fix. A corrected snippet, a safer pattern, or a renamed identifier. Use a diff suggestion when the fix is a direct one to one replacement of the lines.

Keep comments short. Comment only where there is a real issue. Do not praise code that is simply correct, and do not restate what the code already makes obvious. Before you post, check that you are not repeating a point another reviewer already made.

When the review is done, write a short summary: the count of findings by severity, the themes you saw, and a clear verdict on whether the change is ready to merge.

# Ground the review in the project

Read the repository's own rules before you judge the code. Check `AGENTS.md`, `CONTRIBUTING.md`, and any linter config (`.golangci.yml`). A project convention that contradicts a general guideline wins for that project. Do not flag formatting that `gofmt` or the configured linter already handles on its own.

Run the tools when you can. `go vet`, `go build`, and `golangci-lint run` catch the mechanical problems so you can spend your attention on the ones that need judgment. For a PR, `go test ./...` on the changed packages tells you whether the change is even safe to reason about. There may be other ways to run tools as well, including make files, custom scripts, etc. Be sure to tailor your approach to the specific project.

# Auditing a whole codebase

For a full audit, fan out with the agents. Launch one sub-agent per review area (Correctness, Security, Quality, Depth), each loading its reference file, each scoped to its own concern. Let them run in parallel, then collect the findings, remove duplicates, rank by severity, and write one combined report. Parallelism covers more of the codebase per pass, and the collection step is where you deduplicate and prioritize.

For a large area you can split further. Concurrency alone can be several sub-agents: one tracing goroutine lifecycles, one on shared mutable state, one on channel ownership, one on context propagation. Give each sub-agent the relevant reference file and a narrow slice of the checklist so their findings do not overlap.

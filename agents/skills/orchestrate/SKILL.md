---
name: orchestrate
description: Plan, implement, and review work in separate threads or delegated tasks. Use when the user asks to implement or review in another thread, launch, spawn, or create a thread, or delegate tasks. Not for ordinary or small tasks.
---

# Orchestrate threads

Use this workflow only when the user explicitly asks for multi-agent/thread work (for example, asking to implement or review a task in another thread). If the environment has no independent threads or delegated child tasks, say so and continue as a single agent. Use the tools the current environment provides; don't assume specific product or tool names.

## Roles

- **Planning / orchestrator (you):** Keep the user's context, clarify scope and decisions, write self-contained briefs, route questions and findings, and wait for the user's approval. Do not edit code unless the user asks. Reuse existing worker threads for follow-ups so their context is preserved.
- **Implementation:** A persistent top-level thread with its own worktree and branch unless the user or repo says to use the current checkout. Only one writer touches a worktree. It owns the branch/PR, implements the change, runs the repo's checks, commits, and handles approved follow-ups and review comments. Report the commit, what changed, and check results. Do not push or open a PR unless the user asks.
- **Review / research:** A separate read-only thread or delegated child task with fresh context. Give it a self-contained brief: base commit, scope, intent, files/diff, and checks already run. Prefer a persistent thread when the user may want to steer it or ask for a recheck; use a delegated task for bounded one-shot work. Read-only means leaving tracked code and history untouched: no source edits, commits, or pushes. Reviewers may build, run tests, and exercise the built program to verify behavior; temporary files, disposable sessions, and ignored build output are fine. When the platform supports it, give the reviewer its own worktree at the implementation commit so it checks that a clean checkout builds and runs; include any project-specific exercise guidance in the review brief or repo AGENTS.md. Reviewers must not start subagents.

## Flow

1. **Scope and launch.** Decide the roles and isolation. Launch implementation first; launch review when implementation is ready for review.
   **Stay unblocked:** launch and follow up with workers asynchronously, then end your turn instead of waiting or polling for them. That keeps the orchestration thread free for the user to plan, work in parallel, or steer other items. Put your orchestration thread ID/link in every worker brief and ask the worker to send its final report back to you with the thread messaging tool when done; this also works for follow-up fixes sent to an existing worker. Do not also request a launch completion notification when the worker reports back itself, or you may be woken twice. When its message arrives, read the result and take the next step (report it, launch the review, or route approved fixes). Only wait for a worker in the same turn when it has no way to message you back. If a completion notice arrives for work you already handled, treat it as a no-op.
2. **Questions.** Workers use judgment for routine choices, but stop rather than guess when a choice would materially change behavior, config/UX, or conflict with the brief. They report the question, options/tradeoffs, and a recommendation, and message the orchestration thread; they do not commit speculative work. The user may answer through the orchestration thread or directly in the worker thread. Either way, the worker reports the question, the decision, and any resulting change or deviation from the brief back to the orchestration thread so it stays aware without the user shuttling messages.
3. **Findings.** Reviewers report concrete findings with file/line references, a failure scenario, severity (blocking, should-fix, nit), and a suggested fix. Separate nits from blocking issues; don't churn on style unless it hides a bug. Send findings to the user for a decision.
4. **Fix loop.** Route only user-approved findings to the existing implementation thread. Have it make the smallest fix, run checks, and commit. Then have the same reviewer recheck the new commit if a recheck is wanted. Reuse threads instead of spawning replacements.
5. **PR and bot comments.** If a PR is open and Copilot, teammates, or another bot comments, have implementation classify each comment as valid, missing context, or preference with a proposed response. The user approves what to change or say before implementation edits code or replies.
6. **Finish.** Merge only when the user asks, after checks pass. Push or open a PR only when asked. After merge and no pending PR feedback, settle/archive worker threads and remove temporary worktrees/branches when safe.

## Proportionality

Don't use this workflow for small or ordinary tasks unless the user asks. One reviewer is enough for a small change. Skip a re-review for trivial nits unless the user wants it. Multiple reviewers are useful when the change is large or risky: give them distinct focus prompts (for example security, performance, tests/conventions) and expect overlap; synthesize findings before bothering the user. Don't spawn extra agents just to parallelize.

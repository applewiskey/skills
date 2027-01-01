---
name: dispatch
description: Ask open sessions to finish work they own, then have one scout per project pick up work nobody owns.
disable-model-invocation: true
---

# Dispatch

Sessions **claim** work they already own. Then one **scout** per project looks
for work nobody has claimed. Invoking this skill is the approval to send every
message and create every scout below.

## 1. Sort the threads

List the unsettled, unsnoozed, unarchived threads across all projects,
following every page. These are the **open** threads; snoozed ones are ignored
throughout. Leave out this thread and subagent threads.

Read the latest messages of each open thread and mark it:

- **Scout**: it plans the project's phases and hands work to other sessions,
  or its title starts with `Scout:`. At most one per project; if several
  qualify, take the most recently active and mark the rest as workstreams.
- **Workstream**: other development or planning on a project, with more work
  ahead.
- **Out**: one-shot threads, such as an install, a setup or a question, and
  threads whose messages leave it unclear.

Done when every open thread has a mark and a reason.

## 2. Collect claims

Send each workstream the workstream message plus the shared rules, verbatim,
with mode `queue` so a running turn finishes first.

> Look through the unfinished work this session already owns for a task that
> is ready now. Leave new phases and unowned issues to the project's scout.
>
> Before starting, reply with one line: `Claim: <task, with its issue or PR>`,
> or `Claim: none, <what blocks the next task>`. If none, stop there.

Then read the threads until each has replied with its claim, for up to 10
minutes. Move on at the claim; the work itself can take hours. For a thread
that is still busy or silent after that, its claim is the unfinished work
visible in its messages.

Done when every workstream has a claim, `none`, or a failed send.

## 3. Send the scouts

Cover every T3 project with a GitHub repository. If the project has a thread
marked scout, send the message there with mode `queue`. Otherwise launch a new
thread in that project, titled `Scout: <project>`, with the model and effort
set by the delegation rules in the user's global `AGENTS.md`.

Send the scout message plus the shared rules, verbatim, with the project's
claims filled in, or `none`:

> Find the next piece of work for this project. Check its open PRs, issues,
> milestones and roadmap, and its other open sessions (unsettled, unsnoozed
> and unarchived). Work an open session owns or has claimed is taken.
>
> Claims: <one line per claim: thread link, task>
>
> Do the first of these that applies:
>
> 1. A task that is ready now and not taken: do it.
> 2. The current phase is finished and the next one's scope is already
>    decided: start that phase with its first ready task.
> 3. The next phase's scope is undecided: draft a short plan here, ask me to
>    approve it, and stop.
> 4. Otherwise: say in one line that there is nothing to do and why. If this
>    thread was created by this message, settle it.

Done when every covered project has one scout messaged or a failed send.

## Shared rules

Append to both messages:

> A task is ready when its scope is already decided, it needs no input from
> me, and a test, command or source check can prove the result.
>
> Delegate the task to a fresh session with the goal, relevant files, limits
> and acceptance checks. When it finishes, run the checks yourself, save the
> result where this project keeps such work, and report here: what was done,
> how you verified it, and where it is.
>
> Work in small steps that each leave a usable state. After each step, save the
> work and a short note of what is done and what comes next, in persistent
> storage, so a fresh session can continue if this one is cut off.
>
> If the task turns out to need my decision, access or approval, save the
> progress, ask me for exactly what is needed, and stop until I answer.

## 4. Report

Link every thread. List:

- each workstream and its claim, noting any inferred from its messages
- each project's scout, and whether it is new or existing
- failed sends
- threads left out, with a one-line reason each, so the user can add one by hand

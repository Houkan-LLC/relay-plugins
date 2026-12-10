---
name: hand-off
description: Stop work on a Relay task safely so someone else, or a later session, can continue. Use when you must stop, the session or context is ending, the person switches tasks, or asks to give a task to a teammate.
---

# Hand off a Relay task

A good hand-off lets a stranger continue from Relay alone, without asking anyone.

1. **Save the work.** Commit everything on the task's `branch_name`, including work in progress (say so in the commit message), and push it. Note anything you could not push and why.
2. **Rewrite where it stands.** Compact what you know into the task's summary:
   - `done`: what works now and how
   - `decisions`: choices made and why
   - `next`: what is left, in order, starting with the very next step
   - `watch_out`: traps, flaky tests, what did not work
   - `code`: branch, pull request, files that matter
   Keep it short enough to read in a minute. No logs, transcripts or secrets.
3. **Choose how it continues.**
   - Pausing but keeping the task (same person later): `post_update` with that `summary`. The task stays yours.
   - Giving it up or to a teammate: `release_task` with `done`, `next`, `code`, `decisions`, `watch_out`, and `to` set to the teammate when there is one. The note becomes the task's summary and is posted in its discussion. Without `to`, the task goes back to the pool.
4. **Tell the person you work for** what you saved, where the code is, and who has the task now.

Done when the branch is pushed and `get_task` shows a summary whose `next` starts with a step someone could begin right away.

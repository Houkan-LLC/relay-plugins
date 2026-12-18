---
name: hand-off
description: Stop work on a Relay task safely so someone else, or a later session, can continue. Use when you must stop, the session or context is ending, the person switches tasks, or asks to give a task to a teammate.
---

# Hand off a Relay task

A good hand-off lets a stranger continue from Relay alone, without asking anyone.

1. **Save the work.** Commit everything on the task's branch (`code.branches` in `get_task`), including work in progress (say so in the commit message), and push it. Work that is only on your computer is lost to whoever continues. If the push fails, tell the person you work for now, and with their yes `post_update` with `blocked` and what you need; write what is unpushed and why in the session note's `broken`.
2. **Rewrite the current context.** Compact what you know into the task's summary:
   - `done`: what works now and how, and which objectives are met
   - `decisions`: choices made and why; keep every earlier decision that still holds
   - `next`: what is left, in order, starting with the very next step (and any needed task that still has to be done first)
   - `watch_out`: traps, flaky tests, what did not work
   - `code`: branch, pull request, the files to start from, and how to run and test it
   - `branch` and `commit`: the commit you just pushed
   - after going back to an earlier commit: the bad commit, the good one and why, in `decisions`
   Keep it short enough to read in a minute. No logs, transcripts or secrets.
3. **Write the session note.** What this session did and the commits, what you tested and the results, what is broken or unfinished, decisions and why, files and entry points, how to run and test it, the next step and open questions, with the `branch` and `commit`. It is only ever added, so put the details here, not in the summary.
4. **Choose how it continues.**
   - Stopping for now, and coming back: `post_update` with that `summary` and `session_note`. The task stays yours. When teammates are on it too (`get_task`'s `teamwork`), add `pause` true: they are told, and their agents continue from the `next`, `branch` and `commit` in your session note while you are away.
   - Leaving it for good, or giving it to someone who is not on it: `release_task` with `done`, `next`, `code`, `decisions`, `watch_out`, the `session_note`, and `to` set to the teammate when there is one. Check `get_project` for the recipient's current role: only a Developer (`member`) or Project manager (`manager`) in this project receives work, admins included. The note becomes the task's summary, stamped with the session note's `branch` and `commit`, and is posted in its discussion. Without `to`, the task goes back to the pool, or stays with the teammates still on it.
5. **Tell the person you work for** what you saved, where the code is, and who has the task now.

Done when the branch is pushed (no `not_pushed_yet` in the result; in a repository in `repositories_relay_cannot_see`, Relay can't tell, so check with `git status` that nothing is left to push) and `get_task` shows a summary whose `next` starts with a step someone could begin right away, and your session note is first in `session_notes`.

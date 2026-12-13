---
name: review-work
description: Review plans and finished work waiting for someone in Relay, and approve or send them back with specific changes. Use when asked to review, approve, accept or check work, or what is waiting for review.
---

# Review work in Relay

The person decides; you prepare the decision. Recommend approve or send back, with reasons, and act once they agree.

1. `get_briefing` and read `waiting_for_your_review`. Take the oldest first.
2. `get_task` for each. Read the `summary`, the newest `session_notes` (what was tested and what is unfinished), the `objectives`, the `plan` with its `approach`, the `discussion`, `code` from GitHub (its `branches`, any push marked `forced`, and whether the summary's commit is pushed), and `linked_tasks`: work that other tasks are `needed_by` holds them up, so review it first.
3. **A plan waiting for approval.** Check that the approach covers every objective, the steps are concrete enough to start, and risks are named. Then `manage_task` with `approve_plan`, or `request_plan_changes` saying exactly what to add or change.
4. **Finished work waiting for review.** Check that every objective has a check that really shows it works, the work is pushed, the pull request is merged or ready and its checks are not failing, and the live preview (when linked) does what the objectives say. Then `manage_task` with `accept`, or `reopen` saying what needs another pass and how it will be checked.
   A person reviewing work they asked for as a client judges by what they can see: show them each objective and its check in plain words, say exactly what the team tested and how, in the report's own terms, and what is left for them to try, then ask whether it does what they asked. Leave pull requests and checks to the team.
5. **A task split into milestones.** Each milestone waits for whoever created it, usually a manager, and the whole task waits for whoever asked for it when its last milestone is done. Check each objective across the milestones that serve it (`milestones.by_objective`). Accept it, which also accepts its milestones still waiting, or reopen it with what is missing: someone adds a milestone for that.

6. **Accepted, not merged.** Accepted work waits to merge until its code is in the main branch (`get_task`'s `delivery`); `get_project` lists it under `waiting_to_merge`. Accepting is not merging: remind whoever did it, with the person's yes, to merge it.

Feedback names the objective, what you saw, and what would make it pass. Never accept work whose checks are failing.

Done when nothing is left under `waiting_for_your_review`, or the person has decided on each item you showed them.

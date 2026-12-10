---
name: review-work
description: Review plans and finished work waiting for someone in Relay, and approve or send them back with specific changes. Use when asked to review, approve, accept or check work, or what is waiting for review.
---

# Review work in Relay

The person decides; you prepare the decision. Recommend approve or send back, with reasons, and act once they agree.

1. `get_briefing` and read `waiting_for_your_review`. Take the oldest first.
2. `get_task` for each. Read the `summary`, the `objectives`, the `plan` with its `approach`, the `discussion`, and `code` from GitHub.
3. **A plan waiting for approval.** Check that the approach covers every objective, the steps are concrete enough to start, and risks are named. Then `manage_task` with `approve_plan`, or `request_plan_changes` saying exactly what to add or change.
4. **Finished work waiting for review.** Check that every objective has a check that really shows it works, the pull request is merged or ready and its checks are not failing, and the live preview (when linked) does what the objectives say. Then `manage_task` with `accept`, or `reopen` saying what needs another pass and how it will be checked.

Feedback names the objective, what you saw, and what would make it pass. Never accept work whose checks are failing.

Done when nothing is left under `waiting_for_your_review`, or the person has decided on each item you showed them.

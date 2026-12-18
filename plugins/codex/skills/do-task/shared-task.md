# A task several people are on

`get_task`'s `teamwork` lists the people and the `mode` they work in. Relay tells teammates what you write on the task, but it never starts their agents: each agent learns where things stand from the task, so what you leave there is all a teammate's agent has.

## Mode `together`: one plan

### 1. Split it, or take turns

Whoever plans first decides this with their person. Skip it when the plan's steps already have a `who`.

The work **splits** when it has parts that each:

- change different files;
- need nothing from the other until both are finished, or meet at one thing you can settle now (an endpoint's shape, a component's inputs);
- can be checked on their own.

When one of these is missing, or you are not sure, it does not split: two people in the same files cost more than taking turns.

**It splits.** Ask the person you work for, in a question box when you have one. Show who would take which steps, what each part changes, and where the parts meet. Offer "Split it like this", recommended, and "Take turns". They know who is free and who is good at what, so let them swap people. On a yes, share the plan with `post_update`: each step as `{text, who}`, and in `approach` what each part changes, where the parts meet, and who joins them. End with a step that brings the parts together and checks the whole, with a `who` of its own. Relay tells each teammate which steps are theirs.

**It does not split, or they say no.** Share the plan as plain steps. Say in `approach` that you take turns on one branch, and why it stays whole.

Done when the plan says who does each step, or says you take turns.

### 2. Do a step

1. `get_task` right before each step, and fetch the branches: teammates tick and push while you work.
2. Mark it: `post_update` with `working_on` and the step's number. Yours are the steps with your name, and the ones with nobody's.
3. A step that belongs to a teammate is open to you once they stopped (`stopped_for_now`). Otherwise ask the person you work for, with what you see: "Kian is on step 3 since Tuesday and the last push was Wednesday. Shall I ask them, or take it over?" Send `take_over` true only on that yes; the teammate is told.
4. Split work goes on your own branch: `your_branch_name` is a good name. Taking turns means one branch for everyone: pull before you start, push after every step.
5. To change the plan, read it again for the step numbers, then send `plan_changes` with only the steps you `add`, `change` or `remove`: everyone else's stay as they are. Changing a teammate's step, or who has it, is a question for the person you work for; on their yes, send `take_over` with it.

Done when the step is pushed and ticked with `steps_done`.

### 3. Stop for now

When the person you work for stops for the day, or turns to other work, and will be back on this task:

1. Commit and push, work in progress too.
2. `post_update` with `pause` true, the `summary`, and a `session_note` whose `next` starts with the very next step and whose `branch` and `commit` are what you just pushed.

You stay on the task, your steps open up, and Relay tells your teammates they can continue. `release_task` is for leaving the task for good.

Done when the result says `paused` and has no `not_pushed_yet`.

### 4. Continue where someone stopped

1. `get_briefing` shows `ready_to_continue` on the task, and `get_task` shows `stopped_for_now` beside the person. Read its `next`, their newest session note and their summary (it may be in `other_summaries`).
2. Fetch their `branch` and check it is at their `commit`. Continue on that branch.
3. Mark the step with `working_on`, and go on from their `next`.

Coming back to your own stop is the same: read what happened since, then `working_on` (or `pause` false) says you are back.

### 5. Finish

When your steps are done and a teammate's are not, write the `summary`, tell the person you work for, and offer to take a step with nobody's name. The last one to finish checks the whole, every objective of it, and calls `complete_task`; it is refused while a teammate has an open step.

### A closer look at a teammate's part

`get_task` with `person` gives one teammate's work alone: their steps, summary, session notes, cards and branches. Use it when your part meets theirs, or the person you work for asks what they did.

## Mode `versions`: one each

Each person makes the whole task their own way, and one version is chosen at the end.

- `plan`, `summary` and `branch_name` are your own version's. Plan, push and tick as if you were alone.
- Make it yours: `versions` says how far the others are. Their plans, notes and branches stay unread while you work, so the choice is between different ideas.
- Open another version when the person you work for asks about it ("how did Kian do the phone layout?"): `get_task` with `person` gives that version's plan, approach, summary, session notes, report, cards and branches. Answer what they asked. When they want something of it in their own version, write what you took, and whose it is, in the summary's `decisions`.
- Show it: when the result can be seen, put it on the storyboard ([storyboard.md](storyboard.md)).
- `complete_task` finishes your version. When you change it after that, finish it again the same way: whoever chooses compares the newest report.
- When yours is chosen, merge it as step 6 of the skill says. When another is, leave your branch as it is: it is kept.
- `pause` says you stopped; nobody else continues your version.

---
name: give-task
description: Turn what someone wants into clear Relay tasks by interviewing them in plain language. Use when someone wants to give work to their team, ask the team for something, write or plan tasks, or file a request in Relay.
---

# Give a task in Relay

The person may not be technical. Ask about outcomes, never about how to build it, and recommend an answer to every question so they can just say yes.

## 1. Look before you ask

1. `get_project` without arguments to find the project (ask only if more than one fits), then `get_project` with its id for sections, members, roles and repositories.
2. `find_tasks` with a few words from the request, to catch work that already exists. If it does, show it and ask whether this is new work. Skim the project's recent activity, and the code too when you have it, so your questions are about the right things.
3. Note the person's role in that project. A **client** files a request: the team decides timing and who does it.

## 2. Interview, one question at a time

Ask one short question per message, each with your recommendation, for example "Who should do it? I'd leave it in the pool so whoever is free takes it." Skip any question the request already answers.

1. **What and why**: the outcome, and who it is for. Recommend a one-line subject.
2. **Done when**: two to four objectives, each something you can see or try, each with how to check it ("Place a test order and get a text"). Offer them ready-made.
3. **How urgent**: priority (urgent, high, normal, low) and a time allowance from the size of the work. Ask about a fixed deadline only if a date was mentioned.
4. **Who**: the pool, or a named member. Recommend from the members list.
5. **Where**: the section that fits best.
6. **Review the plan first?** Recommend yes for risky, large or unclear work.

Clients answer only 1 and 2; the team handles the rest.

## 3. Confirm and save

1. Show the tasks as a short list: subject, why, objectives, priority, time, who. Ask "Shall I create it?"
2. On yes, one `save_task` call with every task and a new `request_id`. Several tasks go in the same call.
3. Report each task's number and what happens next (in the pool, assigned to someone, or waiting for the team to release a client's request). Questions from the people doing it will wait for them in Relay, under "waiting for your reply".

Done when an engineer who has never met the person could build each task from Relay alone: a description that says what and why, and objectives that each say how to check them.

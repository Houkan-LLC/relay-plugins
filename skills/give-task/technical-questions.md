# Technical questions

For project managers, section managers and admins. The person runs the work and may know the code, so questions can name modules, data, interfaces and tests. Ground every recommendation in what you read in Relay and the code, and follow the patterns the code already uses. In text, ask up to six questions a round; a question box takes as many as it holds. When the frontier holds more, ask first the ones that unblock the most.

## The design tree

Round 1 holds the conflicts you found, the need questions that do not depend on them, and always this one:

**Design it now, or leave it open?**

- **Open**: the Developer who takes it designs it and shares a plan; plan review is on. The task gives the need and the constraints, and says the design is theirs.
- **Designed**: you and the person decide the design now, with the design questions below, and it goes into the description.

Recommend designed when the work changes data, crosses several parts, or is a system change; recommend open when it stays inside one part the team knows well.

### The need (always)

1. **The outcome**: what should be different afterwards, and why. Recommend a one-line subject.
2. **Who and where**: the people it is for, and the part of the product they use.
3. **Scope**: what is in, and what is out of this task.
4. **Constraints**: what must keep working, compatibility, performance, security and privacy, and anything else the person already knows the answer must respect.
5. **Done looks like**, in the last round with an example: two to four objectives, each with how to check it. Checks may be technical (a test, a request and its response, a log line), and at least one is something a person can see or try.

### The design (when designed)

These open only after the person chooses designed: ask them in the round after that answer, never beside it. Ask only the branches this change touches, each with a recommendation from the code:

- **Where it lives**: the modules, services or files that change, and what is reused rather than written new.
- **Data**: new or changed tables and fields, the migration, what happens to existing data.
- **Interfaces**: APIs, MCP tools, screens and events that change, and who calls them.
- **Edges**: errors, permissions and roles, two people at once, limits and empty states.
- **Compatibility and rollout**: old clients and data, the order of deploys, anything to switch on or clean up later.
- **Tests**: what proves it works and keeps working.

### Running it (always, once the need and the design choice are settled)

- **Time allowance**: how long whoever takes it has once they start (`duration_minutes`). Recommend one from the size of the work and the design, and say what it is based on. Milestones each get their own.
- **Deadline**: whether it must be done by a fixed date (`deadline_at`), or not.
- **Priority**: urgent, high, normal or low.
- **One task, or milestones?** Recommend milestones when the work is bigger than one person's few days, or parts can be done by different people. A milestone is a child task, not a date: each serves one of the objectives, and nobody takes the parent task itself. Offer the list, each with the objective it serves, and ask: in order, or in parallel? Recommend parallel unless one truly needs another's result. Milestones in order use `needs`: the next one opens once the one before is accepted, so someone reviews in between.
- **Merge each milestone, or everything together at the end?** Ask whenever there are milestones. `merge_together` on the parent gives the big task its own branch: each milestone starts from that branch and goes back into it once accepted, and the branch is merged into the main branch once, at the end, when everything is done together. Recommend it when the milestones only make sense as a whole (a redesign, a feature nobody should see half finished). Recommend merging each one when every milestone is useful on its own: it reaches people sooner, with fewer conflicts.
- **Done first**: tasks that must be finished before this one starts or finishes; offer the ones you found, and an order when you write several that build on each other.
- **Who**: the pool, or a named Developer or project manager from this project's members, admins included. Whoever takes a task also takes the tasks it needs that are still in the pool; taking a milestone never takes the ones before it.
- **Several people on one task?** Only when the person names more than one. Ask how they work on it (`work_mode`). `together`: one plan and one result; their agents check whether the work can be split between them, ask their people, and otherwise take turns, one continuing where the other stopped. `versions`: each makes the whole thing their own way, and one is chosen at the end. Recommend `together` for building, `versions` for designs and ideas worth comparing. With `versions`, the objectives describe one person's version ("five homepage ideas, each with a desktop and a phone picture"), never everybody's added up, and say how to hand it in: cards on the storyboard, files in the report. The choice comes after everyone finished; tasks that need this one are then given the chosen design. When the parts are clear already, milestones are better than either.
- **Where**: the section that fits best.
- **Review the plan first?** Recommend yes for open designs, system changes, and risky, large or unclear work.

## Where the answers go

- **Description**: what and why; the system change line when there is one; then, for a designed task, a "Design" part with each decision and its reason; for an open task, "The design is up to whoever takes it", followed by the constraints.
- **Objectives**: each with its check.
- **Note**: what only the assignee needs, such as who to ask or where to start.

Done when a Developer could start without asking the person anything: the design is written down, or the task says plainly that the design is theirs and what binds it.

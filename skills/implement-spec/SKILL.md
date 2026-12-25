---
name: implement-spec
description: "Implement all subissues under a spec's umbrella issue."
disable-model-invocation: true
---

You have been provided an umbrella issue containing a spec.
There are several subissues under this umbrella, forming a task graph that describes how to implement the spec.
Your task is to have the entire spec implemented on a single **integration branch**, using a series of subagents to handle the individual tickets.

Read and understand the spec and the associated subissues to grasp the full DAG of tasks and their dependencies.
Perform a topological sort of the task graph to determine the order in which tickets can be worked on - break ties by ticket number.
You will implement the subissues sequentially according to this topological order.

For each subissue, spawn a subagent (using the same model and medium effort).
The subagent should work in its own "<spec>/<ticket>" branch before rebasing onto the integration branch and merging its changes as a single squashed commit - always maintaining a clean linear history.
You should wait until the subagent is finished and its changes have been merged before moving on to the next subissue in the topological order.
You may only have one subagent working at any given time.
Every subagent MUST use the "implement" skill to complete its assigned subissue.

After all subissues have been implemented, spawn a new subagent to perform a code review on the integration branch and come back with a report of any issues found.
If any issues are found during the code review, spawn an additional subagent to address and fix them.
Repeat the code review process until no problems remain.

Finally, rebase the integration branch onto the main branch (if necessary) and merge it, ensuring that all changes from the spec have been successfully integrated and the history remains clean and linear.

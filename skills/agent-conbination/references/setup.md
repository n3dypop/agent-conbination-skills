# Team setup

Use this guide when collaboration starts or when the team or its working environment changes.

## What to record

Put the following details in the project's instructions. Link to existing rules where they already cover a point.

| Topic | What the team needs to know |
|---|---|
| Ownership | Who owns each feature, artifact, or path? Who coordinates edits and integration for shared types, generated files, and specs? |
| Reviews | Which milestones need an independent check? What should the reviewer examine? Assign the owner and reviewer per request. |
| Decisions | Who can approve changes to the specification, costs, or publication? What work can continue while a decision is pending? |
| Request record | Where can everyone find the current status, owner, acceptance criteria, and results? Use the project's issue tracker or another shared record. |
| Workspaces | Do participants share a checkout or work in separate worktrees or repositories? How will they identify versions, and who will integrate the changes? |
| Handoffs | Which routes may each client use? Link applicable client restrictions and identify who will collect and record the result. Use [Agent invocation and assignment](agent-invocation.md) before allocating work, including when a coordinator delegates. |

Point each client's startup instructions or initial request to the same project rules and request record. If the client cannot discover the skill automatically, give it the path to these files. Before work begins, check that each participant can identify the same target, version, and request status.

## Match the setup to the team

| Team arrangement | What to agree on first |
|---|---|
| Implementer and read-only reviewer | The implementer edits and integrates. The reviewer identifies the version examined and reports observations. If the reviewer cannot write to the request record, the requester records the reply. |
| Several contributors in one working tree | Share the paths each person will change. Assign owners and an edit order for shared types, lockfiles, and files touched by bulk formatting. If requests live in one Markdown file, assign a writer or take turns editing it. |
| Separate worktrees, repositories, or machines | Keep request status somewhere everyone can reach. Identify the review target by commit, PR revision, or accessible snapshot of the diff. Share the integration target and its owner. |

If existing permissions do not settle an ownership or sequencing conflict, pause the overlapping edits. Give the decision maker the affected paths and available options. Independent work can continue.

If someone takes over formatting for only part of a change, list the same files in the handoff. Keep the remaining formatting open on the existing request.

## When to involve a coordinator

Routine work within one owner's scope can go directly between the implementer and reviewer. If the project uses a coordinator, involve them when a change affects a contract shared across owners, at an agreed milestone such as a release or migration, or when [a review needs to return to design](handoff.md#reviewing-shared-changes). A team can have one participant coordinate when needed or assign a separate participant.

- **Check who depends on the change.** Before assigning or reviewing work, check the ownership record for shared settings, interfaces, or state. Identify who writes and who reads the affected part, even for a one-line change. If ownership is unclear, identify the affected owners before treating it as routine work.
- **Give the coordinator a mandate.** They can propose or assign work, sequence dependencies, and gather results within their mandate. Name who applies results and who accepts them. Have someone other than the author independently check a proposal, including one the coordinator wrote. Changes to scope, cost, or publication go to the existing decision maker. Follow the [invocation checks](agent-invocation.md) for each delegated task.
- **Use the same request record.** If the coordinator can only read it, have the designated writer record the proposal and its version. If the coordinator becomes unavailable, the authorized person confirms the outgoing owner has stopped writing or is blocked by the shared system, then records the replacement, current revision, and pending decisions. Keep dependent decisions open until somebody can take them over. Independent work can continue.

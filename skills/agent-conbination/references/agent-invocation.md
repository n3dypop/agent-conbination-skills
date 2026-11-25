# Agent invocation and assignment

Read this guide when deciding who takes a task and how they will receive it. Repeat the check before sending, starting, delegating onward, or retrying the task. A role describes what the agent can decide. Its client, account, and delivery route determine how it can participate.

| Intended route | Reference or rule to read |
|---|---|
| Gemini through Antigravity, or a Gemini route with an unknown backend | Read [Antigravity and Gemini](agy-cli-restriction.md) before allocating or trying the task. |
| Gemini through an approved official API | Read [Antigravity and Gemini](agy-cli-restriction.md#automated-gemini-access) and the project's API authorization. |
| Codex, Claude Code, or another client | Read the project's restrictions for the selected client and route, if listed. Follow the existing authorization for its native tools, CLI, or manual handoff. |

1. **Before assignment.** Select the recipient and the actual delivery route. Identify which environment will run the task and whether it can open the target and perform the permitted reads, edits, and checks. Confirm the project's permission to use that route, including access to shared data and any applicable usage limits. Check what a wrapper or MCP tool calls before assigning it work. A model name or tool label alone leaves the route unknown. An unknown or forbidden automatic route cannot be scheduled as an executable task. Use an allowed handoff or leave that dispatch pending.
2. **Before dispatch.** Reopen the applicable restrictions and confirm the selected route still covers this request. The sender is responsible even when an orchestrator, subagent, or wrapper will make the call. Check the routes used by automatic retry and fallback, and use the integration only if those routes can be kept within the same permissions. For a fresh session or onward delegation, include the relevant restriction in the task instructions alongside the reference and permitted actions so it travels with the request. Apply the same checks at each delegation.
3. **Record the delivery.** Use the existing request record. Record the selected route when it affects who acts next, especially for manual handoffs and blocked requests. Preparing a handoff leaves delivery pending until the user gives it to the recipient or the recipient acknowledges it. For interrupted work, also follow [Interrupted requests](handoff.md#interrupted-requests).

A project can link more client-specific references from its instructions. For each client or backend, keep the supported routes, forbidden routes, permission and usage constraints, and what to do if a route fails. Keep machine-specific executable paths in the project's configuration and credentials out of request records.

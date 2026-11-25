# Antigravity and Gemini

Read this reference before assigning work to Gemini if Antigravity is involved or the backend is unclear. Read it again when changing the delivery route or considering a retry.

## Antigravity through another agent

**Under this skill, agents and automation must never run authenticated Antigravity CLI commands.** This includes `agy -p` (including `--print` and `--prompt`), `agy acp`, and any other `agy` invocation that authenticates to or calls the Antigravity service. It applies to a terminal, a subagent, a wrapper, a hook, and an MCP tool that calls the CLI. It applies to a one-off test and to usage queries such as `/usage`, even if no file would change. Existing scripts or a request to run a specific command do not override this rule.

Keep Antigravity OAuth credentials in their own client. Never extract or reuse them in integrations or rotate accounts to bypass limits. If Antigravity output reports `403 PERMISSION_DENIED`, stop that route, report the relevant error with sensitive details removed, and leave the task pending or arrange an authorized manual handoff. Do not retry automatically or switch accounts, credentials, or backends in response. The error code alone does not establish why access was denied.

Google's terms describe suspension or termination as possible consequences of third-party access to Antigravity. The skill uses the restriction above for its own workflows. [Google Antigravity Additional Terms of Service, section 6](https://antigravity.google/terms) · [Antigravity CLI reference](https://antigravity.google/docs/cli/reference.md)

## User-run handoff

Create a short prompt or a shared Markdown request. Include the request ID and target revision, the outcome and scope, files or links the recipient can open, allowed actions, and where to return the result. Include the relevant rules for any onward delegation. Give the handoff to the user to send in their own Antigravity session. Keep delivery pending until the user has passed it on or a reply arrives.

When Gemini is the coordinator, the handoff can ask it to propose assignments, order work, and state the checks for each task. Have it return that plan to the shared record or to the user. Any task it dispatches still needs an authorized route and access appropriate to that task.

## Automated Gemini access

For unattended dispatch, use an official endpoint through the Gemini Developer API or Google Cloud only with separate user authorization for that service and account. Confirm the approved data, authentication, billing, and usage limits before sending a request. Authorization for Antigravity does not cover API use. Until the API route is authorized, keep automated delivery pending or use the user-run handoff. [Gemini API documentation](https://aistudio.google.com/docs) · [Google Cloud setup](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/start)

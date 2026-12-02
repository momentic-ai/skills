# Momentic for Claude

Bug bash web, Android, and iOS apps and review findings with the bundled
`mo-qa` skill. For full-desktop macOS QA across apps, select **Mac** in Mo
when offered; the hosted MCP start tool does not expose that target. See [target
guidance](skills/mo-qa/references/platforms.md) for the platform and client-host
distinctions.
The plugin connects to the hosted MCP server at https://mcp.momentic.ai using
Momentic OAuth. You need a Momentic account to sign in.

The plugin sends your prompts, targets, and briefs to Momentic's hosted MCP
server for QA. Finding statuses can be recorded during evidence-supported
triage. The hosted agent instructions ask Claude to omit a `WORKS_AS_INTENDED`
reason unless you ask to save reusable knowledge; the status can be recorded
without it. They also ask Claude to submit feedback or an `agentObservation`
only after you explicitly ask or confirm the exact short fault detail, and not
to include or summarize prompts, messages, briefs, conversation history, or
transcripts. These prompt and tool-description safeguards are not
server-enforced consent checks. The plugin includes no local servers, hooks, or
scripts. Use hosted tools to discover saved environments, uploaded mobile builds
and existing Connectors. Private web targets need an existing Connector or a
tunnel created with the `qa` CLI. For mobile testing, select an uploaded build
or a configured AWS Device Farm target.

See the [connector guide](https://momentic.ai/docs/mo/chatgpt-and-claude) and
[privacy policy](https://momentic.ai/legal/privacy). For support, contact
support@momentic.ai.

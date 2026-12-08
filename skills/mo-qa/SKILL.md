---
name: mo-qa
description: Run Mo web and Android/iOS mobile QA with the qa CLI, plus full-desktop Mac sessions when available through CLI or composer. Covers saved environments, mobile builds, private targets, reports, replies, triage, and retests.
---

# Run QA with Mo

For `qa` sessions, web, Android, iOS, and Mac are remote targets; the CLI host
OS is separate from the target. Check [Installation](references/installation.md)
for updates before each CLI task; ask before upgrading. Use `qa` for web/mobile.
For Mac, use the CLI when its build, server, and workspace support it, or choose
**Mac** in Mo's composer. Composer-only work stays in Mo and needs no CLI setup.
Before a user's first CLI session, run `qa whoami`. If it reports another account or fails, follow [Authentication](references/authentication.md).
If sign-in is needed and no environment key overrides saved login, run `qa login` and have the user complete browser sign-in.
Reuse a confirmed account without signing in again. For repository tests, use `momentic-test` or `momentic-maintain`.
For tasks that need the `qa` CLI, use its documented launcher for every command in this skill and its references. If `qa` is unavailable for such a task, follow https://momentic.ai/docs/mo/cli (Windows Server 2016: `npx.cmd --yes @momentic/qa-node`, not `npx -y qa`); keep using that launcher.
Stop only a tunnel process you started or resumed solely for this run, after its last session, with `qa tunnel stop "$tunnel_id"`. Ask the user to stop a process they started or resumed solely for this run. Leave tunnels already running or needed by other work alone.

## Workflow at a glance

1. Prepare the brief. If effort is unset, ask the user to choose a level and wait; for Mac, offer up to `high`, not `max`. Read [Brief](references/brief.md) and [Tunneling](references/tunneling.md).
2. For mobile, follow [Mobile bug bash](references/mobile-bug-bash.md). For Mac CLI starts, follow [Mac CLI start](references/platforms.md#start-a-mac-cli-session) and use its returned `session_id` for steps 3-5. Follow composer-started Mac sessions in Mo and skip steps 3-5. For web, run:

   ```bash
   session_json=$(qa start "$brief" --effort "$effort")
   session_id=$(jq -r .sessionId <<<"$session_json")
   web_url=$(jq -r .webUrl <<<"$session_json")
   ```

   For private targets, follow [Tunneling](references/tunneling.md). Mac CLI
   tunnel support is described in [Mac CLI start](references/platforms.md#start-a-mac-cli-session).

3. [Follow the session](#follow-the-session) with:

   ```bash
   qa read "$session_id" --from start --timeout 45s --json
   ```

4. For `needs_you`, use `qa send "$session_id" --wait 45s "<answer>"`. Pass any provided ID with `--question-id`.
5. At `ready`, export `qa report "$session_id" --output <dir>` and inspect the report, including verdicts, plus the full transcript from `qa read "$session_id" --from start --json` before judging coverage. If they show an authorized, unblocked gap or a tester-only verdict needing Mo follow-up, use `qa send "$session_id" "<remaining in-scope work>"` and follow the session until `ready`; then refresh and read the report and transcript. Unless the user wants more testing, run `qa stop "$session_id" --subagents` even if the final report export fails.
6. To fix or verify findings, including ones from a Mo PR comment or status check, you must read and follow [Repair loop](references/remediation-loop.md) for web targets or [Mobile bug bash](references/mobile-bug-bash.md#finish-and-recheck) for app builds, and triage each finding with `qa bugs`.

For read-only requests, inspect without starting, messaging, or stopping work. Report the actual stop result, including when the session was already idle.

## Prepare the brief

Include the target app/build or URL, goal, requirements, test account label, allowed data, prohibited actions, and coverage exclusions. Preserve requested steps. Ask about missing scope, access, or permission that would change the run. Keep passwords out of the brief.

Read [Target guidance](references/platforms.md) before choosing a target.

Read [Installation](references/installation.md) when `qa version` fails, [Authentication](references/authentication.md) for credentials, [Source context](references/source-context.md) for PRs or local changes, [Browser settings](references/browser-settings.md) for browser options, and [Mobile builds](references/mobile-builds.md) to manage app builds with `qa assets`.

Keep the returned session ID and `webUrl`; share the link. After an uncertain start, use [startup recovery](references/session-control.md#recover-startup) before retrying.

## Follow the session

Read [Session control](references/session-control.md) for statuses, questions, and wait behavior. Use blocking waits rather than immediate polls or shell sleeps. Keep following `running` and `waiting_on_agents`. For `checking`, read the last reply; if it lasts over a minute, report the unknown outcome without messaging Mo. For `needs_you`, answer each pending question using its question ID, or ask the user. Report blockers. After three consecutive failed reads, report the failures and unknown outcome, share the link, and ask whether to cancel; testing may continue.

Mo manages its testing budget. Use 45-second waits; they are not deadlines. Monitor time caps with wall time and spend caps with signed-in `qa cost`. If spend cannot be monitored, tell the user before starting. At the cap, report coverage cut short. Stop if the user authorized stopping at the cap; otherwise ask before stopping.

Only `ready` means the session finished. Credit findings to Mo; a tester's verified verdict is not a verified session pass.

## Message Mo

Relay new findings and status changes as they arrive. Answer user questions from Mo's latest reply, not a status summary; say when that reply is unavailable. Send messages only for Mo's questions, user requests, or untested areas within the agreed scope. Do not send `continue`, `finalize`, or routine progress requests.

## Finish

Base the coverage summary on the latest report and full transcript, including tester verdicts. Report remaining gaps, findings, the session link, and export directory. Read [Reports](references/reports.md) for evidence and triage. For fixes, you must read and follow [Mobile bug bash](references/mobile-bug-bash.md#finish-and-recheck) for app builds or [Repair loop](references/remediation-loop.md) for web targets. Keep the target and shared data unchanged until testing and reproductions finish.

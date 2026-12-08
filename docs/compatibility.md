# Compatibility

Agent Johnny 5 uses a portable root `plugin.json` identity and separate host hook
registrations. Native integrations share `scripts/johnny5.mjs`; no runtime packages
are required beyond Node.js 22 or newer.

## Event coverage

| Shared event | Claude Code | Codex | Gemini CLI | Antigravity CLI | Generic interface |
|---|---|---|---|---|---|
| Session started | `SessionStart`: startup, resume, clear | Same | `SessionStart` | `SessionStart` | `play session_started` |
| Prompt submitted | `UserPromptSubmit` | Same | `BeforeAgent` | Not registered | `play prompt_submitted` |
| Approval required | `PermissionRequest`, delayed `Notification.permission_prompt` fallback | `PermissionRequest` | `Notification.ToolPermission` | No native mapping | `play approval_required` |
| Input required | `Notification`: elicitation_dialog, elicitation_url_dialog, agent_needs_input | No native mapping in this release | No native mapping | No native mapping | `play input_required` |
| Ready for input | `Notification.idle_prompt` | No native mapping | No native mapping | No native mapping | `play ready_for_input` |
| Turn completed | `Stop`, optional | `Stop`, optional | `AfterAgent`, optional | `Stop`, any other `terminationReason` | `play turn_completed` |
| Error | `StopFailure`, optional | No native mapping in this release | No native mapping | `Stop`: ERROR or MAX_TOKEN_BUDGET_EXCEEDED, optional | `play error` |
| Tool failed | `PostToolUseFailure` (not interrupts), optional | No native mapping | Not registered | Not registered | `play tool_failed` |
| Subagent started | `SubagentStart`, optional | `SubagentStart`, optional | No native mapping | No native mapping | `play subagent_started` |
| Background agent completed | `Notification.agent_completed` | No native mapping | No native mapping | No native mapping | `play agent_completed` |
| Usage resumed | `Notification.quota_auto_resume_fired` | No native mapping | No native mapping | No native mapping | `play quota_resumed` |
| Permission denied | `PermissionDenied` (auto mode) | No native mapping | No native mapping | No native mapping | `play permission_denied` |
| Task completed | `TaskCompleted`, optional | No native mapping | No native mapping | No native mapping | `play task_completed` |
| Teammate idle | `TeammateIdle`, optional | No native mapping | No native mapping | No native mapping | `play teammate_idle` |
| Interrupted | No native mapping | `Interrupt`, optional | No native mapping | `Stop`: USER_CANCELED, optional | `play interrupted` |
| Context compacting | `PreCompact`, optional | `PreCompact`, optional | `PreCompress`, optional | No native mapping | `play context_compacting` |
| Session ended | `SessionEnd`, optional | `SessionEnd`, optional | `SessionEnd`, optional | No native mapping | `play session_ended` |

Codex documents `PreModelRequest` and `PostModelRequest`, but they run for every
model request attempt, retries included, and report errors as free text with
no usage type. They cannot tell a usage limit from a transient failure, so they
are not registered; Codex has no typed usage or output-limit event. Codex
`Interrupt` runs when you interrupt an active main-thread turn and has a 1 to 3
second timeout, so its registration uses 2 seconds. Codex adds plain-text
`SubagentStart` stdout to the subagent's context, so that hook prints nothing at
all. Agent Johnny 5 does not infer questions from assistant prose or inspect
transcripts. Other agents can map their own notifications to the generic
interface. Gemini CLI has a separately packaged native extension; OpenCode uses
the generic interface in this release.

Antigravity CLI hooks are `SessionStart`, `PreToolUse`, `PostToolUse`,
`PreInvocation`, `PostInvocation`, and `Stop`. The tool and invocation events
run for every tool or model call, so only `SessionStart` and `Stop` are
registered. `Stop` payloads with `continuationActive` (a continuation started by
another Stop hook) are ignored. See [Antigravity integration](antigravity.md).

Claude Code's `agent_completed` notification fires when a background session
finishes or fails while agent view is open. `PermissionDenied` fires only when
the auto mode classifier denies a call, not for a denial in the permission
dialog. `TaskCompleted` and `TeammateIdle` come from task lists and agent teams
and are off by default; their hooks return no decision, so they never keep a
task open or a teammate working.

Shell/file-change approval cues recognize `Bash`, `PowerShell`, `Write`, `Edit`,
`NotebookEdit`, Codex's `apply_patch`, and Gemini's `run_shell_command`,
`write_file`, and `replace` when a notification supplies tool identity. Other tools use the general approval
sound. An MCP tool that writes data is not automatically classified as a
file-change tool.

Destructive-command cues read the approval's command: `tool_input.command` for
Claude Code and Codex, and `details.command` for Gemini when present. A fixed
pattern list (see the README) decides a yes/no flag inside the hook process;
the command itself is never passed to the playback worker, logged, or stored.
Pattern matching is a convenience cue, not a security boundary: an obfuscated
or indirect destructive command can still get the ordinary change cue.

The documented Claude permission notification has no tool details, so its
fallback uses "Need input"; `PermissionRequest` supplies the tool-aware cue. A delayed
fallback within 10 seconds of an approval cue is silent. Independent rapid
approval events can be suppressed by the configured cooldown or an active clip.

`PreToolUse` and `SubagentStop` are not registered. `Stop` means the main agent
finished responding, not necessarily that the entire task succeeded. Continuing
Stop hooks (`stop_hook_active`) and identified subagent SessionStart, Stop,
PreCompact, and SessionEnd payloads are ignored. Approvals from subagents still
need attention and remain eligible. A `SessionStart` after compaction does not
replay the greeting; the optional `context_compacting` cue covers compaction.

## Host packaging

- Claude loads `.claude-plugin/plugin.json`, which references only `hooks/claude.json`.
- Codex loads root `plugin.json`, whose `extensions.com.openai.hooks` references only `hooks/codex.json`.
- Each host has its own marketplace named `agent-johnny5`, exposing plugin `johnny5`.
- The source package has no default `hooks/hooks.json`, avoiding double discovery. Only the generated Gemini extension contains that filename.
- Gemini substitutes `${extensionPath}` into a hook environment variable and the bootstrap reads it as data. See [Gemini packaging](gemini.md).
- Claude's exec-form arguments preserve paths with spaces and shell metacharacters.
- Antigravity loads `.antigravity-plugin/plugin.json`, which takes precedence over the root Codex manifest, and the root `hooks.json`. Its commands run with the plugin root as the working directory, so they use a relative script path. Claude Code, Codex, and Gemini CLI do not read a root `hooks.json`.
- Claude Code reads `userConfig` (preset, exported as `CLAUDE_PLUGIN_OPTION_*`) and the color themes in `themes/`. Gemini reads the same choices from `settings` and the themes from `gemini-extension.json`. Antigravity and Codex have no equivalent, so they use saved preferences.
- Codex's Node bootstrap reads `PLUGIN_ROOT` from the environment, so plugin paths remain data rather than shell source on all operating systems.
- Hook handlers return promptly and launch a detached, output-free playback worker.
- Codex requires hook trust review. Agent Johnny 5 never supplies allow/deny decisions.

The shared root manifest follows [Agent Plugins 1.0.0](https://agent-plugins.org/schemas/1.0.0/plugin.schema.json).
Host-specific packaging remains necessary; the portable schema does not make
every host event available everywhere.

## Operating systems

| OS | Audio backend | Notes |
|---|---|---|
| macOS | `afplay` | Built in |
| Linux | `paplay`, then `pw-play`, then `aplay`, then `ffplay` | Install at least one; requires access to a local audio server/device |
| Windows | `powershell.exe` and `System.Media.SoundPlayer` | No Bash; use PCM WAV |

Node must be on the hook process's PATH. Restart desktop agents after installing
Node or changing PATH. Playback is capped at 10 seconds; overlapping sounds are
dropped, and abandoned locks recover after 30 seconds. Preview commands wait
for playback; hooks do not.

WSL is a Linux environment and needs a working Linux audio bridge. SSH,
containers, cloud execution, and IDE remote sessions do not automatically route
audio to your local speakers. This plugin does not deploy a relay or service.

## Native pet compatibility

Sounds and pets install independently. The `johnny5` plugin registers sound
hooks only. The pet ZIP or `agent-johnny5 pet install` places a local custom pet
without hook registration or avatar selection changes, and the host drives its
activity and animation.

| Surface | Sounds | Native pet |
|---|---|---|
| Claude Code | Native hooks | No integration provided |
| Gemini CLI | Native extension | No integration provided |
| Antigravity CLI | Native plugin, no approval cues | No integration provided |
| Codex desktop | With trusted hooks | Custom pet picker |
| Codex CLI | Native hooks | Graphics-capable terminal required (iTerm2 3.6+, Kitty, or Sixel; not in tmux or Zellij) |
| Codex IDE extension | Depends on host hook support | No picker or overlay |
| ChatGPT web | Not applicable | Separate account upload of the nine-row web atlas |
| Other agents and scripts | Generic event interface | Depends on host; no adapter provided |
| Headless or remote environments | Requires local audio access | No local display is implied |

Asset validation checks the manifest, atlas format, transparency, cell
occupancy, and the web atlas. Installer tests run against the real bundle and
small fixtures and check filesystem behavior rather than native rendering on
every OS. Native desktop and terminal rendering of this bundle have not been
independently recorded. See [pets](pets.md).

## Validation and support baseline

Event names and payload fields were checked against Claude Code 2.1.339 and
Codex CLI 0.172.0, the versions installed when this release was built, and
their hook references. Gemini and Antigravity hook fields follow their hook
references; neither CLI was installed for this release, and Codex
`Interrupt` and Antigravity payloads are covered by fixtures only.
Payload fixture tests cover the documented event contracts. CI runs the shared
runtime on Node 22/24 across macOS, Linux, and Windows, with simulated players.
Physical speaker playback and desktop PATH/trust configuration still depend
on each user's environment. Passing fixtures is not a claim of live end-to-end
testing on every OS and agent surface.

Sources checked December 8, 2026, for Agent Navi; Codex event names rechecked against the 0.160.0 binary on October 19, 2026:

- [Gemini hook reference](https://geminicli.com/docs/hooks/reference/)
- [Gemini extension releases](https://geminicli.com/docs/extensions/releasing/)
- [Claude hook reference](https://code.claude.com/docs/en/hooks)
- [Claude plugin manifest reference](https://code.claude.com/docs/en/plugins-reference)
- [Codex hook reference](https://learn.chatgpt.com/docs/hooks)
- [Antigravity hook reference](https://antigravity.google/docs/hooks)
- [Antigravity plugin packaging](https://antigravity.google/docs/build-plugins)
- [Gemini CLI themes](https://geminicli.com/docs/cli/themes/)
- [OpenAI plugin packaging](https://developers.openai.com/plugins/build/plugins)
- [OpenAI public submission limitations](https://developers.openai.com/plugins/deploy/submission)

OpenAI currently excludes lifecycle-hook ZIPs from public submission. Use the
GitHub marketplace commands in the README for this release.

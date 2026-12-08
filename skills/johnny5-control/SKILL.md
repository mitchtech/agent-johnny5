---
name: johnny5-control
disable-model-invocation: false
description: >-
  Inspect and control Agent Johnny 5 sound notifications without changing pet selection.
  TRIGGER when: the user says "mute Johnny 5", "unmute Johnny 5", "Johnny 5 status",
  "turn off prompt sounds", "enable approval sounds", "Johnny 5 attention mode",
  "turn off easter eggs", "stop the laser lips", "enable compaction sounds",
  "turn on session end sounds", "preview a Johnny 5 sound", "play No disassemble",
  "Number 5 is too loud", "enable subagent sounds", "enable tool failure sounds",
  "background agent sounds", "turn off agent completed", "usage resumed sound",
  "permission denied sound", "auto mode denied", "task completed sounds",
  "teammate idle sounds", "interrupt sound", or asks to inspect or adjust Agent
  Johnny 5 notifications.
  DO NOT TRIGGER when: the user wants operating system volume controls, unrelated
  notification settings, Agent Navi controls (use navi-control), Agent Warcraft
  controls (use warcraft-control), Agent Rocky controls (use rocky-control),
  Agent Star Wars controls (use starwars-control), Agent StarCraft controls (use
  starcraft-control), pet artwork, or pet selection through the host picker.
---

# Johnny 5 sound controls

Resolve this installed SKILL.md's directory. The bundled CLI is
`../../scripts/johnny5.mjs` relative to it. Run it with Node and a quoted absolute
path, rather than assuming a global `agent-johnny5` executable is installed.

- Inspect: `status`, `status --json`, `list`, or `config --effective`.
- Mute/unmute: `mute EVENT|easter-egg|all` or `unmute EVENT|easter-egg|all`.
- Presets: `preset attention` or `preset default`.
- Requested sound preview: `preview CLIP`.

Use `list` to resolve supported event and clip names. Translate a clear request
into the corresponding event: prompt sounds are `prompt_submitted`, approval
sounds are `approval_required`, questions are `input_required`, ready
notifications are `ready_for_input`, compaction sounds are `context_compacting`,
session end sounds are `session_ended`, failed tool calls are `tool_failed`,
subagent starts are `subagent_started`, background-session completion is
`agent_completed`, usage resuming after a limit is `quota_resumed`, auto mode
denials are `permission_denied`, task and teammate notices are `task_completed`
and `teammate_idle`, and interruptions are `interrupted`. Rare bonus lines ("laser lips",
"nice software", "attractive") are `easter-egg`. The destructive-command alarm
("No disassemble, Number Five!") is part of `approval_required`; it cannot be
muted separately without muting approvals. Ask only when the requested event is unclear.

Change preferences only when the user requests that change. Inspection and
troubleshooting do not imply muting, unmuting, applying a preset, or playing audio.
Always specify an event or explicit `all`. Global mute/unmute preserves event
preferences. Presets change event enablement and preserve clips and global mute.

Claude Code and Gemini CLI can also set a preset at install time. That is a
default: a saved `preset` wins, and `status` shows both. To change the
install-time choice itself, point the user to
`/plugin configure johnny5@agent-johnny5` (Claude Code) or
`gemini extensions config agent-johnny5` (Gemini CLI).

Changes persist outside plugin caches and take effect on the next hook. Report
the resulting status. If `AGENT_JOHNNY5_MUTE` overrides the saved preference, explain
that the user must change it in the agent's launch environment. Do not modify
shell startup files or host configuration automatically.

Pet installation and selection are independent. These controls never change
pets, register hooks, or approve agent actions.

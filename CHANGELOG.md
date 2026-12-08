# Changelog

## 0.3.0 - 2026-12-08

Antigravity CLI support, newer Claude Code and Codex events, install-time choices, and color themes.

- Add an Antigravity CLI plugin: `.antigravity-plugin/plugin.json` and a root `hooks.json` that map `SessionStart` and `Stop` (by termination reason) to the session, completion, error, and interruption cues. Install with `agy plugin install https://github.com/mitchtech/agent-johnny5`. Antigravity has no permission or notification hook, so approval and question cues are not available there. See [Antigravity integration](docs/antigravity.md).
- Add six cues that reuse existing lines: `agent_completed` (a Claude Code background session finished), `quota_resumed` (a usage-limited task resumed), and `permission_denied` (auto mode refused a call) are on by default; `task_completed`, `teammate_idle`, and `interrupted` (Codex `Interrupt`, Antigravity cancel) are off. The attention preset keeps `agent_completed` and `quota_resumed`. Catch up with the sibling projects: `subagent_started` ("Hi", Claude Code and Codex) and `tool_failed` ("Uh oh", Claude Code), both off by default.
- Ask for a sound preset at install time: Claude Code `userConfig` (Claude Code 2.1.271 or newer) and Gemini CLI extension settings. They replace the built-in defaults, while choices saved with `agent-johnny5 preset` still win; `status` shows both.
- Add the **Johnny 5 Dark** and **Johnny 5 Light** color themes for Claude Code (`/theme`) and Gemini CLI.
- Add Codex listing metadata (logo, composer icon, brand color, website) and `agents/openai.yaml` display metadata for the control skill.
- Document why Codex `PreModelRequest`/`PostModelRequest` stay unregistered, refresh the compatibility table and validated host versions, and stop pinning an old release in the Gemini install notes.

## 0.2.2 - 2026-11-08

- Update development-only Pillow to 13.0.0 to resolve decoder security advisories. Revalidate pet atlases, web exports, and generated previews; sound runtimes remain dependency-free.

## 0.2.1 - 2026-10-28

- Add a 512 px plugin listing icon, which `claude plugin validate` asks for.
- Link the Agent Rocky, Agent Star Wars, and Agent StarCraft sibling projects in the README, site, control skill, and promotion kit.

## 0.2.0 - 2026-10-21

The Johnny 5 Codex pet ships.

- Bundle the Johnny 5 v2 pet with nine animations and sixteen look directions, an artwork license and provenance, and a lossless WebP that preserves every original PNG pixel. Releases now attach `agent-johnny5-pet.zip`.
- Preserve the original PNG under `assets/original/johnny5` and exercise real-art installation while retaining manifest-only package coverage.
- Add a nine-row `agent-johnny5-pet-web.webp` for ChatGPT account pet uploads, derived by `scripts/export-pet-web.py` and checked against the active atlas.
- Showcase the pet on the site: the hero robot reacts to each clip, and a pet section previews every animation and look direction with ZIP, CLI, and web-atlas install paths. Add a native-pet column to the compatibility table, structured data, and refreshed sharing metadata.
- Add pet animation GIFs to the README, put the robot on the banner and social card, and add a captioned `pet-preview.mp4`. The sound and attention previews now show the robot reacting to each cue.

## 0.1.0 - 2026-10-19

First release, built on the Agent Navi v0.4.0 runtime.

- Play 20 Johnny 5 lines from *Short Circuit* for Claude Code, Codex, and Gemini CLI, plus a generic `play` interface for other agents.
- Map session start to "Number five is alive!" or "Hi", prompts to "Input!", "Yup", or "You got it", approvals to "Need input", questions to "I have questions", and idle notifications to "More input".
- Play "No disassemble, Number Five!" when an approval's command is destructive (`rm -rf`, force push, `git reset --hard`, `DROP TABLE`, and similar). Only a yes/no flag leaves the hook; the command is never stored.
- Add a configurable 2% easter egg ("Hey, laser lips...", "Nice software", "Attractive") limited to non-urgent cues, with `mute easter-egg`.
- Add optional `context_compacting` (PreCompact, Gemini PreCompress) and `session_ended` (SessionEnd) events for all three hosts, off by default.
- Record every clip's source, trim, and output hash in `audio/sources.json`, with a reproducible ffmpeg build and an offline `--check`; clips are loudness-matched at -16 LUFS.
- Ship the Codex pet installer, validation, and packaging with a manifest-only stub; `pet status` reports `not-bundled` until the art lands.
- Add a NOVA Robotics themed site with a live oscilloscope for every clip, waveform previews, and Day/Night themes.
- Publish the Pages site from the pushed commit until the first release exists.

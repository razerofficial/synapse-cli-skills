# synapse-cli skills

An [Agent Skill](https://agentskills.io) for driving Razer peripherals through
`synapse-cli.exe`.

```
skills/
├── razer-device-config/         # the distributable skill: drive devices via synapse-cli
│   ├── CHANGELOG.md            # what changed in each version
│   ├── SKILL.md                # general workflow: discover, read contract, write, read reply
│   └── references/
│       └── troubleshooting.md  # CLI not found, cold start, timeout, no devices, skill updates, bug reports
```

## What razer-device-config does

`synapse-cli.exe` is a self-describing CLI: `list devices` enumerates connected devices
with their capabilities, and `<pid> <capability> help` returns the exact contract — legal
verbs, legal values, legal flags — for that capability *on that device*. The skill teaches
the agent to use that introspection instead of hardcoding device knowledge, so it works on
hardware the skill has never seen.

The skill covers:

- Locating the CLI, and probing whether Synapse is running **without** starting it
- Asking the user before triggering a 60-90 second cold start
- Resolving "my keyboard" to a device through `list devices` `meta.deviceName` / `deviceType`
- Reading a capability contract before writing, at the narrowest useful scope
- Branching on the seven response statuses, and turning `value_error` / `command_error`
  messages into a corrected retry
- Protected writes (`remap` / `snaptap` today): ask the user, quote the literal command, then
  run the `--agent` token handshake
- Relaying contract `warning` text and reply `warnings[]` verbatim, and telling the user
  about changes they will see, hear or feel
- Recognising when a device contradicts its own contract, and preparing a bug report
  instead of working around it

Deliberately **not** in the skill: anything per device or per capability, such as value
lists, ranges, flag names, key ids, reply shapes or known bugs. Those live in the device's
own contract (`help`), which the agent reads at runtime, so the skill stays the same as new
devices gain CLI support.

## Requirements

- Windows
- Razer Synapse 4 (RazerAppEngine) installed, including `synapse-cli.exe` — normally at
  `C:\Program Files\Razer\RazerAppEngine\synapse-cli.exe`
- An agent host that supports Agent Skills

The skill honours `SYNAPSE_CLI` as a path override if the CLI lives somewhere else.

## Compatible agents

The skill works with any agent that runs shell commands directly on your local machine,
because `synapse-cli.exe` has to run where Razer Synapse is installed. Agents that execute
in a cloud environment or a sandbox cannot reach it, even if they can run shell commands.

We tested it with the agents below. Any other agent that supports Agent Skills and has local
command-line execution should work too.

✅ Works (local shell execution):

- Cursor (Desktop App, CLI)
- Claude Code (Desktop App, CLI)
- GitHub Copilot (Desktop App, CLI)
- Google Antigravity (Desktop App, CLI)
- OpenAI Codex (Desktop App, CLI)
- OpenCode
- DeepSeek Harness
- WorkBuddy
- OpenClaw
- Hermes Agent

❌ Doesn't work (cloud/sandboxed execution):

- Cursor Cloud Agent (cloud)
- GitHub Copilot Cloud Agents (cloud)
- Google Jules (cloud)
- OpenAI Codex Cloud (cloud)
- Claude Cowork (sandbox)
- Microsoft 365 Copilot (sandbox)

This list isn't exhaustive. If you're unsure about an agent, check whether its shell commands
run on your own machine or in a remote sandbox. Also, an agent you run in a restricted
sandbox yourself (for example OpenClaw or Hermes Agent with limited permissions) may refuse
the protected writes that need the `--agent` token.

## Installing

A skill is just a directory. Clone or download this repository, then copy
`skills/razer-device-config/` into wherever your agent looks for skills.

| Host | Personal | Project |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Codex | `~/.agents/skills/` | `.agents/skills/` |

```powershell
# Claude Code, personal scope
Copy-Item -Recurse skills\razer-device-config "$env:USERPROFILE\.claude\skills\"

# Codex, personal scope
Copy-Item -Recurse skills\razer-device-config "$env:USERPROFILE\.agents\skills\"
```

Other hosts use their own directory. Each one documents it:
[Deep Code](https://deepcode.vegamo.cn/en/docs/configuration/agent-skills) ·
[OpenClaw](https://docs.openclaw.ai/tools/skills) ·
[Hermes Agent](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills) ·
[Gemini CLI](https://geminicli.com/docs/cli/skills/) ·
[OpenCode](https://opencode.ai/docs/skills/) ·
[Cursor](https://cursor.com/docs/context/skills) ·
[GitHub Copilot](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills)

The frontmatter uses only the six fields the Agent Skills specification defines — `name`,
`description`, `license`, `compatibility`, `metadata`, `allowed-tools` — so it loads
unchanged on any compliant host. Hosts that read only `name` and `description` ignore the
rest harmlessly.

## Versioning

`metadata.version` in `SKILL.md` is the skill's own [semantic version](https://semver.org).
It doesn't follow the Razer Synapse version: the skill works with any Synapse 4 that
includes `synapse-cli.exe`.

Every version bump gets an entry in `skills/razer-device-config/CHANGELOG.md`, so the agent
can tell you what an update changes.

A newer Synapse is fine. The CLI describes itself, so the agent reads whatever is actually
installed. If a command the skill describes stops working, the agent checks whether a
newer version of the skill has been published and tells you. To update, copy the new
`skills/razer-device-config/` over the installed one.

## References

- [Agent Skills specification](https://agentskills.io/specification)

## License

Copyright 2026 Razer Inc.

Licensed under [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).

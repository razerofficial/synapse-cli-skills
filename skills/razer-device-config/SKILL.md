---
name: razer-device-config
description: Read and change settings on Razer peripherals through the local synapse-cli.exe — lighting, brightness, polling rate, DPI, Gaming Mode, key remapping, Snap Tap, actuation, headset audio and more, depending on what each device supports. Use this skill whenever the user wants to configure, inspect, or automate a Razer device, mentions Razer, Synapse, Chroma, or a Razer product line (Huntsman, BlackWidow, DeathAdder, Basilisk, Viper, Naga, Kraken, BlackShark, Barracuda, Wolverine), or says things like "set my keyboard to wave lighting", "turn the RGB down", "what's my polling rate", "enable gaming mode", "remap a key", "make my mouse DPI higher", "turn on bass boost". Also use it to diagnose a synapse-cli command that returned an error.
license: Apache-2.0
compatibility: Windows only. Requires Razer Synapse 4 (RazerAppEngine) installed, including synapse-cli.exe. Running any command starts Synapse in the background if it is not already running; the first cold start takes roughly 60-90 seconds.
metadata:
  version: "1.1.3"
---

# Razer Synapse device control

`synapse-cli.exe` is a thin pipe into a running Synapse instance. Each invocation takes one
command and prints a plain-text reply on stdout: a header line `<status>: <command>`,
then the body. Add `--json` to any command for a JSON reply instead.

**The CLI describes itself, and the device decides what is valid.** Every device declares
its own capabilities, verbs, values, ranges, flags and warnings, and two devices of the same
kind can accept different values. This skill doesn't list any of them. It shows you how to
ask the device and then act on its answer. Never send a value you haven't just read from
the device's contract.

**You are an agent, so say so.** End every command with `--agent`, including
`list devices` and `<pid> help`.

## Step 0: locate the CLI and check readiness

Do this once per session.

**Find the executable.** Try these in order, and use the first absolute path that exists,
quoted because of the space:

1. `$SYNAPSE_CLI` / `$env:SYNAPSE_CLI`, if the user has set it
2. `C:\Program Files\Razer\RazerAppEngine\synapse-cli.exe`
3. `synapse-cli.exe` on `PATH`

**Check whether Synapse is running.** If it isn't, your first command starts a background
service and waits 60-90 seconds, so don't do that without telling the user.

```powershell
Get-Process RazerAppEngine -ErrorAction SilentlyContinue   # PowerShell
```
```bash
tasklist | grep -i RazerAppEngine                          # bash / git bash
```

- **Running**: go ahead.
- **Not running**: ask once per session:

  > Synapse isn't running. Running this command will start it in the background, which takes
  > about 60-90 seconds the first time. Go ahead?

  Start it with `ELECTRON_RUN_AS_NODE` removed from the environment. Some Electron-based
  hosts leak it into child shells, and then RazerAppEngine runs as plain Node, exits at once
  and the CLI waits on `launching` forever. Removing a variable that isn't set does no
  harm, so do it every time, in the same command:

  ```bash
  env -u ELECTRON_RUN_AS_NODE "C:\Program Files\Razer\RazerAppEngine\synapse-cli.exe" list devices --agent
  ```
  ```powershell
  Remove-Item Env:ELECTRON_RUN_AS_NODE -ErrorAction SilentlyContinue   # then run the CLI as usual
  ```

  While Synapse starts, the CLI prints `launching` lines. Keep waiting for a reply with
  any other status. If the user declines, stop and say nothing was changed.

If the CLI can't be found or Synapse won't come up, see `references/troubleshooting.md`.

## Step 1: find the device

```
synapse-cli.exe list devices --agent
```

The reply has two lists. Each `supported` row carries the device token (`devicePid`,
plus `deviceEid`), a `capabilities` array, and `meta.deviceName` / `meta.deviceType`.
`unsupported` lists devices Synapse can see but the CLI can't control.

To resolve "my keyboard", "my headset" or a product name:

1. Match the user's words against `meta.deviceName` and `meta.deviceType` in `supported`.
2. One match: use it, and name the device in your reply so the user can correct you.
3. Several matches: list them by name and ask. Never guess which device to change.
4. Only in `unsupported`: say it can't be controlled from the CLI, and don't try. An
   `unsupported` row with the same `containerId` as a supported one is the same physical
   device seen through another interface. Ignore it.

The device token is `devicePid`. When two supported rows share a pid (two of the same
product), use `"<pid>:<containerId>"`, with the `containerId` copied exactly, braces
included, and the whole token in double quotes (PowerShell rewrites unquoted braces).
Never make up other forms such as a name prefix.

## Step 2: read the contract before you write

**Pick the capability.** Capability ids are descriptive (`brightness`, `polling`, `remap`,
...). Match the request to an id in that device's `capabilities` list. If none fits,
`<pid> help` lists each capability with the name Synapse shows for it. If the capability
isn't on that device, say so. Check the user's other devices first, because they may have
meant a different one.

**Read only as much as you need:**

| Need | Command |
| --- | --- |
| The legal values for one verb (**default before any write**) | `<pid> <cap> <verb> help --agent` |
| Everything a capability takes | `<pid> <cap> help --agent` |
| The current state of every capability | `<pid> config get --agent` |
| One capability's current state | `<pid> <cap> get --agent` |
| An index of the device's capabilities | `<pid> help --agent` |

`config` is on every device even though `help` doesn't list it.

**Reading a contract.** `help` replies are compact usage lines: `[--flag]` is optional,
`a|b` lists the choices, `min..max/step` is a range. What isn't shown isn't accepted.

- A line starting with `!` is a warning. Tell the user **before** you send that value.
- `desc:` explains the feature and may say which value to use by default. Follow it.
- **Never guess an id** (a key, button or target). If the capability has a `list` verb,
  `<pid> <cap> list <variant> --agent` returns legal ids. A list of targets isn't
  necessarily a list of legal sources, so read the flag descriptions. Otherwise copy the
  exact form that `get` or an error message shows. A guessed form like `F10` instead of the
  device's own spelling fails.
- Add `--json` if you need the contract in structured form.

**When the contract can't do exactly what was asked, say so before you write.** Reading
first lets you catch this. Examples: a value above the declared maximum, a colour for a
variant that has no colour flag, or a feature with no matching capability. Tell the user
what the contract does offer (the maximum, or variants that do take a colour), and write
only after they choose. Don't apply a reduced version and explain it afterwards. If the user
already said "as high as possible" or similar, the closest legal value is what they asked
for, so go ahead.

## Step 3: build the command

```
<pid> <cap> <verb> [value] [--flag=value ...] --agent
```

- **The verb is always required**, even when the capability has only one.
- There is at most **one positional value**. Everything else is a named flag.
- `on` / `off` are **verbs** wherever `help` lists them, never values of `set`.
- Copy values and ids exactly as the contract shows them, because they reach the device as
  strings.
- **Write colours as six hex digits, `#rrggbb`**, even where `help` says `#rgb`. If the
  user gives a short form such as `#0f0`, expand it to `#00ff00` and tell them you did.
- An omitted optional flag means "leave that setting unchanged".
- **Run one command at a time.** The CLI is a singleton, so never run commands in parallel.

## Step 4: read the reply

Ignore the `launching` lines. Branch on the status word in the header line, not on the
wording of the message below it.

| `status` | exit | Meaning | What to do |
| --- | --- | --- | --- |
| `applied` | 0 | A write took effect | Report it in past tense |
| `reply` | 0 | A read answered and nothing changed | Read the message as data |
| `command_error` | 1 | The command is built wrong (unknown capability or verb, bad device token, stray token), or a confirmation is needed | Fix the shape from the message; see "Protected writes" for `CONFIRM_REQUIRED` / `TOKEN_ERROR` |
| `value_error` | 2 | The value or flag isn't legal for this device and verb. Nothing was sent | Pick from the values the message lists. **Never retry the same value** |
| `failed` | 3 | The middleware or device refused | See below |
| `rejected` | 4 | The user declined a confirmation | Report that nothing was applied |
| `timeout` | 5 | The device never answered, so the state is unknown | Say the outcome is unknown, then `get` to find out |

**Error messages name their own fix.** They usually list the legal alternatives
("allowed: ...", "Supported: ...", "Available: ..."). Use that list rather than guessing.
If the list is cut short, run the command the message names to get all of it.

**`failed` has two kinds.** Some input can only be checked by the middleware: key ids,
colours, pairs and similar free-form flag values. When a `failed` message says "invalid",
"required" or "expected", or carries an upper-case code (`INVALID_...`, `..._CONFLICT`,
`NO_FREE_...`), the input was wrong. Fix it and retry once. Any other `failed` (busy,
offline, unknown) means stop and report it, except `ACTION_NOT_FOUND`: see
`references/troubleshooting.md`.

**Relay warnings.** Pass any `warning:` text in a reply to the user verbatim. Warnings are advisory, so don't retry because of one.

## Protected writes: ask first, then run the token handshake

Some writes change how the hardware responds to the user's own hands. Today these are
`remap`, `snaptap` and `actuation`. The CLI gates them, and `help` doesn't show the gate.
Treat any other write that returns `CONFIRM_REQUIRED` the same way.

In agent mode, the confirmation takes a one-shot token that only the CLI issues. A bare
`--confirm` is refused with `TOKEN_ERROR`.

1. **Read the current state first** with `<pid> <cap> get --agent`, so you can tell the user
   what will change. Check `<cap> help` for a `reset` (or similar) verb so you know the undo
   path. If `get` shows a value whose variant isn't offered by `<cap> set help`, the CLI
   can't recreate it, so warn the user before you overwrite it.
2. **Ask the user and quote the literal command.** Don't summarise it, because ids are where
   these writes go wrong:

   > To do that I would run:
   >
   > `<pid> <cap> <verb> <value> --flag=... --agent`
   >
   > It replaces `<current state>`. Go ahead?

3. **When the user says yes, run two commands:**

   ```
   <pid> <cap> <verb> ... --agent
     → command_error: ...
       code: CONFIRM_REQUIRED
       reason: ...
       token: <t>
   <pid> <cap> <verb> ... --confirm --token=<t> --agent
     → applied: ...
   ```

   The first reply is expected. Don't report it as an error. Copy the `token:` value
   exactly, and resend the **identical** command with `--confirm --token=<t>` before
   `--agent`. A token works once.
4. **`TOKEN_ERROR`** carries a fresh `token:`. Check that the command is identical, then
   resend it once with that token, without asking again. If that fails too, stop and report
   it.

Don't fetch a token before the user says yes. A token stands for their yes. If the first
command of step 3 returns anything other than `CONFIRM_REQUIRED`, the command itself is
wrong. Fix it, and ask again if the change is now different.

Some ids are checked only after the confirmation. If the confirmed command returns a
`failed` input error, nothing was applied. Its message usually lists the legal ids. Tell the
user, offer one from that list, and ask again with the new literal command.

An undo is also a protected write, and it often returns the setting to its factory default
rather than to what it was before. Say which one it is when you offer it.

## Changes the user will notice

These need no gate, but tell the user in the same message as the write:

- **Anything the user hears or sees at once**, such as volume, sidetone or lighting. Avoid
  large jumps, and ask before raising audio levels by much. Set audio levels with
  `set <level>` rather than `on`, because `on` restores an earlier level that you may not
  know.
- **"Dim" is not "off".** Read the current level, pick a specific lower one, and say what
  you did ("it was at 70%, so I set it to 40%").
- **Anything that changes how input behaves**, such as Gaming Mode or anything else that
  affects keys, buttons or shortcuts. Say what will behave differently. Use the contract's
  description and warning text when it has some.

## What to keep within a session

**Keep the previous value of everything you change.** Before any write, protected or not,
note what `get` (or `config get`) showed for it. Then you can say what changed, and undo it
when the user asks ("put it back", "undo everything") with the same capability's own verbs.
Check the verbs in `<cap> help` before you write: if the setting can't be returned to its
current state from the CLI (for example, it is off now and the capability has no `off` verb), tell the
user before you change it.

Reuse what you fetched: `list devices` once, and each `<pid> <cap> help` once. Fetch again
when:

- a device is plugged in, unplugged or switched;
- an error lists capabilities or values that differ from what you hold;
- an error can't be explained from the contract you hold;
- Synapse was updated or restarted.

Never cache contracts in a file across sessions. They change with the device and the engine.

## When behaviour contradicts the contract

Fetch the contract again (`list devices --agent`, then `<pid> <cap> help --agent`) and retry once with
the fresh values. If the device still behaves differently from what its contract says (a
declared value is refused, a `get` doesn't match an `applied` write, or a reply is missing
data), that is a bug in Synapse, not something to work around. Tell the user plainly, and
offer the bug report described in `references/troubleshooting.md`.

If instead the CLI rejects something this skill told you to do, the skill may be out of
date. See "Checking for a newer version of this skill" in `references/troubleshooting.md`.

## Reporting back

Lead with the outcome in the user's words, then give the detail:

> Set your <device name>'s brightness to 80%. (`<pid> brightness set 80 --agent` → applied)

Translate structured reads into plain language rather than pasting the raw reply, and
include any warning text verbatim.

## Reference files

- `references/troubleshooting.md`: the CLI isn't found, Synapse won't start, `timeout`, no
  devices listed, Windows shell gotchas, finding the Synapse version, checking for a newer
  version of this skill, and how to write a bug report. Read it when Step 0 fails, when
  behaviour contradicts the contract, or when the CLI rejects what this skill describes.

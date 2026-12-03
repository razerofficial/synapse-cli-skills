# Troubleshooting

Read this when Step 0 fails, a command times out, no device shows up, a device behaves
differently from its contract, or the CLI rejects something this skill told you to do.

## Contents

- [synapse-cli.exe not found](#synapse-cliexe-not-found)
- [Synapse will not start or stays on launching](#synapse-will-not-start-or-stays-on-launching)
- [timeout](#timeout)
- [No devices, or the device is unsupported](#no-devices-or-the-device-is-unsupported)
- [A setting is rejected with ACTION_NOT_FOUND](#a-setting-is-rejected-with-action_not_found)
- [Shell gotchas on Windows](#shell-gotchas-on-windows)
- [Finding the Synapse version](#finding-the-synapse-version)
- [Checking for a newer version of this skill](#checking-for-a-newer-version-of-this-skill)
- [Reporting a bug](#reporting-a-bug)

## synapse-cli.exe not found

Look in this order:

1. `$env:SYNAPSE_CLI` / `$SYNAPSE_CLI`
2. `C:\Program Files\Razer\RazerAppEngine\synapse-cli.exe`
3. `synapse-cli.exe` on `PATH`

```powershell
Get-ChildItem 'C:\Program Files\Razer\RazerAppEngine\synapse-cli.exe' -ErrorAction SilentlyContinue
```

If none of them exists, the CLI isn't installed. It ships with Razer Synapse 4. If the
`RazerAppEngine` directory exists but has no `synapse-cli.exe`, the installed Synapse is too
old, and the user needs to update it. Tell the user what is missing. Don't download or
install anything yourself.

## Synapse will not start or stays on launching

While it waits for Synapse, the CLI prints `launching` progress lines.

A cold start normally takes 60-90 seconds. If `launching` lines keep coming well past that,
or the command exits without a non-`launching` line:

1. **Check that the process came up.**
   ```powershell
   Get-Process RazerAppEngine -ErrorAction SilentlyContinue | Select-Object Id, StartTime
   ```
   Several `RazerAppEngine` processes are normal. None after a launch attempt means Synapse
   failed to start.
2. **Check for `ELECTRON_RUN_AS_NODE`.** Step 0 removes it for the cold start; if you
   skipped that, or it is set again, check now. Some Electron-based hosts leak it into child
   shells. If it is set, RazerAppEngine starts as plain Node instead of Synapse and exits right
   away, so no process stays up. This is not an installation problem. Unset it and retry. An
   empty value is not enough; the variable has to be removed.
   ```bash
   echo "${ELECTRON_RUN_AS_NODE-unset}"
   env -u ELECTRON_RUN_AS_NODE "C:\Program Files\Razer\RazerAppEngine\synapse-cli.exe" ...
   ```
   ```powershell
   $env:ELECTRON_RUN_AS_NODE                                   # empty means unset
   Remove-Item Env:ELECTRON_RUN_AS_NODE -ErrorAction SilentlyContinue
   ```
   Unset it before every CLI call, not just the first.
3. **Try once more.** A cold start can lose a race with another Synapse startup, such as at
   login. One retry is reasonable. Don't loop.
4. **Hand it back to the user.** Suggest opening the Synapse app manually. If it doesn't
   open there either, the problem is likely the Synapse installation, which the CLI can't
   fix. Don't kill processes, restart services or try to repair the install.

`<pid> alive get --agent` returns `ok` when the device's handler in Synapse actually runs.
Any other result means Synapse is running but not answering for that device.

## timeout

The device never answered, so **the state is unknown**: the write may or may not have
landed.

- Don't report success or failure. Say the outcome is unknown.
- Run `get` on the same capability and report the result as the current state.
- Don't resend the write blindly. If `get` shows the old value and the user still wants the
  change, ask before you send it again.

Common causes are a wireless device that is asleep or out of range, a device that is
reconnecting, or a device that is still applying the previous command.

## No devices, or the device is unsupported

```
reply: list devices --agent
supported: []
unsupported: []
```

Synapse is answering, but no device has registered a CLI contract. Either no Razer device
is connected, or the connected devices don't have CLI support in this Synapse version yet.
Support is added device by device.

- Ask the user what is plugged in, and whether it shows up in the Synapse app.
- A device listed in `unsupported` is visible to Synapse but can't be controlled from the
  CLI. Say so, and point the user to the Synapse app for that device.
- If a device was just connected, wait a moment and run `list devices` again.

## A setting is rejected with ACTION_NOT_FOUND

`get` works and `help` lists the `set`, but the write fails with `rejected: ACTION_NOT_FOUND`.
The setting probably depends on another one that is off (for example `brightness`), and
Synapse has greyed it out. Check `config get`, ask the user before turning the other setting
on, then retry once. If nothing is off or it fails again, report it as a bug.

## Shell gotchas on Windows

- **Use the absolute path, quoted.** `C:\Program Files\...` contains a space. You don't need
  to `cd` anywhere first.
- **Double-quote a `<pid>:{containerId}` token** (`"<pid>:{...}"`). Unquoted, PowerShell
  treats the braces as a script block and passes `-encodedCommand ...` instead; the CLI then
  reports `expected a containerId after ':'`.
- **git bash rewrites `/FLAG` arguments.** `tasklist /FI ...` gets mangled by MSYS path
  conversion. Use `tasklist | grep -i RazerAppEngine`, or `Get-Process` in PowerShell.
- **Output is plain text by default.** With `--json` it is one JSON object per line, not a
  JSON array; parse the last line.
- **Quote a value that contains a space** (`--name="a b"`).
- **Exit codes mirror `status`:** 0 reply/applied, 1 command_error, 2 value_error, 3 failed,
  4 rejected, 5 timeout. The status word in the reply is still the signal to trust.

## Finding the Synapse version

You need this for a bug report, or to explain a surprise. It can be read without launching
anything:

```powershell
Get-ChildItem 'C:\Program Files\Razer\RazerAppEngine\app-*' -Directory | Select-Object Name
# → app-<engine version>
(Get-Item 'C:\Program Files\Razer\RazerAppEngine\synapse-cli.exe').VersionInfo.FileVersion
```

The engine version (from the `app-*` folder) is the one that matters. Synapse updates it in
the background, while `synapse-cli.exe` rarely changes. Any Synapse 4 version is fine,
because the CLI describes itself. Follow the live `help` replies over anything in this
skill.

## Checking for a newer version of this skill

Don't check routinely. The CLI describes itself, so fetching the contract again answers most
surprises. Check at most once per session, and only when:

- the CLI rejects something this skill told you to do, such as a sentence form, a flag or
  the token handshake (the documented `--agent` fallback in Step 0 doesn't count);
- a reply uses a `status` or a field this skill doesn't describe;
- you can't tell whether a problem comes from the device or from this skill's guidance, and
  you are about to offer a bug report;
- the user asks whether the skill is up to date.

A device that contradicts its own freshly read contract is a Synapse bug, and a newer skill
won't fix it. Go straight to [Reporting a bug](#reporting-a-bug).

**How to check.**

1. Read `metadata.version` from the frontmatter of the installed `SKILL.md`.
2. Fetch the published copy and read the same field:
   `https://raw.githubusercontent.com/razerofficial/synapse-cli-skills/main/skills/razer-device-config/SKILL.md`
3. The published copy is newer if its `version` is higher. Compare the three numbers
   (`major.minor.patch`) one at a time, as numbers.

**What to do with the result.**

- **Newer.** Tell the user the installed and the published versions, and where to get the
  update: `https://github.com/razerofficial/synapse-cli-skills/tree/main/skills/razer-device-config/`.
  Also fetch `CHANGELOG.md` from the same directory as the published `SKILL.md` and
  summarize, in a sentence or two, the entries newer than the installed version. If it
  can't be fetched, skip this. Don't replace the installed skill yourself; updating it is
  the user's call. Carry on with the installed skill, and follow the live `help` replies
  where the two disagree.
- **Same or older.** Say the skill is current, and carry on with the rest of this page.
- **Can't fetch.** The network may be offline or blocked, or the file may have moved. Don't
  retry. Give the user the installed version and this link to check themselves:
  `https://github.com/razerofficial/synapse-cli-skills/blob/main/skills/razer-device-config/SKILL.md`

The check never blocks the user's request. Report the result in one or two sentences, then
get back to the task.

## Reporting a bug

Report a bug when a freshly read contract and the device disagree, for example:

- a value the contract declares is refused;
- a write returns `applied`, but `get` shows something else;
- a reply contradicts the contract's description or warning text;
- the CLI accepts something the Synapse app doesn't allow.

Don't work around it silently, and don't keep retrying. Tell the user what happened, and
offer them a report they can send to Razer by opening an issue at
`https://github.com/razerofficial/synapse-cli-skills/issues`. Issues are public, so tell
them to leave out anything personal before they post it:

```
Device:          <meta.deviceName> (pid <devicePid>)
Synapse engine:  <app-* version>   synapse-cli: <file version>
Command:         <the exact command line>
Reply:           <the exact reply, from the header line on>
Contract:        <the relevant part of `<pid> <cap> help --agent`>
Expected:        <what the contract says should happen>
Observed:        <what happened; include the follow-up `get` if there is one>
```

Then continue with what still works: keep the user's other requests going, and point them
to the Synapse app for the setting that's affected.

# Changelog

Versions follow `metadata.version` in `SKILL.md`. Newest first. Each entry says what changed
for the user, in one line.

## 1.1.3

- Added: the bug report now says where to send it (GitHub Issues) and that issues are public.
- Changed: the skill is now licensed under Apache-2.0.

## 1.1.2

- Fixed: the cold start now removes `ELECTRON_RUN_AS_NODE` up front (Step 0), so agents in
  Electron-based hosts such as DeepSeek Harness and WorkBuddy no longer hang on `launching`
  before reaching the troubleshooting guide.

## 1.1.1

- Fixed: Synapse failing to start when the host sets `ELECTRON_RUN_AS_NODE`. The
  troubleshooting guide now covers it instead of blaming the installation.

## 1.1.0

- Changed: renamed the skill from `razer-synapse-control` to `razer-device-config`.

## 1.0.2

- Added: explains `ACTION_NOT_FOUND` on settings that depend on another setting.

## 1.0.1

- Changed: updated for the CLI's text output.

## 1.0.0

- Changed: the skill now has its own semantic version instead of following the Synapse build.

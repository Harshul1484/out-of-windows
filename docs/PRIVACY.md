# Privacy policy

Effective 17 December 2026. This policy covers `oow` (out-of-windows) however it is installed:
the GitHub release, the install script, winget, Scoop or Chocolatey.

## Summary

- `oow` runs only on your computer. It has no telemetry, analytics, crash reporting,
  advertising, accounts or background service.
- It never sends information about your computer, your files or your apps anywhere.
- It uses the network only when you ask it to: `oow update`, and the install script.

## What oow reads

To show you what it can clean, uninstall or fix, `oow` reads local information:

- file and folder names, sizes and dates in the locations it scans;
- installed apps: names, versions, publishers, install locations and uninstall commands
  (Windows registry, AppX packages, Scoop, Chocolatey);
- programs Windows recorded as having run, to recognise what an uninstalled app left behind;
- running processes and system metrics (CPU, memory, disk, network rates and, when
  `nvidia-smi` is installed, the GPU);
- startup entries, scheduled tasks and the `PATH` variable;
- the Windows version, free space, pending restarts, the Windows Update service state and
  network adapter settings.

This is processed in memory and shown to you. It is not sent anywhere.

## What oow stores

Everything stays in your user profile:

| What | Where | Contains |
|---|---|---|
| Settings | `%APPDATA%\oow\config.json` | your whitelist, purge folders and colour preference |
| History | `%LOCALAPPDATA%\oow\history.jsonl` | one record per run that changed something: time, command, counts and sizes; for uninstalls, the app's name, version, publisher, install location and program files; for setting changes, the previous value, so the change can be undone |
| Logs | `%LOCALAPPDATA%\oow\logs\oow.log` | diagnostics: what was acted on, and errors |
| Backups | `%LOCALAPPDATA%\oow\backups\` | a `.reg` copy of your user `PATH`, written before `oow repair` changes it |

`OOW_CONFIG_DIR` and `OOW_DATA_DIR` move the settings and the other files elsewhere.

## How long it is kept

- Logs are rotated at 5 MB, keeping one previous file.
- History and backups are kept until you delete them.
- Settings are kept until you change or delete them.

## Your controls

- `oow history` shows the history.
- Setting the environment variable `OOW_NO_OPLOG=1` turns the history off.
- You can delete any of these files or folders at any time.
- `oow remove` uninstalls `oow` and moves its settings, history, logs and backups to the
  Recycle Bin (`--keep-data` keeps them). If you installed `oow` with winget, Scoop or
  Chocolatey, uninstall it with that package manager; its files above stay until you delete
  them.

## Network access

`oow` never checks for updates by itself. It connects only when you run:

- `oow update`: asks the GitHub API (`api.github.com`) for the latest release and downloads it
  from GitHub. GitHub receives the request, including your IP address and a user agent naming
  `oow` and its version. If `GITHUB_TOKEN` or `GH_TOKEN` is set, that token is sent to
  `api.github.com` only. [GitHub's privacy statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement)
  applies to those requests.
- the install script (`scripts/install.ps1`), which downloads the release from GitHub in the
  same way.

When you uninstall an app, `oow` runs that app's own uninstaller, or Scoop or Chocolatey when
they manage the app. Those programs, and the package managers you install `oow` with, follow their own
privacy policies.

## Changes and questions

Changes to this policy are made in this file, and its history on GitHub shows each one. Ask
questions in a [GitHub issue](https://github.com/Harshul1484/out-of-windows/issues). Report
security problems privately as described in [SECURITY.md](../SECURITY.md).

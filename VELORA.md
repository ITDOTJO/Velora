# Velora Agent (Velora by IT.JO)

This repository is a modified version of the Tactical RMM Agent v2.12.0
(https://github.com/amidaware/rmmagent), published as required by section 3 of the
Tactical RMM License 1.0 (see LICENSE.md, unchanged).

    Copyright (c) 2023 AmidaWare Inc.
    Licensed under the Tactical RMM License Version 1.0 (the "License").
    You may only use the Licensed Software in accordance with the License.
    A copy of the License is available at: https://license.tacticalrmm.com

Modifications (c) 2026 IT.JO, used by IT.JO to manage its own and its customers' computers.

## Changes (Windows)

- Program `C:\Program Files\Velora Agent\velora-agent.exe`, service `VeloraAgent`
  ("Velora by IT.JO Agent"), data folder `C:\ProgramData\Velora Agent`,
  registry key `HKLM\SOFTWARE\Velora`.
- Message box titles and version output say "Velora by IT.JO".
- Agent self-update through the upstream installer package is disabled; IT.JO delivers updates.
- Uninstall runs the IT.JO uninstaller (`C:\Program Files\IT.JO\itjo-uninstall.exe -silent`).
- The public IP lookup no longer uses icanhazip.tacticalrmm.io.
- PowerShell scripts are called as `-Command "& '<file>'"` (VELORA-PSQUOTE, 2026-11-29): the data folder name has a space,
  and the upstream call passed the bare path, so every Script Manager PowerShell script failed.
- File details and icon of the Windows program (versioninfo.json, build/itjo.ico).

## Changes (Linux and macOS, 2026-11-30)

- Linux: program `/usr/local/bin/velora-agent`, service `velora-agent.service` ("Velora Agent by IT.JO"),
  settings `/etc/velora-agent`, data folder `/opt/velora-agent`, remote access in `/opt/velora-remote`,
  log `/var/log/velora-agent.log`.
- macOS: program `/opt/velora-agent/velora-agent`, LaunchDaemon `jo.it.velora-agent`
  (`/Library/LaunchDaemons/jo.it.velora-agent.plist`), settings `/etc/velora-agent`.
- Agents installed under the old names keep working: the settings file `/etc/tacticalagent` and the
  remote-access program in `/opt/tacticalmesh` are still read when the new ones are missing, and the
  self-restart falls back to the old service name.

## Build (Linux and macOS)

    for t in linux/amd64 linux/386 linux/arm linux/arm64 darwin/amd64 darwin/arm64; do
      CGO_ENABLED=0 GOOS=${t%/*} GOARCH=${t#*/} GOARM=7 go build -trimpath -ldflags "-s -w" -o velora-agent-v2.12.0-${t%/*}-${t#*/} .
    done

## Build (Windows)

    goversioninfo -64 -o resource_windows_amd64.syso versioninfo.json
    goversioninfo -o resource_windows_386.syso versioninfo.json
    GOOS=windows GOARCH=amd64 CGO_ENABLED=0 go build -trimpath -ldflags "-s -w" -o velora-agent-amd64.exe .
    GOOS=windows GOARCH=386   CGO_ENABLED=0 go build -trimpath -ldflags "-s -w" -o velora-agent-386.exe .

## Versions

- 2.12.1 (2026-12-01): first Velora version number. Includes the Linux and macOS Velora names, the PowerShell
  path fix for the "Velora Agent" data folder, and the Windows program details as "Velora by IT.JO Agent".
- 2.12.0: upstream Tactical RMM Agent 2.12.0 with the Windows Velora Agent changes (2026-11-19).

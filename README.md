# HackerRank — Gas Town Project

This repository is managed as a **rig** inside a [Gas Town](https://github.com/gastownhall/gastown) workspace and uses the **GitHub Copilot CLI** as its default agent runtime.

## Environment

- OS: Windows 11
- Shell: PowerShell 7
- Gas Town `gt` binary: `~/go/bin/gt.exe` (built from source)
- Town workspace: `~/gt`
- Default agent runtime: `copilot` (GitHub Copilot CLI)

## Prerequisites installed

| Tool | Purpose | Install command |
| --- | --- | --- |
| Go 1.25+ | Build `gt` from source | (already installed) |
| Git 2.25+ | Worktree-backed hooks | (already installed) |
| Dolt 1.82.4+ | Beads / Wasteland storage | `winget install --id DoltHub.Dolt` |
| beads (`bd`) 0.55.4+ | Issue tracker backing gastown | (already installed) |
| sqlite3 | Convoy database queries | `winget install --id SQLite.SQLite` |
| GitHub CLI (`gh`) | Auth + repo ops | (already installed) |
| GitHub Copilot CLI (`copilot`) | Default agent runtime | (already installed) |
| Claude Code CLI (`claude`) | Alternate runtime | (already installed) |

## Installing Gas Town (`gt`) from source

The npm install (`npm install -g @gastown/gt`) failed silently on Windows because its
postinstall binary download did not extract. Building from source worked:

```powershell
git clone --depth 1 https://github.com/gastownhall/gastown.git $env:TEMP\gastown-src
Push-Location $env:TEMP\gastown-src
go build -o gt.exe ./cmd/gt
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\go\bin" | Out-Null
Move-Item -Force gt.exe "$env:USERPROFILE\go\bin\gt.exe"
Pop-Location

# Ensure ~/go/bin is on PATH (one-time)
$userPath = [System.Environment]::GetEnvironmentVariable("Path","User")
if ($userPath -notlike "*\go\bin*") {
    [System.Environment]::SetEnvironmentVariable("Path", "$userPath;$env:USERPROFILE\go\bin", "User")
}

gt --version   # gt version 1.1.0
```

> If you previously tried the npm install, remove the stale shims first:
> `Remove-Item C:\ProgramData\global-npm\gt, C:\ProgramData\global-npm\gt.cmd, C:\ProgramData\global-npm\gt.ps1`

## Initializing the Town workspace (one-time, ever)

```powershell
gt install $env:USERPROFILE\gt --git
cd $env:USERPROFILE\gt
gt config default-agent copilot     # use GitHub Copilot CLI as the default runtime
gt config agent list                # confirm 'copilot' is listed and Default: copilot
```

## Bootstrapping this repository

Gas Town refuses to add an empty repository as a rig (it requires at least one commit).
That's why this README is the first commit:

```powershell
cd C:\repo\Personal\HakerRank
git init -b main
git remote add origin https://github.com/migarciaduran/HackerRank.git
git add README.md
git commit -m "chore: initial commit (gastown rig bootstrap)"
git push -u origin main
```

## Adding this repo as a rig and creating a crew workspace

```powershell
cd $env:USERPROFILE\gt
gt rig add hackerrank https://github.com/migarciaduran/HackerRank.git
gt crew add migarciaduran --rig hackerrank
cd hackerrank\crew\migarciaduran
```

## Starting work

```powershell
gt mayor attach     # opens the Mayor session; tell it what to build
```

The Mayor will spawn polecat (worker) agents using `copilot --yolo` since that is the
configured default runtime.

## Useful day-to-day commands

```powershell
gt rig list                         # show all rigs in this town
gt agents                           # show running agents
gt convoy list                      # show work convoys
gt sling <bead-id> hackerrank       # assign a bead to an agent
gt dolt stop                        # stop the Dolt server when shutting down
```

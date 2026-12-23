# PowerShell Practice

My notes and scripts for learning PowerShell 7 from the basics, using Docker on a Mac.

## Contents

- [Lab overview](#lab-overview)
- [First-time setup](#first-time-setup)
- [Daily use](#daily-use)
- [Save work to GitHub](#save-work-to-github)
- [Troubleshooting](#troubleshooting)
- [Reset the lab](#reset-the-lab)
- [Syllabus and progress](#syllabus-and-progress)
- [Topic notes](#topic-notes)

## Lab overview

| Item | Value |
|---|---|
| Computer | MacBook Pro (Intel) with Docker Desktop |
| Image | `mcr.microsoft.com/dotnet/sdk:10.0` |
| Container name | `pwsh-lab` |
| PowerShell version | 7.6.11 |
| Container OS | Ubuntu 24.04.5 LTS |
| Folder on the Mac | `~/Documents/Work/powershell-practice` |
| Same folder in the container | `/work` |

```text
Mac                                        Container: pwsh-lab
~/Documents/Work/powershell-practice  <->  /work
edit scripts here (VS Code)                run scripts here (pwsh)
```

**Why a Linux container?** Containers share the kernel of their host. Docker Desktop on a Mac provides a Linux kernel, so Windows containers cannot run on it. PowerShell 7 works on Linux, but Windows-only features (`Get-Service`, Event Log, Registry, Active Directory) need a real Windows machine.

## First-time setup

Do this once per computer. Run every command in the **macOS terminal** unless a step says otherwise.

**Before you start:** Docker Desktop is running, and your SSH key is added to GitHub.

### 1. Clone this repository

```bash
mkdir -p ~/Documents/Work
cd ~/Documents/Work
git clone git@github.com:ManishAhire/powershell-practice.git
cd powershell-practice
```

### 2. Download the image

```bash
docker pull mcr.microsoft.com/dotnet/sdk:10.0
```

Expected: a `Status:` line saying the image was downloaded or is up to date.

### 3. Create the container and start PowerShell

```bash
docker run -it --name pwsh-lab -v "$HOME/Documents/Work/powershell-practice:/work" -w /work mcr.microsoft.com/dotnet/sdk:10.0 pwsh
```

| Part | Meaning |
|---|---|
| `docker run` | Create a new container and start it |
| `-it` | Interactive: you can type into it |
| `--name pwsh-lab` | Name used to start it again later |
| `-v mac-folder:/work` | Share the Mac folder with the container |
| `-w /work` | Start in the `/work` folder |
| `pwsh` | The program to run: PowerShell 7 |

Expected:

```text
PowerShell 7.6.11
PS /work>
```

### 4. Check the setup

Run these **inside PowerShell**:

```powershell
$PSVersionTable    # PSVersion should be 7.x, OS should be Ubuntu
Get-ChildItem      # should list README.md
```

If `README.md` is listed, the shared folder is working.

## Daily use

| Task | Where | Command |
|---|---|---|
| Start PowerShell | macOS | `docker start -ai pwsh-lab` |
| Run a script | PowerShell | `./script-name.ps1` |
| Leave (also stops the container) | PowerShell | `exit` |
| Open a second session while it is running | macOS | `docker exec -it pwsh-lab pwsh` |
| Check the container's status | macOS | `docker ps -a --filter name=pwsh-lab` |

Use `docker run` only for the first setup. After that, use `docker start`.

Edit scripts on the Mac. Saved changes appear in `/work` immediately.

## Save work to GitHub

Run in the **macOS terminal**, not in the container:

```bash
cd ~/Documents/Work/powershell-practice
git status
git add .
git commit -m "Add topic 02 notes"
git push
```

Check the `git status` list before `git add .`, and never commit passwords, tokens or keys.

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| `Cannot connect to the Docker daemon` | Docker Desktop is not running | Open it, wait, and try again |
| `container name "/pwsh-lab" is already in use` | The container already exists | `docker start -ai pwsh-lab` |
| `No such container: pwsh-lab` | It was never created, or was removed | Do setup step 3 |
| `/work` is empty | The folder path in `-v` was wrong | Reset the lab, then check the path in step 3 |
| The time is 5 h 30 min behind India | The container uses UTC | Normal, nothing to fix |

## Reset the lab

If the container is broken, exit PowerShell and run this in the **macOS terminal**:

```bash
docker stop pwsh-lab
docker rm pwsh-lab
```

Then repeat setup step 3. Files in this repository are safe because they are stored on the Mac. Anything installed or saved elsewhere inside the container is lost.

## Syllabus and progress

| # | Topic | Status |
|---|---|---|
| 1 | What PowerShell is, and where it is used | Done |
| 2 | Cmdlets and the help system | Done |
| 3 | Objects and the pipeline | Next |
| 4 | Filtering, sorting, selecting | |
| 5 | Variables, types, strings | |
| 6 | Arrays and hashtables | |
| 7 | Conditions and loops | |
| 8 | Files, CSV, JSON | |
| 9 | Scripts and functions with parameters | |
| 10 | Error handling | |
| 11 | Modules and REST APIs | |
| 12 | Remoting, Windows admin, and the Ansible link | |
| 13 | Mini project: server health report | |

## Topic notes

### 1. What PowerShell is

- PowerShell is both a **shell** (run commands) and a **scripting language** (`.ps1` files).
- Bash commands pass **text** to each other. PowerShell commands pass **objects**, which have named properties.
- Windows PowerShell 5.1 (`powershell`) runs only on Windows. PowerShell 7 (`pwsh`) runs on Windows, Linux and macOS.

| Command | Output on 23 December 2026 |
|---|---|
| `Get-Date` | `Wednesday, 23 December 2026 09:08:28` |
| `(Get-Date).Year` | `2026` |
| `(Get-Date).Month` | `12` |
| `(Get-Date).DayOfWeek` | `Wednesday` |

The brackets run `Get-Date` first. Then `.Year` reads one property from the object it returns.

**Tip:** type `(Get-Date).` and press Tab to see suggested properties and methods.

### 2. Cmdlets and the help system

- A **cmdlet** is a small built-in command named **Verb-Noun**, such as `Get-Process`.
- A **parameter** is an input to a cmdlet. It starts with `-`, such as `-Path`.
- To find a command: guess the noun, list its commands, pick the verb, then read the help.

| I want to... | Command |
|---|---|
| Find commands for a noun | `Get-Command -Noun Item` |
| Download the full help (once per container) | `Update-Help -UICulture en-US` |
| Read the help | `Get-Help New-Item` |
| See examples only | `Get-Help New-Item -Examples` |
| See the properties of a result | `Get-Date \| Get-Member -MemberType Property` |
| Create a folder | `New-Item -Path topic-02 -ItemType Directory` |
| Create a file | `New-Item -Path topic-02/notes.txt -ItemType File` |
| Preview a delete | `Remove-Item -Path topic-02/notes.txt -WhatIf` |
| Delete for real | `Remove-Item -Path topic-02/notes.txt` |
| List a folder | `Get-ChildItem -Path topic-02` |

**Warning:** `Remove-Item` deletes immediately and has no Trash. Run it with `-WhatIf` first.

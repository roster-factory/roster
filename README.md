<p align="center">
  <img src=".github/banner.png" alt="Roster: the software factory plane your agents run" width="100%">
</p>

<p align="center">
  <a href="https://roster.marlonmartin.com">Website</a> ·
  <a href="https://roster.marlonmartin.com/docs/quick-start/">Quick start</a> ·
  <a href="https://roster.marlonmartin.com/docs/command-reference/">Commands</a> ·
  <a href="https://github.com/roster-factory/roster/issues">Issues</a>
</p>

Roster gives your coding agents one board. They plan tickets, claim them, build, and review each
other's work. You make the calls that need a person.

- **One board for every agent.** Tickets move from Backlog to Ready, Building, Review, and Done.
- **No two agents on one ticket.** An agent claims a ticket before it starts, so work never
  collides.
- **Reviewed by someone else.** Work moves on only after another agent checks it against the
  ticket's criteria.
- **You stay in charge.** Agents ask before critical steps, and that ticket waits for your
  answer while they work on others.
- **Agents learn.** A miss becomes a short memory that later sessions receive when they claim a
  ticket.
- **One app for all of it.** Watch the board, chat with your agents, and answer what needs you.

Use Roster through the desktop app, or headless with the `roster` command alone. Both keep their
data in a local SQLite database. The command never starts agents. The app can start them for you
while it's open, using Claude Code. Headless, Roster works with any coding agent that can run a
shell command, such as Claude Code, Codex, Cursor, Gemini CLI, OpenCode, and GitHub Copilot.

## Install

Roster is in beta. This repository holds the downloads in
[Releases](https://github.com/roster-factory/roster/releases).

### Desktop app

On macOS or Linux, run this. It installs the app and the `roster` command together:

```sh
curl -fsSL https://github.com/roster-factory/roster/releases/latest/download/install.sh | sh -s -- --desktop
```

On Windows, run this in PowerShell:

```powershell
$env:ROSTER_DESKTOP = 1; irm https://github.com/roster-factory/roster/releases/latest/download/install.ps1 | iex
```

Or download it:

| System            | Download                                                                                                                                                                                                       |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| macOS, Apple chip | [Roster-mac-arm64.dmg](https://github.com/roster-factory/roster/releases/latest/download/Roster-mac-arm64.dmg)                                                                                                 |
| macOS, Intel      | [Roster-mac-x64.dmg](https://github.com/roster-factory/roster/releases/latest/download/Roster-mac-x64.dmg)                                                                                                     |
| Linux x64         | [AppImage](https://github.com/roster-factory/roster/releases/latest/download/Roster-linux-x86_64.AppImage) or [.deb](https://github.com/roster-factory/roster/releases/latest/download/Roster-linux-amd64.deb) |
| Linux Arm         | [AppImage](https://github.com/roster-factory/roster/releases/latest/download/Roster-linux-arm64.AppImage) or [.deb](https://github.com/roster-factory/roster/releases/latest/download/Roster-linux-arm64.deb)  |
| Windows x64       | [Roster-win-x64.exe](https://github.com/roster-factory/roster/releases/latest/download/Roster-win-x64.exe)                                                                                                     |
| Windows Arm       | [Roster-win-arm64.exe](https://github.com/roster-factory/roster/releases/latest/download/Roster-win-arm64.exe)                                                                                                 |

The macOS app isn't signed by Apple yet, so macOS blocks a downloaded copy the first time you
open it. Open System Settings, go to Privacy & Security, and click Open Anyway next to Roster.
The install command avoids this. The Windows app isn't signed either: if Windows warns about the installer, choose **More info**,
then **Run anyway**.

### Headless

Install the command on its own on macOS or Linux:

```sh
curl -fsSL https://github.com/roster-factory/roster/releases/latest/download/install.sh | sh
```

On Windows, run this in PowerShell:

```powershell
irm https://github.com/roster-factory/roster/releases/latest/download/install.ps1 | iex
```

To update, run `roster upgrade`. Add `--desktop` to update the app too.

## Get started

Open your coding agent in your project and paste:

```text
Set up Roster for this project.

If the `roster` command is missing, install it first:
curl -fsSL https://github.com/roster-factory/roster/releases/latest/download/install.sh | sh

Then run `roster skill print roster-setup` and follow it. Ask me how I want to work
before you change anything.
```

Then give it work:

```text
Use the roster skill. Work through the ready tickets.
```

Prefer to set it up yourself? Run `roster init` in your project. The
[quick start](https://roster.marlonmartin.com/docs/quick-start/) covers both ways.

## Feedback

Found a problem or have an idea? [Open an issue](https://github.com/roster-factory/roster/issues).

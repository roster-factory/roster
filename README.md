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
- **Agents learn.** A miss becomes a short lesson that later sessions receive when they claim a
  ticket.
- **Watch it live.** The Roster desktop app shows a read-only board that updates as your agents work.

Roster is one command that keeps its data in a local SQLite database. It never starts agents.
It works with any coding agent that can run a shell command, such as Claude Code, Codex,
Cursor, Gemini CLI, OpenCode, and GitHub Copilot.

## Install

Roster is in beta. This repository holds the downloads in
[Releases](https://github.com/roster-factory/roster/releases). Install it on macOS or Linux, or
inside WSL on Windows:

```sh
curl -fsSL https://github.com/roster-factory/roster/releases/latest/download/install.sh | sh
```

To update, run the same command again.

### Desktop app

The desktop app shows the board as your agents work. Install it with the `roster` command:

```sh
curl -fsSL https://github.com/roster-factory/roster/releases/latest/download/install.sh | sh -s -- --desktop
```

Or download it:

| System            | Download                                                                                                                                                                                                       |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| macOS, Apple chip | [Roster-mac-arm64.dmg](https://github.com/roster-factory/roster/releases/latest/download/Roster-mac-arm64.dmg)                                                                                                 |
| macOS, Intel      | [Roster-mac-x64.dmg](https://github.com/roster-factory/roster/releases/latest/download/Roster-mac-x64.dmg)                                                                                                     |
| Linux x64         | [AppImage](https://github.com/roster-factory/roster/releases/latest/download/Roster-linux-x86_64.AppImage) or [.deb](https://github.com/roster-factory/roster/releases/latest/download/Roster-linux-amd64.deb) |
| Linux Arm         | [AppImage](https://github.com/roster-factory/roster/releases/latest/download/Roster-linux-arm64.AppImage) or [.deb](https://github.com/roster-factory/roster/releases/latest/download/Roster-linux-arm64.deb)  |

The macOS app isn't signed by Apple yet, so macOS blocks a downloaded copy the first time you
open it. Open System Settings, go to Privacy & Security, and click Open Anyway next to Roster.
The install command avoids this.

## Get started

Open your coding agent in your project and paste:

```text
Set up Roster in this project.

1. If the `roster` command is missing, install it with: curl -fsSL https://github.com/roster-factory/roster/releases/latest/download/install.sh | sh
2. Run `roster adapt --dry-run`, compare the proposal with this repository, and show me the agents and checks. If I agree, run `roster adapt`. It also adds the skill and a note about Roster to AGENTS.md and CLAUDE.md.
3. Tell me which agents I can start and what to say to each one.
```

Then give it work:

```text
Use the roster skill. Work through the ready tickets.
```

Prefer to set it up yourself? Run `roster init` in your project. The
[quick start](https://roster.marlonmartin.com/docs/quick-start/) covers both ways.

## Feedback

Found a problem or have an idea? [Open an issue](https://github.com/roster-factory/roster/issues).

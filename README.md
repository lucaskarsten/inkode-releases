# Inkode

**A desktop control panel for AI coding agents, from any provider.**

Inkode runs each agent's own CLI in a real terminal and shows you, as it works, which files it is touching and what the diff looks like. Claude Code, OpenAI Codex, Gemini CLI, Grok CLI, OpenCode and Aider all run side by side, each in its own isolated copy of your repository if you want one.

Inkode is a panel, not a code editor. You keep your editor and your CLIs; Inkode keeps track of what the agents are doing.

[**Download the latest release →**](https://github.com/lucaskarsten/inkode-releases/releases/latest)

> This repository only hosts the installers and the auto-update feed. The source code is private.

---

## Features

- **Any CLI, one panel.** Start a conversation with any installed agent CLI, or with a plain terminal. Each conversation is a real terminal (xterm.js on a native pty), so the agent's own interface, shortcuts and login work as they always do.
- **Isolated copies.** Optionally give each conversation its own `git worktree` on its own branch, so two agents in the same repository never overwrite each other. Your working folder stays untouched.
- **See what the agent is doing.** A live list of the files being written right now (files your `.gitignore` excludes are hidden), the changed files and the diff of each one, refreshed as the agent works.
- **Know when an agent needs you.** Desktop notifications and a status badge when an agent stops to wait for your answer, finishes, or exits with an error.
- **Hand off between agents.** Pass a conversation to another agent in the same folder and branch, with a summary of what was done so far.
- **MCP overview.** See the MCP servers configured across your CLIs in one place, and whether they respond.
- **Pick up where you left off.** Conversations open at exit come back on the next launch, in the same worktree.
- **Built for all-day use.** Grid or tab layout, maximize a conversation, command palette, keyboard navigation, and shortcuts that never take keys away from the agent in the terminal.
- **Safe cleanup.** Only worktrees with no pending work can be removed: uncommitted changes, commits that exist nowhere else and open conversations keep a worktree in place. Removal asks first and saves a backup ref for any commit that would otherwise become unreachable.

## Requirements

- **Windows 10 or 11, x64.** macOS and Linux builds are planned but not published yet.
- **[Git](https://git-scm.com/download/win)** on your `PATH`.
- **At least one agent CLI** installed and signed in on its own (for example `claude`, `codex`, `gemini`, `opencode`, `aider`). Inkode lists which ones it finds and how to install the rest.

## Installation

1. Download `Inkode-Setup-<version>.exe` from the [latest release](https://github.com/lucaskarsten/inkode-releases/releases/latest).
2. Run it. Inkode installs for your user only (in `%LOCALAPPDATA%\Programs\inkode`), so you don't need administrator rights.
3. The installer is not code-signed yet, so Windows SmartScreen may warn you the first time. Click **More info → Run anyway**.

> The interface is currently in Portuguese (Brazil).

## Updates

Inkode checks this repository for a newer version when it starts and every few hours after that. New versions download in the background and install when you close the app (or right away with **Fechar e instalar**, "close and install"). An update never closes running agents without asking first.

## Privacy and data

- **No accounts, no tokens.** Each CLI handles its own sign-in and credentials. Inkode never reads or stores them.
- **Secrets stay out of the interface.** Values from `.env` files and MCP `env` blocks stay in the main process; the interface only sees names.
- **Local only.** Settings and worktrees live in `%USERPROFILE%\.inkode`. Besides your agents' own traffic, Inkode only goes online to check this repository for updates, to `git fetch` your repository's main branch when an isolated copy is created, and to check the remote MCP servers you configured in your CLIs.
- **Your work is never deleted.** Closing a conversation keeps its worktree. Removing worktrees is always an explicit action that asks for confirmation.

## Uninstall

Use **Settings → Apps → Installed apps → Inkode → Uninstall**. Your repositories are not touched. To remove settings and worktrees as well, delete `%USERPROFILE%\.inkode` after reviewing the worktrees inside it.

## Release notes

See [Releases](https://github.com/lucaskarsten/inkode-releases/releases) for every version.

## License

Copyright © 2026 Lucas Karsten. All rights reserved. Inkode is proprietary software: the installers are provided for use, and no license is granted to copy, modify or redistribute them. Third-party components keep their own licenses.

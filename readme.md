# Linux Scenario Simulator

A self-contained HTML/CSS/JS training tool for sysadmins. No backend, no dependencies, no build step — just open the file in a browser.

## Usage

1. Open `linux-simulator.html` in any modern browser
2. Select a distro (RHEL or Ubuntu)
3. Select a scenario
4. Read the intro, type commands in the terminal, hit Enter
5. Use the 💡 Hint button if you're stuck
6. Use ↺ Restart to reset the current scenario

## Features

- **RHEL / Ubuntu toggle** — switches commands, output, log paths, and service names across all scenarios. Progress is tracked independently per distro per scenario.
- **Per-stage hints** — each stage has a distro-appropriate hint that only shows when requested.
- **Flexible command matching** — each stage accepts multiple equivalent valid commands.
- **Neutral command passthrough** — common commands like `ls`, `pwd`, `whoami`, `clear`, `uptime` work anywhere without advancing the stage.
- **Realistic terminal feel** — prompt shows user@host, switches host on SSH, output flows naturally.
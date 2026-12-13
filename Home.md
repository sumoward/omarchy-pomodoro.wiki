Welcome to the omarchy-pomodoro wiki!
# Pomodoro for Omarchy — Wiki

Welcome to the documentation Wiki for **Pomodoro for Omarchy** (`sumoward.pomodoro`), a focus and break countdown for the Omarchy top bar that works on both **Omarchy Quattro** (native Quickshell bar widget) and **Omarchy 3.x** (Waybar custom module).

Part of Brian Ward's open learning lab at **[sumoward.github.io](https://sumoward.github.io)** — small, dependency-light Linux desktop utilities backed by standard systemd user timers so countdowns survive bar restarts.

## Quick Navigation

- **[Setup and Build](Setup-and-Build)** — Dependencies, full `./install.sh` vs. Quattro plugin-only install, `make check` linting/tests, and CI workflow
- **[Architecture](Architecture)** — `omarchy-pomodoro` Bash CLI, systemd transient user timers, `Pomodoro.qml`, Waybar/Quattro integration, and Mermaid diagram
- **[Usage and FAQ](Usage-and-FAQ)** — Mouse/keyboard controls, cycle durations, `~/.config/omarchy-pomodoro/config`, custom Waybar JSON, and uninstall steps

- **[AI & Agent Lessons Learned](AI-Lessons-Learned)** — ShellCheck + systemd user timers, dual Waybar/Quickshell support, and automated install/rollback testing

## What Was Explored Here

- Designing a single timer core (`omarchy-pomodoro` Bash CLI + `flock` locking + transient `systemd-run --user` timers) that powers both Waybar JSON polling and a native Qt6/QML Quickshell widget (`Pomodoro.qml`)
- Keeping timers resilient across bar hides/restarts and reconciling elapsed phases on status reads
- Automating Waybar/Hyprland/Quattro installation and clean rollback in `install.sh`, `uninstall.sh`, and `integration.py`
- Enforcing ShellCheck, JSON validation, QML parsing (`qmlformat`), and Bash unit/integration tests via `Makefile` and GitHub Actions
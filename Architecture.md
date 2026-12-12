# Architecture

Pomodoro for Omarchy keeps all timer state and phase transitions inside a single Bash script backed by transient `systemd` user timers, allowing the bar UI (Quickshell QML or Waybar) to stay stateless and restart-safe.

## System Flow

```mermaid
flowchart TD
    UI["Pomodoro.qml (Quickshell) or Waybar custom/pomodoro"] -->|toggle / reset / skip / status --json| CLI["omarchy-pomodoro (Bash CLI + flock)"]
    CLI <-->|Reads ~/.config/omarchy-pomodoro/config & state| CFG["Config & Locked State"]
    CLI -->|Schedules / cancels transient user timer| SYSD["systemd-run --user / systemctl --user"]
    SYSD -->|Phase elapsed| NOTIF["notify-send / omarchy-notification-send + optional canberra-gtk-play"]
    INST["install.sh / uninstall.sh + integration.py"] -->|Configures Hyprland binds, Waybar JSON, or Quattro plugin| DESK["Desktop Session"]
```

## Repository Files

| Path | Responsibility |
| --- | --- |
| `omarchy-pomodoro` | Core Bash CLI (`toggle`, `reset`, `skip`, `status`, `status --json`), `flock` state locking, `systemd-run --user` phase timer, and desktop notification/sound trigger |
| `Pomodoro.qml` | Native Omarchy Quattro Quickshell bar widget (`right` section default) |
| `manifest.json` | Omarchy plugin manifest (`sumoward.pomodoro`, `v1.0.0`, `bar-widget`, category `Time`) |
| `install.sh`, `uninstall.sh`, `integration.py` | Desktop detection, `~/.local/bin` symlink setup, Hyprland keybinding registration, and safe Waybar/Quattro config patching & removal |
| `Makefile` | Targets for `install`, `uninstall`, `lint`, `test`, and `check` |
| `tests/core.sh`, `tests/integration.sh` | Bash unit tests for timer state/reconciliation and installer integration tests |
| `.github/workflows/check.yml` | GitHub Actions workflow running ShellCheck, `jq`, `qmlformat`, and test suites |
# AI & Agent Lessons Learned (Pomodoro for Omarchy)

This page records what we learned about working with AI and autonomous coding agents while building **Pomodoro for Omarchy** (`sumoward/omarchy-pomodoro`).

## How AI & Agents Interacted with Bash, systemd & Dual Bars

- **ShellCheck + unit tests turn Bash into an agent-safe language:** Bash scripts are notoriously prone to quoting, race-condition, and word-splitting bugs. Pairing `flock` locking and transient `systemd-run --user` timers with `make check` (ShellCheck, JSON validation, `qmlformat`, and Bash unit/integration tests) gave agents a tight safety net.
- **One timer core for two desktop eras:** Driving both Omarchy 3.x Waybar JSON polling and Omarchy Quattro's native `Pomodoro.qml` from the same `omarchy-pomodoro` CLI avoided duplicating countdown logic across two UIs.
- **Reconciling elapsed state beats trusting continuous daemons:** Computing remaining phase time from persisted timestamps on every status read makes timers survive bar hides, restarts, and suspend/resume cleanly.

## Verification Boundaries

- **Headless CI vs. live `systemd --user` + Waybar/Quickshell:** Linting, JSON schemas, and isolated Bash tests run cleanly in GitHub Actions, while transient `systemd-run --user` notifications and Waybar/Quattro bar styling need a live desktop check.
- **Install/uninstall symmetry:** Automating config edits in `install.sh`, `uninstall.sh`, and `integration.py` required testing rollback paths carefully so uninstall leaves Hyprland and Waybar configs clean.

## Practical Takeaways

- **Always wire `shellcheck` and `make check` into Bash repos:** Never rely on manual review alone for shell scripts authored or edited by AI agents.
- **Model timers with absolute timestamps, not tick counters:** Timestamp reconciliation eliminates drift and survives process restarts automatically.
- **Test uninstall as thoroughly as install:** Desktop utilities that touch user config files should always verify clean rollback.

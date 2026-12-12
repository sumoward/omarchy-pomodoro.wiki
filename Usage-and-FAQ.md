# Usage and FAQ

## Controls

| Action | Mouse | Hyprland Shortcut |
| --- | --- | --- |
| Start, pause, or resume | Left click | `Super + Ctrl + Shift + P` |
| Reset the cycle | Right click | `Super + Ctrl + Shift + Alt + P` |
| Skip the current phase | Middle click | — |

Default cycle: **25 min** focus → **5 min** short break → **15 min** long break after every **4** completed focus sessions. The next phase waits for you to start it, and skipped focus sessions do not count toward the long break.

From a terminal:
```sh
omarchy-pomodoro status
omarchy-pomodoro --help
```

## Configuration

Create `~/.config/omarchy-pomodoro/config` (or under `$XDG_CONFIG_HOME`) with only the keys you want to override (whole numbers `1–1440`):

```ini
work_minutes=25
short_minutes=5
long_minutes=15
sessions_per_long_break=4
sound=off
```

Changes take effect on the next timer you start. Set `sound=on` to play an alert with `canberra-gtk-play` if installed.

## Custom Waybar Setup

If you prefer managing Waybar manually, install CLI-only (`./install.sh cli`) and add `"custom/pomodoro"` to your Waybar bar config:

```json
"custom/pomodoro": {
  "exec": "~/.local/bin/omarchy-pomodoro status --json",
  "return-type": "json",
  "interval": 1,
  "on-click": "~/.local/bin/omarchy-pomodoro toggle",
  "on-click-right": "~/.local/bin/omarchy-pomodoro reset",
  "on-click-middle": "~/.local/bin/omarchy-pomodoro skip"
}
```

## Updating & Uninstalling

- **Full uninstall:** Run `./uninstall.sh` from the repo checkout (removes widget, CLI symlink, and marked config entries, cancels any active timer, and preserves your config file).
- **Quattro plugin-only uninstall:** Right-click the widget to reset/cancel any running timer, then run `omarchy plugin remove sumoward.pomodoro`.

## FAQ

**Does the timer break if Waybar or Quickshell restarts?**  
No. Countdowns run via transient `systemd` user timers (`systemd-run --user`), and if a user timer is ever lost, the next `status` read reconciles any elapsed phase.
# Setup and Build

## Dependencies

- **Desktop:** Omarchy Quattro (native plugin manager) or Omarchy 3.x (Waybar)
- **Timer core:** Bash, a running systemd user session (`systemd-run`, `systemctl`), `flock`, and `notify-send` (or Quattro's `omarchy-notification-send`)
- **Full install / uninstall:** `git` and `python3` (used by `integration.py` to update desktop configuration cleanly; widget-only marketplace install does not require Python)
- **Optional sound:** `canberra-gtk-play`

## Installation

### Option 1: Full Install (CLI + Widget + Hyprland Shortcuts)

```sh
git clone https://github.com/sumoward/omarchy-pomodoro.git
cd omarchy-pomodoro
./install.sh
```

No `sudo` required. `./install.sh` detects your desktop (or pass `./install.sh waybar`, `./install.sh native`, or `./install.sh cli`), symlinks `omarchy-pomodoro` into `~/.local/bin`, and configures Hyprland shortcuts and either Waybar or the native Quattro plugin. Keep the checkout directory for updates and `./uninstall.sh`.

### Option 2: Quattro Widget-Only Install

```sh
omarchy plugin add https://github.com/sumoward/omarchy-pomodoro.git --enable
```

## Linting & Tests

```sh
make check
```

`Makefile` runs:
1. `make lint`:
   - `shellcheck omarchy-pomodoro install.sh uninstall.sh tests/*.sh`
   - `python3 -m json.tool manifest.json >/dev/null`
   - `qmlformat Pomodoro.qml >/dev/null` (if Qt 6 `qmlformat` is installed; `QMLFORMAT=/usr/lib/qt6/bin/qmlformat`)
2. `make test`:
   - `bash tests/core.sh`
   - `bash tests/integration.sh`

To also test against real upstream Omarchy config templates, set `OMARCHY_REFERENCE` to an Omarchy git checkout with `origin/master` and `origin/dev` fetched.

## Continuous Integration

`.github/workflows/check.yml` (**Check**) runs on every push and pull request on `ubuntu-latest`:
- Installs `shellcheck`, `jq`, and `qt6-declarative-dev-tools`
- Runs `make check QMLFORMAT=/usr/lib/qt6/bin/qmlformat`
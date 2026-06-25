# idle-power-manager

**Automatic CPU power profile switcher for GNOME, based on idle detection.**

> **Note:** Most of the code in this repository is AI-generated (with [Claude Code](https://claude.ai/code)) and human-reviewed.

Monitors user activity via GNOME Mutter DBus (Wayland-native, no sudo needed).
Switches to a powersave [tuned](https://tuned-project.org/) profile after a
configurable idle timeout. The profile that was active right before going idle
is remembered and restored as soon as activity is detected — so whatever mode
you were using (e.g. `balanced`) comes back on wake. Set `PERFORMANCE_PROFILE`
to force a fixed profile instead.

## Usage

```
idle-power-manager.sh [-h|--help]
IDLE_THRESHOLD_MINS=20 idle-power-manager.sh
```

## Configuration

All settings are controlled via environment variables:

| Variable             | Default                                        | Description                                     |
|----------------------|------------------------------------------------|-------------------------------------------------|
| `IDLE_THRESHOLD_MINS`| `15`                                           | Minutes of inactivity before switching profiles |
| `PERFORMANCE_PROFILE`| remembered profile from before idle            | Force a fixed profile on wake instead of restoring |
| `IDLE_PROFILE`       | `powersave`                                    | Profile to apply when idle                      |
| `CHECK_INTERVAL`     | `30`                                           | Seconds between idle checks                     |
| `WAKE_THRESHOLD_SECS`| `3`                                            | Idle must drop below this to count as "woke up" |
| `LOG_FILE`           | `~/.local/share/idle-power-manager.log`        | Log file path                                   |
| `MAX_LOG_LINES`      | `10000`                                         | Maximum number of lines to keep in the log file |

## Dependencies

| Dependency | Notes |
|------------|-------|
| `gdbus` | DBus CLI tool from the `glib2` package — usually pre-installed on GNOME |
| `tuned` | Must be installed and the system service running |
| `tuned-adm` | CLI for tuned, part of the `tuned` package |
| polkit / `wheel` group | Profile switching calls tuned via system DBus; polkit grants access to `wheel` group members without sudo |
| GNOME session (Wayland) | Idle time is read from `org.gnome.Mutter.IdleMonitor` |

Install and enable tuned if not present:

```sh
sudo dnf install tuned        # Fedora/RHEL
sudo systemctl enable --now tuned
```

Verify your user is in the `wheel` group:

```sh
groups $USER   # should include 'wheel'
```

## Install as a systemd user service

The service starts automatically after login when the GNOME graphical session is ready.

**1. Copy the script** to `~/bin/` (or adjust `ExecStart` to your preferred path):

```sh
cp idle-power-manager.sh ~/bin/
chmod +x ~/bin/idle-power-manager.sh
```

**2. Create the service file** at `~/.config/systemd/user/idle-power-manager.service`:

```ini
[Unit]
Description=Idle Power Manager - switch to powersave on inactivity
After=graphical-session.target
Wants=graphical-session.target

[Service]
Type=simple
ExecStart=%h/bin/idle-power-manager.sh
Restart=on-failure
RestartSec=10s
Environment="IDLE_THRESHOLD_MINS=15"
Environment="IDLE_PROFILE=powersave"
Environment="CHECK_INTERVAL=30"
Environment="WAKE_THRESHOLD_SECS=3"

[Install]
WantedBy=graphical-session.target
```

**3. Enable and start:**

```sh
systemctl --user daemon-reload
systemctl --user enable --now idle-power-manager.service
```

**4. Check status / logs:**

```sh
systemctl --user status idle-power-manager.service
journalctl --user -u idle-power-manager.service -f
```

## Overriding settings without editing the service file

```sh
systemctl --user edit idle-power-manager.service
```

Add an override section, for example:

```ini
[Service]
Environment="IDLE_THRESHOLD_MINS=20"
```

Then reload: `systemctl --user daemon-reload && systemctl --user restart idle-power-manager.service`

## License

[MIT](LICENSE) © Martin Lutonsky

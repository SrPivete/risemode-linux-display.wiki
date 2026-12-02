# Usage

The installed binary is `~/.local/bin/rise-mode-lcd-x86_64` in user mode and `/usr/bin/rise-mode-lcd-x86_64` in system mode.

## Quick test

Stop the daemon first: it writes to the panel every second and would overwrite a manual value.

```bash
systemctl --user stop rise-mode-lcd
~/.local/bin/rise-mode-lcd-x86_64 --temp 42 --once
systemctl --user start rise-mode-lcd
```

## Flags

| Flag | Description |
|------|-------------|
| `--once` | Sends one report and exits |
| `--probe` | Lists hwmon sensors and hidraw interfaces |
| `--temp N` | Fixed temperature 0-99 (test/VM) |
| `--threshold N` | Blinks when the CPU reaches N C or more |
| `--heartbeat` | Blinks as a watchdog |
| `--interval MS` | Update interval (default 1000 ms; below 1000 can fight the panel's ~1 Hz latch) |
| `--device NAME` | Forces a hidraw (for example `hidraw1`) |
| `--report MODE` | `auto` (default), `11` (descriptor), `24`, or `both` (`24`, then descriptor if it fails) |
| `-V, --version` | Prints the version |
| `-h, --help` | Help |

## Examples

```bash
# Sensor and hidraw diagnosis
~/.local/bin/rise-mode-lcd-x86_64 --probe

# Protocol diagnosis with the daemon stopped
~/.local/bin/rise-mode-lcd-x86_64 --temp 42 --once --report 11
~/.local/bin/rise-mode-lcd-x86_64 --temp 42 --once --report 24
~/.local/bin/rise-mode-lcd-x86_64 --temp 42 --once --report both

# Thermal alert and watchdog
~/.local/bin/rise-mode-lcd-x86_64 --threshold 80 --heartbeat

# Custom interval and forced device
~/.local/bin/rise-mode-lcd-x86_64 --interval 2000
~/.local/bin/rise-mode-lcd-x86_64 --device hidraw3
```

## Service

```bash
systemctl --user status rise-mode-lcd
systemctl --user restart rise-mode-lcd
journalctl --user -u rise-mode-lcd -f
```

In system mode, drop `--user`.

## Error display

The panel alternates `88` and `11` with a rhythm per error:

| Code | Meaning | Rhythm |
|------|---------|--------|
| E1 | No CPU temperature sensor | Toggles every 1 s |
| E2 | Display/USB not found | Toggles every 2 s |
| E3 | Invalid temperature | Toggles every 3 s |

The exact code also appears in `--probe` and in the journal.

## Timing

The default is **1000 ms**, matching the official Windows driver. The panel latches at about 1 Hz; sub-second intervals fight the panel refresh and produce an illegible mix. The official software allows 250 ms to 10 s, but values below 1 s are outside the panel's comfortable range.

## VM note

USB passthrough lets a VM drive the display with `--temp`, but VMs usually do not expose `coretemp`/`k10temp`. `--probe` shows only `AC` in that case. Use bare metal for real temperature.

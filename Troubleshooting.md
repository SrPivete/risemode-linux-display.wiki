# Troubleshooting

## Collect diagnostics first

```bash
# Sensors and hidraw interfaces
~/.local/bin/rise-mode-lcd-x86_64 --probe

# Full installer diagnosis (binary, udev, service, sensors, test write)
./install.sh doctor

# Service logs
journalctl --user -u rise-mode-lcd -f
```

In system mode, use `/usr/bin/rise-mode-lcd-x86_64` and drop `--user` from `journalctl`.

## Common problems

| Symptom | Cause | Fix |
|---------|-------|-----|
| `device not found` | Display not passed through, or the Windows app still owns it | Close the Rise Mode app on Windows before VM passthrough. Check `lsusb` and `ls /dev/hidraw*` |
| `Permission denied` | udev rule not applied to the current session | Re-run the installer, then log out and back in. For a one-off test, use `sudo ... --once` |
| `no CPU temperature sensor found` | `coretemp`/`k10temp` not loaded | `sudo modprobe coretemp` (Intel) or `sudo modprobe k10temp` (AMD) |
| Display blinks `88`/`11` slowly | No CPU sensor (common in VMs) | The daemon is showing E1 on purpose. Use `--temp 42 --once` to test the panel; use bare metal for real temperature |
| Display does not change | Wrong hidraw node or report size | Run `--probe`. If there are two nodes, force one with `--device`. With the daemon stopped, test `--report 11`, `--report 24` and `--report both` |
| `--probe` shows `out=11` | Normal for this unit | It is the HID descriptor size and the default send mode. `auto` falls back to 24 if the kernel refuses |
| OpenRGB conflict | Both programs write to the same HID device | Close OpenRGB or configure it to ignore `AA88:8666` |
| Old service still uses `--tray` | Unit from an older version | Run `./install.sh install` again; the installer rewrites the unit |

## Error codes on the panel

| Code | Meaning | Rhythm |
|------|---------|--------|
| E1 | No CPU temperature sensor | Toggles every 1 s |
| E2 | Display/USB not found | Toggles every 2 s |
| E3 | Invalid temperature | Toggles every 3 s |

The exact code also appears in `--probe` and in the journal.

## VM vs bare metal

USB passthrough allows a VM to drive the display with `--temp`, but VMs usually do not expose `coretemp`/`k10temp`. `--probe` shows only `AC` in that case. Real CPU temperature requires bare metal.

## Reset

```bash
./install.sh uninstall
./install.sh install
```

Add `--system` to operate on the system-wide installation.

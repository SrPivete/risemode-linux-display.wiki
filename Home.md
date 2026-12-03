# Rise Mode Linux Display

Linux daemon for the **Rise Mode Aura Ice** (and compatible Husky) 7-segment USB display. It reads the real CPU temperature and updates the panel at the same **1 Hz** cadence as the official Windows driver.

> **Stable:** **1.0.0 is the first stable release**, validated on real hardware (Husky Glacier 240 / Xeon E5-2697A v4 bare metal). Earlier 0.x releases remain available as pre-releases.

- Device: USB HID `0xAA88:0x8666`
- Static C11 binary, no GTK, no tray, no runtime dependencies
- systemd user or system service
- Real CPU temperature from `coretemp` (Intel) or `k10temp`/`zenpower` (AMD)
- Thermal alert (`--threshold`) and watchdog (`--heartbeat`)
- Reverse-engineered protocol documented in the repository

## Install

```bash
curl -sSL https://raw.githubusercontent.com/SrPivete/risemode-linux-display/main/install.sh | sudo bash -s --
```

For servers and bare metal, use system mode:

```bash
curl -sSL https://raw.githubusercontent.com/SrPivete/risemode-linux-display/main/install.sh | sudo bash -s -- --system
```

## Compatibility

### CPUs

| CPU family | Sensor source | Status |
|---|---|---|
| Intel (`coretemp`) | Average of `Core N` channels | Validated on bare metal (Xeon E5-2697A v4, stress vs `sensors`/`btop`) |
| AMD (`k10temp`, `zenpower`) | `Tdie` → `Tccd` → `Tctl` | Supported by code, awaiting community reports |
| Other / VMs | Thermal zones (`x86_pkg_temp`) | Fallback path |

System: **x86_64 Linux** (static musl binary). ARM/aarch64 builds are not provided yet.

### Coolers

Developed and tested on real hardware with the **Husky Glacier 240 mm ARGB (HWT600PT)**. Rise Mode and Husky share the same display hardware (USB HID `0xAA88:0x8666`), so the daemon **works with any Rise Mode or Husky air cooler or water cooler that has the numeric CPU temperature display** — e.g. the Rise Mode Aura Ice family ([official support page](https://risemode.com/suporte)).

> Only the Husky Glacier 240 mm is validated end-to-end; other models are expected to work — please report your results in the issues.

## Documentation

- [Installation](Installation)
- [Usage](Usage)
- [Architecture](Architecture)
- [Official behavior](Official-Behavior)
- [Troubleshooting](Troubleshooting)

Source, releases and issues: <https://github.com/SrPivete/risemode-linux-display>

Portuguese README: <https://github.com/SrPivete/risemode-linux-display/blob/main/README.pt-BR.md>

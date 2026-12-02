# Official behavior

Static reverse engineering of the official Windows software, recorded so the Linux implementation can be compared against facts instead of guesses.

Full document with the evidence map: <https://github.com/SrPivete/risemode-linux-display/blob/main/docs/OFFICIAL-BEHAVIOR.md>

## Artifacts

| File | Role |
|------|------|
| `Rise Mode Temp CPU Driver R2.2.exe` | WinForms UI, sensor polling, pipe server |
| `SendTemp.exe` | Pipe client, HID writer |
| `CPU Server.exe` | Windows service that starts `SendTemp.exe` |
| `Rise Mode Aura Ice ARGB - Software para Windows -8.0.exe` | Inno Setup package with byte-identical copies of the three files above |

The "Aura Ice ARGB 8.0" installer is not a second protocol or a newer driver: its payload matches the installed R2.2 files hash for hash.

## Architecture

```
Rise Mode Temp CPU Driver R2.2.exe  (WinForms UI)
  |-- LibreHardwareMonitor fork: CPU/GPU/RAM/board sensors
  |-- System.Windows.Forms.Timer, Interval = 1000 ms
  |-- builds an 11-byte packet
  `-- NamedPipeServerStream("tifPipe", InOut, 1, Message)
                    |
                    v
              SendTemp.exe  (pipe client)
                |-- Read(buffer[24], 0, 24)
                `-- HID write to every device VID 0xAA88 / PID 0x8666
                    ^
CPU Server.exe  (service "Service1") starts SendTemp.exe at boot
```

## Timing

- The UI timer interval is **1000 ms**.
- The Update Interval menu offers 250 ms, 500 ms, 1 s, 2 s, 5 s and 10 s. The default is 1 s, persisted as `updateIntervalMenuItem` in `LibreHardwareMonitor.config`.
- Every tick builds and writes the packet, with **no change detection**.
- `SendTemp.exe` retries the pipe every **500 ms** only while disconnected.

So the official refresh rate is **1 Hz**, with an extra 500 ms reconnect poll when the device is missing.

## Packet layout

| Index | Value |
|-------|-------|
| 0 | `0` (report ID / padding) |
| 1 | CPU temperature, integer C (0-99) |
| 2 | GPU temperature |
| 3 | CPU usage % |
| 4 | Memory usage % |
| 5 | Board temperature |
| 6 | GPU usage % |
| 7-10 | `0` |

`SendTemp.exe` reads into a 24-byte buffer and passes the whole buffer to HID. With the 11-byte UI packet, bytes 11-23 remain zero. The device accepts the 11-byte report this project uses; the 24-byte variant is available for diagnostics through `--report 24` or `--report both`.

## What this means for this project

- `INTERVAL_MS 1000` matches the official default. The official menu can go down to 250 ms, but that exceeds the panel latch and is the regime this project avoids.
- No dedupe is needed; the official driver writes every second.
- The official software has no boot animation or transition effects. The threshold blink, heartbeat and error rhythms are additions, paced to the panel's 1 Hz latch.
- The display write path is one-way: UI -> pipe -> `SendTemp.exe` -> HID.

## Limitations

This is static IL inspection: no runtime instrumentation and no Windows HID stack observation. The exact behavior of the 24-byte buffer on Windows was not measured; the 11-byte report was validated on real hardware under Linux.

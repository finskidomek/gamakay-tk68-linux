# GamaKay TK68 Linux CLI Controller (`0461:4002` / `0461:4003`)

Unofficial, open-source native Linux CLI controller for the **GamaKay TK68** mechanical keyboard (RongYuan controller `0461:4002` / `0461:4003`), built as a zero-dependency CLI controller.

No Wine, no Windows VM, no Electron bloat, and no third-party Python packages — communicates directly with the keyboard's EEPROM via the Linux kernel `hidraw` `HIDIOCSFEATURE` / `HIDIOCGFEATURE` `ioctl` interface.

## Features

- **Full Static RGB Control**: Set any custom `#RRGGBB` or `R,G,B` color saved directly to onboard EEPROM.
- **16 Built-in Lighting Effects**: `off`, `static`, `breath`, `neon`, `wave`, `ripple`, `raindrop`, `snake`, `press`, `converge`, `sine`, `kaleidoscope`, `linewave`, `laser`, `circle`, `dazzling`.
- **Rainbow (`DAZZLE`) & Solid Color (`NORMAL`) Modes**: Supports both multi-color rainbow animations and single-color effects.
- **Brightness & Speed Control**: Adjust brightness (`0..4`) and animation speed (`0..4`).
- **Live EEPROM Status Readout**: Read the currently active LED mode, color, brightness, and speed directly from keyboard memory (`0x87`).
- **Hardware Reset**: Instantly recover frozen keys or stuck lighting states (`0x02`) without unplugging the USB cable.
- **Bonus Live Hardware Telemetry (`ledkey`)**: For hardware enthusiasts and monitoring fans — a standalone console app that dynamically syncs keyboard lighting in real time with any CPU/GPU temperature sensor (`sensors`) or CPU load (%).

## Installation

1. **Install udev rule** (allows running without `sudo`):
   ```bash
   sudo cp 99-gamakay-tk68.rules /etc/udev/rules.d/
   sudo udevadm control --reload-rules && sudo udevadm trigger
   ```

2. **Install the CLI tool**:
   ```bash
   chmod +x gamakay ledkey
   sudo cp gamakay ledkey /usr/local/bin/
   ```

## Usage

```bash
# Set a solid RGB color (saved to onboard memory)
gamakay color "#00ffff"
gamakay color "255,0,128" -b 4

# Enable lighting effects (rainbow by default, or add -c for a specific color)
gamakay mode breath
gamakay mode breath -c "#00ffff" -s 2 -b 4
gamakay mode wave -s 3 -b 4
gamakay mode off

# Switch onboard EEPROM profile (0..3)
gamakay profile 1

# Read current profile and LED configuration from keyboard EEPROM
gamakay status

# Perform a hardware reset (fixes frozen keys/LED controller)
gamakay reset
```

## Reverse-Engineered Protocol Details (`0461:4002`)

- **Interface**: USB `input0` (`Usage Page 0x0001`, `Usage 0x0006`, 64-byte Feature Report + `0x00` Report ID = 65 bytes).
- **Commands**:
  - `0x02`: Hardware reset (`getBufSe` checksum at byte 8: `0xFF - (sum(buf[1:8]) & 0xFF)`).
  - `0x07`: Set LED parameters (`getBufEi` checksum at byte 9: `0xFF - (sum(buf[1:9]) & 0xFF)`).
  - `0x87`: Get LED parameters from EEPROM.
- **Color Mode Flags**: `0x06` = `DAZZLE` (rainbow), `0x07` = `NORMAL` (solid RGB; pure white `#ffffff` is safely clamped to `#fafefa` matching official firmware behavior).

## Live Hardware Temperature & Load RGB (`ledkey`)

Want your keyboard to automatically glow **cyan** when cool, **yellow** when warming up, **red** under load, and **purple** at peak temperatures — all natively on Linux without any background bloat?

**`ledkey`** is a simple, plug-and-play console tool included in this repository. Even if you have never configured hardware monitoring on Linux before, you can link your keyboard lighting to **any CPU/GPU temperature sensor** or **CPU usage (%)** in seconds!

### 1. Find Your Sensor Name
Run this command to see all sensors on your PC with their current temperatures:
```bash
ledkey --list-sensors
```
Look for names like `Tctl` or `Package id 0` (CPU), `junction` or `edge` (GPU), or simply use `load` for CPU usage percentage.

### 2. Run `ledkey`
```bash
# React to GPU temperature (runs live in your terminal, press Ctrl+C to stop)
ledkey static auto junction

# React to AMD Ryzen CPU temperature
ledkey static auto Tctl

# Breathing effect that changes color with CPU load (0–100%)
ledkey breath auto load

# One-shot solid color or rainbow animation
ledkey static "#00ffff"
ledkey breath rainbow

# Want to keep using your terminal? Add & at the end to run in the background:
ledkey static auto junction >/dev/null 2>&1 &
```

### Safe for Your Keyboard
`ledkey` only updates the keyboard when a temperature/load threshold is crossed (with built-in hysteresis), protecting your keyboard's onboard EEPROM memory from unnecessary writes.

## Disclaimer
This is an independent, unofficial open-source project and is not affiliated with, endorsed by, or supported by GamaKay.

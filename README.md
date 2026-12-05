# GamaKay TK68 Linux CLI Controller (`0461:4002` / `0461:4003`)

Complete native Linux port of the official **GamaKay TK68** driver (RongYuan controller `0461:4002` / `0461:4003`), built as a zero-dependency CLI controller (RongYuan controller `0461:4002` / `0461:4003`).

No Wine, no Windows VM, no Electron bloat, and no third-party Python packages — communicates directly with the keyboard's EEPROM via the Linux kernel `hidraw` `HIDIOCSFEATURE` / `HIDIOCGFEATURE` `ioctl` interface.

## Features

- **Full Static RGB Control**: Set any custom `#RRGGBB` or `R,G,B` color saved directly to onboard EEPROM.
- **16 Built-in Lighting Effects**: `off`, `static`, `breath`, `neon`, `wave`, `ripple`, `raindrop`, `snake`, `press`, `converge`, `sine`, `kaleidoscope`, `linewave`, `laser`, `circle`, `dazzling`.
- **Rainbow (`DAZZLE`) & Solid Color (`NORMAL`) Modes**: Supports both multi-color rainbow animations and single-color effects.
- **Brightness & Speed Control**: Adjust brightness (`0..4`) and animation speed (`0..4`).
- **Live EEPROM Status Readout**: Read the currently active LED mode, color, brightness, and speed directly from keyboard memory (`0x87`).
- **Hardware Reset**: Instantly recover frozen keys or stuck lighting states (`0x02`) without unplugging the USB cable.

## Installation

1. **Install udev rule** (allows running without `sudo`):
   ```bash
   sudo cp 99-gamakay-tk68.rules /etc/udev/rules.d/
   sudo udevadm control --reload-rules && sudo udevadm trigger
   ```

2. **Install the CLI tool**:
   ```bash
   chmod +x gamakay
   sudo cp gamakay /usr/local/bin/gamakay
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

# Read current LED configuration from keyboard EEPROM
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

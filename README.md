# ESP32 Drone Kit — stock firmware backup

Backup of the factory flash image of the Diymore "ESP32 Drone Kit (Ready to
Use)" quadcopter X-frame, taken with `esptool read_flash` before any
modification — the safe restore point for this device.

![Flight controller](docs/fc-closeup.jpg)

## Identified hardware (probed, not assumed)

| | |
|---|---|
| Chip | **ESP32-D0WDQ6 rev v1.1** — classic dual-core LX6 @ 240 MHz |
| Module | ESP32-WROOM-32, 40 MHz crystal, FCC ID `2AC7Z-ESPWROOM32` |
| Flash | **4 MB** GigaDevice GD25Q32 (5E:4016) |
| MAC | `08:b6:1f:9b:e6:f0` |
| Board | DevKit-core on X-frame: USB-C + CH340 bridge, BOOT/EN buttons, brushed-motor + LED JST arms, PWR buck section, **no IMU/baro** |

![Powered on](docs/powered-on.jpg)

## What the stock firmware flies

The ESP32 hosts its **own web ground station**:

- Access point → open `http://192.168.4.1:8080` on a phone/laptop
- Left + right **virtual joysticks**, **ARM/DISARM** status, flight modes —
  **ACRO** and **STAB** in the app (mode switch maps to more)
- Telemetry console with `ps / imu / rc / arm / disarm / help` commands
- Motors straight off ESP32 GPIOs through the PWR rail — stabilization is
  basic, this is a toy-class stack, and there are **no positioning sensors**

## The backup

| | |
|---|---|
| File | [`drone-esp32-stock-flash-4MB.bin`](drone-esp32-stock-flash-4MB.bin) |
| Size | 4,194,304 bytes (full 4 MB image @0x00000000) |
| SHA-256 | `e0d975429f4a123907ffa2c4871fb44f2236762cd919f3c8e5ea6bdcd8471117` |
| Taken | 2026-12-05, MAC `08:b6:1f:9b:e6:f0` |

## How to restore

```bash
# the board must be in download mode: hold BOOT, tap EN, run:
esptool --chip esp32 --port /dev/cu.usbserial-XXXX --baud 115200 \
  write_flash 0x00000000 drone-esp32-stock-flash-4MB.bin
```

⚠️ `write_flash` erases — this file is the recovery point for exactly that step.

## Kit listing

![Kit](docs/kit-listing.jpg)

Shipped as the Diymore "ESP32 Drone Kit (Ready to Use)": X-frame with four
coreless motors, 6 spare propellers, USB charger cable, batteries not included.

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
| 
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

## Serial console (found during live probing)

The **same console runs over the USB UART** — connect at **115200** and just
type. It exposes more than the web UI shows:

```
help                       p / p <name> / p <name> <value>     preset*
ap <ssid> <password>       sta <ssid> <password>               wifi
raw | stab | acro | auto   arm / disarm                        ps | psq | imu
time | mot | sys           log [dump]                          reboot | reset
cr (RC calib)              ca (gyro/acc calib)                 mfr/mfl/mrr/mrl **
```
\* `preset` **resets** the parameter store (重置参数存储) — it does not save.
\** full-speed motor spin test — props off, always.

## Full factory parameter dump (`p`)

Flight controller parameters found on this unit (M5-style naming):

```
CTL: R/P/Y rate PIDs (0.06/0.2/0.002 …), angle P=7/7/3, rate max 6.28 rad/s,
     tilt max 0.52, FLT_MODE_0..2 = 2
IMU: MPU-6500; rotation yaw -1.5708, acc/gyro bias fields, EST_ACC_WEIGHT 0.003
MOT: pins FL=14 FR=15 RL=12 RR=13, PWM 78125 Hz / 10-bit, thr min 0.1 max 1.0
RC:  RX_PIN 16, 8 channels (zero/max), mode ch
WIFI_MODE = 1 (AP), MAVLink ports 14550/14550, MAV_SYS_ID 1, slow/fast rates 2/10
SF:  RC loss 1 s → descend 10 s (failsafe = slow autorotation-style descent)
```

## Why the SSID can't be renamed on stock firmware (attempted 2026-12-05)

The AP credentials live in a **proprietary, sanity-checked config blob**
(0xb000-0xc000: `ap.ssid` / `ap.passwd` records + the WiFi driver's own
`ap.pmk_info` cluster). Empirically:

- `ap <ssid> <pass>` only sets **RAM** — "reboot to apply" reverts on reboot
- `preset` **resets** the store (wipe, not save)
- any byte-edit of the store → sanity check fails → boot falls back to the
  ESP-IDF default SSID (`ESP_XXXXXX`)
- brute-force over crc32 / additive / xor families found **no** reproducible
  check formula → proprietary hash, or structural validation in
  `config_parse_string` / `config_sanity_check`

The device was restored to a byte-exact stock state after the attempt.
Renaming needs the vendor's config client (none exists) or a custom build.

# Argon ONE V5

Support for the Argon ONE V5 case on a Raspberry Pi 5 running Home Assistant OS:

- **OLED**: clock, CPU/RAM/temperature, storage, network, and UPS pages.
- **Argon Industria UPS**: serial telemetry, embedded Network UPS Tools (NUT)
  server, low-battery automatic host shutdown, RTC sync, power-on wake-up alarm,
  and battery meter reset.
- **Industria Zigbee module** (CC2652P): back up and flash Zigbee, Thread, or
  Bluetooth LE firmware.

This app is experimental and is not affiliated with Argon40.

## Host setup

The OLED, UPS, and Zigbee module need lines in `config.txt` on the boot
partition, which an app cannot change. With a screen and keyboard attached, type
`login` at the `ha >` prompt and edit `/mnt/boot/config.txt`. Add these lines at
the end, under `[all]`:

```ini
# OLED
dtparam=i2c_arm=on
# Internal USB hub, for the UPS and Zigbee module
dtoverlay=dwc2,dr_mode=host
```

The OLED also needs the `i2c-dev` kernel module at every start:

```sh
echo i2c-dev > /etc/modules-load.d/i2c.conf
```

Then shut down, disconnect power completely, and start again. A reboot is enough
for the OLED, but not for the USB hub.

## Options

| Option | Default | Description |
| --- | --- | --- |
| `oled` | `true` | Use the OLED |
| `oled_pages` | `clock`, `system`, `storage`, `network` | Pages in order (`clock`, `system`, `storage`, `network`, `ups`) |
| `oled_page_seconds` | `10` | Seconds per page |
| `oled_off_seconds` | `120` | Turn the OLED off after this time, `0` to keep it on |
| `oled_contrast` | `128` | Brightness, 0 to 255 |
| `ups` | `false` | Enable UPS monitoring, NUT server, and low-battery shutdown |
| `ups_port` | `/dev/ttyACM0` | Serial device path of the Argon Industria UPS |
| `ups_shutdown_percent` | `5` | Battery percentage to trigger host shutdown (`0` disables) |
| `ups_shutdown_delay` | `60` | Seconds to wait before shutting down (cancelled if AC returns) |
| `ups_auto_meter_reset` | `true` | Reset the battery fuel gauge every 30 days |

The web UI shows a live preview of the OLED and live UPS controls.

## UPS

The Argon Industria UPS connects over the internal USB hub as a CDC ACM serial
port (typically `/dev/ttyACM0`, `115200` baud). Because other USB radios such as
Zigbee or Z-Wave dongles can also enumerate as `/dev/ttyACM*`, UPS monitoring is
**disabled by default** (`ups: false`). Confirm the correct device path before
enabling it.

### Home Assistant integration (NUT)

When `ups` is enabled, this app runs an embedded Network UPS Tools (NUT) server
on TCP port `3493`. No MQTT broker is required.

1. Open the app's web UI and note the **Host** value in the **UPS** card.
2. In Home Assistant, go to **Settings → Devices & services → Add integration**
   and choose **Network UPS Tools (NUT)**.
3. Enter that **Host** and port `3493`. Leave username and password blank.

Home Assistant creates native sensors for `ups.status`, `battery.charge`,
`battery.charge.low`, `battery.charger.status`, and (as a diagnostic sensor)
`battery.current`. Argon's protocol does not document the raw unit for charge
current (`cmd 2`); this app treats it as milliamperes (`mA`) and exposes it to
NUT in amperes (`A`).

To let an external NUT client (such as a NAS) read the UPS status, map port
`3493/tcp` in the app's **Network** configuration.

### Low-battery shutdown

When the UPS is discharging (`OB`) and battery charge stays at or below
`ups_shutdown_percent`, a countdown starts for `ups_shutdown_delay` seconds. If
AC power returns before the countdown expires, shutdown is cancelled.

This app requests `hassio_role: admin` so it can call Supervisor's
`POST /host/shutdown` endpoint. Automatic shutdown is deferred while host
uptime is below 120 seconds, matching Argon40's official script. Set
`ups_shutdown_percent` to `0` to disable automatic shutdown.

### RTC, wake-up alarm, and meter reset

From the **UPS** card in the web UI you can:

- **Sync RTC**: write the current UTC time to the UPS hardware clock.
- **Set alarm**: program a UTC power-on wake-up time (entered in local time).
- **Reset battery meter**: send the fuel-gauge reset command manually. When
  `ups_auto_meter_reset` is enabled, the app also performs this reset every 30
  days and stores the timestamp in `/data/ups_meter_reset.txt`.

## Case button

A short press of the case's power button shows the next page, or turns the OLED
on again after it went off. Do not hold it: Home Assistant OS shuts down on a
long press.

The button may not work when the Raspberry Pi is powered by a PoE HAT: on the
Argon Industria PoE+ HAT, presses did not reach the Raspberry Pi.

## Flashing the Zigbee module

Open the app's web UI.

1. Stop everything that uses the module: ZHA, Zigbee2MQTT, or the OpenThread
   Border Router app.
2. Press **Check chip**. It restarts the module and changes nothing on it. If it
   fails, flashing will not work either.
3. Choose the firmware, keep the backup option on, and press **Flash**.

Only CP210x serial ports are listed, so that another radio is not erased by
mistake. If you have another CP210x device, check the serial number first.

Backups appear in the firmware list, so flashing one restores it. They are part
of this app's Home Assistant backup.

### Firmware

| Firmware | Source |
| --- | --- |
| Zigbee coordinator | [Koenkk/Z-Stack-firmware](https://github.com/Koenkk/Z-Stack-firmware), 20250321 |
| Thread RCP, 460800 baud | [jayofelony/ti-ot-rcp-cc2652p](https://github.com/jayofelony/ti-ot-rcp-cc2652p), a community build of TI's OpenThread source |
| Bluetooth LE controller (HCI) | [TI `host_test`](https://github.com/TexasInstruments/simplelink-ble5stack-examples), TI's prebuilt file |

All are builds for TI's `launchpad` board. **None is confirmed on the Argon
module**: with the wrong board variant, the module may start but have poor or no
radio range. You can upload another `.hex` file, or a full 360448-byte `.bin`.

Images that disable the serial bootloader are refused, because the module could
then no longer be flashed over USB.

### After flashing Thread firmware

In the OpenThread Border Router app, select the module's port, set the baud rate
to `460800`, and turn hardware flow control off.

### After flashing Bluetooth LE firmware

Home Assistant does not find the module by itself: the serial port must first be
attached to the host's Bluetooth stack, which this app does not do yet.

## Troubleshooting

- **"I2C is not enabled on the host"**: `/dev/i2c-1` does not exist. See
  [Host setup](#host-setup).
- **UPS stays offline or NUT returns `DRIVER-NOT-CONNECTED`**: verify
  `dtoverlay=dwc2,dr_mode=host` is set (followed by a full power cycle) and that
  `ups_port` matches the UPS serial device.
- **No module found**: the internal USB hub is off or the module is not seated.
- **The module did not enter its bootloader**: the reset wiring is not one the
  app knows. The firmware was not changed.
- **Writing failed**: the module stays in its bootloader. Flash again.

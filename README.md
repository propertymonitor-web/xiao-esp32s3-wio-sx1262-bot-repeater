# XIAO ESP32S3 + Wio-SX1262 MeshCore Repeater Bot

This firmware combines a MeshCore repeater with a channel-based bot. It uses MeshCore's
`simple_repeater` implementation and is configured for the Seeed Studio XIAO ESP32S3 with
Wio-SX1262.

## Features

- MeshCore repeater routing and advertisements
- Admin, read-only, and guest MeshCore login support
- Persistent channel setup through the serial/admin CLI
- Local bot replies for ping, uptime, status, battery, radio time, neighbours, noise, and help
- No internet API or cloud service required
- ESP32 SPIFFS persistence

## Build

```bash
python3 -m pip install platformio
pio run -e Xiao_S3_WIO_Repeater_Bot
```

## Flash

```bash
pio run -e Xiao_S3_WIO_Repeater_Bot -t upload
pio device monitor -b 115200
```

## Configuration

Change `ADMIN_PASSWORD` in `variants/xiao_s3_wio/platformio.ini` before deployment.
The initial development password is `change-me`.

In the serial monitor, configure channels with:

```text
bot add <channel-name> <base64-psk>
bot add <channel-name> <32-character-hex-psk>
bot add <channel-name> <64-character-hex-psk>
bot list
bot remove <channel-name>
```

The 16-byte and 32-byte hex forms are supported, as is MeshCore base64 PSK format.

## Channel queries

Send `bot <command>` or `!<command>` on a configured channel:

```text
ping
uptime
status
battery
time
neighbors
noise
help
```

Example: `bot status`.

## Base repository

This project includes the MeshCore firmware source and is distributed under the MeshCore
repository's license. See `license.txt`.

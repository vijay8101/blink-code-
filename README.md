# Blink Firmware

This repository contains a compiled firmware binary for a Blink example:

- `Blink.ino.bin` — compiled firmware image

The original Arduino source code is not included, so the binary cannot be edited directly. You need a compatible board and the correct flashing tool for the board that produced this file.

## Before flashing

1. Identify the exact board and chip this binary was built for.
2. Confirm the binary's expected flash offset and partition layout.
3. Back up any firmware or data currently on the board.
4. Use a data-capable USB cable and install the required USB serial drivers.

> Important: A `.bin` file is board-specific. Do not flash it to an unknown board. An incorrect binary or flash address can prevent the board from booting or overwrite its data.

## Option 1: Flash an ESP32 or ESP8266 with `esptool`

This is the usual method for Arduino-generated firmware for ESP-based boards.

### Install `esptool`

```bash
python -m pip install esptool
```

Check that the tool is available:

```bash
python -m esptool version
```

### Find the serial port

- Linux: commonly `/dev/ttyUSB0` or `/dev/ttyACM0`
- macOS: commonly `/dev/cu.usbserial-*` or `/dev/cu.usbmodem-*`
- Windows: commonly `COM3`, `COM4`, etc.

Replace `PORT` below with the actual port for your board.

### Erase the existing flash (optional)

Erasing is useful when changing firmware, but it removes the existing application and stored data:

```bash
python -m esptool --chip auto --port PORT erase_flash
```

### Flash the binary

For a **single merged firmware image**, the common ESP32 command is:

```bash
python -m esptool --chip esp32 --port PORT --baud 460800 write_flash 0x0 Blink.ino.bin
```

For an **ESP8266 Arduino image**, the common command is:

```bash
python -m esptool --chip esp8266 --port PORT --baud 460800 write_flash 0x0 Blink.ino.bin
```

If the board does not support the selected speed, retry with `--baud 115200`.

> The `0x0` offset is correct only when this file is a complete, merged image. If this is an application-only binary, the correct offset may be `0x10000` on ESP32 or another board-specific address. Use the build output or board documentation to confirm the offset before flashing.

If the board is not detected, hold its **BOOT/FLASH** button while starting the command, then release it when flashing begins. The exact procedure depends on the board.

## Option 2: Flash with Arduino IDE

For supported ESP32/ESP8266 boards, you can also use the Arduino IDE:

1. Install the board package for the exact board.
2. Select the board under **Tools > Board**.
3. Select the correct serial port under **Tools > Port**.
4. Use the board's **Upload Using Programmer** or equivalent workflow if your IDE version and board package support uploading an existing binary.
5. If the IDE does not provide a binary-upload option, use `esptool` as shown above.

## Verify the upload

After flashing:

1. Press the board's reset button.
2. Open a serial monitor at the baud rate used by the firmware, if known.
3. Confirm that the board starts normally.
4. For a Blink firmware, check whether the onboard LED blinks.

## Troubleshooting

### `No serial data received`

- Check the USB cable and drivers.
- Close other serial-monitor applications.
- Hold the BOOT/FLASH button during connection.
- Try a lower baud rate such as `115200`.

### The board resets repeatedly

- The binary may target a different chip, board variant, flash size, or partition layout.
- Confirm the correct flash mode, frequency, and offset.
- Re-flash the original firmware if you made a backup.

### The LED does not blink

The firmware may use a different LED pin, or the binary may not match your board. The compiled binary does not contain enough project documentation to determine the intended LED pin reliably.

## Recommended project improvements

For reproducible builds, add the original Arduino source file (`Blink.ino`), the target board name, the Arduino core version, the flash offset, and the build/upload command used to create `Blink.ino.bin`.

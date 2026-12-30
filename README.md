# Tessera M5Stack AtomS3 (0.85 inch)

An ESPHome package that runs [Tessera](https://github.com/MaxGramser/homeassistant_espscreen) on the M5Stack AtomS3, as a tiny Home Assistant display with one tile per page.

> **This is for the AtomS3, not the AtomS3R.** The AtomS3R has other display pins, a backlight behind an I2C chip and PSRAM, so its screen stays dark with
> this firmware.

## What to expect

- One tile per page, at most 8 pages (the board has no PSRAM).
- No touch: tiles show values and cannot be pressed. Pages, tiles and settings are changed in the Tessera app and in Home Assistant.
- The picture turns with the device, and moving it wakes it from standby.

The display itself is the key:

| Press | What it does |
| --- | --- |
| Once | Next page |
| Twice | Previous page |
| Hold | Standby on or off |

In standby, a short press only wakes the screen.

## Install it with ESPHome

Add this to an ESPHome device YAML, keeping your own `esphome:`, `api:`, `ota:` and `wifi:` sections. Leave out any `esp32:` section, the package brings its own.

```yaml
packages:
  screen:
    url: https://github.com/CFenner/tessera-board-m5atoms3-0.85
    ref: main
    files:
      - packages/atoms3.yaml
    refresh: 0s
```

The same block is in [installers/atoms3.yaml](installers/atoms3.yaml). Install over USB the first time. If the board is not found, hold its reset button for about two seconds until the green LED inside lights up.

Then add the device to Home Assistant's ESPHome integration, and it appears in the Tessera app.

The package takes Tessera's shared firmware from its `main` branch. To pin it, set the substitution `GITHUB_REF` to a Tessera release tag.

## Adding it by link in Tessera

**This does not work yet.** Tessera 0.4.137 refuses community boards smaller than 160 × 160 pixels, and this one is 128 × 128. The files Tessera needs (`tessera-board.yaml` and `board.yaml`) are already here, for when that limit is lowered.

## Settings

Two switches in Home Assistant, both on at first:

- **Auto rotate** turns the picture with the device. Turn it off to choose **Rotation** by hand.
- **Wake when moved** wakes the screen when it is picked up, tilted or knocked.

If text is too small to read, raise `DISPLAY_DPI` from 143 to 160. Less then fits on a tile.

## Known limitation

The previous picture can stay faintly visible for a while, most noticeably in dark mode. This is afterglow of the panel; the light mode hides it best.

## Board details

- ESP32-S3 with 8 MB flash and no PSRAM
- 128 × 128 GC9107 display over SPI, backlight on GPIO16
- One key under the display, on GPIO41
- MPU6886 motion sensor over I2C (GPIO38 and GPIO39)

See [M5Stack's AtomS3 documentation](https://docs.m5stack.com/en/core/AtomS3) for the hardware.

## Changing the board file

`board.yaml` is the source. `packages/boards/m5stack-atoms3.yaml` is the same file with its includes written as GitHub packages, so make every change in both.

# AtomS3R Muse Gadget

Custom firmware and hardware notes for using the M5Stack AtomS3R with its
Atomic Voice Base as a Muse gadget.

## Hardware

- M5Stack AtomS3R with 8 MB flash and 8 MB PSRAM
- Atomic Voice Base with microphone, speaker, and ES8311 audio codec
- 128 × 128 display; the tested unit uses an ST7735 panel

The sketches in this repository document the display probe and I²C scan used
to identify and verify the hardware. Board revisions may differ; check your
own hardware before relying on the tested panel or peripheral details.

## SDK and firmware status

The firmware is based on Meta's
[Muse Gadget SDK](https://github.com/facebookincubator/muse-gadget-sdk).
AtomS3R board support lives in a
[personal fork](https://github.com/gregm123456/muse-gadget-sdk) of the SDK
(branch `atoms3r-port`), included here as a Git submodule at `muse-gadget-sdk/`.
The outer repository's `main` branch pins the exact SDK revision used to build
the screen-device firmware. The SDK fork's `atoms3r-port` branch is the
screen-device development branch; the fork's `main` is separate and is not
the AtomS3R port.

The outer `merge-upstream-muse-sdk` and SDK `merge-upstream-2026-11-06`
branches are earlier integration snapshots, before the screen-device
push-to-talk changes. Newer upstream SDK changes are not automatically
included in the port. The separate AtomS3R-CAM experiments are not this
screen-device firmware.

Clone with submodules:

```sh
git clone --recurse-submodules https://github.com/gregm123456/atoms3r-muse-gadget.git
```

Then follow the SDK's ESP32 setup instructions and build the AtomS3R target
from `muse-gadget-sdk/esp32/`:

```sh
tools/muse/board.sh build atoms3r
```

The build requires an SDK token. Enter it only in the local, ignored ESP-IDF
`sdkconfig` (as `CONFIG_GADGET_SDK_TOKEN`); never commit that file, paste the
token into source, or publish a firmware build containing a personal token.
Review the [Muse Gadget SDK Terms](https://gadgets.muse.ai/sdk-terms) before
pairing a device.

## What works (tested on one unit)

| Feature | Status |
|---|---|
| ST7735 128×128 display, backlight, custom pixel avatar | Verified |
| BLE pairing, Wi-Fi setup, reconnect after reboot | Verified |
| Voice notes in hands-free mode (hold the button; reply is text) | Verified |
| Live voice calls in hands-free and push-to-talk modes | Verified |
| Home-network tunnel and device discovery through Muse | Verified |
| `sensors.read`: BMI270 accelerometer, gyroscope, die temperature, plus orientation, moving, last-shake and a short in-memory motion history | Verified |
| Shake continuously for about 2 s to hang up a call; face-down and still for 5 s sleeps the screen (`CONFIG_HOMEHUB_ATOMS3R_GESTURES`) | Implemented; 2 s threshold not yet hardware-tested |
| Muse can show pictures on the screen (`display.draw_file` from Muse's files, any source; `display.draw_url` direct HTTPS works for some hosts only) | Verified |
| Menu: volume, speaker, push-to-talk, brightness, mic gain, auto-sleep, phone setup | Verified |
| Wi-Fi OTA updates | Enabled, **not tested**; use USB |
| BMM150 compass, phone-camera video, IR | Not implemented |

The single screen button does everything: tap = start or end a call,
double-tap = menu (in the menu, tap = next item, hold = select). Hands-free is
the default: outside a call, hold to send a voice note. Enable **Push-to-talk**
in the menu to use it for live calls; the selection is saved. In push-to-talk
mode, a tap starts the call with the microphone muted, and holding the screen
lets you talk. Release to listen and tap to end the call.
Calls end after 30 minutes with no speech/audio, or after 2 hours total; the
Muse server may impose a shorter idle limit.
The screen wakes only on a button press; the button can't wake the chip from
deep sleep, so the device sleeps the screen instead. The die temperature runs
warm and is not room temperature.

Memory is tight (about 28 KB free internal RAM when idle). A short soak of six
chat round trips showed no change in free memory; there has been no multi-hour soak.

## Local files and secrets

The root `.gitignore` excludes local environments, build output, the factory
flash backup, personal notes, and credentials and key files. Review
the staged file list before committing, and do not force-add ignored local
configuration or backups.

## License

Original project files in this repository (the README and the sketches) are
offered under the MIT License; see [LICENSE](LICENSE). The Muse Gadget SDK and
other third-party material are not relicensed by this project: retain their
original licenses, copyright notices, and attribution requirements when
including or distributing them.

## Credits and third-party licenses

- **[Muse Gadget SDK](https://github.com/facebookincubator/muse-gadget-sdk)**,
  Copyright (c) Meta Platforms, Inc. and affiliates, Apache License 2.0. The
  `muse-gadget-sdk/` submodule is a fork of it; its `LICENSE`, file headers and
  third-party license table (in its README) apply to everything in it, including
  my AtomS3R board port, which keeps the Apache-2.0 header so it fits the SDK.
- **[M5GFX](https://github.com/m5stack/M5GFX) and
  [M5Unified](https://github.com/m5stack/M5Unified)**, MIT License,
  Copyright (c) 2021 M5Stack. The AtomS3R board port's ST7735S init sequence and
  panel, backlight and audio-codec values are adapted from them, and the probe
  sketch uses them. The MIT notice is kept in the board file's header.
- **[Bosch Sensortec BMI270_SensorAPI](https://github.com/boschsensortec/BMI270_SensorAPI)**,
  BSD-3-Clause, Copyright (c) 2023 Bosch Sensortec GmbH. The BMI270 motion
  sensor's configuration blob (`atoms3r_bmi270_config.h` in the SDK fork) comes
  from it, with its notice in the file.
- This is an independent project, not affiliated with or endorsed by Meta or
  M5Stack. Product and company names belong to their owners.

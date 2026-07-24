# MaoTek Handwired F401

A handwired 5x16 keyboard using an STM32F401 Blackpill and one rotary encoder.

* Keyboard maintainer: [MaoTek](https://github.com/maotek)
* Controller: STM32F401 Blackpill
* Diodes: COL2ROW

## Wiring

Rows, top to bottom: `B13`, `B14`, `B15`, `A8`, `A15`

Columns, left to right: `B10`, `B1`, `B0`, `A7`, `A6`, `A5`, `A4`, `A3`, `A2`, `A1`, `A0`, `B3`, `B4`, `B5`, `B6`, `B7`

Encoder A/B pins: `B8`, `B9`

The default encoder action is volume down/up. On layer 1 it selects the previous/next media track.

## Build

From the QMK repository root:

    qmk compile -kb maotekkeyboardv2 -km default
    qmk compile -kb maotekkeyboardv2 -km via

To enter the STM32 DFU bootloader, hold the Blackpill BOOT0 button, tap NRST, then release BOOT0. The layer-1 top-left key also runs `QK_BOOT` when working firmware is already installed.

Flash with:

    qmk flash -kb maotekkeyboardv2 -km default

See the [QMK build environment documentation](https://docs.qmk.fm/#/getting_started_build_tools) for setup instructions.

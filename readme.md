# MaoTek 71 v1

A custom 3D printed handwired mechanical keyboard powered by QMK and an STM32F401 Blackpill.

## Features

- 71-key layout
- Two programmable layers
- VIA-compatible keymap
- NKRO, Bootmagic, mouse keys, and media keys

## Build

From the QMK firmware root:

```sh
qmk compile -kb maotek71 -km default
qmk compile -kb maotek71 -km via
```

To flash, enter the STM32 DFU bootloader by holding the Blackpill BOOT0 button, tapping NRST, and then releasing BOOT0:

```sh
qmk flash -kb maotek71 -km default
```

Designed and maintained by [MaoTek](https://github.com/maotek).

# zmk-totem-dongle

ZMK config for a wireless [TOTEM](https://github.com/GEIGEIGEIST/TOTEM) (38 keys, column-staggered split)
running on three Seeed Studio XIAO nRF52840 boards: two battery-powered halves plus a USB dongle acting
as the split central.

# Config modifications

## Dongle keyscanning disabled

The dongle has no switches wired to it, so `chosen` points at a mock kscan and the
real matrix node inherited from `totem.dtsi` is disabled outright. Both halves are
needed: re-pointing `chosen` only changes which kscan ZMK reads from, while a node
with no `status` property still defaults to enabled and would have the matrix driver
configure nine unconnected GPIOs on the dongle.

```dts
/ {
    chosen {
        zmk,kscan = &mock_kscan;
    };

    mock_kscan: kscan_1 {
        compatible = "zmk,kscan-mock";
        columns = <0>;
        rows = <0>;
        events = <0>;
    };
};

&kscan0 {
    status = "disabled";
};
```

## Battery level of each half

The dongle reports the battery level and charge state of both halves to the host
over USB HID, one interface per half. This needs the ZMK fork pinned in
`config/west.yml` and `.github/workflows/Dockerfile`, which is
[ZMK PR #3458](https://github.com/zmkfirmware/zmk/pull/3458) plus two fixes and the
battery savings below. After changing that revision, run
`Build and Push Prebaked image` before building.

A half that is switched off or out of range is reported as 0%.

## Longer battery life without deep sleep

Deep sleep stays off, because it delays the first key press. Two changes in the
same ZMK fork lower what the halves draw instead:

- **Slower advertising while the dongle has no power.** A half that lost the dongle
  used to advertise every 100 ms until it came back. Now it does so at full speed
  for 1.28 s and then every 1000 ms. A key press repeats the full-speed burst. This
  builds on [ZMK PR #3593](https://github.com/zmkfirmware/zmk/pull/3593).

  This is a massive battery saver for setups where the dongle has no power at night,
  for example in an external monitor that cuts USB power once the computer is
  unplugged. By calculation, a half waiting for the dongle then draws about 90% less.
- **Flash chip asleep.** The XIAO has a 2 MB flash chip that ZMK does not use. The
  halves put it into deep power-down once at boot.

With 100 mAh batteries and the dongle off for 12 hours a day, this should roughly
double the time per charge. That is a calculation, not measured yet.

Both are on by default for the halves and off for the dongle. To change the interval
(100 to 2000 ms), add this to `totem_left.conf` and `totem_right.conf` in
`boards/shields/totem/`, not to `config/totem.conf`, which the dongle also reads:

```conf
CONFIG_ZMK_SPLIT_BLE_PERIPHERAL_SLOW_ADV_INTERVAL_MS=1000
```

## Boilerplate keymap
Removed as redundant

## `timestamp_generator` job
Artifacts have naming scheme `zmk_DDMMYYYY_HHMM`

# Layout description
tbd

# Attributions
Initially forked from https://github.com/eigatech/zmk-config

## `&bootloader` Support for nRF52840 with [Adafruit bootloader](https://github.com/adafruit/Adafruit_nRF52_Bootloader) (Zephyr 4.1)

This configuration uses ZMK's bootloader support using Zephyr 4.1. The `&bootloader` behavior allows entering the device bootloader from a keypress.

### Configuration

All three boards build for `xiao_ble//zmk`, ZMK's variant of the XIAO BLE. Its
defconfig already enables bootloader entry via retention memory and the
Adafruit boot-mode magic, so the shields need no extra config for it:

```conf
CONFIG_RETENTION=y
CONFIG_RETENTION_BOOT_MODE=y
CONFIG_RETAINED_MEM=y
CONFIG_ZMK_BOOTMODE_MAGIC_VALUE_BOOTLOADER_TYPE_ADAFRUIT_NRF52=y
```

Plain `xiao_ble` is the stock Zephyr board and has none of this (nor ZMK's
settings storage), so do not use it as the build target.

### Usage

#### Triggering Bootloader on Dongle from periferals

> [!IMPORTANT]
> Use a combo: combos run on the dongle, so `&bootloader` in a combo reboots the
> dongle. A plain `&bootloader` key reboots the half you press it on, and so
> does a macro holding one (ZMK since 2024-09-23; macros used to run on the
> central, which is where the old "use a macro" advice came from).

### Requirements

- **Boards**: `xiao_ble//zmk` board variant for Seeeduino XIAO BLE and BLE Sense
- **UF2 bootloader**: Adafruit/TinyUF2 bootloader version 0.9.2 or later required on XIAO BLE boards. Older Seeed UF2 bootloaders (e.g. 0.6.x) may not support this behavior.

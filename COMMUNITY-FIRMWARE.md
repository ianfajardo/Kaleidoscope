# Preonic Community Firmware

**Unofficial** community-maintained firmware for the [Keyboardio Preonic](https://shop.keyboard.io/pages/preonic-help), fixing the Bluetooth reliability problems in the last official release (0.94.0, September 2025). Not affiliated with or endorsed by Keyboardio.

## Why this exists

The official firmware has serious, widely-reported Bluetooth bugs — failure to reconnect after your computer sleeps, "connected but no keystrokes register," endless re-pairing, the rotary-knob sleep lockup ([#1534](https://github.com/keyboardio/Kaleidoscope/issues/1534)), and more (tracked in [#1523](https://github.com/keyboardio/Kaleidoscope/issues/1523)). Official development has been inactive since September 2025 and the community fix ([PR #1540](https://github.com/keyboardio/Kaleidoscope/pull/1540)) has sat unmerged since April 2026. This project applies that fix plus a full audit of the BLE stack.

## What's fixed

**Reconnection**
- Reconnection advertising no longer stops after 60 seconds — the keyboard stays discoverable until connected
- General Discoverable Mode so macOS background scanning actually sees the keyboard (macOS could essentially never reconnect before)
- Radio no longer drops to -40 dBm while sleeping disconnected (the host literally couldn't hear it)

**Pairing / bonding**
- Pairing data can no longer be lost to deep sleep before it's saved to flash (a major cause of "keeps forgetting my computer")
- Notification-subscription (CCCD) state is saved correctly — previously it could be written under a garbage filename or never re-saved, producing bonds that connect but never type (especially on Windows 11)
- Corrupt bond files are rejected safely instead of crashing the keyboard

**"Connected but not typing"**
- The keyboard now sends a Security Request on connect — Windows often reconnects without re-encrypting unless asked, and until then every keystroke silently died
- HID pipeline uses the real connection handle instead of a hardcoded one

**Typing glitches**
- Stuck-key recovery: if the final report (e.g. a key release) can't be delivered, the keyboard forces a brief disconnect so the host stops autorepeating the stuck key
- A failing report no longer blocks the queue for minutes while your typing is discarded

**Device slot switching (Fun+1..4)**
- Fixed a race where the new slot advertised with the previous slot's Bluetooth identity, cross-wiring pairings between computers
- Fixed a crash when unpairing while the peer disconnects

**Sleep / wake**
- Fixed the rotary-knob lockup: half of all knob resting positions poisoned the wake-detection line, making a sleeping keyboard ignore every key until the knob moved
- Fixed the low-battery "coma": one noisy voltage reading (common under Bluetooth load at ~20% charge) locked the keyboard into a state only the power switch could exit; now it takes sustained undervoltage, and any key or USB power revives it

**Battery**
- ~6-7× lower radio drain while sleeping disconnected (slow advertising, instant fast-advertising on wake)
- Removed CPU-burning retry loops on stalled links

## Installing

1. Download the `Preonic-community-*.uf2` file from the [latest release](../../releases/latest)
2. Power the keyboard off and unplug USB
3. Hold the **Hyper** key (bottom-left corner) while plugging USB back in — a **PREONICBOOT** drive appears
4. Drag the `.uf2` onto that drive; the keyboard flashes and reboots
5. **Do a full reset** to clear any corrupted pairing data from the old firmware: unplug, hold **Any + Fun + Knob + Space** while plugging back in, wait for LEDs to go yellow then red, release, wait for LEDs off
6. On every computer/phone previously paired: **remove/forget** the Preonic in Bluetooth settings
7. Pair fresh: **Fun+1** (choose slot), **Fun+5** (pairing mode), select "Preonic (#1)" on the host

Chrysalis keymap editing continues to work over USB. To return to official firmware, use [Chrysalis](https://chrysalis.keyboard.io)'s firmware update.

## Known remaining issues

- After a power cycle the keyboard always wakes on Bluetooth slot 1 rather than the last slot you used (fix in progress)
- Battery flakiness below ~20% charge appears to be hardware (it reproduces on ZMK firmware too)
- Battery percentage is only visible on Bluetooth hosts, not over USB

## Building from source

Requires [arduino-cli](https://arduino.github.io/arduino-cli/) and two repos: this one and [Keyboardio_nRF52_Arduino](https://github.com/ianfajardo/Keyboardio_nRF52_Arduino) (both on branch `fix/ble-tier1`).

```
arduino-cli core update-index --additional-urls https://raw.githubusercontent.com/keyboardio/arduino-kaleidoscope-master/refs/heads/main/package_kaleidoscope_master_index.json
arduino-cli core install keyboardio:nrf52 --additional-urls <same url>
# copy the modified sources from both repos over the installed platform's copies:
#   libraries/Kaleidoscope, libraries/Kaleidoscope-Hardware-Keyboardio-Preonic, libraries/Bluefruit52Lib
arduino-cli compile --fqbn keyboardio:nrf52:preonic \
  plugins/Kaleidoscope-Hardware-Keyboardio-Preonic/examples/Devices/Keyboardio/Preonic
# convert the resulting .hex with tools/uf2conv/uf2conv.py -f 0xADA52840
```

On Windows, keep all paths short (the ARM toolchain hits the 260-character path limit) and expect the compile to exit non-zero at the final UF2 hook — run `uf2conv.py` manually.

## Credits

- [Keyboardio](https://github.com/keyboardio) — the Preonic, Kaleidoscope, and years of open-source firmware work. This project exists because their code was open enough to fix.
- [zachgersh](https://github.com/keyboardio/Kaleidoscope/pull/1540) — the reconnection-after-sleep fix and the diagnosis behind it
- Everyone who reported symptoms in [#1523](https://github.com/keyboardio/Kaleidoscope/issues/1523), [#1534](https://github.com/keyboardio/Kaleidoscope/issues/1534), the Keyboardio community forum, and Discord

## License

Same as upstream: Kaleidoscope is GPLv3; the nRF52 core retains its upstream licenses. All modifications are published in these repositories.

**Disclaimer:** unofficial firmware, provided as-is, no warranty. Flashing is reversible via the bootloader and Chrysalis, but you use it at your own risk.

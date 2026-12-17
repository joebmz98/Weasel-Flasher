# WEASEL firmware

The firmware source is in the WEASEL repo:
**[joebmz98/Weasel-West-Coast-Synthesiser › src/WEASEL_FW](https://github.com/joebmz98/Weasel-West-Coast-Synthesiser/tree/main/src/WEASEL_FW)**

This folder holds the released binaries the flasher offers. `manifest.json`
points at the current one, e.g. `firmware/WEASEL_FW.ino.bin`. See
"Releasing new firmware" in the main README for how to build and add one.

## Current release

| Version | File | Built from |
|---|---|---|
| v1.2.1 | `WEASEL_FW.ino.hex` | WEASEL repo `firmware-1.2.1` (`3139cec`), for the final board: the AW9523s sink the LED current (LEDs were inverted and far too bright), at 30 % brightness; panel LEDs remapped to the final board, with fading indicators for the envelope (D31), pulsar (D35 manual, D37 every burst), each LPG's level (D41 / D45), the random voltage (D62) and a flash on every clock beat (D65); the pot muxes share their select lines; MIDI pitch follow is on by default; the pulsar trigger select steps sequencer, own trigger, MIDI |

Earlier: v1.2.0 from `0ce0e10` (complex oscillator 4x oversampled, envelope up to 2.5 s; prototype boards). v1.1.5 from `ac17063` (the USB port is named **WEASEL**). v1.1.4 from `f61846e` (MIDI clock sync counts ticks, no drift; steady tempo readout; Start / Stop / Continue). v1.1.3 from `71103fe` (buttons act on release; hold midi half a second, then level 1 / level 2, to choose which oscillators follow MIDI pitch; LPG mode LEDs). v1.1.2 from `2c50c4d` (Buchla 292 low pass gate model; sequencer steps that are off send no trigger). v1.1 from `bff9d65` (panel memory: powers up with the last button modes; hold the manual pulsar button at power-up to clear). v1.0 from `727fb33` (hardware 1.0, MIDI input fixes, patch-bay guard, USB link) is in this folder's git history.

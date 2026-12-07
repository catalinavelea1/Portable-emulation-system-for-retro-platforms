# Portable Emulation System for Retro Platforms

A handheld retro gaming console built around a **Raspberry Pi Zero 2 W** and a **custom 2-layer PCB** that integrates the display, controls, class-D audio amplifier, Li-Ion charging, boost conversion and a soft power-latch circuit on a single board.

Bachelor's thesis project, Faculty of Automatic Control and Computer Science, National University of Science and Technology POLITEHNICA Bucharest (2026).

![Assembled PCB](images/pcb_front.png)

## Results

| Metric | Result |
|---|---|
| Display frame rate | **60 FPS** (progressive, no frameskip) on a 3.2" ILI9341 over SPI |
| Battery life | **8 h** continuous gameplay, 15 h idle (5 Ah Li-Ion cell) |
| Tested platforms | Atari 2600, Sega Genesis, SNES, Game Boy Advance |
| Charging | USB Type-C (TP4056, CC/CV, 1 A) |

## Hardware architecture

![Block diagram](images/block_diagram.png)

| Block | Components |
|---|---|
| Processing | Raspberry Pi Zero 2 W (quad-core Cortex-A53, RetroPie) |
| Display | 3.2" TFT, ILI9341 controller, SPI0 + D/C + RESET, 3.3 V via AMS1117 |
| Audio | PAM8403 class-D stereo amplifier integrated on the PCB, fed by hardware PWM (GPIO18/19) through RC low-pass filters |
| Power | 3.7 V Li-Ion → TP4056 charger → TPS61088 boost to 5 V, LC (ferrite bead) filtering per rail |
| Power switch | 3-MOSFET soft latch: push-button on, GPIO20 signal off after a clean Linux shutdown |
| Input | 16 tactile buttons with RC debouncing and TVS ESD protection |

### Key design decisions

- **SPI instead of I²C for the display.** Continuous stream transfers without ACK bits are needed to reach 60 FPS.
- **Class-D amplifier chosen by comparison.** PAM8403 vs. LM386 (class AB), TPA2005D1 and TPA2012D2 at 5 V, 8 Ω, 10 % THD; the PAM8403 gave the highest output power in stereo with a filterless design.
- **LC instead of RC filtering on power rails.** A ferrite bead blocks switching ripple from the boost converter without the DC drop a series resistor would add to the 5 V rail.
- **Power latch, two iterations.** The first 2-transistor design required holding the button for the whole 20–30 s boot and shutdown. The final 3-transistor design latches on a single press and cuts power only after the shutdown sequence completes (RC delay on the off signal). Validated in LTspice and on the oscilloscope:

  ![Oscilloscope measurement of the power-off signal](images/oscilloscope_power_off.png)

### PCB layout

![PCB layout](images/pcb_layout.png)

- 250 × 98 mm, 2 layers, continuous ground plane on the bottom layer
- 0.7 mm traces, 1206 SMD passives for hand soldering
- Audio section placed far from the boost converter; PWM audio traces routed away from the SPI bus
- Custom footprint for the display module, based on its mechanical drawing

An interactive BOM is available in [`hardware/bom/ibom.html`](hardware/bom/ibom.html) (download and open in a browser).

## Software

All configuration was done headless over SSH on RetroPie (Raspbian Buster).

- **Display: [fbcp-ili9341](https://github.com/juj/fbcp-ili9341)** (third-party driver). It writes directly to memory-mapped SPI registers via `/dev/mem` and sends only changed pixels. Lowering the SPI clock divisor from 30 to 6 raised the frame rate from 32 FPS (interlaced, with frameskip) to a native 60 FPS.
  ```bash
  cmake -DILI9341=ON -DGPIO_TFT_DATA_CONTROL=24 -DGPIO_TFT_RESET_PIN=25 \
        -DSPI_BUS_CLOCK_DIVISOR=6 -DDISPLAY_ROTATE_180_DEGREES=ON -DSTATISTICS=0 ..
  ```
- **Buttons: [Adafruit retrogame](https://github.com/adafruit/Adafruit-Retrogame)** (third-party utility). It maps GPIO events to virtual keyboard keys, with internal pull-ups and 20 ms software debouncing.
- **Audio:** PWM audio routed to the amplifier through device-tree overlays; volume buttons handled by custom Python scripts (`gpiozero` + `amixer`).
  ```
  dtparam=audio=on
  dtoverlay=audremap,pins_18_19
  ```
- **Power off:** a custom script in the RetroPie menu triggers shutdown; at the end of it GPIO20 goes high and the latch circuit cuts power.
  ```
  dtoverlay=gpio-poweroff,gpiopin=20,active_delay_ms=5000
  ```

## Emulator performance

| Platform | CPU usage (one core) | ARM clock |
|---|---|---|
| Atari 2600 | 35.3 % | 700 MHz |
| Sega Genesis | 51.3 % | 1000 MHz |
| SNES | 70.6 % | 1000 MHz |
| Game Boy Advance | 68.9 % | 1000 MHz |

## Repository structure

```
hardware/          KiCad 10 project (hierarchical schematic: MCU, LCD, audio, power, buttons) and PCB
hardware/bom/      Interactive BOM
images/            Photos, diagrams and measurements
docs/thesis.pdf    Full thesis with schematics, simulations and design rationale
```

## Future work

- Analog joystick for smoother diagonal movement in 3D titles
- I²S digital amplifier (MAX98357A): clearer sound in tests, but not yet working inside the emulators
- 3D-printed enclosure

## Author

**Cătălina-Ianna Velea** · [LinkedIn](https://www.linkedin.com/in/catalina-velea-373ab343a)

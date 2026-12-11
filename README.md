# Reward Well PCB

KiCad PCB design for the reward well board used in NeuroACT behavioural neuroscience experiments. It connects to the [ECU Interface PCB](https://github.com/NeuroACT-NCBS/ECU-interface-PCB) over USB-A.

The board is about 49.5 x 21.5 mm. It carries:

- three WS2812B RGB LEDs (D4–D6), chained on the illumination line
- a speaker footprint (LS1) for a 12 mm active buzzer (7.6 mm pin pitch, 1 mm holes), or a piezo / ultrasonic transducer soldered on wires
- sockets for an IR LED (D2) and an IR phototransistor (D3), which form the beam-break sensor
- an SMA connector (J2) that outputs the beam-break signal

USB-A pinout (from the ECU interface PCB):

| Pin | Signal | Use |
|---|---|---|
| 1 | VBUS | 5 V supply |
| 2 | D- | Sound: the speaker is on while the ECU pulls this low |
| 3 | D+ | Illumination: WS2812 data for the three LEDs |
| 4 | GND | Ground |

## Requirements

- [KiCad](https://www.kicad.org/) 10.0+
- [NeuroACT-KiCad-libraries](https://github.com/NeuroACT-NCBS/NeuroACT-KiCad-libraries), installed as global libraries (see below)

## Setup

Clone this repository and the library repository:

```bash
git clone https://github.com/NeuroACT-NCBS/Reward-well-PCB.git
git clone https://github.com/NeuroACT-NCBS/NeuroACT-KiCad-libraries.git
```

Then add the library to KiCad as a global library:

1. In KiCad, open **Preferences → Manage Symbol Libraries**, choose the **Global Libraries** tab, and add `NeuroACT.kicad_sym` from the library clone with the nickname `NeuroACT`.
2. Open **Preferences → Manage Footprint Libraries**, choose the **Global Libraries** tab, and add the `NeuroACT.pretty` folder from the library clone with the nickname `NeuroACT`.
3. Open **Preferences → Configure Paths** and add a variable named `NEUROACT_LIBS` set to the library clone folder (the one containing `3D models/`). It is used to load the 3D models.
4. Restart KiCad and open `reward-well-pcb.kicad_pro`.

See the [library README](https://github.com/NeuroACT-NCBS/NeuroACT-KiCad-libraries#installation-as-a-global-library) for details and for editing the global library tables directly.

## Manufacturing

Gerber and drill files are not kept in the repository. Export them into `prototypes/`, which git ignores:

1. In the PCB editor, open **File → Plot**. Choose Gerber and the layers F.Cu, B.Cu, F.Mask, B.Mask, F.Silkscreen, B.Silkscreen, F.Paste, B.Paste and Edge.Cuts. Tick **Check zone fills before plotting**, **Subtract soldermask from silkscreen** and **Use Protel filename extensions**.
2. Click **Generate Drill Files**: Excellon, millimetres, PTH and NPTH in one file.
3. Zip the Gerber files and the `.drl` file as `reward-well-pcb-gerbers.zip` and upload that to the fab.

The tracks have teardrops (**Edit → Add Teardrops**). Run it again after any rerouting, before plotting.

## License

CERN Open Hardware Licence Version 2 — see [LICENSE](LICENSE)

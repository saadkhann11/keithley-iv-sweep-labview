# Keithley SourceMeter I-V Sweep (LabVIEW)

A LabVIEW front end for diode and device I-V characterization with a two-channel **Keithley 2600-series SourceMeter (SMU)**. One channel runs a **voltage-sourced sweep** (I-V curve) and the other a **current-sourced sweep** (V-I curve), each with its own limits, step and live graph.

![Front panel](docs/images/front-panel.png)

## Features

- **Voltage as a source:** sweep from an initial to a final voltage in fixed steps with a current compliance limit, and plot current against voltage.
- **Current as a source:** sweep current with a voltage compliance limit, and plot voltage against current.
- Front or rear terminals, channel selection, and sweep mode (from zero or bipolar)
- Separate VISA resources, so the two sweeps can run on one SMU or on two instruments
- Independent Start buttons and a common Stop

## Hardware

- Keithley 2600-series SourceMeter (for example 2602B or 2612B), connected over GPIB, USB or LAN (VISA)

## Requirements

- LabVIEW 2021 or newer
- NI-VISA
- **Keithley 2600 Series instrument driver**: not included here. Install it from the [NI Instrument Driver Network](https://www.ni.com/en/support/downloads/instrument-drivers.html) into `<LabVIEW>\instr.lib`.

## How to run

1. Install the Keithley 2600 driver, then open `IV-diode.vi`.
2. Select the VISA resource and channel for each sweep, and set the limits, start, step and stop values.
3. Press **Start** above the sweep you want to run.

![Block diagram](docs/images/block-diagram.png)

---
Developed by **Saad Khan**, Certified LabVIEW Developer.

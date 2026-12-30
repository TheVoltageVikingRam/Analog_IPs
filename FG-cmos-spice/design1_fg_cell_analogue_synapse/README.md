# Floating-gate analogue synapse (SKY130)

A small floating-gate cell built from 5 V PFETs (`pfet_g5v0d10v5`). The idea is that charge held on the floating gate (FG) acts as the synaptic weight.

So far this folder answers one question: **how much of a change on `Vin` actually reaches the floating gate?**

![Schematic](fg_130nm_synapse.png)

| Device | W × L | Role |
|---|---|---|
| `Cin` | 3 µm × 2 µm | MOS capacitor coupling `Vin` to FG |
| `Ctun` | 1 µm × 0.5 µm | Tunnelling capacitor to `Vtun` |
| `PM0` | 2 µm × 0.5 µm | Transistor controlled by FG |

## Try it

[![Interactive coupling ratio viewer](alpha_plot_preview.png)](https://thevoltagevikingram.github.io/Analog_IPs/FG-cmos-spice/design1_fg_cell_analogue_synapse/fg_cell_alpha_testbench_interactive.html)

**[Open the interactive version](https://thevoltagevikingram.github.io/Analog_IPs/FG-cmos-spice/design1_fg_cell_analogue_synapse/fg_cell_alpha_testbench_interactive.html)** and drag the `Vin` slider.

## Results

The coupling ratio is α = C_in / C_total. It comes from an AC analysis at 1 MHz, with `Vin` swept from 1 V to 7 V.

| FG bias | α (flat regions) | α (minimum) | Minimum at `Vin` |
|---|---|---|---|
| 4 V | about 0.83 | 0.64 | 4.5 V |
| 3 V | about 0.80 | 0.60 | 3.5 V |

The dip is where `Cin` goes into depletion. It sits about 0.5 V above the FG bias in both sweeps, so keep `Vin − VFG` away from that region if you want a near-constant α.

## Run it

1. In `netlist.scs`, change the `include` line to point to your own SKY130 models.
2. Run `spectre netlist.scs`.
3. For the second sweep, set `vfg=3`.

`Vdd` and `Vtun` are both held at 5 V. FG is driven by a source (`Vsfg`) so that its capacitance can be measured.

## Files

| File | Contents |
|---|---|
| `netlist.scs` | Spectre testbench |
| `vsin.csv`, `vsfg.csv` | C_in and C_total in farads (FG = 4 V) |
| `alpha_values.csv` | α with FG = 4 V |
| `alphas_vfg_3.csv` | α with FG = 3 V |
| `fg_cell_alpha_testbench_interactive.html` | Interactive viewer (FG = 4 V data) |
| `fg_130nm_synapse*.png`, `.tiff` | Schematic and symbol |

## Not covered yet

Tunnelling, injection, retention and weight updates are not simulated here.

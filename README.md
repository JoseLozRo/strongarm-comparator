# StrongARM Dynamic Latch Comparator (FreePDK45, Cadence Virtuoso + Spectre)

Transistor-level design and simulation of a StrongARM clocked comparator in 45 nm (FreePDK45). The study measures decision time and power against tail-transistor width and against input difference, and checks the measured behavior against the standard regeneration model.

> **Scope.** Schematic-level, nominal corner (27 °C, typical models), single supply. No layout, no parasitic extraction, no mismatch (Monte Carlo) or noise simulation yet. See [Limitations](#limitations).

---

## 1. Summary of results

Baseline: VDD = 1.1 V, 1 GHz clock, 5 fF load on each output, tail width 4 µm.

| Quantity | Result |
|---|---|
| Decision time at 10 mV input | 52.9 to 54.2 ps (see note in 5.2) |
| Decision time at 100 µV input | 95.6 ps |
| Regeneration time constant (from the sweep) | about 9 ps |
| Average power at 10 mV input | 38.1 µW (about 38 fJ per decision at 1 GHz) |
| Static power | none by design (clocked, no DC path) [TODO: confirm with a DC current check] |

Main findings:

1. **The decision is correct and repeatable.** With V_ip above V_im, `outp` resolves to VDD and `outm` to 0 V every cycle, and both return to VDD during reset.
2. **Both outputs fall together first.** They discharge to about 0.7 V, then the cross-coupled PMOS turn on and the pair regenerates. The winner dips and recovers; the loser continues to 0 V.
3. **Decision time is logarithmic in the input.** Each factor of 10 in the input difference adds about 20 ps, which matches $t \approx \tau \ln(V_{final}/\Delta V_0)$ with $\tau \approx 9$ ps.
4. **Tail width has diminishing returns.** Going from 2 µm to 4 µm gave 13% faster decisions for 3.6% more power; going from 4 µm to 8 µm gave only 7% faster for 5.8% more power.
5. **Power rises as the input shrinks.** 38.1 µW at 10 mV rises to 53.0 µW at 100 µV (+39%), because a slow decision keeps both cross-coupled pairs conducting longer.

---

## 2. Circuit

Schematic: `mem_lib/strongarm` (symbol with pins `clk`, `vip`, `vim`, `outp`, `outm`). Test bench: `mem_lib/strongarm_tb`.

| Device | Role | Type | W | L |
|---|---|---|---|---|
| M1, M2 | Input pair | NMOS | 2 µm | 100 nm |
| M3 | Clocked tail | NMOS | 4 µm (`w_tail`) | 50 nm |
| M4, M5 | Cross-coupled | NMOS | 2 µm | 50 nm |
| M0, M6 | Cross-coupled | PMOS | 3 µm | 50 nm |
| M7, M9 | Output reset | PMOS | 180 nm | 50 nm |
| M8, M10 | Internal-node reset | PMOS | 180 nm | 50 nm |

All devices are `NMOS_VTG` / `PMOS_VTG` from the NCSU FreePDK45 kit. All NMOS bodies are tied to ground and all PMOS bodies to VDD.

![StrongARM schematic](images/strongARMSchematic.png)

### Operation

| Phase | Clock | What happens |
|---|---|---|
| Reset | low | Tail M3 off; M7 to M10 on and pull all four nodes to VDD; no DC current |
| Evaluate | high | M7 to M10 off, M3 on; the input pair discharges the internal nodes at rates set by the inputs |
| Regeneration | high | Cross-coupled pairs amplify the small difference until one output is at VDD and the other at 0 V |

---

## 3. Test bench and measurements

- **Supply:** 1.1 V DC.
- **Clock:** pulse, 0 to 1.1 V, 1 ns period, 500 ps width, 20 ps edges.
- **Inputs:** V_ip = 0.6 V + dv/2, V_im = 0.6 V − dv/2 (dv = 10 mV unless swept). The tail-width sweep used V_ip = 0.61 V and V_im = 0.60 V.
- **Load:** 5 fF from each output to ground.
- **Analysis:** transient, 0 to 5 ns, Spectre, FreePDK45 models through a wrapper file (`models_vtg.scs`).

![Test bench](images/strongARMTb.png)

**Measurement definitions** (Maestro expressions):

| Quantity | Definition |
|---|---|
| Decision time `t_dec` | From the second rising clock edge (through 0.55 V) to the losing output falling through 0.55 V. The second cycle is used to skip the startup transient. |
| Average power `p_avg` | 1.1 V × |average of the VDD source current| over 1 ns to 5 ns (four full cycles) |

---

## 4. Tail-width sweep (dv = 10 mV)

| `w_tail` | `t_dec` | Average power |
|---|---|---|
| 2 µm | 60.56 ps | 36.87 µW |
| 4 µm | 52.86 ps | 38.18 µW |
| 8 µm | 49.17 ps | 40.39 µW |

- 2 µm to 4 µm: 13% faster, 3.6% more power.
- 4 µm to 8 µm: 7% faster, 5.8% more power.
- Power barely moves because it is dominated by recharging capacitance each cycle rather than by tail current:

$$P_{dyn} \approx f_{clk}\,(2C_P + C_X)\,V_{DD}^2$$

*(Dynamic power: clock rate × switched capacitance × supply squared)*

---

## 5. Input-difference sweep (`w_tail` = 4 µm)

### 5.1 Results

| dv | `t_dec` | Average power |
|---|---|---|
| 10 mV | 54.21 ps | 38.06 µW |
| 3 mV | 65.52 ps | 42.20 µW |
| 1 mV | 75.98 ps | 45.96 µW |
| 300 µV | 86.59 ps | 49.81 µW |
| 100 µV | 95.63 ps | 53.02 µW |

[TODO: add plot, `images/tdec_vs_dv.png` (t_dec versus dv on a log axis).]

### 5.2 Regeneration time constant

On a log axis the decision time is a straight line. The regeneration model gives:

$$t_{dec} \approx \tau \ln\frac{V_{final}}{\Delta V_0}$$

*(Regeneration time: time constant × log of the required gain)*

Each decade of input adds $\tau \ln 10$, so

$$\tau \approx \frac{\Delta t_{decade}}{\ln 10} \approx \frac{20\ \text{ps}}{2.30} \approx 9\ \text{ps}$$

*(Time constant estimated from the slope)*

Between adjacent sweep points the estimate ranges from 8.2 to 9.5 ps.

**Note on the 10 mV point:** the tail sweep read 52.86 ps and this sweep read 54.21 ps. The input common-mode differs by 5 mV (0.605 V versus 0.600 V between the two runs), which accounts for the small shift. Quote the number from the run that matches the stated conditions.

---

## 6. Waveform observations

![Transient response for the input-difference sweep](images/wafeform_STRONGARM.png)

The plot shows `clk` and `outm` for each input difference in the sweep (100 µV to 10 mV, with the results table alongside). As the input shrinks, the loser's falling edge moves later.

- Both outputs start at VDD during reset.
- On the clock rising edge, both fall to about 0.7 V (roughly VDD minus a PMOS threshold). [TODO: check |V_THP| in the model file to confirm.]
- The loser continues to 0 V in about 0.15 ns; the winner recovers to VDD.
- A small bump to about 1.16 V appears when the clock falls, which I attribute to clock feedthrough through the reset PMOS gates (not separately tested).

---

## 7. Tools and how to reproduce

| Tool | Use |
|---|---|
| Cadence Virtuoso (schematic editor) | Circuit entry |
| Maestro (ADE Explorer) with Spectre | Transient simulation, parametric sweeps, measurement expressions |
| FreePDK45 (NCSU kit) | Transistor models |

To reproduce: build `strongarm`, create the symbol, build `strongarm_tb`, add the model file in Maestro, add design variables `w_tail` (default 4u) and `dv` (default 10m), and run the parametric sweeps in Sections 4 and 5.

---

## 8. What went wrong (and what I learned)

| Problem | What happened | Fix / lesson |
|---|---|---|
| Output pins on the wrong terminal | The `outm` and `outp` pins were wired to the body terminals of M4 and M5, not to the output nodes | Checked which square on the symbol is the body; moved the pins |
| Cross-coupling wires shorted the outputs | Both horizontal feedback wires touched both columns, tying `outp` to `outm` | Cut the wires so each reaches only one column; highlighted each net to verify |
| Wrong plotted signal | The `outp` output row pointed at `/outm` | Corrected the net name; named nets in the test bench |
| Duplicate `clk` pins | Three `clk` pins in the schematic produced three clk terminals on the symbol | Edited the pin list so the symbol has one `clk` |
| Floating bodies | Body terminals on every device were initially unconnected | Tied NMOS bodies to ground, PMOS bodies to VDD |

---

## 9. Limitations

- **Schematic-level, nominal corner only.** No process, voltage or temperature corners yet.
- **No mismatch or Monte Carlo.** Input-referred offset has not been measured, so the numbers describe an ideal, matched circuit.
- **No noise simulation.** Transient simulation is noise-free, so there is no probability of a wrong decision at small inputs here.
- **No layout parasitics.** Capacitances are only the device models plus the 5 fF output loads.
- **No output latch.** The outputs are valid only during evaluate; a following SR latch would hold the result.
- **Power covers the VDD supply current only,** not the clock driver.
- **Single operating point for the sweeps:** fixed 1 GHz clock and 0.6 V common mode.

---

## 10. Next steps

- Monte Carlo (or injected threshold-voltage mismatch if the kit has no mismatch statistics) to measure input-referred offset.
- Corner simulation (temperature and supply).
- Add an SR latch and measure the held output.
- Sweep input common-mode and clock frequency.
- Compare the measured $\tau$ against a hand estimate from $C/g_m$.

---

## Open items before publishing (delete this section when done)

- [ ] Put the three screenshots in `images/` with these exact names: `strongARMSchematic.png`, `strongARMTb.png`, `wafeform_STRONGARM.png`.
- [ ] Add a plot of `t_dec` versus `dv` on a log axis (`images/tdec_vs_dv.png`) and link it in Section 5.1.
- [ ] Verify the 0.7 V turning point against the PMOS threshold in the model file.
- [ ] Confirm zero static current with a DC or clock-low current check.
- [ ] Re-run the 10 mV point under identical input conditions in both sweeps, or keep the note in 5.2.
- [ ] Add the GitHub link to the resume once the repo is public.

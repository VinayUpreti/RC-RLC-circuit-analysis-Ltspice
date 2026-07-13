# RC / RLC Circuit Lab — LTspice Study (Week 0 → Week 3)

Four LTspice assignments from a Network Theory / Analog Circuits lab, combined into one document. Each assignment builds on the reasoning and results of the one before it — the connections between them are called out explicitly in each section, along with the CMOS/IC-design relevance of the result.

Roll No. BT23ECE018

## Contents

1. [Week 0 — RC Circuit](#week-0--rc-circuit)
2. [Week 1 — Loading Effect](#week-1--loading-effect)
3. [Week 2 — RLC Circuit with Pulse Input](#week-2--rlc-circuit-with-pulse-input)
4. [Week 3 — Series & Parallel RLC Circuit Analysis](#week-3--series--parallel-rlc-circuit-analysis)
5. [Repo structure](#repo-structure)
6. [Tools used](#tools-used)

---

## Week 0 — RC Circuit

**Aim:** study the transient and frequency-domain behavior of an RC circuit, and how R, C, and temperature affect it.

**Reasoning**

- The capacitor voltage cannot change instantaneously. This single fact governs the whole assignment: charging follows `Vc(t) = Vs(1 − e^(−t/τ))`, discharging follows `Vc(t) = V0 e^(−t/τ)`, with `τ = RC`. After `5τ` the circuit is treated as settled (99.3% of final value).
- For a sinusoidal input (R = 100 kΩ, C = 5 µF, τ = 0.5 s), the output was hand-calculated at four points per cycle (t = π/2, π, 3π/2, 2π) and matched against simulation, for both a zero-offset and a 10 V-offset input. In both cases the exponential transient dies out and the output settles into a phase-shifted, amplitude-reduced version of the input.
- In the frequency domain, Laplace analysis gives the transfer function `H(jω) = 1/(1 + jωRC)`, with cutoff `fc = 1/(2πRC)`. For R = 100 kΩ, C = 5 µF this gives `fc ≈ 0.318 Hz`, confirmed by the simulated −3 dB point. Below `fc` gain ≈ 0 dB; above `fc` gain falls at −20 dB/decade — first-order low-pass behaviour.
- Sweeping R (C fixed) and C (R fixed) confirms `τ` scales linearly with each: larger R or C → slower charge/discharge.
- A temperature-dependent resistor model `R(T) = R_ref[1 + α(T − T_ref)]` was used to check how much `τ` drifts with temperature and with the temperature coefficient α. Both cause a slight shift in the transient response, but the effect is small compared to directly changing R or C — i.e. temperature is a second-order effect on `τ`, not a dominant one.
- Applying a pulse instead of a sinusoid confirms the same charge/discharge law during ON/OFF intervals. When the pulse period is shorter than `5τ`, the capacitor never fully settles within a cycle and the output ramps up gradually across cycles — this observation is the direct motivation for Week 1 and Week 2, where the RC network is driven by a non-ideal source and by digital switching.

**CMOS relevance:** `τ = RC` here is the same equation used in Elmore-delay-based static timing analysis for gate and wire delay. The `fc`/bandwidth result is the same math used to size an ADC's sampling-network settling time relative to the clock period.

**Note on figures:** the original assignment's embedded LTspice screenshots were lost in the source `.docx` (every image reference pointed to the same corrupted 1×1 px placeholder). The plots below reconstruct the same governing equations for the values actually used in the hand calculations (R = 100 kΩ, C = 5 µF → τ = 0.5 s, fc ≈ 0.318 Hz), so the numeric results are preserved even though the original screenshots are not.

| | |
|---|---|
| ![Transient tracking of a sinusoid, with and without DC offset](assets/rc_fundamentals/01_transient_sine_offset.png) | ![Effect of R and C on the time constant](assets/rc_fundamentals/02_time_constant_sweep.png) |

![RC low-pass frequency response, fc = 0.318 Hz](assets/rc_fundamentals/03_frequency_response_bode.png)

---

## Week 1 — Loading Effect

**Aim:** study how connecting a load to a resistive voltage divider changes its output, and how a buffer prevents this.

**Reasoning**

- A 10 V supply feeds a divider R1 = R2 = 10 kΩ, giving Thevenin values `Rth = R1‖R2 = 5 kΩ`, `Vth = 5 V`.
- **Without a buffer**, connecting `RL = 100 Ω` directly: `Vo = Vth·RL/(Rth+RL) = 5×100/5100 ≈ 0.1 V` — the output collapses from 5 V to ~0.1 V because `RL << Rth`. The divider is electrically correct but functionally useless once loaded.
- Sweeping `RL = 100 Ω, 1 kΩ, 5 kΩ, 10 kΩ` shows the output rising toward 5 V as `RL` increases: loading is severe at 100 Ω, still significant at 1 kΩ, borderline at 5 kΩ (`Rth/RL ≈ 1`), and negligible at 10 kΩ (`Rth/RL << 1`). This gives the general rule: **no loading effect requires `RL >> Rth`.**
- **With a buffer** (op-amp voltage follower, `V+ = V−` ⇒ `Vo = Vin`): the op-amp's high input impedance draws negligible current from the divider, and its low output impedance supplies the load current instead. The divider now sees essentially no load, and `Vo` stays at 5 V regardless of `RL` — **provided the required load current stays within the op-amp's output-current capability.** At `RL = 100 Ω` the op-amp would need to source ~50 mA, which exceeds a practical op-amp's output current limit, so the buffered output actually drops to ~2.5 V here too. This is an important caveat: a buffer removes the *impedance-based* loading effect, but not a *current-limited* one.
- The same loading question was then repeated with a non-ideal **voltage source** (`Rint = 1 Ω`) and a **current source** driving `RL`. The voltage source barely sags across the same `RL` sweep because `Rint << RL` in every case. The current source, in contrast, shows `Vo = I×RL` — output voltage scales directly with `RL`, so loading is inherent to a current-source drive and cannot be removed just by increasing `RL`; a current source needs to see a controlled impedance, not a large one.
- Finally, `RL` was made **temperature-dependent**. Without a buffer, the output drifts from ~3.3 V at 25 °C toward 5 V as temperature rises to 200 °C, because the changing load resistance directly changes the divider ratio. With the buffer in place, the output stays at ~5 V across the whole temperature sweep — the buffer isolates the divider from *any* variation in `RL`, whether that variation comes from a fixed mismatch or from a drifting temperature-dependent load.

**Connection to Week 0 → Week 2:** Week 0 treated the RC pair as driven by an ideal source. Week 1 shows what happens once the source is not ideal or the load is not negligible — the same buffer (voltage follower) introduced here to isolate a *resistive* divider from a resistive load is reused in Week 2 to isolate an *RC* network from a pulse source, and the same condition (`Rth >> load` without a buffer, `ro << RL` with one) reappears there.

**CMOS relevance:** the divider-plus-buffer structure here is the same reasoning used to justify buffer/driver insertion for any weak or high-impedance node on a chip (bandgap reference buffering, bias-voltage distribution, sensor-output buffering). The current-limited buffer case is the same effect that limits how much capacitive/resistive load a standard-cell buffer or op-amp output stage can drive before its output droops — i.e. driver sizing / fan-out limits in physical design.

| Schematic (no buffer) | RL sweep setup |
|---|---|
| ![Divider without buffer](assets/loading_effect/01_divider_no_buffer_schematic.png) | ![Resistor sweep setup](assets/loading_effect/02_resistor_sweep_setup.png) |

![Transient response, no buffer: output collapses as RL drops](assets/loading_effect/03_no_buffer_transient_RL_sweep.png)

| Schematic (with buffer) | Transient response, buffered |
|---|---|
| ![Divider with buffer](assets/loading_effect/04_divider_with_buffer_schematic.png) | ![Transient response with buffer](assets/loading_effect/05_with_buffer_transient_RL_sweep.png) |

| Voltage-source loading schematic | Current-source loading schematic |
|---|---|
| ![Voltage source loading](assets/loading_effect/06_voltage_source_loading_schematic.png) | ![Current source loading](assets/loading_effect/07_current_source_loading_schematic.png) |

| Voltage-source loading response | Current-source loading response |
|---|---|
| ![Voltage source loading transient](assets/loading_effect/08_voltage_source_loading_transient.png) | ![Current source loading transient](assets/loading_effect/09_current_source_loading_transient.png) |

| Temp-dependent load, no buffer | Temp-dependent load, with buffer |
|---|---|
| ![Temp dependent load schematic, no buffer](assets/loading_effect/10_temp_dependent_load_no_buffer_schematic.png) | ![Temp dependent load schematic, with buffer](assets/loading_effect/11_temp_dependent_load_with_buffer_schematic.png) |

| Response vs. temperature, no buffer | Response vs. temperature, with buffer |
|---|---|
| ![Temp sweep, no buffer](assets/loading_effect/12_temp_sweep_no_buffer_transient.png) | ![Temp sweep, with buffer](assets/loading_effect/13_temp_sweep_with_buffer_transient.png) |

---

## Week 2 — RLC Circuit with Pulse Input

**Aim:** study RC transient behavior under pulsed (rather than sinusoidal) voltage and current sources, the role of a buffer, and a MOSFET-switched RC path.

**Reasoning**

- First-order RC/RL step response is unified as `v(t) = v(∞) + [v(0⁺) − v(∞)]e^(−t/τ)`, with `τ = RC` for an RC network and `τ = L/R` for an RL network — same governing form as Week 0, just written generally.
- **Voltage pulse into a bare RC network:** pulse period set to ≈ 2×(5τ) so a full charge/discharge cycle is visible. Simulation matches the hand-derived exponential charge/discharge equations. In the degenerate case `R = 0`, `τ → 0`, so the output tracks the input instantaneously and the current becomes an impulsive spike at each edge (`i = C dv/dt`, `dv/dt → ∞` for an ideal step) — physically unrealizable at infinite magnitude, but the direction of the effect (very large transient current at fast switching edges) is real.
- **Current pulse into a bare RC network:** a constant current into a capacitor gives linear (ramp) charging, `V(t) = (I/C)t`, not exponential — because `i = C dV/dt = const`. Repeated pulses build a staircase waveform. With `R = 0`, the output equals the capacitor voltage directly and the staircase is even cleaner, since there's no resistor drop to add.
- **Buffer (voltage follower) inserted between source and RC network**, extending the Week 1 result: without the buffer, the source must supply whatever current the RC network needs, loading the source. With the buffer, the op-amp draws negligible input current and supplies the load current from its own supply — the RC output is essentially unchanged, but the current now drawn from the original source drops sharply. This was shown for both the voltage-pulse and current-pulse case; for the current-pulse case specifically, the current first develops a voltage at the high-impedance buffer input (`V+ = I×Rin`), and the buffer reproduces that voltage at its low-impedance output, so `Vout ≈ I(t)×Rin` and the RC network then behaves as if voltage-driven (exponential), not current-driven (linear).
- **MOSFET-gated discharge path (assignment question):** an RC network whose discharge path is opened by a MOSFET switch, driven by a separate digital pulse. When the gate signal goes high, the MOSFET turns on and adds a low-resistance discharge path, changing the network's effective `τ` mid-simulation. Simulation shows the expected exponential discharge starting exactly when the gate pulse goes high, and re-charging once it goes low.
- A companion RL switching circuit (inductor current interrupted by a switch) reinforces the same idea from the dual side: opening the switch forces a sudden voltage spike (inductor opposing the change in current), followed by exponential decay with `τ = L/R`.

**Connection to Week 1:** the buffer analysis here is the direct extension of Week 1's buffered voltage divider — same isolation mechanism (`ro << RL` / negligible buffer input current), now applied to a *dynamic* (pulsed) rather than *static* (DC) load, and to both voltage-pulse and current-pulse sources.

**CMOS relevance:** the buffer stage here is functionally what a CMOS driver/inverter chain does — isolates a weak or high-impedance node from a capacitive load, which is the justification for repeater/buffer insertion on long interconnects. The MOSFET-gated RC path is the same structure as a pass-transistor/transmission-gate sampling switch, e.g. in a sample-and-hold or switched-capacitor circuit, where the switch's on-resistance sets the acquisition time constant. The R = 0 current-spike case is the same mechanism behind dI/dt (simultaneous switching) noise on a digital supply rail. Current-pulse → linear ramp is the same principle used in a charge pump or in a ramp-based (single/dual-slope) ADC.

| Schematic | Transient response |
|---|---|
| ![RC circuit with voltage pulse](assets/rlc_pulse_buffer/01_rc_voltage_pulse_schematic.png) | ![Transient response — voltage pulse](assets/rlc_pulse_buffer/02_rc_voltage_pulse_transient.png) |

![RC circuit with R=0: instantaneous tracking + current spikes](assets/rlc_pulse_buffer/03_rc_voltage_pulse_zero_R_transient.png)

| Schematic | Transient response |
|---|---|
| ![RC circuit with current pulse](assets/rlc_pulse_buffer/04_rc_current_pulse_schematic.png) | ![Staircase charging under current pulse](assets/rlc_pulse_buffer/05_rc_current_pulse_transient.png) |

| Voltage-pulse buffering schematic | Current-pulse buffering schematic |
|---|---|
| ![With/without buffer schematics](assets/rlc_pulse_buffer/06_buffer_schematics_voltage_pulse.png) | ![With/without buffer schematics, current pulse](assets/rlc_pulse_buffer/08_buffer_schematics_current_pulse.png) |

| Buffer effect — voltage pulse | Buffer effect — current pulse |
|---|---|
| ![Buffer effect on RC response — voltage pulse](assets/rlc_pulse_buffer/07_buffer_effect_voltage_pulse.png) | ![Buffer effect on RC response — current pulse](assets/rlc_pulse_buffer/09_buffer_effect_current_pulse.png) |

| MOSFET-gated discharge path | Resulting transient response |
|---|---|
| ![MOSFET-switched RC schematic](assets/rlc_pulse_buffer/10_mosfet_switched_rc_schematic.png) | ![MOSFET-switched RC transient response](assets/rlc_pulse_buffer/11_mosfet_switched_rc_transient.png) |

| RL switching schematic | RL switching transient (voltage spike + decay) |
|---|---|
| ![RL switch schematic](assets/rlc_pulse_buffer/12_rl_switch_schematic.png) | ![RL switch transient response](assets/rlc_pulse_buffer/13_rl_switch_transient.png) |

---

## Week 3 — Series & Parallel RLC Circuit Analysis

**Aim:** study the transient and resonant behavior of series and parallel RLC circuits.

**Reasoning**

- Adding a second energy-storage element (inductor, alongside the Week-0/2 capacitor) turns the governing equation from first-order to second-order — the circuit can now oscillate, which a single-energy-storage RC/RL circuit structurally cannot.
- **Series RLC, DC step input:** shows decaying oscillations (underdamped step response) — energy sloshes between L and C while R dissipates a little each cycle, settling to the DC steady-state value.
- **Series RLC, AC input:** only a brief transient appears before the circuit settles into forced sinusoidal steady state, with L and C developing a phase-shifted voltage relative to the source — a continuously driven source doesn't let the circuit ring at its own natural frequency the way a step does.
- **Series RLC, AC sweep / resonance:** at `f0 = 1/(2π√LC)`, inductive and capacitive reactance cancel, impedance is minimum (purely resistive), current and hence output voltage peak, and power factor hits unity. Hand calculation gives `f0 ≈ 1.59 kHz`; simulation gives `≈ 1.58 kHz`. From the −3 dB bandwidth, `Q = f0/BW ≈ 10` (theory and simulation agree closely) — the series circuit is a moderate-selectivity **voltage amplifier at resonance** (voltage across L and C can exceed the source voltage).
- **Parallel RLC, transient and resonance:** the dual topology flips the conclusions — minimum admittance (maximum impedance) at resonance, so source current is minimized while large currents circulate internally between L and C. This makes the parallel circuit a **current amplifier** and a **rejector** of source current at resonance, as opposed to the series circuit's role as an **acceptor**. Measured `Q ≈ 69` here is well below the ideal `Q ≈ 1000` from theory — far more sensitive to loading than the series case, since any additional current path directly reduces the effective parallel resistance and increases damping.

**Connection to earlier weeks:** this is the same first-order reasoning from Week 0 (charge/discharge, time constant, cutoff frequency) extended to a second energy-storage element — resonance and oscillation are what a first-order RC circuit cannot show, but a second-order RLC circuit can. The current-source-driven parallel RLC circuit (branch currents, source loading by a reactive network) is also a direct continuation of the current-source loading behavior studied in Week 1.

**CMOS relevance:** the parallel RLC tank here is the same structure as an on-chip LC tank (spiral inductor + MOM/varactor capacitor), the resonant core of an LC-VCO inside a PLL. The measured Q maps directly to phase noise: a tank that's easier to load down (as observed here) has lower Q and hence worse phase noise, which is why loading sensitivity matters in real VCO design. The series-RLC voltage-amplification-at-resonance result is the same principle behind LNA input/output matching networks and peaking inductors used to extend amplifier bandwidth. Underdamped ringing on a DC step is what a real power-delivery network or poorly terminated high-speed interconnect does when parasitic inductance resonates with decoupling/load capacitance — the mechanism behind supply-rail ringing and signal-integrity overshoot.

| DC-step schematic | AC schematic |
|---|---|
| ![Series RLC, DC input](assets/rlc_resonance/01_series_rlc_dc_schematic.png) | ![Series RLC, AC input](assets/rlc_resonance/02_series_rlc_ac_schematic.png) |

| Underdamped ringing (DC step) | Forced sinusoidal steady state (AC) |
|---|---|
| ![Series RLC transient, DC step, decaying oscillation](assets/rlc_resonance/03_series_rlc_dc_transient.png) | ![Series RLC transient, AC excitation](assets/rlc_resonance/04_series_rlc_ac_transient.png) |

| AC-analysis schematic | Resonance peak in swept response |
|---|---|
| ![Series RLC schematic for AC analysis](assets/rlc_resonance/05_series_rlc_ac_analysis_schematic.png) | ![Series RLC resonance response, peak near 1.58 kHz](assets/rlc_resonance/06_series_rlc_resonance_response.png) |

![Zoomed magnitude/phase at resonance](assets/rlc_resonance/07_series_rlc_resonance_zoom.png)
![Power delivered vs. frequency, peak at resonance](assets/rlc_resonance/08_series_rlc_power_vs_freq.png)

| Current-source-driven schematic | Voltage-source-driven schematic |
|---|---|
| ![Parallel RLC, current source](assets/rlc_resonance/09_parallel_rlc_current_source_schematic.png) | ![Parallel RLC, voltage source](assets/rlc_resonance/10_parallel_rlc_voltage_source_schematic.png) |

| Decaying oscillation (current source) | Branch-current phase relationships (voltage source) |
|---|---|
| ![Parallel RLC transient, current source](assets/rlc_resonance/11_parallel_rlc_transient_current_source.png) | ![Parallel RLC transient, voltage source, phase relationships](assets/rlc_resonance/12_parallel_rlc_transient_voltage_source.png) |

| AC-analysis schematic | Sharp resonance peak (rejector behavior) |
|---|---|
| ![Parallel RLC schematic for AC analysis](assets/rlc_resonance/13_parallel_rlc_ac_schematic.png) | ![Parallel RLC resonance response, sharp peak near 15.85 kHz](assets/rlc_resonance/14_parallel_rlc_resonance_response.png) |

![Zoomed admittance/phase at resonance](assets/rlc_resonance/15_parallel_rlc_resonance_zoom.png)

---

## Repo structure

```
.
├── README.md
└── assets/
    ├── rc_fundamentals/        (Week 0 — RC circuit)
    ├── loading_effect/         (Week 1 — Loading effect)
    ├── rlc_pulse_buffer/       (Week 2 — RC + pulse + buffer + MOSFET)
    └── rlc_resonance/          (Week 3 — Series & Parallel RLC)
```

## Tools used

- **LTspice** — all transient and AC simulations (Weeks 1, 2, 3 figures are original LTspice screenshots).
- **Python / matplotlib** — regenerated Week 0 figures, reconstructed from the assignment's own hand-derived equations after the original LTspice screenshots were lost to a corrupted image reference in the source document.
- Hand calculations (KVL/KCL, Thevenin equivalents, Laplace-domain transfer functions, exponential and resonance formulas) underpin every simulated result and are summarized in each section above.

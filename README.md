# RC / RLC Circuit Lab — LTspice Study (Week 0 → Week 3)

Four LTspice assignments from a Network Theory / Analog Circuits lab, combined into one record. Each week is kept in its original lab-report structure — **Aim → Theory → Calculations → Simulation → Observation → Conclusion** — and each week closes with an **Applications & Relevance** section connecting the result to CMOS design, SRAM, ADCs, and filters, with the reasoning for each connection spelled out rather than just asserted.


## Contents

1. [Week 0 — RC Circuit](#week-0--rc-circuit)
2. [Week 1 — Loading Effect](#week-1--loading-effect)
3. [Week 2 — RLC Circuit with Pulse Input](#week-2--rlc-circuit-with-pulse-input)
4. [Week 3 — Series & Parallel RLC Circuit Analysis](#week-3--series--parallel-rlc-circuit-analysis)
5. [Repo structure](#repo-structure)
6. [Tools used](#tools-used)

---

## Week 0 — RC Circuit

**Aim:** to study the behaviour of an RC circuit by simulation in LTspice.

**Objectives**
- Study the transient behaviour of an RC circuit at different frequencies.
- Study the frequency response of an RC circuit by AC analysis.
- Study the effect of different R and C values on the time constant.
- Study the effect of a pulse input on an RC circuit.

### Theory

- **Time constant:** `τ = RC`. This is the time for the capacitor voltage to reach ~63.2% of its target value while charging, or fall to ~36.8% while discharging. After `5τ` the circuit is treated as having reached steady state.
- **Transient response:** charging `Vc(t) = Vs(1 − e^(−t/τ))`, discharging `Vc(t) = V0 e^(−t/τ))`.
- **AC / frequency response:** capacitive reactance `Xc = 1/(2πfC)`; cutoff frequency (where `R = Xc`) is `fc = 1/(2πRC)`.
- **Thermal effect:** a resistor's value with temperature is modelled as `R(T) = R_ref[1 + α(T − T_ref)]`, so any temperature change causes a small drift in `τ`.

### Part 1 — Transient response at different frequencies

**Given:** R = 100 kΩ, C = 5 µF ⇒ `τ = RC = 0.5 s = 500 ms`. Input: `Vin(t) = 5 sin(ωt)`, ω = 1 rad/s (and a second case with a 10 V DC offset).

**Calculations — Voffset = 0 V**

`Vout(t) = Vin(t)[1 − e^(−t/τ)] = 5 sin(t)[1 − e^(−t/0.5)]`, capacitor initially discharged (`Vout(0) = 0`).

| t | Vin | Vout (calculated) |
|---|---|---|
| π/2 | 5 V | ≈ 4.73 V |
| π | 0 V | ≈ 0 V |
| 3π/2 | −5 V | ≈ −4.99 V |
| 2π | 0 V | ≈ 0 V |

**Calculations — Voffset = 10 V**

`Vin(t) = 10 + 5 sin(t)`, `Vout(t) = (10 + 5 sin(t))[1 − e^(−t/0.5)]`.

| t | Vin | Vout (calculated) |
|---|---|---|
| π/2 | 15 V | ≈ 14.19 V |
| π | 10 V | ≈ 9.98 V |
| 3π/2 | 5 V | ≈ 4.99 V |
| 2π | 10 V | ≈ 10.00 V |

As `t` increases the exponential transient term decays toward zero, so the output settles into the sinusoidal input shape (shifted by the DC offset where present).

**Observation:** the simulated transient matches the hand calculations in both cases. During the positive half-cycle, when `Vin > Vc`, the capacitor charges; during the negative half-cycle, when `Vin < Vc`, current reverses and the capacitor discharges. Sweeping input frequency (0.1 Hz, 0.3 Hz, 1 kHz) shows the output tracking the input closely at low frequency (0.1 Hz, 0.3 Hz) and progressively attenuated as frequency rises, dropping substantially by 1 kHz.

**Conclusion**
- Without offset: the RC circuit passes low-frequency signals and attenuates high-frequency ones — the output amplitude falls as frequency increases, due to the capacitor's filtering action.
- With offset: the same low-pass behaviour is observed, but the waveform is shifted by the DC offset; higher-frequency components are still damped while the DC component passes through unattenuated.

| | |
|---|---|
| ![Transient tracking of a sinusoid, with and without DC offset](assets/rc_fundamentals/01_transient_sine_offset.png) | ![Effect of R and C on the time constant](assets/rc_fundamentals/02_time_constant_sweep.png) |

### Part 2 — Frequency response by AC analysis

**Calculations** (output taken across C, R = 100 kΩ, C = 5 µF):

```
Xc = 1/(Cs)
KVL:  V(s) − I(s)R − I(s)/(Cs) = 0  ⇒  I(s) = V(s) / (R + 1/(Cs))
Vo(s) = Xc·I(s) = V(s) / (1 + RCs)
H(s)  = Vo(s)/Vi(s) = 1 / (1 + RCs)

s = jω:  H(jω) = 1 / (1 + jRCω)
|H(jω)| = 1 / √(1 + (RCω)²)
Gain(dB) = −10 log10(1 + (RCω)²)

Cutoff condition: |H(jω)| = 1/√2 ⇒ Gain = −3 dB
   −3 = −10 log10(1 + (RCω)²)  ⇒  (RCω)² ≈ 1  ⇒  ωc = 1/RC
   fc = ωc/2π = 1/(2πRC)  →  fc = 0.318 Hz  (for R=100kΩ, C=5µF)

BW = fc − 0 = 0.318 Hz;  τ = RC  ⇒  fc = 1/(2πτ),  BW ∝ 1/τ
ω << ωc: |H| ≈ 1, Gain ≈ 0 dB
ω >> ωc: Gain falls at −20 dB/decade
```

**Observation:** the simulated AC sweep confirms the −3 dB gain occurs at `fc ≈ 0.317 Hz`, matching the hand calculation.

**Conclusion:** the RC circuit behaves as a first-order low-pass filter. Gain stays close to 0 dB well below `fc`, falls to −3 dB exactly at `fc = 1/(2πRC)`, and falls at approximately −20 dB/decade beyond it — matching the expected first-order roll-off.

![RC low-pass frequency response, fc = 0.318 Hz](assets/rc_fundamentals/03_frequency_response_bode.png)

### Part 3 — Effect of R, C, and temperature on the time constant

**Reasoning:** with C fixed, increasing R restricts current into the capacitor, so it takes longer to charge/discharge (`τ` increases); decreasing R has the opposite effect. With R fixed, increasing C means more charge must be stored/released for the same voltage change, so `τ` increases; decreasing C reduces `τ`. A resistor's temperature dependence, `R(T) = R_ref[1 + α(T−T_ref)]`, was also swept, once holding α constant while varying T, and once holding T constant while varying α.

**Conclusion**
1. **Resistance:** τ = RC, so increasing R increases τ (slower response); decreasing R decreases τ (faster response).
2. **Capacitance:** increasing C increases τ; decreasing C decreases τ — the same proportional relationship.
3. **Temperature:** since `τ = RC` and `R` drifts only slightly with `T` for realistic α, the simulation shows even large temperature swings cause only a small change in the RC response — temperature is a **second-order** effect on `τ` compared to directly changing R or C.
4. **Temperature coefficient (α):** a larger α means resistance (and hence τ) is more sensitive to temperature; simulation confirms higher α values slightly increase τ and slow the transient response further.

### Part 4 — Effect of a pulse input

**Conclusion**
1. During the ON time of the pulse, the capacitor charges per `Vout(t) = Vin(1 − e^(−t/RC))`.
2. During the OFF time (`Vin = 0`), the capacitor discharges per `Vout(t) = V0 e^(−t/RC)`.
3. Because `τ = RC` is comparable to or larger than the pulse period in this case, the capacitor cannot fully charge or discharge within a single cycle, so the output ratchets upward gradually over multiple cycles rather than reaching a fixed steady-state swing immediately.
4. The simulation reproduces this behaviour, confirming the theoretical transient response for a pulse input.

> **Note on figures:** the original assignment's embedded LTspice screenshots were lost in the source `.docx` (every image reference pointed to the same corrupted 1×1 px placeholder). The plots above reconstruct the governing equations at the exact values used in the hand calculations (R = 100 kΩ, C = 5 µF), so the numeric results (τ = 0.5 s, fc ≈ 0.318 Hz) are preserved even though the original screenshots are not.

### Applications & Relevance

- **CMOS gate/wire delay:** every logic gate driving the next gate's input capacitance (plus wire capacitance) behaves as the same `τ = RC` charging problem studied here. This is exactly the basis of the **Elmore delay model** used in static timing analysis (STA) — a wire is modelled as a distributed RC ladder, and the same `Vc(t) = Vs(1−e^{-t/τ})` equation is used to estimate 50%-point propagation delay.
- **SRAM:** during a read operation, the bitline capacitance is discharged through the access transistor and the cell's pull-down path — an RC discharge event with exactly the form derived in Part 1. The sense amplifier's strobe timing is set relative to this bitline `τ`, so the RC settling analysis here is directly the same analysis used to decide when it is safe to fire the sense amp in an SRAM read.
- **ADC:** an ADC's front-end sample-and-hold network (switch resistance + hold capacitor) is an RC network, and its acquisition time must satisfy the same "`5τ` for settling" rule used in Part 1 to reach the required resolution before the switch opens. The Part 2 result (`fc = 1/(2πRC)`) is also literally the design equation for the **anti-aliasing filter** placed before an ADC's sampling stage.
- **Filters:** the RC network studied here *is* the simplest possible analog filter — a first-order low-pass. The −3 dB point and −20 dB/decade roll-off derived in Part 2 are the baseline every higher-order filter (Sallen-Key, multiple-feedback, ladder filters) is built up from.

---

## Week 1 — Loading Effect

**Aim:** to study the loading effect by simulation in LTspice.

**Objectives**
- Study transient behaviour without a buffer (loading effect).
- Study transient behaviour using a buffer (reducing loading effect).
- Study transient behaviour with voltage-source loading vs. current-source loading.
- Study the effect of a temperature-dependent load on a voltage divider, with and without a buffer.

### Theory

In a purely resistive network, voltage and current are set by the resistor values. Connecting a load changes the voltage distribution — this is the **loading effect**. A practical voltage source has internal resistance, so a connected load divides voltage between that internal resistance and the load. A current source instead forces a fixed current, so the load voltage depends directly on the load's resistance. A **buffer** (high input impedance, low output impedance) isolates a divider or source from a load and prevents this effect.

### Case 1 — Without a buffer (direct loading)

**Calculation:** divider R1 = R2 = 10 kΩ from a 10 V supply.

```
Rth = R1‖R2 = 5 kΩ,  Vth = 5 V

With RL = 100 Ω:
Vo = Vth · RL/(Rth+RL) = 5 × 100/(5000+100) ≈ 0.098 V ≈ 0.1 V
```

**Conclusion:** the output collapses from 5 V to ≈ 0.1 V because `RL << Rth`. The load draws excessive current and disturbs the divider ratio; the circuit is electrically correct but functionally unreliable once loaded.

**Simulation — RL swept (100 Ω, 1 kΩ, 5 kΩ, 10 kΩ):** the output rises toward 5 V as `RL` increases — heavy loading at 100 Ω, still significant at 1 kΩ, borderline at 5 kΩ (`Rth/RL ≈ 1`), and negligible at 10 kΩ (`Rth/RL << 1`). **General condition for no loading effect (no buffer): `RL >> Rth`.**

| Schematic (no buffer) | RL sweep setup |
|---|---|
| ![Divider without buffer](assets/loading_effect/01_divider_no_buffer_schematic.png) | ![Resistor sweep setup](assets/loading_effect/02_resistor_sweep_setup.png) |

![Transient response, no buffer: output collapses as RL drops](assets/loading_effect/03_no_buffer_transient_RL_sweep.png)

### Case 2 — With a buffer (voltage follower)

**Configuration:** divider output → op-amp non-inverting input; op-amp output fed back to inverting input (unity-gain follower). Since `V+ = V−`, `Vo = Vin = 5 V`.

**Reasoning:** the op-amp's very high input impedance draws negligible current from the divider, and its low output impedance supplies whatever current the load needs, from its own supply. **General condition for no loading effect (with buffer): `ro << RL`.**

**Observation:** for RL = 1 kΩ, 5 kΩ, 10 kΩ the output stays close to the expected 5 V. But at RL = 100 Ω the output drops to ≈ 2.5 V — not because of divider loading (the buffer already removed that), but because the op-amp would need to source ≈ 50 mA, which exceeds a practical op-amp's output current capability, forcing it into current limiting.

**Conclusion:** a buffer removes the *impedance-based* loading effect of the divider, but it cannot overcome the *output-current limitation* of a real op-amp — the two are separate failure modes.

| Schematic (with buffer) | Transient response, buffered |
|---|---|
| ![Divider with buffer](assets/loading_effect/04_divider_with_buffer_schematic.png) | ![Transient response with buffer](assets/loading_effect/05_with_buffer_transient_RL_sweep.png) |

### Case 3 — Voltage-source loading vs. current-source loading

**Observation:** with a non-ideal voltage source (`Rint = 1 Ω`) driving the same `RL` sweep, the output stays close to 10 V for every value of RL, dropping only slightly at RL = 100 Ω — because `Rint << RL` throughout (`Rint/RL << 1`). With a current source instead, the output changes significantly with RL, since `Vo = I × Req` depends directly on the load — the loading effect here cannot be removed just by increasing RL; it is inherent to a current-source drive.

| Voltage-source loading schematic | Current-source loading schematic |
|---|---|
| ![Voltage source loading](assets/loading_effect/06_voltage_source_loading_schematic.png) | ![Current source loading](assets/loading_effect/07_current_source_loading_schematic.png) |

| Voltage-source loading response | Current-source loading response |
|---|---|
| ![Voltage source loading transient](assets/loading_effect/08_voltage_source_loading_transient.png) | ![Current source loading transient](assets/loading_effect/09_current_source_loading_transient.png) |

### Case 4 — Temperature-dependent load

**Observation — without buffer:** as `RL(T)` changes with temperature, the divider ratio changes with it: output is ≈ 3.3 V at 25 °C and gradually rises toward 5 V as temperature increases to 50 °C, 100 °C, 150 °C, 200 °C.

**Observation — with buffer:** output stays at ≈ 5 V across the entire temperature sweep — the buffer isolates the divider from *any* change in RL, whether from a fixed mismatch or a drifting temperature-dependent load.

| Temp-dependent load, no buffer | Temp-dependent load, with buffer |
|---|---|
| ![Temp dependent load schematic, no buffer](assets/loading_effect/10_temp_dependent_load_no_buffer_schematic.png) | ![Temp dependent load schematic, with buffer](assets/loading_effect/11_temp_dependent_load_with_buffer_schematic.png) |

| Response vs. temperature, no buffer | Response vs. temperature, with buffer |
|---|---|
| ![Temp sweep, no buffer](assets/loading_effect/12_temp_sweep_no_buffer_transient.png) | ![Temp sweep, with buffer](assets/loading_effect/13_temp_sweep_with_buffer_transient.png) |

### Overall Conclusion

Without a buffer, the output is highly sensitive to both load resistance and temperature-driven load variation, making the divider unreliable once anything is connected to it. With a buffer, the divider is effectively isolated from the load, and the output stays constant regardless of load resistance or temperature changes — subject only to the buffer's own output-current limits.

### Applications & Relevance

- **CMOS:** a resistor-divider or bandgap-derived reference node inside an IC is exactly this circuit — it must be buffered before being routed anywhere current is drawn, otherwise the reference voltage itself sags under load. This is the standard justification for inserting a **unity-gain buffer stage** between a bias/reference generator and the circuit blocks it feeds.
- **SRAM:** a bitline being read is a high-impedance node that must not be loaded down by the sensing circuitry, for the same reason the divider here must not be loaded by RL — this is why sense amplifiers are designed to present a high input impedance to the bitline. Conversely, a wordline driver must behave like the buffer here: low enough output impedance to charge the wordline capacitance quickly across the whole row without significant IR drop.
- **ADC:** a resistor-string (R-2R or divider-based) reference network, exactly like the one simulated here, needs a buffer before it feeds an ADC's reference input — otherwise the ADC's sampling switch loading the reference node shifts the effective reference voltage, directly corrupting conversion accuracy. The same reasoning applies to buffering the analog input signal itself before the ADC's sampling capacitor.
- **Filters:** cascading two passive RC (or RLC) filter stages back-to-back changes the effective transfer function of the first stage, because the second stage's input impedance loads the first stage's output — exactly the `RL` loading a divider's output here. This is why active filter topologies (e.g. Sallen-Key) insert an op-amp buffer between stages: to reproduce the intended per-stage frequency response without one stage loading the next.

---

## Week 2 — RLC Circuit with Pulse Input

**Aim:** to study RLC circuits by simulation in LTspice.

**Objectives**
- Study the transient behaviour of an RC circuit with a voltage pulse and a current pulse.
- Study the role of a buffer in an RC circuit under voltage-pulse and current-pulse excitation.
- Work through assignment questions by hand calculation and simulation.

### Theory

A first-order circuit's step/pulse response is written in unified form:

```
v(t) = v(∞) + [v(0⁺) − v(∞)] e^(−t/τ)
i(t) = i(∞) + [i(0⁺) − i(∞)] e^(−t/τ)
```

with `τ = RC` for an RC network and `τ = L/R` for an RL network (found by removing the storage element and finding the equivalent resistance seen by it). This single unified form covers charging/discharging voltage and current for both RC and RL networks without solving each case's differential equation separately.

### A — Voltage pulse into a bare RC network

**Setup:** pulse period ≈ 2×(5τ), so a full charge/discharge cycle is visible per period.

**Observation:** the simulated behaviour matches the hand-derived charging/discharging equations. When the pulse goes high, capacitor voltage (blue) rises exponentially toward the input, nearing steady state since the pulse width is close to `5τ`; current (red) peaks then decays exponentially to zero. When the pulse goes low, the capacitor discharges exponentially toward zero and current reverses sign, again decaying exponentially from a negative peak.

**R = 0 case:** with no resistance, `τ → 0`, so output voltage (green) tracks the input instantaneously with no exponential shape, while current (blue) shows very sharp spikes at each edge. Since `i = C(dv/dt)` and `dv/dt` is very large at an ideal step edge, the current spikes are large — in a real circuit, parasitic resistance always limits this to a finite value.

**Conclusion:** simulation matches the hand-derived first-order transient equations. Because the pulse duration is close to `5τ`, the capacitor nearly reaches steady state on both the charge and discharge half-cycles, validating the analytical assumptions.

| Schematic | Transient response |
|---|---|
| ![RC circuit with voltage pulse](assets/rlc_pulse_buffer/01_rc_voltage_pulse_schematic.png) | ![Transient response — voltage pulse](assets/rlc_pulse_buffer/02_rc_voltage_pulse_transient.png) |

![RC circuit with R=0: instantaneous tracking + current spikes](assets/rlc_pulse_buffer/03_rc_voltage_pulse_zero_R_transient.png)

### B — Current pulse into a bare RC network

**Observation:** with a constant current pulse, capacitor voltage rises **linearly** during the ON period (`i = C dV/dt = const`), while the resistor develops a fixed `V = IR` drop for that interval. During OFF, current and resistor drop go to zero, but capacitor voltage holds — no discharge path — producing flat regions and, cycle over cycle, a staircase waveform. With `R = 0`, the same linear ramp appears, but now the output voltage equals the capacitor voltage directly, since there is no resistor drop to add.

**Conclusion:** an RC network under a voltage pulse shows exponential charge/discharge (set by `τ = RC`); the same network under a current pulse shows linear, staircase-like charging instead, because the governing law switches from `V = V_s(1-e^{-t/\tau})` to `V = (I/C)t`. With `R = 0`, transient behaviour disappears for the voltage-pulse case (instantaneous tracking) but the current-pulse case still shows continuous linear accumulation — resistance is what makes an RC network's response "look like RC" at all; without it the response is either instantaneous or purely integrating.

| Schematic | Transient response |
|---|---|
| ![RC circuit with current pulse](assets/rlc_pulse_buffer/04_rc_current_pulse_schematic.png) | ![Staircase charging under current pulse](assets/rlc_pulse_buffer/05_rc_current_pulse_transient.png) |

### C — Role of the buffer

**Observation — voltage pulse:** without a buffer, the source directly drives the RC network and must supply the load current itself, causing loading and slight distortion. With a buffer inserted, current drawn from the input source becomes very small while the RC network's output is essentially unchanged — the required current is now supplied by the buffer's own power rails, and the input source only sets the voltage level.

**Observation — current pulse:** without a buffer, the current source must develop whatever voltage is needed to maintain its constant current through the RC network, which can become large — and since a constant current is charging the capacitor, its voltage rises linearly. With a buffer, the current source instead sees the buffer's high input impedance, so it settles at a lower voltage while current stays constant; the RC network is now driven by the buffer's low-impedance output and shows the usual exponential charge/discharge instead of a linear ramp.

**Calculation (buffer, current-pulse case):** for the op-amp voltage follower, `Vin_diff = V+ − V− ≈ 0` (since `Vout ≈ V+ = V−`). The current source sees only the buffer's input resistance `Rin = 100 MΩ` (op-amp draws ~0 input current), so by KCL:

```
I(t) = V+ / Rin  ⇒  V+ = I(t) × Rin,  Vout ≈ V+ = I(t) × Rin
Vcs(t) = I(t) × Rin   (voltage across the current source)
```

This voltage then drives the RC network through the buffer. KCL at the capacitor node with `Vout = I(t)×Rin`:

```
(Vout − Vc)/R = C·dVc/dt
⇒ dVc/dt + Vc/(RC) = I(t)·Rin /(RC)
⇒ Vc(t) = I0·Rin·(1 − e^(−t/RC))     (positive pulse interval)
```

So the current pulse first develops a voltage at the buffer's high-impedance input node, the buffer reproduces that voltage at low output impedance, and the RC network then responds as if voltage-driven (exponential), not current-driven (linear).

**Conclusion:** a buffer isolates the source from the RC network in both the voltage-pulse and current-pulse case, preventing loading and preserving the input signal. For a current-pulse source specifically, the buffer converts a current-defined input into a stable, low-impedance voltage drive, so the RC network sees normal exponential behaviour instead of linear ramping, while the voltage across (and power drawn from) the original current source is reduced.

| Voltage-pulse buffering schematic | Current-pulse buffering schematic |
|---|---|
| ![With/without buffer schematics](assets/rlc_pulse_buffer/06_buffer_schematics_voltage_pulse.png) | ![With/without buffer schematics, current pulse](assets/rlc_pulse_buffer/08_buffer_schematics_current_pulse.png) |

| Buffer effect — voltage pulse | Buffer effect — current pulse |
|---|---|
| ![Buffer effect on RC response — voltage pulse](assets/rlc_pulse_buffer/07_buffer_effect_voltage_pulse.png) | ![Buffer effect on RC response — current pulse](assets/rlc_pulse_buffer/09_buffer_effect_current_pulse.png) |

### D — Assignment questions: MOSFET-gated RC path, and an RL switching circuit

**MOSFET-gated RC discharge path.** Input `vin(t)` is a pulse from 0 V to 5 V between 10 ms and 20 ms. Before 10 ms the capacitor sits at steady state (~5 V) via a DC source and resistor.

**Observation:** at t = 10 ms, `vin` going high turns the MOSFET ON, opening an additional 20 kΩ discharge path, so the capacitor discharges exponentially and the output drops rapidly (with a slight undershoot from the sudden switching). At t = 20 ms, `vin` returns low, the MOSFET turns OFF, the extra discharge path is removed, and the capacitor recharges exponentially back toward 5 V.

**Conclusion:** the MOSFET effectively controls the charging/discharging path of the capacitor, producing exponential decay and rise exactly as expected; the small undershoot is a switching artifact, but the overall behaviour matches the theoretical RC dynamics — and the circuit's *effective τ changes mid-simulation* depending on whether the MOSFET path is active.

| MOSFET-gated discharge path | Resulting transient response |
|---|---|
| ![MOSFET-switched RC schematic](assets/rlc_pulse_buffer/10_mosfet_switched_rc_schematic.png) | ![MOSFET-switched RC transient response](assets/rlc_pulse_buffer/11_mosfet_switched_rc_transient.png) |

**RL switching circuit.** Before t = 0 the switch is closed; the inductor behaves as a short, steady-state current is 0.1 A, output voltage is 0 V. At t = 0 the switch opens: the inductor opposes the sudden change in current, so the output drops sharply (theoretically toward −10 V through the 100 Ω path) and then rises exponentially toward 0 with `τ = L/R = 20 µs`. At t = 100 µs the switch closes again and the output settles back toward its steady-state value (theoretically ≈ 10 V).

**Conclusion:** the simulated waveform shape matches the expected exponential charge/discharge of the network, but the exact voltage levels differ from the ideal hand calculation — attributed to non-ideal MOSFET behaviour (threshold voltage, channel resistance), switching transients, and parasitics not present in the ideal analysis. This is a useful, realistic reminder that theoretical `τ`-based predictions set the *shape* of the response reliably, while exact levels depend on second-order device effects.

| RL switching schematic | RL switching transient (voltage spike + decay) |
|---|---|
| ![RL switch schematic](assets/rlc_pulse_buffer/12_rl_switch_schematic.png) | ![RL switch transient response](assets/rlc_pulse_buffer/13_rl_switch_transient.png) |

### Applications & Relevance

- **CMOS:** the op-amp buffer here is functionally the same job a **CMOS driver/inverter chain** does — isolating a weak or high-impedance node from a capacitive load — which is exactly why **repeater/buffer insertion** is used on long on-chip interconnects and why standard-cell libraries provide graded-strength buffers for fan-out. The MOSFET-gated RC path is a **pass-transistor / transmission-gate primitive**, the building block of pass-transistor logic.
- **SRAM:** the MOSFET-gated discharge path studied in Part D is structurally the same event as an **SRAM bitline read**: the access transistor (gated by the wordline) opens a discharge path from the bitline capacitance through the cell's pull-down transistor, and the bitline's effective `τ` only exists while that transistor is ON — exactly like the capacitor here only discharging while the MOSFET is gated on. The same pass-transistor structure, gated by the wordline, is also what charges/discharges the storage node during an SRAM **write**.
- **ADC:** the buffer + MOSFET-switch + hold-capacitor combination studied across Parts C and D is precisely a **sample-and-hold (S&H) circuit**: the buffer isolates the source (as shown here), and the switch's on-resistance together with the hold capacitance sets the acquisition time constant, the same `τ = RC` reasoning used throughout. The current-pulse → linear-ramp result (Part B) is the same operating principle behind a **charge pump** and behind the integrating stage of a **single-/dual-slope ADC**.
- **Filters:** the buffer's role in preventing one stage from loading another is exactly why **active filter topologies (e.g. Sallen-Key, multiple-feedback filters)** place an op-amp between RC stages — without it, cascading passive RC sections shifts each stage's cutoff frequency, the same loading effect demonstrated on the divider in Week 1 and reproduced here on a dynamic (pulsed) RC load.

---

## Week 3 — Series & Parallel RLC Circuit Analysis

**Aim:** to study the behaviour of series and parallel RLC circuits using simulation in LTspice.

**Objectives**
- Analyze the transient response of series and parallel RLC circuits.
- Perform AC analysis and determine the resonant frequency of both.

### Theory

- RLC circuits are **second-order** systems: the resistor dissipates energy, the inductor stores energy in a magnetic field, the capacitor stores energy in an electric field, and their interaction produces oscillatory, frequency-dependent behaviour.
- **Resonance** occurs when inductive and capacitive reactance cancel: `f0 = 1/(2π√LC)`. At resonance the circuit is purely resistive.
- **Series RLC:** all elements share current; impedance is *minimum* and current is *maximum* at resonance; power factor is unity there; below resonance the circuit is capacitive, above it is inductive. Because current peaks at resonance, a series RLC circuit is called an **acceptor circuit**.
- **Parallel RLC:** all elements share voltage; admittance is *minimum* (impedance maximum) at resonance, so source current is minimized while large currents circulate internally between L and C. Because it rejects source current at resonance, it is called a **rejector circuit**.
- **Bandwidth and Q:** bandwidth is the range between the two −3 dB (half-power) points; `Q = f0/BW`. High Q ⇒ narrow bandwidth, low losses, sharp resonance. In series RLC, high Q gives **voltage amplification** (L, C voltages exceed the source); in parallel RLC, high Q gives **current amplification** (L, C branch currents exceed the source current).
- **Damping:** as a second-order system, an RLC circuit's transient response is underdamped (oscillatory), critically damped (fastest non-oscillatory), or overdamped (slow), depending on R.

| Feature | Series RLC | Parallel RLC |
|---|---|---|
| Resonance behaviour | Minimum impedance | Maximum impedance |
| Current | Maximum | Minimum |
| Nature | Acceptor circuit | Rejector circuit |
| Amplification | Voltage | Current |
| Control parameter | R/L | R/C |

### A/B — Series RLC: transient response and resonance

**Observation — transient, DC step input:** output voltage oscillates and gradually decays, settling to the steady-state value (~10 V) — a high initial peak followed by alternating, decaying oscillations.

**Observation — transient, AC input:** a small oscillatory transient decays quickly, after which inductor and capacitor voltages become sinusoidal at the input frequency but phase-shifted from each other (inductor voltage leads, capacitor voltage lags), settling into steady amplitudes.

**Conclusion (transient):** the DC-step case shows underdamped natural response — energy continuously exchanges between L and C while R dissipates it, producing decaying oscillation before settling. The AC case shows only a brief transient because the continuously driven source doesn't let the circuit ring at its own natural frequency the way a step does; instead it forces a steady-state sinusoidal response with phase differences across R, L, C.

| DC-step schematic | AC schematic |
|---|---|
| ![Series RLC, DC input](assets/rlc_resonance/01_series_rlc_dc_schematic.png) | ![Series RLC, AC input](assets/rlc_resonance/02_series_rlc_ac_schematic.png) |

| Underdamped ringing (DC step) | Forced sinusoidal steady state (AC) |
|---|---|
| ![Series RLC transient, DC step, decaying oscillation](assets/rlc_resonance/03_series_rlc_dc_transient.png) | ![Series RLC transient, AC excitation](assets/rlc_resonance/04_series_rlc_ac_transient.png) |

**Calculations (AC sweep / resonance):**

```
f0 (hand calculation) ≈ 1.59 kHz        f0 (simulation) ≈ 1.58 kHz
Maximum output voltage at resonance ≈ 10 V   (band-pass behaviour confirmed)
Maximum power (calculated) = 10 mW; simulation shows peak power near this value
Lower/upper 3dB frequencies (calc)  ≈ 1.513 kHz / 1.673 kHz
Lower/upper 3dB frequencies (sim)   ≈ 1.46 kHz / 1.73 kHz
Impedance at resonance ≈ 100 Ω (matches R, as expected)
Power factor at resonance ≈ unity (purely resistive)

Quality factor from simulation:
  BW = fH − fL = 1.673 − 1.513 = 0.16 kHz
  Q  = f0 / BW = 1.59 / 0.16 ≈ 9.93 ≈ 10
```

**Observation:** output voltage rises with frequency, peaks near `f0 ≈ 1.58 kHz`, then falls — a band-pass response. Power follows the same shape, with half-power (−3 dB) points near 1.46 kHz and 1.73 kHz. Impedance is minimum (≈ R) at resonance and rises on either side. Power factor is ≈ 1 at resonance, capacitive below it, inductive above it.

**Conclusion:** theoretical and simulated `Q ≈ 10` agree closely, because in a series RLC circuit the loss-causing resistance sits explicitly in the current path, making the result less sensitive to external loading or non-ideal effects. A moderate Q means a moderately narrow, frequency-selective band-pass response. At resonance the circuit's minimum, purely resistive impedance produces maximum current, and hence larger voltage drops across L and C than the source itself supplies — the series RLC circuit acts as a **voltage amplifier**, with the degree of amplification set by Q.

| AC-analysis schematic | Resonance peak in swept response |
|---|---|
| ![Series RLC schematic for AC analysis](assets/rlc_resonance/05_series_rlc_ac_analysis_schematic.png) | ![Series RLC resonance response, peak near 1.58 kHz](assets/rlc_resonance/06_series_rlc_resonance_response.png) |

![Zoomed magnitude/phase at resonance](assets/rlc_resonance/07_series_rlc_resonance_zoom.png)
![Power delivered vs. frequency, peak at resonance](assets/rlc_resonance/08_series_rlc_power_vs_freq.png)

### C/D — Parallel RLC: transient response and resonance

**Observation — transient, current source drive:** output voltage shows decaying oscillations (underdamped) while input current stays nearly constant; amplitude decreases due to resistance and the waveform settles near zero.

**Observation — transient, voltage source drive:** capacitor current `I_C` leads the applied voltage, inductor current `I_L` lags it, with a clear phase difference between them (`I_C` peaking earlier); resistor current `I_R` stays in phase with voltage; total source current is the sum of all three branch currents.

**Calculation (why I_C dominates at this frequency, f = 100 kHz):**

```
Xc = 1/(2π f C) ≈ 15.9 Ω
Xl = 2π f L     ≈ 628 Ω
```
Since `Xc << Xl`, the capacitor offers much less opposition to current, so a larger current flows through it (leading, since capacitor current depends on `dv/dt`), while inductor current stays smaller and lags (since inductor current takes time to build once voltage is applied).

**Conclusion:** the circuit shows an underdamped transient with decaying oscillation, confirming second-order behaviour and continuous L–C energy exchange with resistive damping, matching theoretical predictions.

| Current-source-driven schematic | Voltage-source-driven schematic |
|---|---|
| ![Parallel RLC, current source](assets/rlc_resonance/09_parallel_rlc_current_source_schematic.png) | ![Parallel RLC, voltage source](assets/rlc_resonance/10_parallel_rlc_voltage_source_schematic.png) |

| Decaying oscillation (current source) | Branch-current phase relationships (voltage source) |
|---|---|
| ![Parallel RLC transient, current source](assets/rlc_resonance/11_parallel_rlc_transient_current_source.png) | ![Parallel RLC transient, voltage source, phase relationships](assets/rlc_resonance/12_parallel_rlc_transient_voltage_source.png) |

**Calculations (AC sweep / resonance):**

```
f0 (hand calculation) ≈ 15.915 kHz      f0 (simulation) ≈ 15.84 – 15.85 kHz
Maximum power (ideal, theoretical) ≈ 100 kW
Maximum power (simulated)          ≈ 11.82 kW   (limited by non-ideal/finite-source effects)
3dB cutoff frequencies (sim) ≈ 15.74 kHz and 15.97 kHz  (power ≈ 8.8 kW there)
Minimum admittance at resonance ≈ 84.67 µS  (maximum impedance)
Power factor at resonance ≈ unity

Quality factor:
  BW = fH − fL = 15.97 − 15.74 = 0.23 kHz
  Q  = f0 / BW = 15.85 / 0.23 ≈ 68.9 ≈ 69        (theoretical ideal Q ≈ 1000)
```

**Observation:** output voltage stays small over most of the swept range but rises sharply to a high peak near `f0 ≈ 15.85 kHz`, then falls again — a sharp, highly selective response. Power peaks the same way; admittance is minimum and impedance maximum at resonance; power factor approaches unity at resonance, inductive below it, capacitive above it.

**Conclusion:** the large gap between the ideal `Q ≈ 1000` and the practically observed `Q ≈ 69` shows that a **parallel** RLC circuit's Q is highly sensitive to external loading — any additional current path effectively reduces the equivalent parallel resistance and increases damping, unlike the series case where the loss resistance is explicit and loading-independent. At resonance the circuit behaves as a **current amplifier**: circulating currents in L and C are much larger than the source current, with the degree of amplification set by Q. Thus Q governs both frequency selectivity and the degree of current amplification, with practical values falling short of ideal ones due to real-world loading.

| AC-analysis schematic | Sharp resonance peak (rejector behavior) |
|---|---|
| ![Parallel RLC schematic for AC analysis](assets/rlc_resonance/13_parallel_rlc_ac_schematic.png) | ![Parallel RLC resonance response, sharp peak near 15.85 kHz](assets/rlc_resonance/14_parallel_rlc_resonance_response.png) |

![Zoomed admittance/phase at resonance](assets/rlc_resonance/15_parallel_rlc_resonance_zoom.png)

### Applications & Relevance

- **CMOS:** a parallel RLC tank built from a spiral inductor and a MOM/varactor capacitor is the resonant core of an **LC-VCO** inside a **PLL**, used for clock generation and RF frequency synthesis. The Q-sensitivity-to-loading result observed here maps directly onto **phase noise**: any parasitic loading on the tank (from adjacent circuitry, substrate coupling, or non-ideal switches) lowers its effective Q, which directly worsens the oscillator's phase noise — the same mechanism demonstrated by the Q drop from 1000 (ideal) to 69 (loaded) in this assignment. The series-RLC voltage-amplification-at-resonance result is the same principle behind **LNA input/output matching networks** and **peaking inductors** used to extend a wideband amplifier's bandwidth by resonating out a parasitic node capacitance.
- **SRAM:** the underdamped ringing seen on a DC step here (Part A) is structurally the same event as **power-delivery-network ringing** in a large SRAM array — bond-wire/package parasitic inductance resonating with on-die decoupling and bitline/wordline capacitance can produce exactly this kind of decaying oscillation on the supply rail, which, if large enough, can disturb bitline sensing margins during a read.
- **ADC:** a low-jitter clock is essential for high-speed ADC performance (clock jitter directly degrades effective number of bits at high input frequency), and that clock is very often generated by an **LC-VCO-based PLL** — the same resonant structure studied here, where Q (and its sensitivity to loading) sets how clean the resulting clock edge is. RF front-ends ahead of high-speed ADCs also frequently use **LC band-pass filters** for anti-aliasing/image rejection before the signal reaches the sampling stage — a direct application of the series/parallel resonance results derived in this assignment.
- **Filters:** series and parallel RLC circuits *are* the classic band-pass/band-stop **tuned circuits** used in IF filters, tuned amplifiers, and channel-select filters in communication systems — the bandwidth/selectivity and Q relationships derived here are the design equations for exactly that class of filter.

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
- Hand calculations (KVL/KCL, Thevenin equivalents, Laplace-domain transfer functions, exponential and resonance formulas) underpin every simulated result and are reproduced in each section above exactly as derived in the original assignments.

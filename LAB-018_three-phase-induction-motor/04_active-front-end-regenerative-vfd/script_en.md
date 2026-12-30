# LAB-018-04 — Social Media Copy & Metadata

- **Episode ID:** `LAB-018-04`
- **Topic:** Active Front End (AFE) Regenerative VFD — 45 kW Crane Hoist, 650–680 V DC Bus & <5% THDi
- **Repository Path:** `LAB-018_three-phase-induction-motor/04_active-front-end-regenerative-vfd/script_en.md`
- **Format:** `1080×1920` (9:16), `60 fps`, `12 Mbps`, `14.0 s` cycle (`840 frames`, time-compressed)
- **Cover / Thumbnail Frame:** `0:10 – 0:11` (`Pos 3`: `REGEN`, `−3,072 rpm`, `Pgrid = −42.2 kW`, `4.2% THDi`, `180°` inverted vs. `0 A` flat 6-pulse line burning `43.3 kW`)
- **Modeling Mode:** Calibrated Real-World Design (generic IEC nomenclature; zero proprietary brands)

---

## YouTube Shorts

**Title:** 
```text
45 kW Crane Braking: Waste 43.3 kW or Feed It Back? (AFE VFD)
```

**Description:**
```text
Lowering a 45 kW crane load turns gravity into 47.2 kW of shaft power—a 6-pulse diode VFD blocks reverse flow and burns 43.3 kW in a braking resistor (≤ 12.0 Ω at 720 V DC), while an Active Front End (AFE) with an LCL filter returns 42.2 kW to the 400 V grid at 650 V DC.
Across a 14.0 s calibrated cycle (time-compressed), line current stays sinusoidal under 5% THDi (3.8% hoisting at 72.7 A, 4.2% regenerating at 60.9 A, 180° inverted, ±1.00 power factor) versus twin-peaked 35% THDi pulses on a 6-pulse bridge (79.4 A hoisting, 0 A regenerating).
Calibrated real-world design (generic IEC nomenclature) · KINE lab | by KINETIA (@kinelab.kinetia)

#Shorts #Engineering #KINElab #VFD #ActiveFrontEnd #PowerElectronics #RegenerativeBraking #ThreePhaseMotor
```

**Tags:** 
```text
active front end, regenerative VFD, crane drive, braking chopper, LCL filter, total harmonic distortion, IGBT rectifier, 4 quadrant drive, three phase induction motor, power electronics, variable frequency drive, electrical engineering
```

**Pinned comment:** 
```text
Raising the DC bus from 540 V to 650 V enables clean grid regeneration—but every PWM pulse jumps +20.4% in height. For a crane with long motor cables, would you prioritize an AFE, or keep a braking resistor to lower dV/dt stress?
```
---

##  Instagram Reels
**Caption:**
```text
Stopping a 45 kW crane load without burning heat in resistors: a braking chopper, or an Active Front End?

Most VFDs use a 6-pulse diode bridge that only lets power flow one way. When a loaded crane lowers, gravity spins the 2-pole induction motor above synchronous speed (−3,072 rpm, −2.4% slip) while torque stays positive (+147 N·m) to hold the load back—pushing −47.2 kW of mechanical power back through the inverter. Without a bidirectional front end, the DC bus climbs to 720 V and dumps 43.3 kW as pure heat into a braking resistor (≤ 12.0 Ω).

Replacing the diode bridge with an Active Front End (AFE) of six IGBTs (A1–A6) plus an LCL filter regulates the DC bus at 650 V (650–680 V range) and feeds energy straight back to the 400 V, 50 Hz grid:

• HOIST (0.0–4.2 s): +2,928 rpm, +45.0 kW shaft, +50.4 kW from grid at 72.7 A (0° in phase, 3.8% THDi) vs. 79.4 A twin-peaked pulses at 35% THDi on a 6-pulse bridge.
• HOLD (5.4–7.4 s): 0 rpm with the fail-safe spring-applied disc brake clamped; DC bus held steady at 650 V on ~0.4 kW standby (~0.6 A).
• REGEN (8.4–12.6 s): −3,072 rpm, −42.2 kW returned to the grid at 60.9 A (180° inverted, cosφ = −1.00, 4.2% THDi) vs. 0 A returned and 43.3 kW burned as heat on a 6-pulse + chopper drive.

The trade-off: each PWM pulse rises +20.4% (from 540 V in LAB-018-03 to 650 V), raising dV/dt stress on long motor cables—so AFE pays off most on high-duty cranes, hoists, and centrifuges, not steady-state pumps or fans.

Calibrated real-world design (generic IEC nomenclature) · 14.0 s cycle (time-compressed).
Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #ElectricalEngineering #PowerElectronics #VFD #ActiveFrontEnd #RegenerativeBraking #MotorControl #ThreePhaseMotor #InductionMotor #CraneEngineering #IndustrialAutomation #Harmonics #THDi #PowerQuality #IGBT #LCLFilter #ControlSystems #EnergyEfficiency #GridTie #HighPowerElectronics #EngineeringExplained #PhysicsSimulation #TechnicalAnimation #CADAnimation
```
**Pinned comment**
```text
45 kW crane: pay for an AFE to recover 42.2 kW, or just burn 43.3 kW in a braking resistor? Which camp are you in? ⚡🔥
```

**Cover text:** 
```text
43.3 kW Saved: AFE vs. Braking Chopper
```

**Alt text:** 
Technical CAD animation showing an AFE VFD cabinet cutaway (LCL filter, A1–A6, 650 V Cdc, Q1–Q6) connected via three shielded U-V-W cables to a 45 kW TEFC finned motor with an IC416 fan cowl, spring-applied disc brake, cantilever crane drum, and suspended load block above a circular magnifying lens detailing the LCL filter, A1–A6 bridge, 650 V DC bus with precharge and bypass, Q1–Q6 inverter with upward-cathode freewheeling diodes feeding M 3~, a dual-lane 14 s cycle scope plotting DC voltage and grid power, and a bottom 40 ms grid-current chart comparing sinusoidal blue AFE current against dashed red 6-pulse pulses and a flat 0 A regeneration line.

---

## Technical Parameters (GitHub Documentation)

### Modeling Mode Declaration
- **Calibrated Real-World Design (generic IEC nomenclature):** Zero manufacturer names, trademarks, or proprietary drive series. Shares the exact same `45.0 kW / 400 V / 50 Hz / 2-pole` squirrel-cage induction motor nameplate across the `LAB-018` series. The `14.0 s` crane cycle and PWM switching display are time-compressed for visual legibility.

### Governing Equations

1. **Synchronous Speed, Slip & Rated Torque** ($p = 2$, $f_N = 50\text{ Hz}$):
   $$n_s = \frac{120 f}{p} = 3{,}000\text{ rpm}, \qquad s = \frac{n_s - n_r}{n_s}, \qquad \tau_N = \frac{P_N}{2\pi n_{r,N}/60} = \frac{45{,}000}{2\pi(2928)/60} = 146.76\text{ N}\cdot\text{m} \approx 147\text{ N}\cdot\text{m}$$
   In `Q2` lowering ($f = -50\text{ Hz}$, $n_s = -3{,}000\text{ rpm}$, $n_r = -3{,}072\text{ rpm}$):
   $$s = \frac{-3000 - (-3072)}{-3000} = -0.024\ (-2.4\%), \qquad P_{\text{mech,Q2}} = \tau_N \cdot \frac{2\pi(-3072)}{60} = -47.21\text{ kW}$$

2. **SVPWM Linear Headroom & Pulse Boost vs. Passive 6-Pulse Bus** ($V_{DC} = 650\text{ V}$; editable to $680\text{ V}$):
   $$V_{LL,\max}^{\text{SVPWM}} = \frac{V_{DC}}{\sqrt{2}} = 459.6\text{ V}\ (+14.9\%\text{ vs. }400\text{ V},\ m_a = 0.870)$$
   $$V_{DC,\text{6p}} = \frac{3\sqrt{2}}{\pi}V_{LL} = 540.19\text{ V} \implies \text{pulse step} = \frac{650}{540} - 1 = +20.4\%$$
   *(If `CFG.vDc` is changed to `680.0`: $V_{LL,\max}^{\text{SVPWM}} = 480.8\text{ V}$ ($+20.2\%$, $m_a = 0.832$), pulse step $+25.9\%$, $I_{DC} = +72.2\ /\ -63.6\text{ A}$.)*

3. **Efficiency Chain & Bidirectional Power Balance** ($\eta_m = 0.940$, $\eta_{\text{inv}} = 0.975$, $\eta_{\text{AFE}} = 0.975 \Rightarrow \eta_{\text{1-way}} = 89.4\%$):
   - **Q1 Hoisting ($P_{\text{mech}} > 0$):**
     $$P_{DC} = \frac{P_{\text{mech}}}{\eta_m \eta_{\text{inv}}}, \qquad P_{\text{grid}} = \frac{P_{DC}}{\eta_{\text{AFE}}}, \qquad I_{\text{grid}} = \frac{|P_{\text{grid}}|}{\sqrt{3}\,V_{LL}}$$
   - **Q2 Regenerative Lowering ($P_{\text{mech}} < 0$):**
     $$P_{DC} = P_{\text{mech}}\,\eta_m \eta_{\text{inv}}, \qquad P_{\text{grid}} = P_{DC}\,\eta_{\text{AFE}}, \qquad I_{DC} = \frac{P_{DC}}{V_{DC}}$$

4. **Passive 6-Pulse Power Factor & Braking Chopper Resistance Limit** ($\eta_{\text{6p}} = 0.985$, $\text{DPF} = 0.96$, $\text{THD}_i = 35.0\%$):
   $$\text{DF} = \frac{1}{\sqrt{1 + \text{THD}_i^2}} = \frac{1}{\sqrt{1 + 0.35^2}} = 0.944, \qquad \text{PF}_{\text{6p}} = \text{DPF}\cdot\text{DF} = 0.906 \approx 0.91$$
   $$I_{\text{grid,6p}} = \frac{P_{DC,\text{Q1}}/\eta_{\text{6p}}}{\sqrt{3}\,V_{LL}\,\text{PF}_{\text{6p}}} = 79.4\text{ A RMS}, \qquad R_{\max} = \frac{V_{\text{chop}}^2}{|P_{DC,\text{Q2}}|} = \frac{720^2}{43{,}271} = 11.98\ \Omega \approx 12.0\ \Omega$$

### Parameter Table (Synchronized with `CFG` & `DERIVED`)

| Parameter | Symbol | Value | Notes |
| --- | --- | --- | --- |
| Rated motor power | $P_N$ | `45.0 kW` | Same 2-pole TEFC motor as `LAB-018-01/02/03` |
| Grid line-to-line voltage / freq. | $V_{LL}\ /\ f_N$ | `400.0 V RMS` / `50.0 Hz` | $V_{LL,\text{peak}} = 565.7\text{ V}$ |
| Rated speed / slip / current | $n_{r,N}\ /\ s_N\ /\ I_N$ | `+2,928 rpm` / `+2.4%` / `81.0 A` | $f_{\text{slip}} = 1.2\text{ Hz}$, $n_s = 3{,}000\text{ rpm}$ |
| Rated torque (opposing gravity) | $\tau_N$ | `147 N·m` (`146.76` exact) | Stays positive in both `Q1` hoisting & `Q2` lowering |
| Regulated DC bus (nominal / range) | $V_{DC}$ | `650 V DC` (`650–680 V`) | Editable single parameter `CFG.vDc` |
| Reference 6-pulse DC bus (`LAB-018-03`) | $V_{DC,\text{ref}}$ | `540 V DC` (`540.19` exact) | Loaded diode bridge baseline |
| Braking chopper clamp threshold | $V_{\text{chop}}$ | `720 V DC` | Resistor ceiling $R_{\max} \le 12.0\ \Omega$ |
| Efficiency chain (one-way) | $\eta_m \cdot \eta_{\text{inv}} \cdot \eta_{\text{AFE}}$ | `0.940 × 0.975 × 0.975 ≈ 89.4%` | `6-pulse` $\eta_{\text{6p}} = 98.5\%$, $\text{DPF} = 0.96$, $\text{THD}_i = 35\%$ |
| Cycle duration / export | $T_{\text{anim}}$ | `14.0 s` (`60 fps`, `840 frames`) | `1080×1920`, `12 Mbps`, time-compressed |
| Waveform chart window | $T_{\text{win}}$ | `40 ms` (`2 cycles @ 50 Hz`) | `±175 A` vertical scale, ticks `±160 / ±80 / 0 A` |

### Operating States (`14.0 s` Cycle)

| State (`Key`) | Window (`Hold t`) | $n_r$ (`rpm`) | $\tau_e$ (`N·m`) | $P_{\text{mech}}$ (`kW`) | $P_{DC}$ / $I_{DC}$ | $P_{\text{grid}}$ / $I_{\text{grid}}$ | $\cos\varphi$ | $\text{THD}_i$ (AFE vs. 6-pulse) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Pos 1: HOIST** (`[1]`) | `0.0–4.2 s` (`2.1 s`) | `+2,928` | `+147` | `+45.0` | `+49.1 kW` / `+75.5 A` | `+50.4 kW` / `72.7 A` | `+1.00` (`0°`) | `3.8%` vs. `35%` (`79.4 A`) |
| **Pos 2: HOLD** (`[2]`) | `5.4–7.4 s` (`6.4 s`) | `0` (brake) | `0` (static) | `0.0` | `+0.4 kW` / `+0.6 A` | `+0.4 kW` / `0.6 A` | `—` | `—` (`650 V` standby) |
| **Pos 3: REGEN** (`[3]`) | `8.4–12.6 s` (`10.5 s`) | `−3,072` | `+147` | `−47.2` | `−43.3 kW` / `−66.6 A` | `−42.2 kW` / `60.9 A` | `−1.00` (`180°`) | `4.2%` vs. `0 A` (`43.3 kW` heat) |

*Transitions:* `4.2–5.4 s` decel `+50 → 0 Hz` (brake clamps `4.95–5.4 s`, click at `5.15 s`); `7.4–8.4 s` brake release (`7.4–7.65 s`, click at `7.45 s`) and ramp `0 → −50 Hz`; `12.6–14.0 s` seamless return ramp (`−3,072 → +2,928 rpm`).

### Real-World Engineering & Safety Notes
- **When an AFE pays off:** Best suited to high-duty cranes, hoists, elevators, winders, and centrifuges—or plants with strict harmonic limits (`<5% THD_i`). On pumps and fans that rarely regenerate, added cost and LCL filter losses make passive 6-pulse or 12-pulse front ends more economical.
- **Mechanical holding brake & low-speed cooling:** Under open-loop V/f control, static crane loads are held with a fail-safe spring-applied electromechanical disc brake (or closed-loop vector/FOC torque control). Continuous rated torque at low speed requires auxiliary forced cooling (`IC416`).
- **Elevated DC bus trade-off:** Moving from `540 V` (`LAB-018-03`) to `650 V` (`+20.4%`, or `+25.9%` at `680 V`) raises PWM pulse amplitude and $dV/dt$ reflected-wave stress on long motor cables.
- **Power-stage topology rules:** Both bridges (`A1–A6` and `Q1–Q6`) enforce complementary switching with dead-band (zero shoot-through), include a parallel `precharge + bypass` network on the DC link, and orient all freewheeling diode (`FWD`) cathodes strictly **UP** toward `+650 V DC`.
- **Procedural audio (`OfflineAudioContext`, no VO):** Soft `100 Hz` electromagnetic hum + subtle `200 Hz`/`150 Hz` regeneration shimmer, scaled PWM carrier texture, drum rumble tied to $|n_r|$, and discrete brake clamp/release clicks (`5.15 s`, `7.45 s`, `8.40 s`). Exported via `MiniMp4Muxer` (`[R]` → `LAB-018-04_9x16_en.mp4`).

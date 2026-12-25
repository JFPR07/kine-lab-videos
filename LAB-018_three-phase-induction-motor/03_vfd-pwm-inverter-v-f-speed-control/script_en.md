- **Episode ID:** LAB-018-03
- **Topic:** Three-Phase Induction Motor — VFD, 540–566 V DC Bus & SVPWM V/f Speed Control (45 kW, 15–75 Hz)
- **Format:** 1080×1920 (9:16), 60 fps, 14.0 s cycle (PWM carrier and ramp times scaled for readability)
- **Cover / Thumbnail Frame:** 0:06 – 0:07 (Pos 2 — Base Speed at 50.0 Hz: 400.0 V, 8.00 V/Hz, φ = 100% / 0.85 T, nᵣ = 2,928 rpm, τₑ = 147 N·m, P = 45.0 kW; red V-only marker at 120 V @ 50 Hz = 13 N·m / 9%)

---

## YouTube Shorts (vertical 9:16, ≤ 60 s)

**Title:**
```text
45 kW Motor Speed Control: 147 N·m V/f Drive vs 9% Torque
```
**Description**
```text
Throttling AC voltage alone at a fixed 50 Hz grid collapses a 45 kW 2-pole induction motor's torque as V²—at 120 V, available torque drops to just 13 N·m (9% of its 147 N·m rated value).

A Variable Frequency Drive (VFD) solves this in three stages: a 6-pulse diode rectifier (D1–D6) converts 400 V / 50 Hz AC into a +540 V DC bus (566 V peak) filtered by Ldc, a precharge-and-bypass resistor, and Cdc capacitors; then a 6-IGBT inverter (Q1–Q6) with dead-time blanking (no shoot-through) and upward-facing freewheeling diodes uses SVPWM (third-harmonic injection) to drive three shielded U·V·W leads.

• Constant Torque (15–50 Hz): Scales voltage and frequency together at 8.00 V/Hz, keeping air-gap flux φ = 100% (0.85 T) and full 147 N·m torque from 828 rpm to 2,928 rpm. Continuous low-speed torque requires forced IC416 cooling.
• Field Weakening (50–75 Hz): Caps voltage at 400.0 V, weakens flux to 66.7% (0.57 T), tapers torque to 98 N·m, and holds mechanical power flat at 45.0 kW up to 4,392 rpm.

Calibrated Real-World Design (generic IEC nomenclature, carrier and ramp times scaled for readability).
Simulated inside KINE lab | by KINETIA.

#Shorts #Engineering #KINElab #VFD #PWM #SVPWM #PowerElectronics #InductionMotor
```

**Tags:**
```text
VFD, variable frequency drive, PWM inverter, SVPWM, V/f control, induction motor, 45 kW motor, torque control, field weakening, power electronics, electrical engineering, DC bus
```

**Pinned comment:**
```text
To hold 147 N·m continuously at 828 rpm (15 Hz), a self-cooled motor loses airflow—have you seen drives rely on forced IC416 blowers in the field, or do you upsize the motor frame instead?
```
---

## Instagram Reels (vertical 9:16)

**Caption:**
```text
Lower a 45 kW motor's voltage alone at 50 Hz and torque drops to 9% (13 N·m).

A Variable Frequency Drive (VFD) solves this by keeping V/f constant at 8.0 V/Hz from 15 to 50 Hz:
• Rectifier (D1–D6): Converts 400 V AC into a +540 V DC bus (566 V peak) smoothed by Ldc, precharge + bypass, and Cdc.
• IGBT Inverter (Q1–Q6): Uses SVPWM with third-harmonic injection and dead-time blanking (no shoot-through) to drive three shielded U·V·W leads.
• Constant Torque (15–50 Hz): Holds 100% air-gap flux (0.85 T) and full 147 N·m from 828 rpm to 2,928 rpm.
• Field Weakening (50–75 Hz): Voltage caps at 400 V, flux weakens to 66.7% (0.57 T), torque tapers to 98 N·m, and power holds flat at 45.0 kW.

Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #VFD #PWM #SVPWM #PowerElectronics #InductionMotor #ElectricalEngineering #MotorControl #IndustrialAutomation #ControlSystems #Mechatronics #EngineeringSimulation #HighVoltage #IGBT #Rectifier #Torque #MechanicalEngineering #STEM #EngineeringDesign #Electromagnetism #Automation
```

**Cover text:**
```text
Constant V/f Drive: 147 N·m Without Stall
```

**Alt text:**
```text
Technical 2D cutaway showing a VFD cabinet feeding three shielded U, V, and W cables into a 45 kW TEFC induction motor with IC416 blower and dynamometer brake, linked to a circular lens displaying rectifier D1–D6, DC bus with Ldc, precharge resistor and Cdc, six IGBTs Q1–Q6 with anti-parallel freewheeling diodes, a live SVPWM oscilloscope, and a dual-axis torque and power chart featuring a fixed red V-only marker at 50 Hz.
```

---

## Technical Parameters (GitHub Documentation)

### Governing Equations

- **Synchronous speed:**
  $$n_s = \frac{120 f}{p}$$
- **3-phase 6-pulse diode rectifier DC bus voltage (average under load vs. peak):**
  $$V_{\text{DC,load}} = \frac{3\sqrt{2}}{\pi} V_{LL} \approx 540.19\text{ V} \qquad V_{\text{DC,pk}} = \sqrt{2}\,V_{LL} \approx 565.69\text{ V}$$
- **Constant $V/f$ ratio and air-gap magnetic flux ($\varphi$):**
  $$\frac{V_{LL}}{f} = \frac{400.0\text{ V}}{50.0\text{ Hz}} = 8.00\text{ V/Hz} \implies \varphi \propto \frac{V_{LL}}{f}, \quad B_{\text{pk,nom}} = 0.85\text{ T}\ (100\%)$$
- **Electromagnetic torque scaling (constant $V/f$ vs. V-only comparison at fixed $50\text{ Hz}$):**
  $$\tau_e \propto \left(\frac{V_{LL}}{f}\right)^2 \qquad \tau_{\text{V-only}} = \tau_{\text{rated}} \left(\frac{120\text{ V}}{400\text{ V}}\right)^2 = 0.09\,\tau_{\text{rated}} \approx 13.2\text{ N}\cdot\text{m}\ (9\%)$$
- **Mechanical shaft power:**
  $$P = \tau_e \cdot \omega_r = \tau_e \cdot \frac{2\pi n_r}{60}$$
- **Pure SPWM vs. SVPWM (min-max / 3rd-harmonic injection) maximum line-to-line voltage from $540.19\text{ V}_{\text{DC}}$:**
  $$V_{\text{SPWM,max}} = \frac{\sqrt{3}}{2\sqrt{2}}\,V_{\text{DC}} \approx 330.8\text{ V} \qquad V_{\text{SVPWM,max}} = \frac{2}{\sqrt{3}}\,V_{\text{SPWM,max}} \approx 381.9\text{ V}\ (\text{up to }400\text{ V}_{\text{LL}}\text{ rated in overmodulation})$$

### Operating Points Table (Synchronized with `CFG`)

| State | Hold Window | $f$ (Hz) | $V_{LL}$ (V) | $V/f$ (V/Hz) | $\varphi$ / $B_{\text{pk}}$ | $m_a$ | $n_s$ (rpm) | $f_{\text{slip}}$ (Hz) | $n_r$ (rpm) | $\tau_e$ (N·m) | $P$ (kW) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Pos 1** (`CONST. TORQUE`) | `0.0–4.0 s` (`[1]` 2.0 s) | 15.0 | 120.0 | 8.00 | 100% (0.85 T) | 0.30 | 900 | 1.2 | 828 | 147 | 12.7 |
| **Pos 2** (`BASE SPEED`) | `5.0–8.5 s` (`[2]` 6.8 s) | 50.0 | 400.0 | 8.00 | 100% (0.85 T) | 1.00 | 3,000 | 1.2 | 2,928 | 147 | 45.0 |
| **Pos 3** (`FIELD WEAK.`) | `9.5–12.5 s` (`[3]` 11.0 s) | 75.0 | 400.0 | 5.33 | 66.7% (0.57 T) | 1.00 | 4,500 | 1.8 | 4,392 | 98 | 45.0 |
| **V-only** (Fixed ref.) | Static marker | 50.0 | 120.0 | 2.40 | 30.0% (0.26 T) | — | 3,000 | — | — | 13 (9%) | — |

*Note: Breakdown torque in field weakening scales as $\varphi^2 \approx (50/75)^2 \approx 44\%$.*

### Real-World Engineering Notes

- **Low-frequency $I R$ boost:** Below ~10–15 Hz, stator winding resistance drop ($I_s R_s$) becomes significant compared to applied voltage; real drives apply a small voltage boost so air-gap flux does not droop at startup.
- **Thermal derating & forced IC416 cooling:** A standard self-cooled (IC411) motor loses fan efficiency drastically at 828 rpm (15 Hz). Sustaining $147\text{ N}\cdot\text{m}$ continuously requires an independent forced-ventilation blower (`IC416`) as depicted on the rear cowl.
- **DC bus precharge + bypass:** When energized, uncharged $C_{\text{dc}}$ capacitors act as a near short circuit; a precharge resistor limits inrush current before a bypass contactor closes across it during normal run mode.
- **Dead-time blanking:** Each inverter leg (`Q1/Q4`, `Q3/Q6`, `Q5/Q2`) inserts a brief off-state dead band (`0.06` normalized in simulation) so high-side and low-side IGBTs never conduct simultaneously (*no shoot-through*).
- **Freewheeling diode (FWD) polarity:** All six anti-parallel FWD cathodes point strictly upward toward the $+540\text{ V}_{\text{DC}}$ rail to return inductive motor current safely during dead-time and regeneration.

### Modeling Declaration

**Calibrated Real-World Design** — Generic IEC nomenclature (45 kW 2-pole, 400 V / 50 Hz, 3 shielded leads U·V·W, IC416 cooling, 6-pulse diode bridge + 6-IGBT inverter). Zero commercial brands or manufacturers referenced.

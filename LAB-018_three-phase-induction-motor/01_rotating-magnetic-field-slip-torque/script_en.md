# LAB-018-01 — Three-Phase Induction Motor: Rotating Magnetic Field, Slip & Torque

## YouTube Shorts (Vertical 9:16, ≤ 60 s)

**Title:**
```text
How a 3-Phase Induction Motor Spins Without Brushes or Magnets (1,500 rpm)
```

**Description:**
```text
Three stationary stator windings fed by 120°-shifted sinusoidal currents create a 0.85 T rotating magnetic field at 1,500 rpm—spinning a brushless aluminum squirrel-cage rotor through electromagnetic slip (0.2% to 5.0%) and induced Lorentz torque up to 540 N·m. Calibrated Real-World Design (45 kW, 400 V, 50 Hz, 4-pole; shown 150× slower).

#Shorts #Engineering #KINElab #ElectricalEngineering #InductionMotor #ThreePhase #Electromagnetism
```

**Tags:**
```text
three phase induction motor, squirrel cage rotor, rotating magnetic field, electromagnetic slip, induced torque, 3 phase AC motor, stator windings, electrical engineering, KINE lab, KINETIA
```

**Pinned comment:**
```text
What happens to induced rotor torque if rotor speed ever reaches exact synchronous speed (n_r = 1,500 rpm, slip s = 0%)? Drop your answer below!
```
---

## Instagram Reels (Vertical 9:16)

**Caption:**
```text
How do you spin a 45 kW industrial rotor without brushes, commutators, or permanent magnets?

Three stationary stator windings spaced 120° apart carry three-phase sinusoidal currents (blue i_A, red i_B, green i_C). Their vector sum creates a pure 0.85 T rotating magnetic field spinning at n_s = 1,500 rpm.

When mechanical load slows the 28-bar aluminum squirrel-cage rotor slightly below synchronous speed (slip s = 0.2% at no-load → 2.4% at 45.0 kW rated load → 5.0% under overload), the rotating flux cuts the rotor bars, inducing axial currents and electromagnetic torque up to 540 N·m.

Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #ElectricalEngineering #InductionMotor #ThreePhase #Electromagnetism #MechanicalEngineering #EngineeringExplained #PhysicsSimulation #PowerEngineering #ACMotor #SquirrelCage #STEM #EngineeringDesign #IndustrialEngineering #TechnicalDrawing #CAD #MotorControl #ElectricMachines #EnergyConversion
```

**Cover text:**
```text
3-Phase Induction Motor: Rotating Field & Slip
```

**Alt text:**
```text
Technical CAD cutaway animation of a 45 kW 4-pole three-phase squirrel-cage induction motor showing a 24-slot stator, rotating 0.85 T magnetic field vector, 28-bar aluminum rotor with slip lag, live equations, and 120°-shifted sinusoidal phase currents.
```
---

## Technical Parameters

### Modeling Mode Declaration
* **Calibrated Real-World Design:** All electrical ratings ($45.0\text{ kW}$, $400\text{ V}$ line-to-line RMS, $50\text{ Hz}$, $4\text{ poles}$), synchronous speed ($n_s = 1{,}500\text{ rpm}$), air-gap geometry ($D_s = 240\text{ mm}$, $g = 1.0\text{ mm}$, $B_{\text{peak}} = 0.85\text{ T}$), slot/bar counts ($24$ stator slots, $28$ squirrel-cage rotor bars), and steady-state operating points ($s \in [0.2\%, 5.0\%]$, $I_{\text{rms}} \in [28\text{ A}, 142\text{ A}]$, $\tau_e \in [14\text{ N}\cdot\text{m}, 540\text{ N}\cdot\text{m}]$) are calibrated to standard industrial 3-phase induction motor physics using generic KINE lab technical nomenclature without proprietary manufacturer references. Visual playback is slowed by a factor of $150\times$ ($f_{e,\text{vis}} = \frac{1}{3}\text{ Hz}$, $T_{e,\text{vis}} = 3.0\text{ s}$).

### Governing Equations
* **Synchronous Speed & Angular Velocity:**
  $$n_s = \frac{120 \cdot f}{p} = \frac{120 \times 50}{4} = 1{,}500\text{ rpm}, \qquad \omega_s = \frac{2\pi n_s}{60} = 157.1\text{ rad/s}$$
* **Per-Unit & Percentage Slip:**
  $$s = \frac{n_s - n_r}{n_s} = \frac{\Delta n}{n_s}, \qquad n_r = n_s (1 - s)$$
* **Three-Phase Balanced Stator Currents ($120^\circ$ Electrical Shift):**
  $$i_A(t) = I_{\text{peak}}\sin(\omega_e t), \qquad i_B(t) = I_{\text{peak}}\sin(\omega_e t - 120^\circ), \qquad i_C(t) = I_{\text{peak}}\sin(\omega_e t - 240^\circ)$$
  where $I_{\text{peak}} = \sqrt{2}\,I_{\text{rms}}$.
* **Resultant Rotating Air-Gap Magnetic Flux Density:**
  $$\vec{B}_s(t) = \frac{2}{3} B_{\text{peak}} \left[ i_A(t)\,\hat{u}_A + i_B(t)\,\hat{u}_B + i_C(t)\,\hat{u}_C \right] / I_{\text{peak}}, \qquad |\vec{B}_s(t)| = 0.85\text{ T}$$
* **Mechanical Shaft Power & Induced Electromagnetic Torque:**
  $$P_{\text{mech}} = \tau_e \cdot \omega_r = \tau_e \cdot \frac{2\pi n_r}{60}$$

### Calibrated System & Operating Parameters

| Parameter | Symbol | Value / Range | Unit |
| :--- | :---: | :---: | :---: |
| Rated Mechanical Power | $P_{\text{rated}}$ | $45.0$ | $\text{kW}$ |
| Rated Line-to-Line Voltage | $V_{\text{LL}}$ | $400$ | $\text{V}_{\text{rms}}$ |
| Supply Frequency | $f$ | $50$ | $\text{Hz}$ |
| Number of Magnetic Poles | $p$ | $4$ | — |
| Synchronous Speed | $n_s$ | $1{,}500$ ($157.1\text{ rad/s}$) | $\text{rpm}$ |
| Stator Inner Bore Diameter | $D_s$ | $240$ | $\text{mm}$ |
| Radial Air-Gap Length | $g$ | $1.0$ | $\text{mm}$ |
| Peak Air-Gap Flux Density | $B_{\text{peak}}$ | $0.85$ | $\text{T}$ |
| Stator Slots / Rotor Bars | $N_s / N_r$ | $24 / 28$ | — |
| **Pos 1 — No-Load** ($0.0\text{–}3.8\text{ s}$, Key `[1]`) | $s / n_r / I_{\text{rms}} / \tau_e$ | $0.2\% \;/\; 1{,}497\text{ rpm} \;/\; 28\text{ A} \;/\; 14\text{ N}\cdot\text{m}$ | — |
| **Pos 2 — Rated Load** ($3.8\text{–}9.2\text{ s}$, Key `[2]`) | $s / n_r / I_{\text{rms}} / \tau_e$ | $2.4\% \;/\; 1{,}464\text{ rpm} \;/\; 81\text{ A} \;/\; 294\text{ N}\cdot\text{m}$ | — |
| **Pos 3 — Peak Overload** ($9.2\text{–}12.6\text{ s}$, Key `[3]`) | $s / n_r / I_{\text{rms}} / \tau_e$ | $5.0\% \;/\; 1{,}425\text{ rpm} \;/\; 142\text{ A} \;/\; 540\text{ N}\cdot\text{m}$ | — |
| Visual Time Scaling Factor | — | $150\times$ slower ($14.0\text{ s}$ loop) | — |

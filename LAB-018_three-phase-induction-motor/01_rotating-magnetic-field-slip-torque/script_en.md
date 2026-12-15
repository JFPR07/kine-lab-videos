# LAB-018-01 — Social Media Copy & Metadata

- **Episode ID:** `LAB-018-01`
- **Topic:** Three-Phase Induction Motor — Rotating Magnetic Field & Slip Torque
- **Format:** `1080×1920` (9:16), `60 fps`, `12 Mbps`, `14.0 s` cycle (`150×` slower time scale)
- **Cover / Thumbnail Frame:** `0:06 – 0:07` (Pos 2: `45.0 kW` rated load, `2,928 rpm` rotor speed, `2.4%` slip, `147 N·m` torque, `B_s = 0.85 T` vector rotating)

---

## YouTube Shorts

### Title
```text
How a 3,000 rpm Rotating Field Spins a Brushless 45 kW Rotor
```

### Description
```text
Spinning a 3-phase induction rotor without brushes or magnets: mechanical commutators, or a rotating magnetic field? Inside a 45 kW 2-pole squirrel-cage motor (400 V, 50 Hz), three opposite stator phase pairs (+A/−A, +B/−B, +C/−C) fed by 120°-shifted AC currents generate a 0.85 T magnetic field rotating at 3,000 rpm.

• No-Load Operation (Pos 1 — s = 0.2%, 2,994 rpm): With minimal brake load, the 28-bar aluminum squirrel-cage rotor spins nearly in step with the 3,000 rpm rotating field, drawing 28 A rms and producing 7 N·m of torque.
• Rated 45.0 kW Load (Pos 2 — s = 2.4%, 2,928 rpm): Applying mechanical load slows the rotor to 2,928 rpm; the relative slip cuts the rotor bars, inducing axial currents (⊙ / ⊗) and generating 147 N·m of electromagnetic torque at 81 A rms.
• Peak Overload & Recovery (Pos 3 — s = 5.0%, 2,850 rpm): Under heavy brake torque, slip rises to 5.0% (2,850 rpm), driving phase current to 142 A rms and peak torque to 270 N·m before unloading smoothly across a 14.0 s cycle shown 150× slower.

Calibrated real-world design (45 kW, 400 V, 50 Hz, 2-pole squirrel-cage induction motor with 6 salient stator poles) · 14.0 s simulation cycle · 150× slower time scale — subscribe to KINE lab | by KINETIA (@kinelab.kinetia) for more engineering & physics simulations.

#Shorts #Engineering #KINElab #InductionMotor #ElectricalEngineering #Electromagnetism #RotatingMagneticField #ThreePhase #Physics #STEM
```

### Tags
```text
three phase induction motor, rotating magnetic field, squirrel cage rotor, slip torque, electrical engineering, electromagnetism simulation, AC motor physics, 3000 rpm synchronous speed, 120 degree phase shift, Lorentz force, KINE lab, KINETIA
```

### Pinned Comment
```text
What happens to the induced rotor torque if the rotor ever reaches exact synchronous speed (3,000 rpm, 0% slip) — and why?
```
---

## Instagram Reels

### Caption
```text
Spinning a 3-phase induction rotor without brushes or magnets: mechanical commutators, or a rotating magnetic field?

Inside a 45 kW 2-pole squirrel-cage induction motor (400 V, 50 Hz), nothing physically touches the rotor to deliver electrical current:

• 120°-Shifted Stator Windings: Energizing three opposite phase pairs (+A/−A, +B/−B, +C/−C) with 50 Hz three-phase currents creates a 2-pole (N–S) magnetic field of 0.85 T rotating smoothly at 3,000 rpm.
• No-Load vs. Rated 45.0 kW Load: At no-load, the 28-bar aluminum rotor spins at 2,994 rpm (0.2% slip, 28 A, 7 N·m). Under 45.0 kW rated load, the rotor lags behind at 2,928 rpm (2.4% slip), cutting the sweeping flux to induce bar currents and 147 N·m of torque at 81 A.
• Peak Overload: At 5.0% slip (2,850 rpm), current climbs to 142 A and electromagnetic torque reaches 270 N·m before smoothly unloading across a 14.0 s cycle shown 150× slower.

Calibrated real-world design · 50 Hz electrical cycle shown 150× slower — KINE lab | by KINETIA.
Full engineering simulation library on YouTube: @kinelab.kinetia

### Hashtags
#KINElab #KINETIA #ElectricalEngineering #InductionMotor #SquirrelCageMotor #Electromagnetism #RotatingMagneticField #ThreePhase #ElectricMotors #PowerEngineering #EngineeringDesign #PhysicsSimulation #TechnicalDrawing #CAD #STEM #MechanicalEngineering #LorentzForce #IndustrialEngineering #CleanTech #ScienceExplained
```

### Cover Text
```text
3,000 rpm Rotating Magnetic Field (45 kW)
```

### Alt Text
```text
Technical CAD cross-section animation of a 45 kW three-phase squirrel-cage induction motor showing six salient stator poles with copper windings, rotating magnetic flux lines, force vectors on a 28-bar aluminum rotor, and synchronized 120-degree phase current sine waves.
```

---

## Technical Parameters & Simulation Notes

- **Modeling Mode:** **Calibrated Real-World Design** — 45.0 kW, 400 V rms, 50 Hz, 2-pole three-phase squirrel-cage induction motor modeled with 6 salient stator poles (3 opposite phase pairs spaced at 120°), rendered 150× slower than real electrical frequency.

### Governing Physical Equations

1. **Synchronous Rotating Field Speed:**
   $$n_s = \frac{120\,f}{p} = \frac{120 \times 50\text{ Hz}}{2} = 3{,}000\text{ rpm} \qquad (\omega_s = 314.2\text{ rad/s})$$

2. **Rotor Slip & Mechanical Shaft Speed:**
   $$s = \frac{n_s - n_r}{n_s} \quad \Longrightarrow \quad n_r = n_s (1 - s)$$

3. **Resultant Rotating Air-Gap Flux Vector (120°-Shifted Three-Phase Excitation):**
   $$\vec{B}_s(t) = \frac{2}{3}\,B_{\text{peak}}\Big[\sin(\omega t)\,\hat{u}_A + \sin\!\left(\omega t - \tfrac{2\pi}{3}\right)\hat{u}_B + \sin\!\left(\omega t - \tfrac{4\pi}{3}\right)\hat{u}_C\Big], \qquad |\vec{B}_s(t)| = 0.85\text{ T}$$

4. **Induced Lorentz Force on Squirrel-Cage Rotor Bars:**
   $$\vec{F} = I_{\text{bar}}\,(\vec{L} \times \vec{B}_s) = \vec{F}_t + \vec{F}_r$$
   where the tangential component $\vec{F}_t$ produces net electromagnetic shaft torque $\tau_e$.

### System Parameter Table

| Parameter | Symbol | Value | Unit | Notes / Reference |
| :--- | :---: | :---: | :---: | :--- |
| Rated Mechanical Output Power | $P_{\text{rated}}$ | $45.0$ | $\text{kW}$ | Continuous S1 duty at rated load |
| Line-to-Line Voltage & Frequency | $V_{LL} / f$ | $400 / 50$ | $\text{V}_{\text{rms}}\text{ / Hz}$ | Balanced 3-phase supply ($V_{\text{ph,peak}} = 326.6\text{ V}$) |
| Magnetic Poles / Stator Geometry | $p / N_{\text{salient}}$ | $2 / 6$ | $\text{poles}$ | 3 opposite salient pole pairs ($+A/-A, +B/-B, +C/-C$) |
| Synchronous Field Speed | $n_s$ | $3{,}000$ | $\text{rpm}$ | $\omega_s = 314.2\text{ rad/s}$ |
| Air-Gap Flux Density & Radial Gap | $B_{\text{peak}} / g$ | $0.85 / 1.0$ | $\text{T / mm}$ | Constant-amplitude dipole rotating field |
| Squirrel-Cage Rotor Bars | $N_{\text{bars}}$ | $28$ | $\text{bars}$ | Cast-aluminum bars with copper end-rings |
| Operating Slip States (Pos 1 / 2 / 3) | $s$ | $0.2\text{ / }2.4\text{ / }5.0$ | $\%$ | No-load / Rated $45.0\text{ kW}$ / Peak overload |
| Mechanical Rotor Speed | $n_r$ | $2{,}994\text{ / }2{,}928\text{ / }2{,}850$ | $\text{rpm}$ | Lags synchronous field by $6\text{ / }72\text{ / }150\text{ rpm}$ |
| Stator Phase RMS Current | $I_{\text{rms}}$ | $28\text{ / }81\text{ / }142$ | $\text{A}$ | Peak instantaneous current up to $200.8\text{ A}$ at overload |
| Electromagnetic Shaft Torque | $\tau_e$ | $7\text{ / }147\text{ / }270$ | $\text{N·m}$ | $\tau_e = 147\text{ N·m}$ delivers $45.0\text{ kW}$ at $2{,}928\text{ rpm}$ |
| Visualization Time Scale | $\tau$ | $150\times\text{ slower}$ | — | $14.0\text{ s}$ deterministic cycle ($3.0$ electrical periods, $60\text{ fps}$) |

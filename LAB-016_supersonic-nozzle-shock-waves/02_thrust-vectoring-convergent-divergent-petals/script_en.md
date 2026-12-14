# LAB-016-02 — Social Media Copy & Metadata

- **Episode ID:** `LAB-016-02`
- **Topic:** Thrust-Vectoring Nozzle — ±20° Gimbal Convergent-Divergent Petals
- **Format:** `1080×1920` (9:16), `60 fps`, `12 Mbps`, `14.0 s` cycle (`15×` slower time scale)
- **Cover / Thumbnail Frame:** `0:05 – 0:06` (Pos 2: `δ_v = −20.0°` downward nozzle deflection, `+48.0 mm` upper hydraulic stroke at `280 bar`, `+44.5 kN` normal pitch force)

---

## YouTube Shorts

### Title
```text
±20° Thrust-Vectoring Nozzle Petals at 280 Bar | +44.5 kN Post-Stall Control
```

### Description
```text
Steering a supersonic fighter jet beyond aerodynamic stall: tail rudders alone, or ±20° pitch-yaw thrust-vectoring nozzle petals? Opposing 280-bar hydraulic actuators drive a gimbal sync-ring across a ±48.0 mm stroke (140 mm lever arm), tilting the divergent petals ±20.0° and deflecting a 130.0 kN afterburning supersonic plume (M = 1.89, NPR = 6.50, γ = 1.33) to generate ±44.5 kN of instantaneous normal pitch force independent of airflow over the tail.

Calibrated illustrative model (F = 130.0 kN, γ = 1.33, 280 bar) · 14.0 s simulation cycle · 15× slower time scale — KINE lab | by KINETIA.

#Shorts #Engineering #KINElab #AerospaceEngineering #SupersonicFlow #ThrustVectoring #FluidMechanics
```

### Tags
```text
thrust vectoring nozzle, supersonic nozzle, convergent divergent nozzle, shock diamonds, afterburner, hydraulic actuator, post stall maneuver, aerospace engineering, fluid mechanics, telemetry, KINE lab, KINETIA
```

### Pinned Comment
```text
At ±20.0° deflection, axial thrust drops only 6.0% (from 130.0 kN to 122.2 kN) while unlocking ±44.5 kN of normal pitch force—what mechanical or thermal trade-offs limit gimbal nozzle angles beyond ±20°?
```

---


## Instagram Reels

### Caption
```text
Steering a supersonic fighter jet beyond aerodynamic stall: tail rudders alone, or ±20° pitch-yaw thrust-vectoring nozzle petals?

When high angle-of-attack airflow separates over conventional control surfaces, a 3-actuator gimbal sync-ring redirects the engine's 130.0 kN afterburning exhaust directly at the tail:

• Pos 1 (0.0° axial cruise): Both 280-bar hydraulic cylinders stay centered (Δs = 0.0 mm), discharging a straight Mach 1.89 supersonic plume (NPR = 6.50, γ = 1.33) for F_x = 130.0 kN axial thrust and F_y = 0.0 kN normal force.
• Pos 2 (−20.0° post-stall pitch-up): The upper 280-bar actuator extends +48.0 mm (blue) while the lower retracts −48.0 mm (red) across a 140 mm gimbal lever arm, tilting the divergent petals 20.0° downward and generating F_y = +44.5 kN of upward normal pitch force (F_x = 122.2 kN).
• Pos 3 (+20.0° pitch-down recovery): Reversing the hydraulic differential (+48.0 mm lower extension, −48.0 mm upper retraction) tilts the petals 20.0° upward, inducing an upper-wall oblique shock and opposite Prandtl-Meyer expansion fan to deliver F_y = −44.5 kN downward recovery force.

Calibrated illustrative model (F = 130.0 kN, γ = 1.33, 280 bar) · 14.0 s deterministic cycle · 15× slower time scale.

Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #AerospaceEngineering #ThrustVectoring #SupersonicFlow #FluidDynamics #MechanicalEngineering #HydraulicActuators #JetPropulsion #ShockWaves #GasDynamics #EngineeringDesign #Aerodynamics #ControlSystems #CADDesign #STEMEducation #PhysicsSimulation #Turbofan #Afterburner #MechanicalDesign
```

### Cover Text
```text
±20° Thrust-Vectoring Nozzle at 280 Bar
```

### Alt Text
```text
Technical CAD cutaway animation of a 280-bar hydraulic gimbal sync-ring pivoting supersonic convergent-divergent nozzle petals ±20.0 degrees, deflecting a Mach 1.89 shock-diamond exhaust plume to generate ±44.5 kN of normal pitch control force.
```

---

## Technical Parameters

- **Modeling Mode:** **Calibrated Illustrative Model** ($F = 130.0\text{ kN}$, $\gamma = 1.33$, $P_{\text{hyd}} = 280\text{ bar}$, $15\times$ slower time scale).

### Governing Physical Equations

1. **Gimbal Sync-Ring Kinematics (3-Actuator Triad):**
   $$\delta_v(t) = -\arcsin\!\left(\frac{\Delta s(t)}{r_{\text{arm}}}\right), \qquad \Delta s_{\max} = \pm 48.0\text{ mm at } r_{\text{arm}} \approx 140\text{ mm} \implies \delta_{v,\max} = \pm 20.0^\circ$$

2. **Thrust Vector Decomposition:**
   $$F_x(t) = F \cos\delta_v(t), \qquad F_y(t) = -F \sin\delta_v(t)$$
   At $|\delta_v| = 20.0^\circ$ and $F = 130.0\text{ kN}$:
   $$F_x = 130.0 \cos(20.0^\circ) = 122.2\text{ kN}, \qquad F_y = \mp 130.0 \sin(20.0^\circ) = \pm 44.5\text{ kN}$$

3. **Supersonic Nozzle & Prandtl-Meyer Flow Reference ($\gamma = 1.33$):**
   $$\nu(M) = \sqrt{\frac{\gamma + 1}{\gamma - 1}} \arctan\!\sqrt{\frac{\gamma - 1}{\gamma + 1}(M^2 - 1)} - \arctan\!\sqrt{M^2 - 1} = 24.3^\circ \text{ at } M_{\text{jet}} = 1.89$$

### System Parameter Table

| Parameter | Symbol | Value | Unit | Notes / Assumptions |
| :--- | :---: | :---: | :---: | :--- |
| Afterburning Total Thrust | $F$ | $130.0$ | $\text{kN}$ | Constant total thrust magnitude ($\text{NPR} = 6.50$) |
| Exhaust Specific Heat Ratio | $\gamma$ | $1.33$ | — | Afterburning combustion gas mixture |
| Sonic Throat Mach Number | $M^*$ | $1.00$ | — | Choked convergent-divergent nozzle throat |
| Fully Expanded Jet Mach | $M_{\text{jet}}$ | $1.89$ | — | Prandtl-Meyer angle $\nu(1.89) = 24.3^\circ$ |
| Hydraulic Supply Pressure | $P_{\text{hyd}}$ | $280$ | $\text{bar}$ | High-pressure closed-loop servo-hydraulic system |
| Differential Actuator Stroke | $\Delta s$ | $-48.0 \text{ to } +48.0$ | $\text{mm}$ | Opposing cylinders driving 3-actuator sync-ring |
| Gimbal Lever Arm Radius | $r_{\text{arm}}$ | $140$ | $\text{mm}$ | Effective moment arm ($140.34\text{ mm}$ exact for $\pm 20.0^\circ$) |
| Nozzle Vector Deflection Angle | $\delta_v$ | $-20.0 \text{ to } +20.0$ | $\text{deg}$ | $-20.0^\circ$ downward jet / $+20.0^\circ$ upward jet |
| Normal Pitch Control Force | $F_y$ | $-44.5 \text{ to } +44.5$ | $\text{kN}$ | $F_y = -F\sin(\delta_v)$ transverse force at tail |
| Deflected Axial Thrust | $F_x$ | $122.2 \text{ to } 130.0$ | $\text{kN}$ | $F_x = F\cos(\delta_v)$ ($122.2\text{ kN}$ at $\pm 20.0^\circ$) |
| Simulation Cycle & Time Scale | $T_{\text{cycle}}$ | $14.0$ ($15\times$ slower) | $\text{s}$ | Deterministic $60\text{ fps}$ ($840$ frames) |

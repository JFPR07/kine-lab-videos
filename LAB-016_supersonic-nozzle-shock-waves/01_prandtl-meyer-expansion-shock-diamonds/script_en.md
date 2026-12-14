# LAB-016-01 — Supersonic Nozzle Shock Waves (Prandtl-Meyer Expansion & Shock Diamonds)

---

## YouTube Shorts

**Title:**
```text
How Supersonic Fighter Nozzles Create Shock Diamonds at Mach 1.89
```

**Description:**
```text
A straight tailpipe chokes at Mach 1.00. Inside a variable converging-diverging afterburning nozzle (γ = 1.33), hydraulic actuators articulate the divergent flaps from area ratio Ae/At = 1.25 to 1.42 as Nozzle Pressure Ratio climbs from NPR = 2.60 to 6.50—driving Prandtl-Meyer expansion fans (ν = 24.3°) and luminous shock diamonds at M = 1.89. Calibrated illustrative model shown 12,000× slower.
#Shorts #Engineering #KINElab #Aerodynamics #Supersonic #Propulsion #ShockDiamonds #FluidMechanics
```

**Tags:**
```text
supersonic nozzle, shock diamonds, Prandtl-Meyer expansion, Mach 1, converging diverging nozzle, afterburner, nozzle pressure ratio, compressible flow, aerodynamics, propulsion engineering, KINE lab
```

**Pinned comment:**
```text
Why do shock diamonds vanish completely at NPR = 4.45, yet reappear in both overexpanded (NPR = 2.60) and underexpanded (NPR = 6.50) regimes?
```

---

## Instagram Reels

**Caption:**
```text
A straight exhaust pipe chokes at Mach 1.00—so how does a supersonic fighter push exhaust to Mach 1.89?

By articulating a variable converging-diverging nozzle. Hot gas from the afterburner (γ = 1.33) accelerates to exactly M = 1.00 at the sonic throat, then expands through hydraulically actuated divergent flaps (Ae/At = 1.25 → 1.42) as Nozzle Pressure Ratio climbs from NPR = 2.60 to 6.50.

• NPR = 2.60 (Overexpanded, Pe < Pa): Oblique shocks form right at the nozzle lips and pinch the jet inward (M = 1.58, ν = 15.1°).
• NPR = 4.45 (Adapted, Pe = Pa): Exit pressure matches ambient air—producing a parallel supersonic stream with zero shock diamonds (M = 1.65, ν = 17.1°).
• NPR = 6.50 (Underexpanded, Pe > Pa): Radial Prandtl-Meyer expansion fans (ν = 24.3°) reflect off the outer jet boundary as oblique shocks, crossing on the centerline to ignite a train of luminous shock diamonds at M = 1.89.

Calibrated illustrative model shown 12,000× slower.

Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #AerospaceEngineering #Supersonic #ShockDiamonds #PrandtlMeyer #Propulsion #FluidDynamics #CompressibleFlow #MechanicalEngineering #JetEngine #Thermodynamics #EngineeringDesign #STEM #TechnicalDrawing #CAD #Physics #Mach1 #NozzleDesign #Aeronautics
```

**Cover text:**
```text
How Supersonic Nozzles Form Shock Diamonds at Mach 1.89
```

**Alt text:**
```text
Technical CAD cutaway animation of a twin-tail supersonic fighter's variable converging-diverging afterburning nozzle showing throat acceleration at Mach 1.00, hydraulic flap actuation, Prandtl-Meyer expansion fans, and shock diamonds synchronized with a live Mach and NPR chart.
```
---

## Technical Parameters

### Governing Compressible-Flow Equations ($\gamma = 1.33$)

1. **Isentropic Area–Mach Relation:**
   $$\frac{A_e}{A_t} = \frac{1}{M_e} \left[ \frac{2}{\gamma + 1} \left( 1 + \frac{\gamma - 1}{2} M_e^2 \right) \right]^{\frac{\gamma + 1}{2(\gamma - 1)}}$$

2. **Nozzle Pressure Ratio ($\text{NPR}$):**
   $$\text{NPR} = \frac{P_0}{P_a}$$
   - Overexpanded: $\text{NPR} < \frac{P_0}{P_e}$ ($P_e < P_a$)
   - Ideally Adapted: $\text{NPR} = \frac{P_0}{P_e} = 4.45$ ($P_e = P_a$)
   - Underexpanded: $\text{NPR} > \frac{P_0}{P_e}$ ($P_e > P_a$)

3. **Prandtl-Meyer Expansion Function $\nu(M)$:**
   $$\nu(M) = \sqrt{\frac{\gamma + 1}{\gamma - 1}} \arctan\sqrt{\frac{\gamma - 1}{\gamma + 1}(M^2 - 1)} - \arctan\sqrt{M^2 - 1}$$

### Calibrated Simulation Parameters (`CFG`)

| Parameter | Symbol | Pos 1 (Overexpanded) | Pos 2 (Adapted) | Pos 3 (Underexpanded) | Units |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Cycle Keyframe Timestamp | $t_{\text{hold}}$ | $1.6$ | $5.6$ | $10.0$ | $\text{s}$ |
| Specific Heat Ratio | $\gamma$ | $1.33$ | $1.33$ | $1.33$ | — |
| Nozzle Pressure Ratio | $\text{NPR} = P_0/P_a$ | $2.60$ | $4.45$ | $6.50$ | — |
| Exit-to-Throat Area Ratio | $A_e / A_t$ | $1.25$ | $1.31$ | $1.42$ | — |
| Throat Mach Number | $M_t$ | $1.00$ | $1.00$ | $1.00$ | — |
| Peak Jet Mach Number | $M$ | $1.58$ | $1.65$ | $1.89$ | — |
| Prandtl-Meyer Turning Angle | $\nu(M)$ | $15.1^\circ$ | $17.1^\circ$ | $24.3^\circ$ | $\text{deg}$ |
| Exit Static Pressure Condition | $P_e \text{ vs. } P_a$ | $P_e < P_a$ | $P_e = P_a$ | $P_e > P_a$ | — |
| Temporal Playback Scale | — | $12{,}000\times \text{ slower}$ | $12{,}000\times \text{ slower}$ | $12{,}000\times \text{ slower}$ | — |

### Modeling Mode Declaration

**Calibrated Illustrative Model ($\gamma = 1.33$):** All geometric contours, twin-tail supersonic fighter profile proportions, and variable converging-diverging afterburning nozzle kinematics use generic KINE lab technical nomenclature calibrated to standard compressible-flow gas dynamics ($\gamma = 1.33$, cruise altitude $11{,}000\text{ m}$) rather than proprietary manufacturer or military specifications.

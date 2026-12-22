# LAB-022-01 — Social Media Copy & Technical Script

- **Episode ID:** `LAB-022-01`
- **Topic:** Centrifugal Gas Compressor — 8-Stage Barrel Train & Tandem Dry Gas Seal (API 617 / API 692)
- **Format:** `1080×1920` (9:16), `60 fps`, `12 Mbps`, `14.0 s` cycle (time-compressed)
- **Cover / Thumbnail Frame:** `0:06` (Pos 2: Steady film at `10,500 rpm`, `P_seal = 26.0 bar`, `h = 5.0 μm`, `Q_vent = 4.20 scfm`)

---

## YouTube Shorts

**Title:**
```text
Compressing CH₄ 25 → 120 bar Oil-Free: 5.0 μm Dry Gas Seal
```

**Description:**
```text
How do you compress methane (CH₄) from 25.0 to 120.0 bar without oil contamination? Inside this 8-stage API 617 barrel compressor (2 sections × 4 closed impellers, Ø440 mm), 14 logarithmic spiral grooves (15°, 5.0 μm deep) on the rotating SiC ring lift the mating carbon face onto a 5.0 μm gas film at 10,500 rpm (Uₜᵢₚ = 241.9 m/s) — compressing to a stiffer 3.2 μm during a 34.0 bar surge while holding primary vent flow at most 10 scfm (EPA 40 CFR 60.5380b).

#Shorts #Engineering #KINElab #Turbomachinery #DryGasSeal #API617 #API692 #MechanicalEngineering
```

**Tags:**
```text
centrifugal gas compressor, dry gas seal, API 617, API 692, spiral groove seal, turbomachinery, mechanical engineering, natural gas compression, fluid dynamics, engineering simulation, seal telemetry, KINE lab
```

**Pinned comment:**
```text
What is the most critical failure mode you have seen on tandem dry gas seals in the field: gas conditioning (dew point / 1–3 μm filtration) or reverse pressurization?
```

---

## Instagram Reels

**Caption:**
```text
Compressing CH₄ gas 25 → 120 bar oil-free: wet oil seals, or a 5.0 μm dry gas seal?

Inside an 8-stage API 617 vertically split barrel compressor (2 sections × 4 closed impellers, D₂ = 440 mm, intercooler at 54.8 bar / 35.0 °C), a balance drum offsets 80–85% of axial thrust back to P₁ — leaving zero margin for shaft-sealing failure.

Here is how the API 692 tandem dry gas seal holds the line across a 14.0 s cycle (time-compressed):

• Pos 1 (0 rpm · 0.0 bar): Faces sit in full mechanical contact (h = 0.0 μm, Q_vent = 0.19 scfm).
• Lift-off (450 rpm): 14 logarithmic spiral grooves (15° angle, 5.0 μm depth) etched into the rotating SiC ring pump filtered CH₄ (1–3 μm, +20 °C dew pt) inward to separate the faces.
• Pos 2 (10,500 rpm · 26.0 bar): Steady hydrodynamic gas film of h = 5.0 μm (U_tip = 241.9 m/s, Q_vent = 4.20 scfm). Zero oil, zero rubbing wear.
• Pos 3 (34.0 bar surge): The film compresses non-linearly to h = 3.2 μm — boosting stiffness to prevent face contact while keeping primary vent flow at Q_vent = 6.80 scfm (≤ 10 scfm EPA limit).

Which seal architecture do you trust most for high-pressure natural gas service?

Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #API617 #API692 #DryGasSeal #Turbomachinery #CentrifugalCompressor #MechanicalEngineering #NaturalGas #OilAndGasEngineering #RotatingEquipment #SealTechnology #GasCompression #FluidDynamics #EngineeringSimulation #CADAnimation #TechnicalIllustration #ProcessEngineering #MechanicalDesign #STEM #IndustrialEngineering #CompressorEngineering #EnergyEngineering #EngineeringShorts #Tribology

```

**Cover text:**
```text
25 → 120 bar Oil-Free: 5.0 μm Seal
```

**Alt text:**
```text
Technical CAD cutaway animation of an 8-stage API 617 centrifugal gas compressor with an intercooler and balance line, paired with a circular magnifying lens showing an API 692 tandem dry gas seal, 14 spiral grooves on a rotating SiC ring, radial pressure profile P(r), live equations, and synchronized dual-curve chart of film gap h and seal pressure P_seal over a 14-second cycle.
```
---

## Technical Parameters

- **Modeling Mode:** Calibrated Real-World Design (API 617 9th ed., Apr 2022 · API 692 1st ed., reaffirmed Dec 2025 · EPA 40 CFR 60.5380b Subpart OOOOb; ideal $\mathrm{CH_4}$ gas with $Z = 1.0$, illustrative gas-film stiffness curve calibrated to Pos 2 / Pos 3).

### Governing Equations

$$U_{\text{tip}} = \frac{\pi D_2 N}{60}$$

$$F_{\text{open}}(N, P_{\text{seal}}, h) = F_{\text{close}}(P_{\text{seal}}) = F_{\text{spring}} + P_{\text{seal}} \cdot A_{\text{bal}}$$

$$h(P_{\text{seal}}) = h_{\text{nom}} \left(\frac{P_{\text{nom}}}{P_{\text{seal}}}\right)^{\alpha}, \qquad \alpha = \frac{\ln(5.0 / 3.2)}{\ln(34.0 / 26.0)} \approx 1.6636$$

$$\frac{n - 1}{n} = \frac{k - 1}{k \, \eta_p} = 0.2958 \implies n = 1.420$$

### Physical Parameters (`CFG` Single Source of Truth)

| Parameter | Symbol | Value | Unit / Notes |
| :--- | :---: | :---: | :--- |
| Process gas | $\mathrm{CH_4}$ | $M = 16.043$ | $\text{kg/kmol}$ ($k = 1.31$, $R = 518.26\text{ J/(kg}\cdot\text{K)}$, $Z = 1.0$) |
| Compressor configuration | — | $2 \times 4 = 8$ | closed impellers ($D_2 = 440\text{ mm}$) |
| Nominal speed | $N_{\text{nom}}$ | $10{,}500$ | $\text{rpm}$ ($U_{\text{tip}} = 241.9\text{ m/s}$) |
| Lift-off speed | $N_{\text{lift}}$ | $450$ | $\text{rpm}$ |
| Suction / Interstage / Discharge pressure | $P_1 / P_{\text{inter}} / P_2$ | $25.0 / 54.8 / 120.0$ | $\text{bar abs}$ ($\text{PR}_{\text{sec}} = 2.191$, $\text{PR}_{\text{stg}} = 1.217$) |
| Suction / Sec 1 discharge temperature | $T_1 / T_{2,\text{sec}}$ | $35.0 / 115.5$ | $^\circ\text{C}$ ($T_1 = 308.15\text{ K}$) |
| Polytropic head (section / stage) | $H_{p,\text{sec}} / H_p$ | $141.0 / 35.2$ | $\text{kJ/kg}$ ($\eta_p = 0.80$, $\psi_p = 0.602$) |
| Balance drum compensation | — | $80\text{--}85$ | $\%$ of axial thrust returned to $P_1$ |
| Seal pressure (Pos 1 / Pos 2 / Pos 3) | $P_{\text{seal}}$ | $0.0 / 26.0 / 34.0$ | $\text{bar}$ |
| Gas-film gap (Pos 1 / Pos 2 / Pos 3) | $h$ | $0.0 / 5.0 / 3.2$ | $\mu\text{m}$ |
| Primary vent flow (Pos 1 / Pos 2 / Pos 3) | $Q_{\text{vent}}$ | $0.19 / 4.20 / 6.80$ | $\text{scfm}$ (limit $\le 10.0\text{ scfm}$) |
| Spiral grooves (SiC mating ring) | — | $14$ | log-spiral, $\beta = 15.0^\circ$, depth $5.0\ \mu\text{m}$ |
| Gas conditioning | — | $1\text{--}3\ \mu\text{m}$ | $+20\ ^\circ\text{C}$ dew-point margin |
| Seal balance area / spring preload | $A_{\text{bal}} / F_{\text{spring}}$ | $0.0086\text{ m}^2 / 0.65\text{ kN}$ | illustrative API 692 scale |
| Closing force (Pos 1 / Pos 2 / Pos 3) | $F_{\text{close}}$ | $0.65 / 23.01 / 29.89$ | $\text{kN}$ ($F_{\text{open}} = F_{\text{close}}$ for $N > 450\text{ rpm}$) |
| Simulation cycle duration | $T$ | $14.0$ | $\text{s}$ ($60\text{ fps}$, periodic loop) |

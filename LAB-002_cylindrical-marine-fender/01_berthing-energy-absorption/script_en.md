# LAB-002-01 — Social Media Copy & Metadata

- **Episode ID:** `LAB-002-01`
- **Topic:** Hollow Cylindrical Rubber Cell Fender — Progressive Buckling Physics
- **Format:** `1080×1920` (9:16), `60 fps`, `14 Mbps`, `14 s` cycle (4× slower inspection scale)
- **Scheduled Release:** `2026-12-07` at `18:00` (VET / UTC-4)
- **Cover / Thumbnail Frame:** `0:09` (Pos 3: `52.5%` rated load, `δ = 839 mm`, `R = 1,452 kN`, `E = 1,019 kN·m`)

---

## YouTube Shorts

### Title
```text
How a Hollow Rubber Cell Fender Stops a 50,000-Ton Ship ⚓ | Progressive Buckling Physics
```

### Description
```text
⚓ Stopping a 50,000-ton ship at the dock: rigid concrete wall, or progressive hollow-cylinder buckling? If a 50,000-ton class tanker (54,500 t displacement) berthing at 0.16 m/s (0.31 knots) struck a bare concrete breasting dolphin, stopping over just a few millimeters would generate catastrophic reaction forces and buckle the vessel's side shell plating—so marine terminals rely on hollow cylindrical rubber cell fenders coupled to symmetric square frontal panels.

• Hollow-Cylinder Geometry & Symmetric Square Panel: Anchored to the reinforced concrete pile cap via eight M48 stainless-steel rods on a Ø1,800 mm bolt circle, the Maritime MCS 1600 G2.0 cell fender (H₀ = 1,600 mm, Ø2,000 mm flange, Ø920 mm inner bore) is centered symmetrically behind a 3,000 × 3,000 mm closed-back steel frontal frame faced with a 40 mm low-friction UHMW-PE pad and stabilized by 36 mm tension and 28 mm weight chains.
• Progressive Buckling Reaction Plateau: Unlike a linear coil spring whose force spikes proportionally to stroke, the thick elastomeric walls fold outward radially around 27% deflection (δ = 432 mm) and maintain a nearly constant reaction plateau (~1,453 kN) up to 52.5% rated deflection (δ = 840 mm)—absorbing E = 1,020 kN·m of berthing kinetic energy while spreading hull contact pressure uniformly to 161 kPa (well below the 200 kPa BSI 6349-4 hull limit).
• Viscoelastic Hysteresis Damping: During unloading, natural/SBR elastomer hysteresis dissipates ~40% of the absorbed kinetic energy internally, preventing violent vessel rebound off the pier.

Illustrative marine berthing reference case · 14 s simulation cycle · 4× slower inspection scale — KINE lab | by KINETIA.

#KINElab #KINETIA #MarineEngineering #PortEngineering #MechanicalEngineering #StructuralEngineering #Physics #Simulation
```

---

## Instagram Reels

### Caption
```text
⚓ Stopping a 50,000-ton ship at the dock: rigid concrete wall, or progressive hollow-cylinder buckling? If a 50,000-ton class tanker (54,500 t displacement) berthing at 0.16 m/s (0.31 knots) struck a bare concrete breasting dolphin, stopping over just a few millimeters would generate catastrophic reaction forces and buckle the vessel's side shell plating—so marine terminals rely on hollow cylindrical rubber cell fenders coupled to symmetric square frontal panels.

• Hollow-Cylinder Geometry & Symmetric Square Panel: Anchored to the reinforced concrete pile cap via eight M48 stainless-steel rods on a Ø1,800 mm bolt circle, the Maritime MCS 1600 G2.0 cell fender (H₀ = 1,600 mm, Ø2,000 mm flange, Ø920 mm inner bore) is centered symmetrically behind a 3,000 × 3,000 mm closed-back steel frontal frame faced with a 40 mm low-friction UHMW-PE pad and stabilized by 36 mm tension and 28 mm weight chains.
• Progressive Buckling Reaction Plateau: Unlike a linear coil spring whose force spikes proportionally to stroke, the thick elastomeric walls fold outward radially around 27% deflection (δ = 432 mm) and maintain a nearly constant reaction plateau (~1,453 kN) up to 52.5% rated deflection (δ = 840 mm)—absorbing E = 1,020 kN·m of berthing kinetic energy while spreading hull contact pressure uniformly to 161 kPa (well below the 200 kPa BSI 6349-4 hull limit).
• Viscoelastic Hysteresis Damping: During unloading, natural/SBR elastomer hysteresis dissipates ~40% of the absorbed kinetic energy internally, preventing violent vessel rebound off the pier.

Illustrative marine berthing reference case · 14 s simulation cycle · 4× slower inspection scale — KINE lab | by KINETIA.
Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #MarineEngineering #PortEngineering #MechanicalEngineering #StructuralEngineering #Physics #Simulation
```

## Technical Parameters

### Governing Physical Equations

1. **Effective Berthing Kinetic Energy Demand (`PIANC WG33` / `BS 6349-4`):**
   $$E_{\text{berth}} = \frac{1}{2}\,M_D\,C_m\,C_e\,C_s\,C_c\,v_b^2$$
   where $M_D = 54{,}500\text{ t}$ ($40{,}000\text{ DWT}$ design tanker displacement), $v_b = 0.16\text{ m/s}$ ($0.31\text{ knots}$) berthing velocity, $C_m = 1.50$ hydrodynamic added-mass coefficient, $C_e = 0.50$ eccentricity factor, and $C_s = C_c = 1.00$.

2. **Non-Linear Elastomeric Energy Absorption:**
   $$E(\delta) = \int_{0}^{\delta} R(\tilde{\delta})\,d\tilde{\delta}, \qquad \varepsilon = \frac{\delta}{H_0} \in [0, 0.525]$$
   yielding nominal energy capacity $E_{\text{nom}} = 1{,}020\text{ kN}\cdot\text{m}$ at rated deflection $\delta_{\text{nom}} = 840\text{ mm}$ ($52.5\%$ of $H_0 = 1{,}600\text{ mm}$) and nominal reaction $R_{\text{nom}} = 1{,}453\text{ kN}$.

3. **Uniform Hull Contact Pressure on Symmetric Square Panel:**
   $$p_{\text{hull}} = \frac{R(\delta)}{A_{\text{panel}}} = \frac{1{,}453\text{ kN}}{3.00\text{ m} \times 3.00\text{ m}} = 161.4\text{ kPa} < 200\text{ kPa}\;(2.04\text{ kgf/cm}^2)$$

### System Parameter Table

| Parameter | Symbol | Value | Unit | Notes / Assumptions |
| :--- | :---: | :---: | :---: | :--- |
| Design Tanker Displacement | $M_D$ | $54{,}500$ | t | $40{,}000\text{ DWT}$ tanker ($L = 220\text{ m}$, $B = 33\text{ m}$, $d = 13.2\text{ m}$) |
| Berthing Approach Velocity | $v_b$ | $0.16$ | m/s | $0.31\text{ knots}$ rated lateral berthing speed |
| Rubber Cell Fender Model | — | $\text{MCS } 1600\text{ G2.0}$ | — | Maritime International hollow cylindrical cell fender |
| Uncompressed Fender Height | $H_0$ | $1{,}600$ | mm | $\varnothing 2{,}000\text{ mm}$ mounting flange; $\varnothing 920\text{ mm}$ hollow bore |
| Rated Axial Deflection | $\delta_{\text{nom}}$ | $840$ ($52.5\%$) | mm | Buckling plateau onset at $27.0\%$ ($432\text{ mm}$) |
| Nominal Reaction Force | $R_{\text{nom}}$ | $1{,}453$ | kN | $148.2\text{ tf}$ (maximum $1{,}540\text{ kN}$ at $55.0\%$ deflection) |
| Nominal Energy Absorption | $E_{\text{nom}}$ | $1{,}020$ | kN·m | $1.02\text{ MJ}$ rated absorption; $\sim 40\%$ hysteresis damping |
| Symmetric Frontal Panel | $W \times H$ | $3{,}000 \times 3{,}000$ | mm | Closed-back Q345B steel box ($A = 9.00\text{ m}^2$, centered $e = 0$) |
| Low-Friction Facepad | $t_{\text{pad}}$ | $40$ | mm | Blue UHMW-PE bolted with $64\times 5/8"$ 316 S.S. studs |
| Uniform Hull Pressure | $p_{\text{hull}}$ | $161.4$ | kPa | Below $200\text{ kPa}$ ($2.04\text{ kgf/cm}^2$) BSI 6349-4 limit |
| Chain Restraint Assemblies | — | $36\text{ mm} / 28\text{ mm}$ | Gr. 3 | Tension chains ($118.8\text{ tf}$ MBL) & weight chains ($73.0\text{ tf}$ MBL) |
| Simulation Time Scale | $\tau$ | $4\times$ slower | — | $14.0\text{ s}$ deterministic cycle ($60\text{ fps}$) |

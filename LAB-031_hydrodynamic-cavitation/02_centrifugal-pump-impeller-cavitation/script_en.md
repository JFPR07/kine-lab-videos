# LAB-031-02 — Social Media Copy & Technical Documentation

- **Episode ID:** LAB-031-02
- **Topic:** Centrifugal Pump NPSH Cavitation & Eye Implosion (DN100, 2,950 rpm, Ø185 mm)
- **Format:** 1080×1920 (9:16), 60 fps, 14.0 s cycle (impeller slowed ~150×; Rayleigh collapse 82.8 μs slowed 25,000×)
- **Cover / Thumbnail Frame:** 0:10.4 – 0:11.2 (Pos 3: severe eye cavitation, NPSHa = 1.91 m vs. NPSHr = 2.90 m, Ps = 19.8 kPa abs, H = 33.6 m, Q = 60.0 m³/h, 148.0 MPa Rayleigh micro-loupe); alternate: 0:06.1 – 0:06.9 (Pos 2: gauge trap Ps = 31.2 kPa abs vs. Pv = 3.17 kPa abs, −3.0% head drop at H = 42.7 m, Q = 70.6 m³/h)

---

## YouTube Shorts

### Title
```text
31.2 kPa Inlet Still Boils 25 °C Water: Pump NPSH Cavitation
```

### Description
```text
Boiling cold 25 °C water inside a centrifugal pump: safe inlet pressure, or cavitation at the eye? Across a deterministic 14.0 s cycle (1080×1920, 60 fps, 840 frames), this cutaway pairs a DN100 end-suction circuit at the top (open sump, clogging basket strainer, analog flange gauge, DN80 discharge) with a center circular CAD detail lens showing the live P(r) pressure profile, hatched volute, 6-vane impeller (~150× slower), and an integrated Rayleigh bubble-collapse micro-loupe (25,000× slower) above a synchronized triple chart plotting NPSHa, NPSHr, and dashed pump head H.

• Pump & Suction Setup (25.0 °C Water, DN100 / DN80): Lifting fresh water (ρ = 997.0 kg/m³, μ = 0.890 mPa·s, speed of sound cw = 1,497 m/s) from an open sump zs = −2.00 m below shaft centerline through a DN100 Sch 40 pipe (Ds = 102.26 mm, As = 82.13 cm²; discharge DN80, Dd = 77.9 mm). With Patm = 101.33 kPa abs (10.36 m) and vapor pressure Pv = 3.17 kPa abs (0.32 m), the suction side starts with 10.36 − 2.00 − 0.32 = 8.04 m available before friction. The Ø185.0 mm 6-vane closed impeller spins at 2,950 rpm (2-pole, 50 Hz; tip speed U₂ = 28.58 m/s, nq = 24.4 SI, eye D₁ = 88.0 mm, Nss = 174.4 SI / 9,006 US within the API 610 up to 11,000 US limit). At BEP, hydraulic power is 8.60 kW and shaft power is 11.3 kW (η = 76%, typical 15 kW motor).
• Pos 1 — Clean Strainer & Safe Margin BEP (0.0–3.6 s, [1] at t = 2.0 s, Blue): With a clean basket strainer (Ktot = 6.4, friction loss hf = 1.94 m at vs = 2.44 m/s), the inlet flange gauge reads Ps = 59.9 kPa abs and NPSHa = 6.10 m stays well above NPSHr = 3.20 m (+2.90 m margin, 1.91×). The pump runs smoothly at Q = 72.0 m³/h and H = 44.0 m (eye velocities cm1 = 3.72 m/s, W₁ = 14.09 m/s, β₁ = 15.3°) with zero vapor in the eye.
• Incipient Bubbles vs. Catalog NPSH₃ (3.6–5.2 s Strainer-Clogging Ramp): Under ISO 9906 and ANSI/HI 9.6.1, catalog NPSHr does NOT mark the first bubble — it defines NPSH₃, the point where total head has already dropped 3.0%. As solids clog the basket strainer, NPSHa falls past NPSHi (≈ 1.15–1.30× NPSH₃, around 3.8–4.1 m), where the first microscopic bubbles nucleate quietly before any drop shows on a discharge gauge.
• Pos 2 — The 31.2 kPa Gauge Trap & −3.0% Head Drop (5.2–8.2 s, [2] at t = 6.5 s, NPSH₃): At NPSHa = NPSHr = 3.16 m (Ktot = 16.8, hf = 4.88 m, vs = 2.39 m/s, σ = 0.074), the suction flange gauge STILL reads Ps = 31.2 kPa abs (31.22 kPa static, 34.06 kPa stagnation) — nearly 10× higher than Pv = 3.17 kPa. Yet cold water still boils at the eye because local acceleration into the leading edge (cm1 ≈ 3.7 m/s, W₁ ≈ 14.1 m/s) creates an extra 30.90 kPa dynamic pressure drop, pinning static pressure flat at 3.16 kPa ≈ Pv. An attached red vapor sheet coats the vane suction side, dropping total head 3.0% (44.0 → 42.7 m) and shifting flow to 70.6 m³/h.
• Pos 3 — Severe Cavitation & System-Curve Collapse (8.2–12.6 s, [3] at t = 10.8 s, Red): Continued clogging pushes Ktot to 29.2 (hf = 6.13 m) and drops Ps to 19.8 kPa abs. NPSHa falls to 1.91 m vs. NPSHr = 2.90 m (−0.99 m deficit, 0.66×). Expanding vapor chokes the impeller passages, plunging head to 33.6 m (−23.6% vs. BEP) and forcing the operating point down the system curve Hsys = 10.0 + 0.006559 · Q² from 72.0 → 70.6 → 60.0 m³/h (vs = 2.03 m/s), before a smooth return to the clean baseline (12.6–14.0 s).
• 82.8 μs Rayleigh Collapse & 148.0 MPa Micro-Jets (Micro-Loupe): Shedding R₀ = 1.0 mm bubbles swept into Pcol = 125.0 kPa abs (ΔP = 121.8 kPa) implode asymmetrically near the blade wall in tc = 82.8 μs (shown 25,000× slower, ~2.07 s on screen). Plesset–Chapman collapse drives a 99.2 m/s liquid micro-jet whose water-hammer impact (ρ · cw · vjet) reaches 148.0 MPa (final shock waves above 240 MPa) — exceeding gray cast iron fatigue strength (EN-GJL-250 / ASTM A48 Cl. 35) and carving pitting craters with zero grit. (Hydrodynamic cavitation energy ladder: Venturi 139 MPa → Pump 148 MPa.)

Calibrated Real-World Design (ISO 9906 / ANSI/HI 9.6.1, Stepanoff/Gülich-type eye correlation, Rayleigh–Plesset & Plesset–Chapman; declared reference assumptions: Hsys, Ktot, Pcol = 125.0 kPa abs, R₀ = 1.0 mm) · 14.0 s cycle · impeller ~150× slower · collapse 25,000× slower. Audio: procedural hydro-mechanical foley (2,950 rpm hum with attenuated 295 Hz 6-vane blade-pass harmonic, fine crackle crossing NPSHi, gravel-like roar in Pos 3, implosion snap synced to the micro-loupe) — subscribe to KINE lab | by KINETIA (@kinelab.kinetia) for more engineering & physics simulations.

#Shorts #Engineering #KINElab #Cavitation #CentrifugalPump #NPSH #FluidMechanics #MechanicalEngineering
```

### Tags
```text
centrifugal pump cavitation, NPSH cavitation, NPSHa vs NPSHr, NPSH3 head drop, pump impeller eye cavitation, Rayleigh bubble collapse, hydrodynamic cavitation, ISO 9906, suction gauge trap, fluid mechanics, mechanical engineering, KINE lab
```

### Pinned Comment
```text
At the exact NPSH₃ threshold where pump head drops 3.0% (44.0 → 42.7 m), the suction flange gauge still reads 31.2 kPa abs — nearly 10× higher than the 3.17 kPa vapor pressure of 25 °C water. Why does water still boil inside the impeller eye when the inlet pipe looks safely pressurized, and how do you diagnose it in the field before cavitation pits the casing?
```
---

## Instagram Reels

### Caption
```text
Boiling cold 25 °C water at a 31.2 kPa inlet: safe pipe pressure, or eye cavitation?

A suction flange gauge reading 31.2 kPa abs looks safely pressurized — nearly 10× above the 3.17 kPa vapor pressure of 25 °C water. Yet inside a DN100 end-suction centrifugal pump (Ø185 mm 6-vane impeller, 2,950 rpm, open sump at zs = −2.00 m), fluid acceleration into the impeller eye drops local static pressure by 30.90 kPa straight down to Pv.

Three states across one deterministic 14.0 s cycle:
• Pos 1 (2.0 s — Safe Margin BEP): Clean basket strainer, NPSHa = 6.10 m vs. NPSHr = 3.20 m (+2.90 m margin), Ps = 59.9 kPa abs, Q = 72.0 m³/h, H = 44.0 m. Zero vapor.
• Pos 2 (6.5 s — NPSH₃, −3.0% Head): As solids clog the strainer, microbubbles start early at NPSHi (3.8–4.1 m). At NPSHa = NPSHr = 3.16 m, Ps still reads 31.2 kPa abs while vapor sheets coat the leading edge and head drops 3.0% to 42.7 m (Q = 70.6 m³/h).
• Pos 3 (10.8 s — Severe Cavitation): NPSHa falls to 1.91 m (−0.99 m deficit vs. 2.90 m NPSHr), Ps drops to 19.8 kPa abs, and head collapses to 33.6 m (−23.6%, Q = 60.0 m³/h along Hsys). Shedding clouds implode via 82.8 μs Rayleigh collapse (99.2 m/s micro-jet, 148.0 MPa impact) — exceeding gray cast iron fatigue strength.

Calibrated real-world design (ISO 9906 / ANSI/HI 9.6.1, impeller ~150× slower, collapse 25,000× slower) — KINE lab | by KINETIA.
Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #CentrifugalPump #Cavitation #NPSH #FluidMechanics #MechanicalEngineering #PumpEngineering #HydrodynamicCavitation #RotatingEquipment #Hydraulics #ProcessEngineering #ChemicalEngineering #IndustrialEngineering #FluidDynamics #ISO9906 #ReliabilityEngineering #PipingEngineering #MechanicalDesign #CADDesign #TechnicalDrawing #PhysicsSimulation #EngineeringAnimation #BubbleCollapse #STEM
```

### Cover Text
```text
31.2 kPa Inlet Still Boils 25 °C Water
```

### Alt Text
```text
Vertical 2D CAD engineering simulation showing an open sump, a clogging basket strainer, an analog suction gauge, and a DN100 end-suction centrifugal pump at the top, a circular detail lens in the center displaying a live P(r) pressure profile above the axial cutaway of a hatched volute and 6-vane impeller with red vapor cavities plus a 148 MPa Rayleigh bubble-collapse micro-loupe, and a synchronized temporal chart plotting NPSHa, NPSHr, and dashed pump head H across a 14.0 s cycle at the bottom.
```
---

## Technical Parameters

### Modeling Mode Declaration

- **Calibrated Real-World Design (`ISO 9906` / `ANSI/HI 9.6.1`):** Horizontal single-stage end-suction centrifugal pump (DN100 Sch 40 suction, DN80 discharge, 6-vane closed backward-curved impeller $\varnothing 185.0\text{ mm}$, $2{,}950\text{ rpm}$, $N_{ss} = 174.4\text{ SI} \approx 9{,}006\text{ US}$, within the `API 610` limit of $\le 11{,}000\text{ US}$).
- **Declared Reference Assumptions:** The system curve ($H_{\text{stat}} = 10.0\text{ m}$, $k_{\text{sys}} = 0.006559\text{ m}\cdot\text{h}^2/\text{m}^6$), basket-strainer clogging loss coefficient ($K_{\text{tot}}$), mean channel recovery collapse pressure ($P_{\text{col}} = 125.0\text{ kPa abs}$), and representative bubble initial radius ($R_0 = 1.0\text{ mm}$) are explicitly declared as calibrated reference assumptions.
- **IP & Naming Policy:** 100% generic technical nomenclature (`horizontal end-suction pump`, `6-vane closed impeller`, `basket strainer`, `volute casing`, `vapor sheet cavity`). Zero commercial brands, manufacturers, or proprietary model numbers.

### Governing Equations

1. **Available Net Positive Suction Head ($NPSH_a$, ISO 9906 / ANSI/HI 9.6.1):**
   $$NPSH_a = \frac{P_{\text{atm}} - P_v}{\rho g} + z_s - h_{f,s} = \frac{P_s - P_v}{\rho g} + \frac{v_s^2}{2g}, \qquad h_{f,s} = K_{\text{tot}}\frac{v_s^2}{2g}, \qquad v_s = \frac{Q}{A_s}$$
   At Pos 2 ($NPSH_3$), flange static pressure $P_s = 31.22\text{ kPa abs}$ plus velocity head gives stagnation pressure $P_{0,s} = 34.06\text{ kPa abs}$; subtracting the $30.90\text{ kPa}$ internal eye/leading-edge drop yields $P_{\min} = 3.16\text{ kPa abs} \approx P_v = 3.17\text{ kPa abs}$.

2. **Required NPSH Eye-Drop Correlation ($NPSH_r$, Stepanoff/Gülich-type):**
   $$NPSH_r = 1.15\frac{c_{m1}^2}{2g} + 0.236\frac{W_1^2}{2g}, \qquad c_{m1} = \frac{Q}{A_{\text{eye}}}, \qquad W_1 = \sqrt{c_{m1}^2 + U_1^2}, \qquad \beta_1 = \arctan\!\left(\frac{c_{m1}}{U_1}\right)$$
   Catalog $NPSH_r$ represents $NPSH_3$ ($-3.0\%$ head drop), while incipient vapor bubbles emerge earlier at $NPSH_i \approx 1.15\text{–}1.30 \times NPSH_3$ ($\approx 3.8\text{–}4.1\text{ m}$).

3. **System Equilibrium Curve, Specific Speed & Hydraulic Power:**
   $$H_{\text{sys}}(Q) = 10.0 + 0.006559\,Q^2 \quad (Q \text{ in m}^3/\text{h}), \qquad \sigma = \frac{NPSH_a}{H}, \qquad N_{ss} = \frac{N\sqrt{Q_{\text{BEP}}}}{NPSH_{r,\text{BEP}}^{0.75}}$$
   $$P_{\text{hyd}} = \rho g Q_{\text{BEP}} H_{\text{BEP}}, \qquad P_{\text{shaft}} = \frac{P_{\text{hyd}}}{\eta}$$

4. **Asymmetric Bubble Collapse (Rayleigh / Plesset–Chapman):**
   $$t_c = 0.915\,R_0\sqrt{\frac{\rho}{P_{\text{col}} - P_v}}, \qquad v_{\text{jet}} \approx 8.97\sqrt{\frac{P_{\text{col}} - P_v}{\rho}}, \qquad P_{wh} = \rho\,c_w\,v_{\text{jet}}$$

### Synchronized CFG Parameter Table

| Group | Parameter | Symbol | Value | Unit | Notes / Reference |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Fluid** | Water temperature | $T$ | $25.0$ | $^\circ\text{C}$ | Fresh water |
| | Density / dynamic viscosity | $\rho / \mu$ | $997.0 / 0.890$ | $\text{kg/m}^3 \;/\; \text{mPa}\cdot\text{s}$ | At $25.0\ ^\circ\text{C}$ |
| | Speed of sound in water | $c_w$ | $1{,}497$ | $\text{m/s}$ | Used in $P_{wh}$ water-hammer estimate |
| | Atmospheric pressure / head | $P_{\text{atm}} / h_{\text{atm}}$ | $101.33 / 10.36$ | $\text{kPa abs} \;/\; \text{m}$ | Sea-level reference |
| | Vapor pressure / head | $P_v / h_v$ | $3.17 / 0.32$ | $\text{kPa abs} \;/\; \text{m}$ | Boiling threshold at $25.0\ ^\circ\text{C}$ |
| **Suction / Pipe** | Static suction lift (open sump) | $z_s$ | $-2.00$ | $\text{m}$ | $h_{\text{atm}} + z_s - h_v = 8.04\text{ m}$ |
| | Suction pipe DN100 Sch 40 | $D_s / A_s$ | $102.26 / 82.13$ | $\text{mm} \;/\; \text{cm}^2$ | Basket strainer + foot valve |
| | Discharge pipe DN80 | $D_d$ | $77.9$ | $\text{mm}$ | Vertical outlet |
| **Pump / Impeller** | Impeller outer diameter / vanes | $D_2 / Z$ | $185.0 / 6$ | $\text{mm} \;/\; -$ | Closed, backward-curved vanes |
| | Rotational speed (2-pole, 50 Hz) | $N$ | $2{,}950$ | $\text{rpm}$ | Blade pass $295\text{ Hz}$; visual $\sim 150\times$ slower |
| | Impeller tip speed | $U_2$ | $28.58$ | $\text{m/s}$ | $\pi D_2 N / 60$ |
| | Eye / hub diameter / area | $D_1 / D_h / A_{\text{eye}}$ | $88.0 / 30.0 / 53.75$ | $\text{mm} \;/\; \text{mm} \;/\; \text{cm}^2$ | Eye tip speed $U_1 = 13.59\text{ m/s}$ |
| | Specific speed / suction specific speed | $n_q / N_{ss}$ | $24.4 / 174.4$ | $\text{SI}$ | $N_{ss} \approx 9{,}006\text{ US}$ ($\le 11{,}000\text{ US}$) |
| | BEP eye velocities / angle | $c_{m1} / W_1 / \beta_1$ | $3.72 / 14.09 / 15.3$ | $\text{m/s} \;/\; \text{m/s} \;/\; ^\circ$ | Yields $NPSH_r = 3.20\text{ m}$ |
| | BEP hydraulic / shaft power | $P_{\text{hyd}} / P_{\text{shaft}}$ | $8.60 / 11.3$ | $\text{kW}$ | $\eta = 76\%$; typical $15\text{ kW}$ motor |
| **State: Pos 1** | Safe margin BEP (`t = 2.0 s`, `0.0–3.6 s`) | $Q / H$ | $72.0 / 44.0$ | $\text{m}^3/\text{h} \;/\; \text{m}$ | Zero vapor, clean strainer |
| | Suction / required NPSH / margin | $NPSH_a / NPSH_r / \Delta$ | $6.10 / 3.20 / +2.90$ | $\text{m}$ | Ratio $1.91\times$ |
| | Velocity / loss / flange pressure | $v_s / h_{f,s} / P_s$ | $2.44 / 1.94 / 59.9$ | $\text{m/s} \;/\; \text{m} \;/\; \text{kPa abs}$ | $K_{\text{tot}} = 6.4$ |
| **Ramp** | Incipient cavitation (`3.6–5.2 s`) | $NPSH_i$ | $3.8\text{–}4.1$ | $\text{m}$ | $1.15\text{–}1.30 \times NPSH_3$ |
| **State: Pos 2** | $NPSH_3$ threshold (`t = 6.5 s`, `5.2–8.2 s`) | $Q / H$ | $70.6 / 42.7$ | $\text{m}^3/\text{h} \;/\; \text{m}$ | $-3.0\%$ head drop; $\sigma = 0.074$ |
| | Suction / required NPSH / margin | $NPSH_a / NPSH_r / \Delta$ | $3.16 / 3.16 / 0.00$ | $\text{m}$ | Attached vapor sheet on leading edge |
| | Velocity / loss / flange pressure | $v_s / h_{f,s} / P_s$ | $2.39 / 4.88 / 31.2$ | $\text{m/s} \;/\; \text{m} \;/\; \text{kPa abs}$ | $K_{\text{tot}} = 16.8$; $P_s = 31.22$, $P_{0,s} = 34.06\text{ kPa}$ |
| **State: Pos 3** | Severe cavitation (`t = 10.8 s`, `8.2–12.6 s`) | $Q / H$ | $60.0 / 33.6$ | $\text{m}^3/\text{h} \;/\; \text{m}$ | $-23.6\%$ head drop on $H_{\text{sys}}$ |
| | Suction / required NPSH / deficit | $NPSH_a / NPSH_r / \Delta$ | $1.91 / 2.90 / -0.99$ | $\text{m}$ | Ratio $0.66\times$; cloud shedding & pitting |
| | Velocity / loss / flange pressure | $v_s / h_{f,s} / P_s$ | $2.03 / 6.13 / 19.8$ | $\text{m/s} \;/\; \text{m} \;/\; \text{kPa abs}$ | $K_{\text{tot}} = 29.2$ |
| **Micro-loupe** | Initial bubble radius / recovery pressure | $R_0 / P_{\text{col}}$ | $1.0 / 125.0$ | $\text{mm} \;/\; \text{kPa abs}$ | Driving $\Delta P = 121.8\text{ kPa}$ |
| | Rayleigh collapse time | $t_c$ | $82.8$ | $\mu\text{s}$ | Slowed $25{,}000\times$ ($\approx 2.07\text{ s}$ visual) |
| | Plesset–Chapman micro-jet velocity | $v_{\text{jet}}$ | $99.2$ | $\text{m/s}$ | Asymmetric wall-directed jet |
| | Water-hammer impact pressure | $P_{wh}$ | $148.0$ | $\text{MPa}$ | Exceeds `EN-GJL-250` / `ASTM A48 Cl. 35` fatigue limit; shock waves $> 240\text{ MPa}$ |
| **Cycle** | Total loop / frame rate / reset | $T_{\text{cycle}} / \text{fps}$ | $14.0 / 60$ | $\text{s} \;/\; \text{Hz}$ | $840$ frames; return `12.6–14.0 s` |

# KINE lab | Script & Technical Metadata

- **Episode ID:** LAB-031-03
- **Topic:** 25 MW Ship Propeller Wake Cavitation & Bronze Erosion (Ø8.4 m 5-Blade FPP, C95800)
- **Format:** 1080×1920 (9:16), 60 fps, 14.0 s cycle (propeller slowed ~4× in overview; Rayleigh collapse 73.9 μs slowed 25,000×)
- **Cover / Thumbnail Frame:** `0:10.4 – 0:11.2` (Pos 3 steady plateau at 90.0 rpm; peak impact frame at `0:10.8`, where one blade sits exactly at 2 h / θ = +60° and the micro-magnifier hits `collapsePhase = 0.79` with expanding 171.8 MPa shockwaves into the C95800 crater; red sheet & cloud vapor strictly across 11–2 h vs. clean blue 6 h at P_min = 95.7 kPa; P_D = 25.00 MW, V_s = 19.6 kn, T = 2,241 kN, σ_0.7,TDC = 0.35 ≤ 0.70, σ_n = 2.11)

---

## YouTube Shorts (Vertical 9:16, ≤ 60 s)

**Title:**
```text
25 MW Ship Propeller: 171.8 MPa Vapor Jets Eating Solid Bronze
```

```text
Spinning an Ø8.40 m, 5-blade Ni-Al-Bronze (C95800) ship propeller to 90.0 rpm (25.00 MW) drops local blade pressure inside the sternpost wake to seawater vapor pressure (P_v = 1.67 kPa abs), ripping red sheet & cloud vapor strictly across the 11–2 h upper arc — while 6 h stays completely clean (95.7 kPa).

At the 2 h closure zone (θ = +60°, P_col = 159.0 kPa abs), each 1.0 mm vapor bubble collapses asymmetrically in 73.9 μs and fires a 111.1 m/s liquid micro-jet into solid bronze at 171.8 MPa water-hammer pressure (~5,400 wake passes/hour per blade).

WHY ONLY 11–2 H CAVITATES (NOT 6 H)
The exact same blade sweeps from 12 h TDC to 6 h BDC just 333 ms apart at 90.0 rpm, yet experiences two completely different pressure regimes:
• Global vs. local trap: Traditional σ_n = 2.11 looks safely high, while local σ_0.7,TDC = 0.35 (≤ 0.70 onset) exposes severe cavitation behind the sternpost.
• Hydrostatic depth swing (ΔP_rev = 59.2 kPa): At 0.7R, 12 h sits at 4.26 m draft (144.2 kPa abs) vs. 10.14 m at 6 h (203.4 kPa abs). Blade tips span 3.00 m (131.5 kPa) to 11.40 m (216.0 kPa).
• Sternpost wake peak: Flow slows behind the hull skeg (w_TDC = 0.52 vs. w_BDC = 0.16), raising suction peak (-C_p,min = 0.70 vs. 0.25). Potential pressure at 12 h drops to −139.9 kPa (clamped physically at P_v = 1.67 kPa), while 6 h holds P_min = 95.7 kPa — zero bubbles.

14.0 s OPERATING CYCLE (60 fps)
• 0:00.0–0:03.4 | [1] CLEAN THRUST (hold 0:02.0) — 45.0 rpm, V_s = 9.8 kn, P_D = 3.13 MW, T = 560 kN, Q = 663 kN·m, V_tip = 19.79 m/s, σ_0.7,TDC = 1.40 (σ_n = 8.45), P_min = 73.2 kPa (12 h) / 176.4 kPa (6 h).
• 0:03.4–0:06.4 | Ramp 45 → 64 rpm — crosses inception N_i = 63.7 rpm at t ≈ 6.24 s (8.88 MW, 13.9 kn, T = 1,124 kN, σ_0.7,TDC = 0.70, σ_n = 4.21).
• 0:06.4–0:08.0 | [2] INCEPTION (hold 0:06.5) — 64.0 rpm, 13.9 kn, 8.99 MW, T = 1,133 kN, Q = 1,342 kN·m, σ_0.7,TDC = 0.69, P_min = 1.67 kPa (pot. 0.52 kPa) / 148.9 kPa (6 h).
• 0:08.0–0:09.6 | Ramp 64 → 90 rpm — transitions to SHEET & CLOUD at 72.0 rpm as red vapor expands over 11–2 h.
• 0:09.6–0:12.6 | [3] 25 MW FULL SPEED (hold 0:10.8) — 90.0 rpm, 19.6 kn, 25.00 MW, T = 2,241 kN, Q = 2,653 kN·m, V_tip = 39.58 m/s, σ_0.7,TDC = 0.35 (σ_n = 2.11). Peak 171.8 MPa impact frame hits at 0:10.8.
• 0:12.6–0:14.0 | Smooth deceleration 90.0 → 45.0 rpm (seamless loop).

HOW TO READ THE SIMULATION
• Top band (stern profile): Side view of the hull overhang, rudder, shaft bossing, hydrostatic datum lines, 11–1 h trailing wake cloud, and optical reticle locked on 0.7R at 12 h.
• Main lens (aft view, CW): Angular P_min(θ) strip along the top (clamped flat at P_v = 1.67 kPa), skewed Ø8.40 m bronze disk with vapor restricted to 11–2 h, and clean blue flow at 6 h.
• Micro-magnifier (2 h closure): Asymmetric Rayleigh–Plesset / Plesset–Chapman collapse (R_0 = 1.0 mm, ΔP_col = 157.33 kPa, t_c = 73.9 μs, v_jet = 111.1 m/s, P_wh = 171.8 MPa) impacting a fatigue crater in C95800 bronze.
• Bottom chart: Local σ_0.7,TDC (blue) vs. cubic power P_D (red) against the 0.70 inception threshold.

LAB-031 CAVITATION TRILOGY (IMPACT LADDER)
1. LAB-031-01 | DN100 Venturi Valve (25 °C water, P_col ~110 kPa, t_c ~88 μs, v_jet = 93.0 m/s, pipe/valve metal) → 139.0 MPa
2. LAB-031-02 | Centrifugal Pump NPSH (25 °C water, P_col = 125.0 kPa, t_c = 82.8 μs, v_jet = 99.2 m/s, gray cast iron) → 148.0 MPa
3. LAB-031-03 | 25 MW Ship Propeller (15 °C seawater, P_col = 159.0 kPa, t_c = 73.9 μs, v_jet = 111.1 m/s, Ni-Al-Bronze C95800) → 171.8 MPa

DESIGN PARAMETERS & GOVERNING EQUATIONS
• Propeller: Skewed B-series FPP, NACA 66 mod @ 0.7R | D = 8.40 m, D_h = 1.50 m, Z = 5, A_E/A_0 = 0.72, (P/D)_0.7 = 0.92 (φ_p,0.7 = 22.70°), Ni-Al-Bronze C95800 (CuAl10Fe5Ni5).
• Open-water law: J = 0.60, K_T = 0.195, K_Q = 0.02748, η_0 = 67.8%, w_m = 0.25, h_s = 7.20 m (P_∞,axis = 173.8 kPa abs), BPF = 3.75–7.50 Hz.
• Seawater (15.0 °C, 35 PSU): ρ = 1,026.0 kg/m³, c_w = 1,507.0 m/s, g = 9.80665 m/s², P_atm = 101.33 kPa abs, P_v = 1.67 kPa abs.
• Equations: P_D = 2π·ρ·n³·D⁵·K_Q | t_c = 0.915·R_0·√(ρ/ΔP_col) | v_jet = 8.97·√(ΔP_col/ρ) | P_wh = ρ·c_w·v_jet.
• Slow-motion & mode: Overview slowed ~4× (4 rev / 14.0 s); Rayleigh collapse slowed 25,000× (1.8475 s period). Modeled as Calibrated Real-World Design (generic, zero trademarks).

Which stage of the LAB-031 trilogy hits hardest against its material — pipe/valve metal, gray cast iron, or C95800 bronze? Comment below.

KINE lab | by KINETIA — calibrated engineering simulations
Full library: @kinelab.kinetia

#Shorts #Engineering #KINElab #Cavitation #MarineEngineering #Propeller #FluidMechanics #NavalArchitecture #RayleighCollapse #Hydrodynamics
```

**Description:**
```text
Spinning an Ø8.4 m, 5-blade C95800 propeller to 90.0 rpm (25.00 MW) drops local pressure in the sternpost wake to P_v = 1.67 kPa (σ_0.7,TDC = 0.35 ≤ 0.70), shedding red vapor clouds across 11–2 h while 6 h stays clean (95.7 kPa).
At the 2 h closure zone (P_col = 159.0 kPa), each 1.0 mm bubble collapses asymmetrically in 73.9 μs, firing a 111.1 m/s micro-jet that hits solid Ni-Al-Bronze at 171.8 MPa water-hammer pressure (~5,400 passes/h).
Slow-motion note: propeller overview slowed ~4×; Rayleigh collapse slowed 25,000×. Finale of the LAB-031 cavitation trilogy (139 → 148 → 171.8 MPa) by KINE lab | by KINETIA.

#Shorts #Engineering #KINElab #Cavitation #MarineEngineering #Propeller #FluidMechanics #NavalArchitecture
```

**Tags:**
```text
ship propeller cavitation, marine cavitation erosion, hydrodynamic cavitation, Rayleigh collapse, Plesset-Chapman micro-jet, Ni-Al-Bronze C95800, wake cavitation, cavitation number, naval architecture, fluid mechanics, KINE lab, KINETIA
```

**Pinned Comment:**
```text
If the exact same blade spins through both points 333 ms apart, why does vapor tear into the bronze across the 11–2 h upper arc while 6 h stays completely clean (P_min = 95.7 kPa)?
```
---

## Instagram Reels (Vertical 9:16)

**Caption:**
```text
25 MW of marine propulsion can fire 171.8 MPa vapor jets straight into solid Ni-Al-Bronze.

An Ø8.4 m, 5-blade fixed-pitch propeller (C95800) runs in 15 °C seawater (ρ = 1,026 kg/m³, P_v = 1.67 kPa abs). Yet at full speed (90.0 rpm, 25.00 MW, 19.6 kn), cavitation does NOT happen evenly around the disk:

• Global σ_n = 2.11 looks safe — local σ_0.7,TDC = 0.35 (≤ 0.70 onset) exposes the truth.
• 12 h TDC (4.26 m draft): hydrostatic pressure drops 59.2 kPa relative to 6 h (144.2 vs. 203.4 kPa), and the sternpost wake peaks at w_TDC = 0.52. Sheet & cloud vapor erupt across 11–2 h.
• 6 h BDC (10.14 m draft): deeper water and clean wake (w_BDC = 0.16) hold P_min = 95.7 kPa — zero bubbles.
• 2 h closure zone (P_col = 159.0 kPa): 1.0 mm vapor bubbles collapse in 73.9 μs (slowed 25,000×), driving a 111.1 m/s micro-jet and 171.8 MPa water-hammer shockwave ~5,400 passes/hour per blade.

Trilogy finale — LAB-031 impact ladder:
Venturi (139 MPa) → Pump NPSH (148 MPa) → 25 MW Propeller (171.8 MPa).

Overview rotation slowed ~4× · Rayleigh collapse slowed 25,000×.
Modeled as Calibrated Real-World Design (KINE lab | by KINETIA).

Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #Cavitation #HydrodynamicCavitation #MarineEngineering #NavalArchitecture #ShipPropeller #FluidMechanics #Propulsion #MechanicalEngineering #EngineeringSimulation #PhysicsSimulation #CFD #RayleighCollapse #Maritime #Bronze #NiAlBronze #FatigueErosion #PressureDrop #EngineeringReels #ScienceReels #CADAnimation #STEM #Engineering
```

**Cover Text:**
```text
25 MW Propeller: 171.8 MPa Vapor Jets
```

**Alt Text:**
```text
Vertical technical CAD diagram showing a ship stern profile with rudder, 5-blade propeller, red wake vortices, and translucent hull telemetry at the top, a circular magnifying lens displaying the angular P_min(θ) profile strip, aft view of the Ø8.4 m C95800 bronze propeller disk with red sheet and cloud cavitation strictly across the 11–2 h arc (clean blue flow at 6 h), and an integrated Rayleigh collapse micro-magnifier showing a 171.8 MPa shockwave hitting bronze in the center, and a dual-axis time graph of local σ_0.7,TDC and cubic delivered power P_D over a 14.0 s cycle at the bottom.
```
---

## Technical Parameters (GitHub Documentation)

### Governing Equations

**1. Local cavitation number & resultant relative velocity at $0.7R$ TDC ($\theta = 0$):**

$$V_{0.7,\text{TDC}} = \sqrt{\left[V_s (1 - w_{\text{TDC}})\right]^2 + \left(0.7\,\pi\,n\,D\right)^2}, \qquad V_s = \frac{V_a}{1 - w_m} = \frac{J\,n\,D}{1 - w_m}$$

$$\sigma_{0.7,\text{TDC}} = \frac{P_{\infty,\text{TDC}} - P_v}{\tfrac{1}{2}\,\rho\,V_{0.7,\text{TDC}}^2}, \qquad \sigma_n = \frac{P_{\infty,\text{axis}} - P_v}{\tfrac{1}{2}\,\rho\,n^2 D^2}$$

Cavitation inception occurs when $\sigma_{0.7,\text{TDC}} \le -C_{p,\min,\text{TDC}} = 0.70$, yielding the analytical inception shaft speed:

$$N_i = 60 \sqrt{\frac{(P_{\infty,\text{TDC}} - P_v) / (-C_{p,\min,\text{TDC}})}{\tfrac{1}{2}\,\rho\,\left[\left(\tfrac{J D}{1 - w_m}(1 - w_{\text{TDC}})\right)^2 + (0.7\,\pi\,D)^2\right]}} = 63.7\text{ rpm}$$

**2. Angular wake, pressure coefficient & minimum blade pressure ($\theta = 0$ at 12 h TDC, $\theta \in (-\pi, \pi]$):**

$$w(\theta) = w_{\text{BDC}} + 0.04\,\frac{1 + \cos\theta}{2} + \left(w_{\text{TDC}} - w_{\text{BDC}} - 0.04\right)\exp\!\left[-\left(\frac{\theta}{0.72}\right)^2\right]$$

$$-C_{p,\min}(\theta) = -C_{p,\min,\text{BDC}} + \left(-C_{p,\min,\text{TDC}} + C_{p,\min,\text{BDC}}\right)\left[\operatorname{clamp}_{[0,1]}\!\left(\frac{w(\theta) - w_{\text{BDC}}}{w_{\text{TDC}} - w_{\text{BDC}}}\right)\right]^{1.25}$$

$$h(\theta) = h_s - 0.7\,\frac{D}{2}\cos\theta, \qquad P_{\infty}(\theta) = P_{\text{atm}} + \rho\,g\,h(\theta), \qquad P_{\min}(\theta) = \max\!\left(P_v,\; P_{\infty}(\theta) - (-C_{p,\min}(\theta))\,q(\theta)\right)$$

**3. Propulsion cubic law — Delivered power $P_D$, thrust $T$, torque $Q$ & open-water efficiency $\eta_0$:**

$$P_D = 2\pi\,\rho\,n^3 D^5 K_Q, \qquad T = \rho\,n^2 D^4 K_T, \qquad Q = \frac{P_D}{2\pi n} = \rho\,n^2 D^5 K_Q, \qquad \eta_0 = \frac{J\,K_T}{2\pi\,K_Q} = 67.8\%$$

**4. Asymmetric Rayleigh collapse & Plesset–Chapman micro-jet impact at 2 h ($\theta = +60^\circ$, $h = 5.73\text{ m}$):**

$$t_c = 0.915\,R_0\,\sqrt{\frac{\rho}{P_{\text{col}} - P_v}}, \qquad v_{\text{jet}} = 8.97\,\sqrt{\frac{P_{\text{col}} - P_v}{\rho}}, \qquad P_{\text{wh}} = \rho\,c_w\,v_{\text{jet}}$$

### Synchronized `CFG` Parameter Table

| Group | Parameter | Symbol | Value | Unit / Note |
| :--- | :--- | :--- | :--- | :--- |
| **Fluid (Seawater)** | Temperature / Salinity | $T$ / $S$ | 15.0 / 35 | °C / PSU |
| | Density | $\rho$ | 1,026.0 | kg/m³ |
| | Speed of sound | $c_w$ | 1,507.0 | m/s |
| | Gravity | $g$ | 9.80665 | m/s² |
| | Atmospheric pressure | $P_{\text{atm}}$ | 101.33 | kPa abs |
| | Vapor pressure | $P_v$ | 1.67 | kPa abs |
| **Propeller (FPP)** | Material designation | — | Ni-Al-Bronze C95800 | CuAl10Fe5Ni5 |
| | Propeller / Hub diameter | $D$ / $D_h$ | 8.40 / 1.50 | m |
| | Blades | $Z$ | 5 | Fixed-pitch, skewed B-series |
| | Expanded area ratio | $A_E / A_0$ | 0.72 | — |
| | Pitch-diameter ratio @ $0.7R$ | $(P/D)_{0.7}$ | 0.92 | Pitch angle $\phi_{p,0.7} = 22.70^\circ$ |
| **Hydrostatic Drafts** | Upper blade tip (12 h) | $h_{\text{tip}}$ | 3.00 | m ($P_\infty = 131.5\text{ kPa abs}$) |
| | $0.7R$ TDC (12 h) | $h_{0.7,\text{TDC}}$ | 4.26 | m ($P_{\infty,\text{TDC}} = 144.2\text{ kPa abs}$) |
| | $0.7R$ Closure (2 h, $\theta = 60^\circ$) | $h_{2\text{h}}$ | 5.73 | m ($P_{\text{col}} = 159.0\text{ kPa abs}$) |
| | Shaft centerline | $h_s$ | 7.20 | m ($P_{\infty,\text{axis}} = 173.8\text{ kPa abs}$) |
| | $0.7R$ BDC (6 h) | $h_{0.7,\text{BDC}}$ | 10.14 | m ($P_{\infty,\text{BDC}} = 203.4\text{ kPa abs}$) |
| | Lower blade tip (6 h) | $h_{\text{bot}}$ | 11.40 | m ($P_\infty = 216.0\text{ kPa abs}$) |
| | Hydrostatic swing per rev | $\Delta P_{\text{rev}}$ | 59.2 | kPa ($P_{\infty,\text{BDC}} - P_{\infty,\text{TDC}}$) |
| **Open-Water & Wake** | Advance coefficient | $J$ | 0.60 | Held constant across law |
| | Thrust / Torque coefficients | $K_T$ / $K_Q$ | 0.195 / 0.02748 | $\eta_0 = 67.8\%$ |
| | Mean / TDC / BDC wake fraction | $w_m$ / $w_{\text{TDC}}$ / $w_{\text{BDC}}$ | 0.25 / 0.52 / 0.16 | Assumed reference wake |
| | Suction pressure coeff. | $-C_{p,\min,\text{TDC}}$ / $-C_{p,\min,\text{BDC}}$ | 0.70 / 0.25 | NACA 66 mod @ $0.7R$ |
| | Inception shaft speed | $N_i$ | 63.7 | rpm (crossing at $t \approx 6.24\text{ s}$) |
| **2 h Rayleigh Collapse** | Initial bubble radius | $R_0$ | 1.0 | mm |
| | Collapse driving pressure | $P_{\text{col}}$ / $\Delta P_{\text{col}}$ | 159.0 / 157.33 | kPa abs / kPa |
| | Rayleigh collapse time | $t_c$ | 73.9 | μs (period $1.8475\text{ s}$ at $25{,}000\times$) |
| | Micro-jet velocity | $v_{\text{jet}}$ | 111.1 | m/s (Plesset–Chapman) |
| | Water-hammer impact pressure | $P_{\text{wh}}$ | 171.8 | MPa ($\rho c_w v_{\text{jet}}$) |
| | Visual time dilation | — | $\sim 4\times$ / $25{,}000\times$ | Overview (4 rev / 14 s) / micro-lupa |

### Keyframe Operating States (`14.0 s` Loop)

| State (Hold Time) | Timeline Window | $N$ (rpm) | $V_s$ (kn) | $P_D$ (MW) | $T$ (kN) | $Q$ (kN·m) | $V_{\text{tip}}$ (m/s) | $\sigma_n$ | $\sigma_{0.7,\text{TDC}}$ | $P_{\min}$ 12 h (kPa) | $P_{\min}$ 6 h (kPa) | Regime |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Pos 1** (`2.0 s`) | `0.0–3.4 s` | 45.0 | 9.8 | 3.13 | 560 | 663 | 19.79 | 8.45 | 1.40 | 73.2 | 176.4 | `CLEAN THRUST` |
| **Inception** ($t \approx 6.24\text{ s}$) | `3.4–6.4 s` ramp | 63.7 | 13.9 | 8.88 | 1,124 | 1,331 | 28.03 | 4.21 | 0.70 | 1.67 | 149.4 | Threshold crossing |
| **Pos 2** (`6.5 s`) | `6.4–8.0 s` | 64.0 | 13.9 | 8.99 | 1,133 | 1,342 | 28.15 | 4.18 | 0.69 | 1.67 *(pot. 0.52)* | 148.9 | `INCEPTION` |
| **Pos 3** (`10.8 s`) | `9.6–12.6 s` | 90.0 | 19.6 | 25.00 | 2,241 | 2,653 | 39.58 | 2.11 | 0.35 | 1.67 *(pot. −139.9)* | 95.7 *(clean)* | `SHEET & CLOUD` |

*Note: Ramp `8.0–9.6 s` smoothly climbs from `64.0` to `90.0 rpm` (switches badge to `SHEET & CLOUD` at `72.0 rpm`); decel `12.6–14.0 s` returns smoothly from `90.0` to `45.0 rpm`. At `90.0 rpm`, each blade crosses the upper wake arc `5,400 passes/h` (blade-pass frequency `BPF = 3.75–7.50 Hz`).*

### LAB-031 Trilogy Comparison Table

| Episode | System & Geometry | Fluid ($P_v$) | Collapse $P_{\text{col}}$ (kPa abs) | $R_0$ (mm) | $t_c$ (μs) | $v_{\text{jet}}$ (m/s) | $P_{\text{wh}}$ (MPa) | Target Material |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **LAB-031-01** | DN100 Venturi Valve ($P_1 = 220\text{ kPa}$, $P_t = 3.17\text{ kPa}$) | Water 25 °C (3.17 kPa) | ~110* | 1.0 | ~88* | 93.0 | 139.0 | Pipe / valve metal |
| **LAB-031-02** | Centrifugal Pump Suction (NPSH) | Water 25 °C (3.17 kPa) | 125.0 | 1.0 | 82.8 | 99.2 | 148.0 | Gray cast iron |
| **LAB-031-03** | Ø8.4 m 5-Blade FPP (25 MW Wake) | Seawater 15 °C (1.67 kPa) | 159.0 | 1.0 | 73.9 | 111.1 | 171.8 | Ni-Al-Bronze C95800 |

*\*LAB-031-01 $P_{\text{col}}$ and $t_c$ align with the documented 110–125 kPa abs / 74–88 μs Rayleigh collapse band across LAB-031-01 and LAB-031-02 (all three episodes visualize collapse slowed 25,000×).*

### Modeling Mode & Assumptions

- **Modeling Mode:** **Calibrated Real-World Design** (generic Wageningen B-series geometry, NACA 66 mod suction section at $0.7R$, Ni-Al-Bronze C95800 / CuAl10Fe5Ni5).
- **Explicit Assumptions:** Reference hull wake fractions ($w_m = 0.25$, $w_{\text{TDC}} = 0.52$, $w_{\text{BDC}} = 0.16$), peak suction pressure coefficients ($-C_{p,\min,\text{TDC}} = 0.70$, $-C_{p,\min,\text{BDC}} = 0.25$), constant open-water propulsion point ($J = 0.60$, $K_T = 0.195$, $K_Q = 0.02748$), representative cavity closure at $\theta = +60^\circ$ (2 h, $P_{\text{col}} = 159.0\text{ kPa abs}$), single bubble radius $R_0 = 1.0\text{ mm}$, and deterministic overview/micro-collapse time scaling (~4× / 25,000×). Clamped minimum pressure enforces $P_{\min} \ge P_v = 1.67\text{ kPa abs}$.
- **Trademark Policy:** Zero commercial trademarks, zero vessel names, zero operator or shipyard identifiers.

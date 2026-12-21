# LAB-024-01 — Rotational Couette Dynamic Viscometer (9:16, EN)

**Repository path:** `LAB-024_rotational-couette-viscometer/01_newtonian-vs-shear-thinning/script_en.md`
**HTML file:** `LAB-024_rotational-couette-viscometer/01_newtonian-vs-shear-thinning/LAB-024-01_9x16_en.html`
**Modeling mode:** Calibrated Illustrative Design (Narrow-Gap Concentric Couette Geometry & Synthetic Binary Fluid Model)

---

## YouTube Shorts (vertical 9:16, ≤ 60 s)

**Title:**
```text
Same 2 mm Couette Gap: 556 to 79 mPa·s Shear-Thinning Drop
```

**Description:**
```text
Measuring viscosity with one drop or one fixed speed hides how non-Newtonian fluids actually behave. Inside a concentric Couette viscometer (Rᵢ = 20.0 mm bob, Rₒ = 22.0 mm fixed cup, 10–500 rpm sweep), a Newtonian reference oil stays constant at 250.0 mPa·s while a power-law shear-thinning fluid (n = 0.50) drops 7.1× from 556.2 to 78.7 mPa·s—crossing at exactly 51.8 s⁻¹ (49.5 rpm).
Calibrated illustrative narrow-gap Couette model with visual gap scaling (not to scale) and exaggerated concave velocity profile (effective ratio 1.65) for clarity; seamless 14.0 s loop.
#Shorts #Engineering #KINElab #Rheology #CouetteFlow #FluidMechanics #NonNewtonian
```

**Tags:**
```text
Couette viscometer, viscosity measurement, shear thinning, non-Newtonian fluid, Newtonian fluid, rheology, power law fluid, dynamic viscometer, laminar Couette flow, polymer alignment, mechanical engineering, engineering telemetry
```

**Pinned comment:**
```text
If you tested both fluids at only 50 rpm, they would read the exact same viscosity (250 mPa·s)—where in your field (coatings, lubricants, food processing, drilling muds) has a single-point viscosity spec ever misled you?
```
---

## Instagram Reels (vertical 9:16)

**Caption:**
```text
Same 2 mm gap. Same spindle speed. One fluid stays 250 mPa·s; the other drops 7.1×.

Measuring viscosity at one single drop or one fixed speed hides what non-Newtonian fluids actually do. Inside a concentric Couette viscometer (Rᵢ = 20.0 mm rotating bob, Rₒ = 22.0 mm fixed cup, 10–500 rpm sweep), both test fluids experience the exact same shear rate γ̇ = ω·Rᵢ/h:

• Blue (Newtonian reference oil): viscosity stays flat at 250.0 mPa·s from 10.5 to 523.6 s⁻¹. Shear stress climbs 50× (2.62 → 130.90 Pa), and torque rises from 0.39 to 19.74 mN·m.
• Red (power-law shear-thinning fluid, K = 1.80 Pa·s⁰·⁵, n = 0.50): coiled polymer chains tangle at low shear (556.2 mPa·s, 2.22× blue) and uncoil along streamlines as shear increases, dropping to 78.7 mPa·s (31.5% of blue) at 500 rpm.
• Crossover: at 49.5 rpm (γ̇ = 51.8 s⁻¹, t = 4.46 s), both curves intersect at exactly 250.0 mPa·s, τ = 12.96 Pa, and M = 1.95 mN·m.

Same geometry, opposite conclusion depending on where you measure on the curve.

Key states across the 14.0 s loop:
• Pos 1 (10 rpm · 10.5 s⁻¹): red 556.2 mPa·s vs. blue 250.0 mPa·s (2.22×)
• Crossover (49.5 rpm · 51.8 s⁻¹): equal η = 250.0 mPa·s
• Pos 2 (100 rpm · 104.7 s⁻¹): red 175.9 mPa·s (70.4% of blue)
• Pos 3 (500 rpm · 523.6 s⁻¹): red 78.7 mPa·s (31.5% of blue)

Calibrated illustrative narrow-gap Couette model (Rₒ/Rᵢ = 1.10; visual gap not to scale, concave velocity profile exaggerated for clarity at effective ratio 1.65, 10 periodic bob revolutions per 14.0 s loop).

Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #Rheology #Viscosity #FluidMechanics #NonNewtonian #ShearThinning #CouetteFlow #Viscometer #MechanicalEngineering #ChemicalEngineering #ProcessEngineering #PhysicsSimulation #EngineeringAnimation #CADDesign #TechnicalIllustration #PolymerScience #LaminarFlow #EngineeringEducation #STEM #LabInstrumentation #FluidDynamics #MaterialsScience #IndustrialEngineering
```

**Cover text:**
```text
250 vs. 79 mPa·s: Same Shear Gap
```

**Alt text:**
```text
Technical cutaway animation of a concentric Couette dynamic viscometer comparing constant 250.0 mPa·s Newtonian oil in blue with a shear-thinning polymer fluid in red whose apparent viscosity drops from 556.2 to 78.7 mPa·s across a 10 to 500 rpm sweep, with live shear-rate equations and a dual-curve chart.
```
---

## Technical Parameters (GitHub Documentation)

* **Modeling Mode:** **Calibrated Illustrative Design** — narrow-gap concentric cylinder geometry representative of ISO 3219 / DIN 53019 coaxial viscometers ($R_o / R_i = 1.10$), driven by exact narrow-gap rheology equations paired with synthetic reference fluids and disclosed visual scaling for readability.
* **Audio & Export:** Procedural Web Audio foley (bandpass viscous shear hiss + servo spindle hum + detent/focus pings) rendered deterministically via `OfflineAudioContext` alongside `MiniMp4Muxer` (WebCodecs H.264 `avc1.64002A`, `1080×1920`, `60 fps`, `840` frames, `14.000 s`). Export with `[R]` from desktop Chrome or Edge; fallback `MediaRecorder` may drop opening frames on unsupported browsers.

### Governing Equations

$$\omega = \frac{2\pi N}{60}, \qquad \dot{\gamma} = \frac{\omega R_i}{h} = \frac{\omega R_i}{R_o - R_i}, \qquad v_{\text{bob}} = \omega R_i$$

$$G_M = 2\pi R_i^2 L = 1.508 \times 10^{-4}\ \text{m}^3, \qquad M = \tau\, G_M$$

$$\text{Newtonian (Blue):}\quad \tau_N = \eta_N \dot{\gamma}, \qquad \eta_N = 0.250\ \text{Pa}\cdot\text{s} = 250.0\ \text{mPa}\cdot\text{s}$$

$$\text{Power-Law Shear-Thinning (Red):}\quad \tau_{\text{st}} = K \dot{\gamma}^{n}, \qquad \eta_{\text{st}}(\dot{\gamma}) = K \dot{\gamma}^{n-1}$$

$$\text{Crossover:}\quad \dot{\gamma}_{\text{cross}} = \left(\frac{K}{\eta_N}\right)^{\frac{1}{1-n}} = \left(\frac{1.80}{0.250}\right)^{2} = 51.84\ \text{s}^{-1} \quad (N_{\text{cross}} = 49.50\ \text{rpm})$$

$$\text{Laminar Power-Law Velocity Profile:}\quad \frac{v(s)}{\omega R_i} = r\cdot\frac{(\beta/r)^{2/n} - 1}{\beta^{2/n} - 1}, \qquad r = 1 + s(\beta - 1),\quad s \in [0, 1]$$

### Design Constants (`CFG`)

| Parameter | Symbol / Key | Value |
| :--- | :--- | :--- |
| Inner rotating bob radius | $R_i$ (`RiMm`) | $20.0\ \text{mm}$ ($0.020\ \text{m}$) |
| Outer stationary cup radius | $R_o$ (`RoMm`) | $22.0\ \text{mm}$ ($0.022\ \text{m}$) |
| Radius ratio | $R_o / R_i$ | $1.10$ (narrow-gap) |
| Annular shear gap | $h = R_o - R_i$ (`hMm`) | $2.0\ \text{mm}$ ($0.002\ \text{m}$) |
| Submerged bob length | $L$ (`LMm`) | $60.0\ \text{mm}$ ($0.060\ \text{m}$) |
| Geometric torque factor | $G_M = 2\pi R_i^2 L$ | $1.508 \times 10^{-4}\ \text{m}^3$ ($150.80\ \text{cm}^3$) |
| Rotational speed sweep | $N$ (`nMin`–`nMid`–`nMax`) | $10.0$ / $100.0$ / $500.0\ \text{rpm}$ |
| Newtonian viscosity (Blue) | $\eta_N$ (`etaN_mPas`) | $250.0\ \text{mPa}\cdot\text{s}$ (constant) |
| Power-law consistency index (Red) | $K$ | $1.80\ \text{Pa}\cdot\text{s}^{0.5}$ |
| Flow behavior index (Red) | $n$ | $0.50$ ($n < 1$: shear-thinning) |
| Viscosity drop factor ($10 \to 500\ \text{rpm}$) | $\eta_{\text{st,min}} / \eta_{\text{st,max}}$ | $\sqrt{50} \approx 7.07\times$ |
| Cycle duration / export | $T$ (`duration`) @ `fps` | $14.0\ \text{s}$ @ $60\ \text{fps}$ ($840$ frames) |
| Visual bob revolutions / loop | `visualBobRevs` | $10$ exact rev ($4.37\times$ slower than integrated $43.72$ real rev) |
| Streamline loops (Blue / Red) | `nStreamlineRevs` / `stStreamlineRevs` | $[8, 6, 4, 2]$ / $[6, 4, 2, 1]$ at $s = [0.20, 0.40, 0.60, 0.80]$ |
| Visual profile curvature ratio | $\beta_{\text{eff}}$ (`profileVisualBeta`) | $1.65$ (exaggerated vs. real $\beta = 1.10$, where mid-gap sag is $3.7\%$ of $v_{\text{bob}}$) |

### Key Cycle States (Exact Telemetry Readouts)

| State (Key / Time) | $N$ (rpm) | $\omega$ (rad/s) | $\dot{\gamma}$ ($\text{s}^{-1}$) | $v_{\text{bob}}$ (m/s) | $\tau_N$ (Pa) | $\tau_{\text{st}}$ (Pa) | $M_N$ (mN·m) | $M_{\text{st}}$ (mN·m) | $\eta_{\text{st}}$ (mPa·s) | Ratio $\eta_{\text{st}}/\eta_N$ | Chain Label |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Pos 1** (`[1]`, $t = 1.80\ \text{s}$; hold $0.0\text{–}3.5\ \text{s}$) | $10$ | $1.05$ | $10.5$ | $0.021$ | $2.62$ | $5.82$ | $0.39$ | $0.88$ | $556.2$ | $2.22\times$ blue | *entangled chains* |
| **Crossover** ($t = 4.46\ \text{s}$, sweep) | $49.5$ | $5.18$ | $51.8$ | $0.104$ | $12.96$ | $12.96$ | $1.95$ | $1.95$ | $250.0$ | $1.00\times$ blue | *uncoiling & orienting* |
| **Pos 2** (`[2]`, $t = 6.50\ \text{s}$; hold $5.6\text{–}8.0\ \text{s}$) | $100$ | $10.47$ | $104.7$ | $0.21$ | $26.18$ | $18.42$ | $3.95$ | $2.78$ | $175.9$ | $70.4\%$ of blue | *uncoiling & orienting* |
| **Pos 3** (`[3]`, $t = 11.00\ \text{s}$; hold $10.0\text{–}12.5\ \text{s}$) | $500$ | $52.36$ | $523.6$ | $1.05$ | $130.90$ | $41.19$ | $19.74$ | $6.21$ | $78.7$ | $31.5\%$ of blue | *flow-aligned chains* |

*Note on laminar regime sanity check:* assuming a representative oil/solution density $\rho = 870\ \text{kg/m}^3$ at $500\ \text{rpm}$, the Taylor number is $\text{Ta} \approx 5.3$ (Newtonian) and $\text{Ta} \approx 53.7$ (shear-thinning at $\eta_{\text{st}} = 78.7\ \text{mPa}\cdot\text{s}$), well below the Taylor-vortex threshold ($\text{Ta}_c \approx 1{,}708$).

*Visual scaling disclosures:* (1) the $2.0\ \text{mm}$ annular gap is enlarged graphically for legibility (`gap = 2.0 mm (not to scale)`); (2) the concave power-law velocity profile uses $\beta_{\text{eff}} = 1.65$ (`concave (exagg.)`) because the real narrow-gap ratio $R_o / R_i = 1.10$ yields a mid-gap velocity of $0.4627\,v_{\text{bob}}$ vs. $0.5000\,v_{\text{bob}}$ ($3.7\%$ sag); (3) chart sweep spans $x \in [0, 550]\ \text{s}^{-1}$ and $y \in [0, 600]\ \text{mPa}\cdot\text{s}$ with smoothstep deceleration from $12.5 \to 14.0\ \text{s}$.

*Keyboard controls (Zero-UI):* `[1]` / `[2]` / `[3]` hold key states · `[0]` resume · `[Space]` pause/play · `[M]` mute/unmute procedural audio · `[R]` offline MP4 export (`LAB-024-01_9x16_en.mp4`).

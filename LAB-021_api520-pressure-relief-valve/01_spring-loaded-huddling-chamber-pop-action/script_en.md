# LAB-021-01 — Social Media Copy & Technical Documentation

- **Episode ID:** `LAB-021-01`
- **Repository Path:** `LAB-021_api520-pressure-relief-valve/01_spring-loaded-huddling-chamber-pop-action/`
- **Topic:** API 520/526 Pressure Relief Valve — Spring-Loaded Huddling Chamber & Pop-Action (CH₄, 3J4)
- **Format:** `1080×1920` (9:16), `60 fps`, `14.0 s` loop (`time-compressed`)
- **Cover / Thumbnail Frame:** `0:07` (`Pos 2`: full pop relief at `11.0 barg` / `+10%` overpressure, lift `L = 8.13 mm`, sonic `CH₄` discharge `5,751 kg/h`)

---

## YouTube Shorts (Vertical 9:16)

### Title
```text
How a Pop-Action Safety Valve Protects a Gas Separator (API 520)
```

### Description
```text
Protecting a pressurized gas separator from overpressure: a one-shot rupture disc, or a pop-action spring-loaded safety valve? A rupture disc relieves permanently and dumps the entire vessel inventory, forcing a costly plant shutdown to replace it.

Inside a conventional API 526 3J4 pressure relief valve guarding sweet process gas (CH₄) at a 10.0 barg set pressure:
• Pos 1 — Sealed (8.5 barg, L = 0.00 mm): inlet pressure pushes upward on the seat area A₁ = 830.3 mm² with Fᵤₚ = 705.8 N against a spring preload of Fₛₚᵣᵢₙg = 830.3 N (124.5 N net seating margin, 0 kg/h leak).
• Pop-Action (10.0 barg, t ≈ 4.6 s): as the disc cracks open, gas floods the annular huddling chamber skirt, expanding the effective pressure area from A₁ to A₂ = 1,120.9 mm² (+35% illustrative geometry). Upward force jumps instantly by +290.6 N, snapping the disc straight to full lift.
• Pos 2 — Full Pop Relief (11.0 barg, +10% overpressure): the valve lifts to L = 8.13 mm and vents sonic CH₄ (Mach 1.0, critical ratio rᴄ = 0.544) at W = 5,751 kg/h (1.60 kg/s) toward the flare knockout drum and elevated flare stack.
• Pos 3 — Blowdown Reseat (9.3 barg, −7.0% blowdown): once vessel pressure drops, the huddling chamber depressurizes, Aₑff collapses back to A₁, and the spring slams the disc shut (Fᵤₚ = 772.2 N, less than 830.3 N) with zero inventory loss below 9.3 barg.

Hybrid model: API 520 Part I/II, API 526 3J4 & ASME Section VIII Div. 1 calibrated sizing + illustrative huddling skirt ratio (A₂/A₁ = 1.35, kₛ = 49.5 N/mm). 14.0 s cycle, time-compressed.

Subscribe to KINE lab | by KINETIA (@kinelab.kinetia) for more engineering & physics simulations.

#Shorts #Engineering #ProcessEngineering #API520 #PressureReliefValve #SafetyValve #OilAndGas #MechanicalEngineering #KINElab #KINETIA
```

### Tags
```text
pressure relief valve, safety valve, API 520, API 526, huddling chamber, pop action valve, blowdown ring, ASME Section VIII, process engineering, gas separator, flare stack, choked flow Mach 1, mechanical engineering, KINE lab, KINETIA
```

### Pinned Comment
```text
Why does a conventional safety valve close at 9.3 barg instead of 10.0 barg when it opened at 10.0 barg? It's all about the huddling chamber hysteresis (A₁ → A₂ → A₁). What's your favorite overpressure protection detail?
```
---

## Instagram Reels (9:16)

### Cover Text
```text
Pop-Action Safety Valve: API 520 Explained
```

### Caption
```text
Protecting a gas separator from overpressure: a one-shot rupture disc, or a pop-action safety valve?

A rupture disc vents everything until the vessel is empty. A conventional spring-loaded API 526 3J4 pressure relief valve snaps wide open at set pressure, dumps only the excess gas to flare, and slams itself shut once safe pressure returns.

Here is the physics happening inside the 14-second cycle (CH₄, 10.0 barg set):
1️⃣ Sealed (8.5 barg): upward gas force on the seat (A₁ = 830.3 mm²) is 705.8 N vs 830.3 N spring preload → 124.5 N net sealing margin, 0 kg/h flow.
2️⃣ Pop-Action (10.0 barg): as the disc cracks, gas floods the huddling chamber skirt (A₁ → A₂ = 1,120.9 mm², +35% illustrative area). Force jumps +290.6 N instantly, snapping the valve open.
3️⃣ Sonic Relief (11.0 barg, +10%): full lift L = 8.13 mm vents sweet methane at Mach 1.0 (5,751 kg/h / 1.60 kg/s) to the knockout drum and flare stack.
4️⃣ Blowdown Reseat (9.3 barg, −7.0%): the chamber vents, A_eff drops back to A₁, and the spring closes the valve at 772.2 N < 830.3 N—keeping the separator online.

Hybrid model: API 520 Part I/II & API 526 3J4 sizing + illustrative huddling skirt ratio (A₂/A₁ = 1.35, k_s = 49.5 N/mm). Time-compressed.

Full engineering simulation library on YouTube: @kinelab.kinetia

#Engineering #ProcessEngineering #API520 #API526 #PressureReliefValve #SafetyValve #ASME #OilAndGas #Petrochemical #MechanicalEngineering #ChemicalEngineering #PlantSafety #FlareStack #FluidMechanics #Thermodynamics #ChokedFlow #CAD #TechnicalAnimation #STEM #EngineeringStudent #KINElab #KINETIA
```

---

## Technical Parameters & Governing Equations

### Modeling Mode Declaration
- **Calibrated Real-World Design (Standards):** API 526 `3J4` flange & orifice dimensions (`3 in × 4 in`, Class `150 × 150`, $A_1 = 830.3\text{ mm}^2 = 1.287\text{ in}^2$, $d_{\text{eq}} = 32.5\text{ mm}$), API 520 Part I critical gas sizing for sweet methane ($\text{CH}_4$), API 520 Part II inlet/backpressure limits, and ASME Section VIII Div. 1 (`+10%` single-valve non-fire overpressure accumulation). Zero proprietary manufacturer brands or logos.
- **Illustrative Geometry (Assumed for Visualization):** Huddling chamber skirt area ratio $A_2 / A_1 = 1.35$ ($A_2 = 1{,}120.9\text{ mm}^2$), helical spring rate $k_s = 49.5\text{ N/mm}$, and nominal full lift $L_{\max} = d_{\text{eq}} / 4 = 8.13\text{ mm}$.

### Single Source of Truth (`CFG` Exact Values)

| Parameter | Symbol | Value | Notes |
| :--- | :---: | :---: | :--- |
| Valve Designation | `3J4` | 3 in × 4 in, Cl. 150 | Conventional spring-loaded PRV (API 526) |
| Effective Seat Area | $A_1$ | $830.3\text{ mm}^2$ | $1.287\text{ in}^2$, $d_{\text{eq}} = 32.5\text{ mm}$ |
| Huddling Skirt Area | $A_2$ | $1{,}120.9\text{ mm}^2$ | Illustrative $1.35 \times A_1$ |
| Maximum Disc Lift | $L_{\max}$ | $8.13\text{ mm}$ | $d_{\text{eq}} / 4$ |
| Spring Rate | $k_s$ | $49.5\text{ N/mm}$ | Illustrative linear compression spring |
| Operating Pressure | $P_{\text{op}}$ | $8.5\text{ barg}$ | $85\%$ of set pressure |
| Set Pressure (MAWP) | $P_{\text{set}}$ | $10.0\text{ barg}$ | $\approx 145.0\text{ psig}$ |
| Relieving Pressure | $P_1$ | $11.0\text{ barg}$ | $12.013\text{ bara}$ ($1{,}201.3\text{ kPa abs}$, $+10\%$) |
| Reseat Pressure | $P_{\text{reseat}}$ | $9.3\text{ barg}$ | $-7.0\%$ blowdown hysteresis |
| Flare Backpressure | $P_2$ | $0.50\text{ barg}$ | $1.513\text{ bara}$ superimposed |
| Gas Specific Heat Ratio | $k$ | $1.31$ | Sweet gas ($\text{CH}_4$) |
| Molar Mass | $M$ | $16.04\text{ kg/kmol}$ | Methane ($\text{CH}_4$) |
| Relieving Temperature | $T$ | $320.0\text{ K}$ | Compressibility $Z = 1.00$ |
| API 520 Gas Constant | $C$ | $0.02641$ | SI units |
| Discharge Coefficient | $K_d$ | $0.975$ | Certified gas ($K_b = K_c = 1.00$) |
| Critical Pressure Ratio | $r_c$ | $0.544$ | $P_2 / P_1 = 0.126 \le r_c$ (Choked) |
| Rated Mass Flow | $W$ | $5{,}751\text{ kg/h}$ | $1.60\text{ kg/s}$ at Mach $1.0$ |

### Governing Equations

1. **API 520 Part I Critical Gas Constant ($C$):**
$$C = 0.03948 \sqrt{k \left(\frac{2}{k+1}\right)^{\frac{k+1}{k-1}}} = 0.02641$$

2. **Critical Pressure Ratio ($r_c$) & Choked Flow Check:**
$$r_c = \left(\frac{2}{k+1}\right)^{\frac{k}{k-1}} = 0.544$$
$$\frac{P_2}{P_1} = \frac{1.513\text{ bara}}{12.013\text{ bara}} = 0.126 \le 0.544 \implies \text{Choked (Mach } 1.0\text{)}$$

3. **API 520 Part I Critical Mass Flow Rate ($W$, SI units):**
$$W = A_1 \, C \, K_d \, P_{1,\text{kPa}} \, K_b \, K_c \sqrt{\frac{M}{T Z}} = 5{,}751\text{ kg/h} \;\;(1.60\text{ kg/s})$$

4. **Force Balance Across Disc & Huddling Chamber:**
$$F_{\text{up}} = P_{\text{in}} \cdot A_{\text{eff}}, \qquad F_{\text{spring}} = F_{\text{set}} + k_s \cdot L$$
- **Sealed ($8.5\text{ barg}$, $L = 0$):** $F_{\text{up}} = 705.8\text{ N} < F_{\text{spring}} = 830.3\text{ N}$
- **Pop-Action ($10.0\text{ barg}$, $A_1 \to A_2$):** $F_{\text{up}}$ jumps $830.3 \to 1{,}120.9\text{ N}$ ($\Delta F_{\text{pop}} = +290.6\text{ N}$)
- **Full Relief ($11.0\text{ barg}$, $L = 8.13\text{ mm}$):** $F_{\text{up}} = 1{,}233.0\text{ N} \approx F_{\text{spring}} = 1{,}232.7\text{ N}$
- **Blowdown Reseat ($9.3\text{ barg}$, $A_2 \to A_1$):** $F_{\text{up}} = 772.2\text{ N} < F_{\text{spring}} = 830.3\text{ N}$

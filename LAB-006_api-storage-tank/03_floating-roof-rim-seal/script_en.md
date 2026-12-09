# LAB-006-03 — Social Media Copy & Metadata

- **Episode ID:** `LAB-006-03`
- **Topic:** API 650 Storage Tank — Floating Roof Pantograph Shoe & Dual Rim Seal
- **Format:** `1080×1920` (9:16), `60 fps`, `12 Mbps` H.264 MP4, `14.0 s` cycle (`1,800×` slower time scale)
- **Cover / Thumbnail Frame:** `0:05 – 0:06` (`Pos 2`: `g = 270 mm` wide oval shell section, `Δg = +70 mm`, scissor pantograph extended at `17.5 kPa` radial shoe load with `0 mm` leak gap)

---

## (A) YouTube Shorts

### Title
```text
Sealing a Floating Roof Inside an Oval Steel Tank | 200 ± 70 mm Pantograph Shoe
```

### Description
```text
Keeping a floating roof sealed as tank wall roundness varies: a fixed rubber gasket, or a spring-loaded pantograph shoe? Inside an API 650 Annex C external floating roof storage tank (TK-105, Ø56.0 m × 20.0 m, 50,000 m³ nominal capacity, 8 staggered butt-welded steel courses), tank shell out-of-roundness shifts the annular rim gap across 200 ± 70 mm (130 mm to 270 mm) as the roof rises and falls—while an 850 mm galvanized steel mechanical shoe, X-arm scissor pantograph, preload leaf spring, bolted vapor barrier, and secondary wiper maintain 0 mm shoe leak gap and 99.2% vapor retention across a 14.0 s cycle shown 1,800× slower.

#Shorts #Engineering #KINElab #KINETIA #MechanicalEngineering #StructuralEngineering #OilAndGasEngineering #ChemicalEngineering #StorageTank #API650 #PhysicsSimulation

```
### Tags
```text
floating roof rim seal, mechanical shoe seal, scissor pantograph seal, API 650 storage tank, external floating roof tank, tank shell ovality, vapor barrier curtain, secondary wiper seal, mechanical engineering, oil and gas engineering, KINE lab, KINETIA
```

### Pinned Comment
```text
As a 56-meter floating roof travels 20 meters vertically, tank shell ovality shifts the rim gap by ±70 mm (130 to 270 mm), yet the mechanical shoe maintains 0 mm contact gap and 99.2% vapor retention. What causes the biggest radial wear on primary shoe seals over decades of service: horizontal butt-weld seams, wind-induced shell ovality, or wax buildup on the inner wall?
```

---

## (C) Instagram Reels

### Caption
```text
Keeping a floating roof sealed as tank wall roundness varies: a fixed rubber gasket, or a spring-loaded pantograph shoe?

Inside an API 650 Annex C external floating roof storage tank (TK-105, Ø56.0 m × 20.0 m, 50,000 m³ nominal capacity, 8 staggered steel courses), cylindrical wall out-of-roundness shifts the rim space between 130 mm and 270 mm as the floating deck rides the crude oil surface:

• Nominal Concentric Wall (Pos 1 — g = 200 mm, 25.0 kPa): In a true round shell section (Δg = 0 mm), the preload leaf spring and X-arm scissor pantograph hold the 850 mm galvanized steel shoe flush against the inner shell wall at 25.0 kPa radial contact pressure (0 mm shoe leak gap).
• Wide Oval Shell Excursion (Pos 2 — g = 270 mm, 17.5 kPa): Where the tank shell widens outward by Δg = +70 mm, the scissor pantograph extends smoothly while the flexible bolted vapor barrier curtain unfolds—preserving continuous wall contact at 17.5 kPa with zero gap opening.
• Narrow Inward Ovality & Secondary Wiper (Pos 3 — g = 130 mm, 32.5 kPa): Where the shell narrows inward by Δg = −70 mm, the pantograph arms compress to absorb the radial stroke at 32.5 kPa while the upper tip-mounted secondary wiper closes the top rim annulus—achieving 99.2% evaporative vapor retention across a 14.0 s cycle shown 1,800× slower.

API 650 Annex C mechanical shoe rim seal model with calibrated engineering parameters; illustrative reference case only · 14.0 s simulation cycle · 1,800× slower time scale — KINE lab | by KINETIA.
Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #MechanicalEngineering #StructuralEngineering #OilAndGasEngineering #ChemicalEngineering #FluidMechanics #StorageTank #API650 #RimSeal #Pantograph #MechanismDesign #IndustrialEngineering #Kinematics #PhysicsSimulation #EngineeringDesign #STEM #RefineryEngineering #ProcessEngineering #MechanicalDesign #HowItWorks
```

### Cover Text
200 ± 70 mm Gap: 0 mm Leak Seal

### Alt Text
Technical cutaway animation of an API 650 external floating roof storage tank with a circular optical loupe zooming into the rim seal assembly, showing a scissor pantograph, preload leaf spring, bolted vapor barrier, and secondary wiper keeping an 850 mm mechanical shoe pressed against a tank wall whose radial gap varies from 130 mm to 270 mm.

---

## (D) Technical Parameters

**Modeling Mode:** `Calibrated Real-World Design` — tank shell geometry, annular rim space tolerances, mechanical shoe height, radial contact pressure envelope, and vapor retention efficiency calibrated to API 650 Annex C / API MPMS Chapter 19.2 external floating roof rim seal specifications across a `14.0 s` deterministic cycle (`60 fps`, `1,800×` slower time scale).

### Governing Physical Equations

1. **Instantaneous Annular Rim Gap ($g(t)$):**
   $$g(t) = g_{\text{nom}} + \Delta g(t) = 200\text{ mm} + \Delta g(t), \qquad \Delta g(t) \in [-70\text{ mm},\, +70\text{ mm}]$$
   yielding a full operating rim-space envelope of $g(t) \in [130\text{ mm},\, 270\text{ mm}]$ while maintaining $g_{\text{shoe}} = 0\text{ mm}$ between the shoe face and the inner tank shell wall.

2. **Linearized Pantograph & Leaf-Spring Radial Shoe Contact Pressure ($P_{\text{shoe}}(t)$):**
   $$P_{\text{shoe}}(t) = P_{\text{nom}} - k_r \, \Delta g(t) = 25.0\text{ kPa} - \left(\frac{7.5\text{ kPa}}{70\text{ mm}}\right)\Delta g(t) \in [17.5\text{ kPa},\, 32.5\text{ kPa}]$$

3. **Scissor Pantograph Arm Angle ($\theta_{\text{arm}}(t)$):**
   $$\theta_{\text{arm}}(t) = \arccos\!\left(\frac{g(t) - w_{\text{mount}}}{L_{\text{arm}}}\right)$$
   coupling horizontal rim-space variations $\Delta g(t)$ directly into symmetric X-arm scissor articulation without binding against horizontal shell butt-weld seams.

### System Specifications

| Parameter | Symbol | Value | Unit | Notes / Standards |
| :--- | :---: | :---: | :---: | :--- |
| Tank Tag & Nominal Capacity | $V_{\text{nom}}$ | $\text{TK-105} \cdot 50{,}000$ | $\text{m}^3$ | API 650 Annex C external floating roof crude tank |
| Tank Diameter & Shell Height | $D \times H$ | $56.0 \times 20.0$ | $\text{m}$ | $8$ staggered butt-welded steel courses ($2.5\text{ m}$/course) |
| Nominal Annular Rim Space | $g_{\text{nom}}$ | $200$ | $\text{mm}$ | Concentric design clearance (`Pos 1`, $\Delta g = 0\text{ mm}$) |
| Shell Ovality Radial Excursion | $\Delta g$ | $\pm 70$ | $\text{mm}$ | Out-of-roundness envelope ($130\text{ mm}$ narrow to $270\text{ mm}$ wide) |
| Operating Rim Gap Range | $g(t)$ | $130 \text{–} 270$ | $\text{mm}$ | Tracked continuously by scissor pantograph linkage |
| Mechanical Shoe Contact Gap | $g_{\text{shoe}}$ | $0$ | $\text{mm}$ | Zero radial separation across full $\pm 70\text{ mm}$ excursion |
| Galvanized Steel Shoe Height | $H_{\text{shoe}}$ | $850$ | $\text{mm}$ | Submerged $300\text{ mm}$ into crude oil below rim deck |
| Radial Shoe Contact Pressure | $P_{\text{shoe}}$ | $17.5 \text{–} 32.5$ | $\text{kPa}$ | $25.0\text{ kPa}$ nominal preload via leaf spring & scissor arms |
| Dual-Seal Vapor Retention | $\eta_{\text{vap}}$ | $99.2$ | $\%$ | Primary shoe + bolted vapor barrier + secondary wiper |
| Simulation Cycle & Time Scale | — | $14.0\text{ s} \cdot 1{,}800\times$ | — | Deterministic offline H.264 MP4 export at $60\text{ fps}$ |

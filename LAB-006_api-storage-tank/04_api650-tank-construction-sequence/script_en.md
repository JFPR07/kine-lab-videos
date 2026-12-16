# LAB-006-04 — Social Media Copy & Metadata

- **Episode ID:** `LAB-006-04`
- **Topic:** API 650 Bottom-Up Erection — Tank `TK-106` (`Ø16.0 m × 12.5 m`, `2,500 m³`, Stepped Shell & Self-Supporting Cone Roof)
- **Format:** `1080×1920` (9:16), `60 fps`, `12 Mbps`, `36.0 s` cycle (`shown 80,000× slower`)
- **Cover / Thumbnail Frame:** `0:29` (`Pos 3`: 16-sector self-supporting cone roof `12.0 mm` at `16.5°` slope, crown cap & vent, `P_base = 122.6 kPa`, `σ_θ1 = 95.6 MPa`)

---

## YouTube Shorts

**Title:**
```text
Building a 12.5 m Steel Tank Under API 650: Staggered Floor & Stepped Shell
```

**Description:**
```text
Watch the full 36-second conventional bottom-up erection of API 650 storage tank TK-106 (Ø16.0 m × 12.5 m, 2,500 m³; shown 80,000× slower). Staggered 6.0 mm bottom plates are scribed to Ø16.0 m and trimmed before butt-welding the 16-plate 8.0 mm annular ring, stacking five stepped shell courses (10.0 → 8.0 → 6.0 mm) flush from the base, closing the 16-sector self-supporting cone roof (12.0 mm, zero internal columns), installing the full-wrap helical stairway, and running a 12.5 m full-height hydrostatic test (122.6 kPa, σ_θ1 = 95.6 MPa).

#Shorts #Engineering #KINElab #API650 #CivilEngineering #StructuralEngineering #SteelTank #MechanicalEngineering
```

**Tags:**
```text
API 650, storage tank construction, bottom-up tank erection, annular bottom plate, stepped shell courses, self-supporting cone roof, hydrostatic test, hoop stress, KINE lab, structural engineering, pressure vessels, crawler crane
```
**Pinned comment:**
```text
Why do API 650 storage tanks trim the staggered center bottom plates to Ø16.0 m before welding the thicker 8.0 mm annular ring underneath the shell wall?
```
---


## Instagram Reels

**Caption:**
```text
Why isn’t a 12.5 m steel storage tank built with uniform wall thickness—and why is the floor scribed before the annular ring goes in?

Under API 650, hydrostatic pressure increases linearly with depth (P_base = 122.6 kPa at 12.5 m), so shell thickness steps down from 10.0 mm in Course 1 to 8.0 mm in Course 2 and 6.0 mm in Courses 3–5.

Here is the real bottom-up field sequence (TK-106 · Ø16.0 m × 12.5 m · 2,500 m³ · shown 80,000× slower):
1. Concrete ringwall poured → staggered running-bond 6.0 mm center bottom plates laid overhanging Ø16.0 m → circular perimeter scribed & excess offcuts trimmed → 16 curved 8.0 mm annular plates butt-welded around the perimeter + central drainage sump.
2. Five stepped courses (8 plates/course with staggered vertical seams) erected flush plate-by-plate from the base upward.
3. 16-sector self-supporting cone roof (16.5° slope, 12.0 mm plates, zero internal columns) closed with the center crown cap ("gorro chino") and API 2000 gooseneck vent, followed by scaffold removal and full-wrap safety-yellow helical stairway installation.
4. Full-height 12.5 m hydrostatic water fill verifying Course 1 hoop stress (σ_θ1 = 95.6 MPa).

Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #API650 #Engineering #CivilEngineering #StructuralEngineering #MechanicalEngineering #SteelConstruction #StorageTank #TankConstruction #Hydrotest #IndustrialEngineering #CAD #EngineeringAnimation #ProcessEngineering #WeldingEngineering #ConstructionSequence #STEM
```

**Cover text:**
```text
API 650 Tank Build: Floor to 12.5 m Hydrotest
```

**Alt text:**
```text
Technical blueprint animation showing the 36-second bottom-up construction sequence of an API 650 steel storage tank (Ø16.0 m by 12.5 m), including staggered floor scribing, 16-plate annular ring welding, five stepped shell courses, a 16-sector self-supporting cone roof, helical stairway, and 12.5 m hydrostatic pressure test.
```
---

## Technical Parameters (`Calibrated Real-World Design`)

- **Modeling Mode:** `Calibrated Real-World Design` (API 650 1-Foot Method & API 2000 atmospheric venting)
- **Simulation Cycle:** $T_{\text{cycle}} = 36.0\text{ s}$ (`shown 80,000× slower`), Keyframes: `Pos 1 = 7.6 s`, `Pos 2 = 14.5 s`, `Pos 3 = 29.0 s`

### Governing Equations
$$P_{\text{base}} = \rho_w \cdot g \cdot h_w$$
$$\sigma_{\theta,1} = \frac{4.9 \cdot D \cdot (h_w - 0.3)}{t_1}$$

| Parameter | Symbol / ID | Value | Unit | Notes |
| :--- | :--- | :---: | :---: | :--- |
| Tank Designation & Standard | `TK-106` | API 650 / API 2000 | — | Conventional bottom-up erection |
| Nominal Diameter & Height | $D \times H$ | $16.0 \times 12.5$ | $\text{m}$ | Nominal capacity $2,500\text{ m}^3$ |
| Bottom Center Plates | $t_{\text{bottom}}$ | $6.0$ | $\text{mm}$ | Staggered running-bond, scribed to $\varnothing 16.0\text{ m}$ |
| Annular Bottom Ring | $t_{\text{annular}}$ | $8.0$ | $\text{mm}$ | $16$ butt-welded curved plates placed post-trim |
| Shell Courses (5 × 2.5 m) | $t_1 \dots t_5$ | $10.0, 8.0, 6.0, 6.0, 6.0$ | $\text{mm}$ | $8$ plates/course, staggered vertical seams |
| Self-Supporting Cone Roof | $t_{\text{roof}}, \alpha$ | $12.0\text{ mm} \,/\, 16.5^\circ$ | — | $16$ overlapping sectors, $0$ internal columns |
| Peak Hydrostatic Base Pressure | $P_{\text{base}}$ | $122.6$ | $\text{kPa}$ | Water $G = 1.00$ ($\rho_w = 1000\text{ kg/m}^3$, $h_w = 12.5\text{ m}$) |
| Peak Course 1 Hoop Stress | $\sigma_{\theta,1}$ | $95.6$ | $\text{MPa}$ | Evaluated at $h_w = 12.5\text{ m}$ |

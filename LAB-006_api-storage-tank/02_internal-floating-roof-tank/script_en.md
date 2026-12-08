# LAB-006-02 — Social Media Copy & Metadata

- **Episode ID:** `LAB-006-02`
- **Topic:** API 650 Storage Tank — Aluminum Geodesic Dome, Honeycomb Internal Floating Roof & Bleeder Vent
- **Format:** `1080×1920` (9:16), `30 fps`, `10 Mbps`, `14.0 s` cycle (`1,800×` slower time scale)
- **Cover / Thumbnail Frame:** `0:06 – 0:07` (`Pos 2`: `18.0 m` full-contact float, bleeder vent `SEALED (0 mm)`, `< 10% LEL`, `−98%` VOC loss)

---

## YouTube Shorts

### Title
```text
Storing Volatile Fuel Under a Geodesic Dome Without Explosive Vapor ⚙️ | Internal Floating Roof Tank
```

### Description
```text
Storing volatile fuel under a fixed roof without an explosive vapor zone: an open liquid surface, or a geodesic dome shielding an internal floating deck? ⚙️ Inside an API 650 Annex G/H storage tank (Ø56.0 m × 20.0 m, 8 staggered steel courses on a concrete ringwall), a self-supporting aluminum geodesic dome shields a 50 mm full-contact aluminum honeycomb internal floating roof (IFR) across a 14.0 s fill-and-drain cycle.

• Landed Maintenance & Open Bleeder Vent (Pos 1 — 2.2 m Level, 110 mm Bleeder Lift): At the 2.2 m low-level landing (5,419 m³ stored), tubular support legs carry the 1,650 kN floating deck deadweight above the lower manhole while a floor striker foot opens the automatic bleeder vent to 110 mm—equalizing pressure and purging vapor safely into the ventilated dome headspace.
• Buoyant Liftoff & Full-Contact Float (Pos 2 — 2.5 m → 18.0 m, 0 mm Vapor Space): Rising fuel lifts the 50 mm aluminum honeycomb deck off its legs at 2.5 m (0.30 m draft, unloading legs from 1,650 kN to 0 kN) and closes the bleeder vent to 0 mm (SEALED). Up to 18.0 m (44,334 m³ working capacity), dual wiper rim seals, grounding shunts, and a slotted anti-rotation guide pole keep zero vapor space beneath the deck—cutting VOC losses by 98% while peripheral eave vents hold the geodesic dome headspace below 10% LEL.
• Controlled Drawdown & Leg Touchdown (Pos 3 — 18.0 m → 2.2 m): Draining fuel lowers the deck smoothly until its tubular legs land back on the floor bearing pads at 2.2 m, automatically reopening the bleeder vent to 110 mm across a 14.0 s cycle shown 1,800× slower.

API 650 Annex G/H internal floating roof tank model with calibrated engineering parameters; illustrative reference case only · 14.0 s simulation cycle · 1,800× slower time scale — subscribe to KINE lab | by KINETIA (@kinelab.kinetia) for more engineering & physics simulations.

#KINElab #KINETIA #MechanicalEngineering #StructuralEngineering #ChemicalEngineering #OilAndGasEngineering #FluidMechanics #StorageTank #GeodesicDome #API650 #PhysicsSimulation
```

---

## Instagram Reels

### Caption
```text
Storing volatile fuel under a fixed roof without an explosive vapor zone: an open liquid surface, or a geodesic dome shielding an internal floating deck? ⚙️ Inside an API 650 Annex G/H storage tank (Ø56.0 m × 20.0 m, 8 staggered steel courses on a concrete ringwall), a self-supporting aluminum geodesic dome shields a 50 mm full-contact aluminum honeycomb internal floating roof (IFR) across a 14.0 s fill-and-drain cycle.

• Landed Maintenance & Open Bleeder Vent (Pos 1 — 2.2 m Level, 110 mm Bleeder Lift): At the 2.2 m low-level landing (5,419 m³ stored), tubular support legs carry the 1,650 kN floating deck deadweight above the lower manhole while a floor striker foot opens the automatic bleeder vent to 110 mm—equalizing pressure and purging vapor safely into the ventilated dome headspace.
• Buoyant Liftoff & Full-Contact Float (Pos 2 — 2.5 m → 18.0 m, 0 mm Vapor Space): Rising fuel lifts the 50 mm aluminum honeycomb deck off its legs at 2.5 m (0.30 m draft, unloading legs from 1,650 kN to 0 kN) and closes the bleeder vent to 0 mm (SEALED). Up to 18.0 m (44,334 m³ working capacity), dual wiper rim seals, grounding shunts, and a slotted anti-rotation guide pole keep zero vapor space beneath the deck—cutting VOC losses by 98% while peripheral eave vents hold the geodesic dome headspace below 10% LEL.
• Controlled Drawdown & Leg Touchdown (Pos 3 — 18.0 m → 2.2 m): Draining fuel lowers the deck smoothly until its tubular legs land back on the floor bearing pads at 2.2 m, automatically reopening the bleeder vent to 110 mm across a 14.0 s cycle shown 1,800× slower.

API 650 Annex G/H internal floating roof tank model with calibrated engineering parameters; illustrative reference case only · 14.0 s simulation cycle · 1,800× slower time scale — KINE lab | by KINETIA.
Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #MechanicalEngineering #StructuralEngineering #ChemicalEngineering #OilAndGasEngineering #FluidMechanics #StorageTank #GeodesicDome #API650 #PhysicsSimulation
```

---

## Technical Parameters & Simulation Notes

### Governing Physical Equations

1. **Automatic Bleeder Vent Lift & Support Leg Load Transfer:**
   $$L_{\text{bleed}}(h) = \begin{cases} 110\text{ mm (OPEN)}, & h \le h_{\text{landed}} = 2.2\text{ m} \\[6pt] 110 \left(1 - \dfrac{h - h_{\text{landed}}}{\Delta h_{\text{draft}}}\right)\text{ mm}, & 2.2\text{ m} < h < 2.5\text{ m} \\[8pt] 0\text{ mm (SEALED)}, & h \ge h_{\text{liftoff}} = 2.5\text{ m} \end{cases}$$
   $$F_{\text{legs}}(h) = \begin{cases} 1{,}650\text{ kN}, & h \le 2.2\text{ m} \\[6pt] 1{,}650 \left(1 - \dfrac{h - 2.2}{0.30}\right)\text{ kN}, & 2.2\text{ m} < h < 2.5\text{ m} \\[8pt] 0\text{ kN}, & h \ge 2.5\text{ m} \end{cases}$$
   where $\Delta h_{\text{draft}} = h_{\text{liftoff}} - h_{\text{landed}} = 0.30\text{ m}$ is the buoyant liftoff transition band.

2. **Full-Contact Honeycomb Deck Elevation & Stored Fuel Volume:**
   $$z_{\text{deck}}(h) = \max\!\left(h_{\text{landed}},\, h\right), \qquad V(h) = \frac{\pi D^2}{4}\, h$$
   With $D = 56.0\text{ m}$ ($A = 2{,}463.0\text{ m}^2$), stored fuel volume scales from $V(2.2\text{ m}) = 5{,}419\text{ m}^3$ at leg touchdown to $V(18.0\text{ m}) = 44{,}334\text{ m}^3$ at maximum operating level with $0\text{ mm}$ vapor gap beneath the honeycomb deck.

### System Parameter Table

| Parameter | Symbol | Value | Unit | Notes / Standards |
| :--- | :---: | :---: | :---: | :--- |
| Tank Nominal Diameter | $D$ | $56.0$ | m | Cylindrical vertical steel shell ($A = 2{,}463.0\text{ m}^2$) |
| Tank Shell Height | $H$ | $20.0$ | m | $8$ staggered butt-welded courses ($2.5\text{ m}$ each) |
| Fixed Roof Architecture | — | Aluminum Geodesic Dome | — | Self-supporting triangulated space-frame (API 650 Annex G) |
| Internal Floating Roof (IFR) | $t_{\text{deck}}$ | $50$ | mm | Full-contact aluminum honeycomb deck ($0\text{ mm}$ vapor gap) |
| Nominal Geometric Capacity | $V_{\text{nom}}$ | $50{,}000$ | $\text{m}^3$ | $44{,}334\text{ m}^3$ working capacity at $h_{\max} = 18.0\text{ m}$ |
| Landed Deck Maintenance Level | $h_{\text{landed}}$ | $2.2$ | m | Tubular support legs bearing $1{,}650\text{ kN}$; bleeder open |
| Buoyant Liftoff Liquid Level | $h_{\text{liftoff}}$ | $2.5$ | m | Deck lifts off legs ($0\text{ kN}$); bleeder vent seals ($0\text{ mm}$) |
| Maximum Operating Liquid Level | $h_{\max}$ | $18.0$ | m | Full-contact float below geodesic dome tension ring |
| Automatic Bleeder Vent Lift | $L_{\text{bleed}}$ | $110 \rightarrow 0$ | mm | `OPEN` (`110 mm`) when landed; `SEALED` (`0 mm`) when floating |
| Headspace Vapor Concentration | $\text{LEL}$ | $< 10\%$ | — | Maintained by peripheral circulation eave vents |
| Evaporative VOC Loss Reduction | $\Delta\dot{m}_{\text{VOC}}$ | $-98\%$ | — | Full-contact honeycomb deck + dual wiper rim seals |
| Simulation Time Scale | $\tau$ | $1{,}800\times$ slower | — | $14.0\text{ s}$ deterministic cycle ($30\text{ fps}$ MP4 export) |

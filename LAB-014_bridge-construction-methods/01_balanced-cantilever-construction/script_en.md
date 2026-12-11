# LAB-014-01 — Balanced Cantilever Bridge Construction & Overhead Form Traveler

## YouTube Shorts

### Title
```text
Building a 200 m Canyon Bridge Without Scaffolding | 8,400 kN Post-Tensioning
```

### Description
```text
Building a 200-meter concrete bridge across a deep canyon without ground scaffolding: massive falsework towers, or balanced cantilever form travelers? Using four balanced overhead form travelers atop two 80 m piers, symmetric 5.0 m hollow box-girder segments advance across the canyon with zero pier overturning unbalance (ΔM = 0.0 MN·m) before mid-span closure transforms the cantilevers into a continuous frame (Calibrated Illustrative Model, 450,000× faster).

#Shorts #Engineering #KINElab #KINETIA #CivilEngineering #StructuralEngineering #BridgeConstruction #PostTensioning #MechanicalEngineering
```

### Tags
```text
balanced cantilever bridge, overhead form traveler, segmental bridge construction, post-tensioning tendons, hollow box girder, pier hogging moment, mid-span closure, civil engineering simulation, structural engineering, KINE lab, KINETIA, bridge engineering
```

### Pinned Comment
```text
At mid-span closure (200.0 m), stressing the bottom continuity tendons at 12,600 kN drops the pier hogging moment from −285 MN·m down to −218 MN·m—what structural constraint changes when the two cantilever tips lock together?
```

---

## Instagram Reels

### Caption
```text
Building a 200-meter concrete bridge across a deep canyon without ground scaffolding: massive falsework towers, or balanced cantilever form travelers?

• Symmetric Pier Tables & Early Cantilevers (Pos 1 — 52.0 m): Two 80.0 m reinforced concrete piers founded on bedrock pile caps support rigidly cast 12.0 m pier tables (24.0 m initial deck). Threaded rear tie-down bars with bearing plates anchor the overhead steel truss against overturning as segments 1–4 are cast and stressed (M_pier = −38 MN·m, ΔM = 0.0 MN·m).
• Form Traveler Launch & Progressive Post-Tensioning (Pos 2 — 198.0 m): Across segments 5–18, horizontal hydraulic cylinders (blue) advance the overhead form travelers along top-deck steel rails in 5.0 m increments while the box-girder depth tapers parabolically from 10.5 m at the pier to 4.2 m near mid-span. Each 5.0 m segment is locked in compression by top cantilever tendons (19 × Ø15.7 mm) stressed in red at F_PT = 8,400 kN/pair as pier hogging moment reaches M_pier = −285 MN·m.
• Mid-Span Closure & Continuity Redistribution (Pos 3 — 200.0 m): When opposing cantilevers meet at mid-span, a 2.0 m central closure segment is poured and bottom continuity tendons are stressed to 12,600 kN—converting two determinate cantilevers into a continuous hyperstatic frame and dropping pier hogging moment by 23.5% to M_pier = −218 MN·m (Calibrated Illustrative Model · 14 s cycle · 450,000× faster).

Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #CivilEngineering #StructuralEngineering #BridgeEngineering #BridgeConstruction #PostTensioning #BoxGirder #CantileverBridge #MechanicalEngineering #HydraulicEngineering #InfrastructureEngineering #EngineeringSimulation #PhysicsSimulation #ConstructionEngineering #ConcreteStructures #StructuralMechanics #GeotechnicalEngineering #HeavyCivil #EngineeringDesign
```

### Cover Text
```text
200 m Canyon Bridge Without Ground Scaffolding
```

### Alt Text
```text
Technical CAD cross-section animation of an overhead form traveler casting and post-tensioning 5.0 m concrete box-girder segments across an 80 m deep canyon, paired with live pier hogging moment and deck span telemetry curves.
```

---

## Technical Parameters

### Modeling Mode Declaration
- **Calibrated Illustrative Model:** Geometric dimensions, segmental construction sequence, post-tensioning tendon forces, and pier hogging moment redistribution represent a calibrated structural engineering reference model for a 400 m three-span ($100\text{ m} + 200\text{ m} + 100\text{ m}$) cast-in-place balanced cantilever box-girder bridge; no proprietary formwork manufacturer, contractor, or trademarked structure is represented.

### Governing Structural & Kinematic Relations

1. **Parabolic Box-Girder Haunch Depth Profile ($s \in [6.0, 100.0]\text{ m}$ from pier centerline):**
   $$h(s) = h_{\text{mid}} + \left(h_{\text{pier}} - h_{\text{mid}}\right)\left(\frac{100.0 - s}{94.0}\right)^2$$
   with $h_{\text{pier}} = 10.5\text{ m}$ at the pier table edge ($s = 6.0\text{ m}$) and $h_{\text{mid}} = 4.2\text{ m}$ at mid-span ($s = 100.0\text{ m}$).

2. **Balanced Cantilever Pier Equilibrium:**
   $$\Delta M_{\text{unbal}}(t) = M_{\text{left}}(t) - M_{\text{right}}(t) = 0.0\text{ MN}\cdot\text{m}$$
   achieved by synchronized casting and post-tensioning of opposite segment pairs ($4$ overhead form travelers operating simultaneously).

3. **Continuity Post-Tensioning Moment Redistribution at Mid-Span Closure:**
   $$\Delta M_{\text{pier, closure}} = M_{\text{pier, cont}} - M_{\text{pier, cant}} = -218 - (-285) = +67\text{ MN}\cdot\text{m}\quad (-23.5\%\text{ hogging reduction})$$

### Physical & Simulation Parameter Table

| Parameter | Symbol | Value | Unit | Notes / Assumptions |
| :--- | :---: | :---: | :---: | :--- |
| Total bridge & main span length | $L_{\text{tot}} \,/\, L_{\text{main}}$ | $400.0 \,/\, 200.0$ | $\text{m}$ | Three-span layout ($100 + 200 + 100\text{ m}$) |
| Main reinforced concrete pier height | $H_{\text{pier}}$ | $80.0$ | $\text{m}$ | Bedrock pile caps; river channel at $-80\text{ m}$ |
| Pier table length (2 piers) | $L_0$ | $12.0$ | $\text{m}$ | $24.0\text{ m}$ initial deck length ($t = 0.0\text{ s}$) |
| Cast-in-place segment length & count | $L_{\text{seg}} \,/\, N_{\text{seg}}$ | $5.0\text{ m} \,/\, 18$ | — | Per cantilever arm ($4$ balanced form travelers) |
| Box-girder depth (pier / mid-span) | $h_{\text{pier}} \,/\, h_{\text{mid}}$ | $10.5 \,/\, 4.2$ | $\text{m}$ | Parabolic soffit haunch variation |
| Cantilever top post-tensioning force | $F_{\text{PT}}$ | $8{,}400$ | $\text{kN/pair}$ | $19 \times \varnothing 15.7\text{ mm}$ strands stressed in pairs |
| Mid-span closure segment & continuity PT | $L_{\text{cl}} \,/\, F_{\text{cont}}$ | $2.0\text{ m} \,/\, 12{,}600\text{ kN}$ | — | Bottom-slab continuity tendons at Pos 3 |
| Pier hogging moment (Pos 1 / Pos 2 / Pos 3) | $M_{\text{pier}}$ | $-38 \,/\, -285 \,/\, -218$ | $\text{MN}\cdot\text{m}$ | $23.5\%$ hogging relief after mid-span closure |
| Pier overturning unbalance | $\Delta M_{\text{unbal}}$ | $0.0$ | $\text{MN}\cdot\text{m}$ | Balanced symmetric pair construction |
| Cycle duration & time compression | $T_{\text{loop}} \,/\, \tau$ | $14.0\text{ s} \,/\, 450{,}000\times$ | — | $60\text{ fps}$ deterministic cycle (`1080×1920`) |

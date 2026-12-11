# LAB-015-01 — Social Media Copy & Metadata

- **Episode ID:** `LAB-015-01`
- **Topic:** EPB Tunnel Boring Machine — Face Pressure Balance, Hydraulic Thrust & Precast Segment Lining
- **Format:** `1080×1920` (9:16), `60 fps`, `12 Mbps` H.264 MP4, `14.0 s` cycle (`300×` faster time scale)
- **Cover / Thumbnail Frame:** `0:05 – 0:06` (`Pos 2`: `70.0 MN` hydraulic shield advance, `2.80 bar` EPB chamber balance, `1.80 m` ring stroke)

---

## YouTube Shorts

### Title
```text
Digging a 10 m Tunnel Under City Buildings Without Collapse | 2.80 bar EPB
```

### Description
```text
Excavating a 10-meter metro tunnel beneath city buildings without surface collapse: drill-and-blast mining, or a pressurized EPB tunnel boring machine? At 25 m urban cover below an −8.0 m water table, a Ø10.0 m Earth Pressure Balance (EPB) shield holds conditioned soil at 2.80 bar against 2.75 bar of earth and hydrostatic pressure—advancing 1.80 m per ring under 70.0 MN of hydraulic thrust while limiting surface settlement to 3.2 mm (well below the 10 mm urban threshold).

Calibrated illustrative model · 14.0 s deterministic cycle · 300× faster time scale — KINE lab | by KINETIA (@kinelab.kinetia).

#Shorts #Engineering #KINElab #KINETIA #Tunneling #CivilEngineering #GeotechnicalEngineering #MechanicalEngineering #TBM #Hydraulics
```

### Tags
```text
EPB tunnel boring machine, earth pressure balance shield, TBM excavation, precast concrete tunnel lining, hydraulic thrust jacks, screw conveyor pressure gradient, urban tunneling settlement, geotechnical engineering, civil engineering, mechanical engineering, KINE lab, KINETIA
```

### Pinned Comment
```text
Balancing 2.75 bar of underground soil and groundwater pressure with a 2.80 bar pressurized muck chamber limits surface building settlement to just 3.2 mm. Which subsystem is most critical to keeping that face pressure stable during continuous excavation: the foam conditioning nozzles at the cutterhead, the inclined screw conveyor pressure gradient, or the tail shield grease wire-brush seals?
```

---

## Instagram Reels

### Caption
```text
Excavating a 10-meter metro tunnel beneath city buildings without surface collapse: drill-and-blast mining, or a pressurized EPB tunnel boring machine?

Beneath city foundations at 25 m cover and an −8.0 m water table, a Ø10.0 m Earth Pressure Balance (EPB) tunnel boring machine excavates and lines a metro bore continuously without destabilizing overlying structures:

• Face Pressure Equilibrium (Pos 1 — 2.80 bar vs. 2.75 bar): Inside the sealed excavation chamber, foam-conditioned soil is pressurized to 2.80 bar (F_face = 22.0 MN over A_face = 78.54 m²), counterbalancing 2.75 bar of combined geostatic and hydrostatic ground pressure so surface settlement stays at 3.2 mm (< 10 mm limit).
• Hydraulic Thrust & Screw Conveyor Discharge (Pos 2 — 70.0 MN, Δx = 0.00 → 1.80 m): Driven at 1.8 rpm, the Ø10.0 m disc-cutter wheel excavates ahead while 28 perimeter hydraulic jacks (28 × 2,500 kN = 70.0 MN at 315 bar) push off the last concrete ring across a 1.80 m stroke, and an inclined screw conveyor steps muck down from 2.80 bar to 0.00 bar atmospheric belt discharge.
• Jack Retraction & Precast Ring Assembly (Pos 3 — 1.80 m × 400 mm Lining): Once the 1.80 m stroke completes, thrust jacks retract to 0.0 MN while chamber pressure remains locked at 2.80 bar; the mechanical segment erector places a 6 + 1 key reinforced concrete ring inside the grease-brush-sealed tail shield, followed by simultaneous annular backfill grouting.

Calibrated illustrative model · 14.0 s simulation cycle · 300× faster time scale — KINE lab | by KINETIA.
Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #Tunneling #CivilEngineering #GeotechnicalEngineering #MechanicalEngineering #UndergroundConstruction #Hydraulics #StructuralEngineering #TBM #MetroConstruction #EngineeringDesign #PhysicsSimulation #STEM #Infrastructure #HowItWorks #HeavyMachinery #SoilMechanics #ConcreteStructures #TunnelEngineering
```

### Cover Text
```text
10 m Tunnel Under City Buildings: 3.2 mm Settlement
```

### Alt Text
```text
Orthogonal urban geological cutaway showing a 10-meter diameter Earth Pressure Balance tunnel boring machine advancing 25 meters beneath city buildings and an 8-meter water table, paired with a circular longitudinal CAD cutaway of the cutterhead, 2.80 bar EPB chamber, inclined screw conveyor, 70.0 MN thrust jacks, and precast concrete segment erector, live pressure and thrust equations, and a synchronized 14.0-second timeline graph.
```

---

## Technical Parameters

**Modeling Mode:** `Calibrated Illustrative Model` — generic KINE lab engineering nomenclature and calibrated full-scale urban soft-ground EPB shield parameters across a deterministic `14.0 s` cycle (`60 fps`, `300×` faster time scale).

### Governing Physical Equations

1. **Excavation Face Area ($A_{\text{face}}$) & Chamber Support Force ($F_{\text{face}}$):**
   $$A_{\text{face}} = \frac{\pi D^2}{4} = \frac{\pi (10.0\ \text{m})^2}{4} = 78.54\ \text{m}^2$$
   $$F_{\text{face}} = P_{\text{face}} \cdot A_{\text{face}} = (2.80 \times 10^5\ \text{Pa}) \times 78.54\ \text{m}^2 = 21.99\ \text{MN} \approx 22.0\ \text{MN}$$
   maintaining a $+0.05\ \text{bar}$ positive overbalance above combined geostatic and hydrostatic ground pressure ($P_{\text{earth}} = 2.75\ \text{bar}$) to prevent face collapse and restrict surface settlement to $\delta_{\text{surf}} = 3.2\ \text{mm} < 10.0\ \text{mm}$.

2. **Total Perimeter Hydraulic Thrust Force ($F_{\text{thrust}}$) & Ring Advance Stroke ($\Delta x$):**
   $$F_{\text{thrust}}(t) = N_{\text{jacks}} \cdot F_{\text{jack}}(t) = 28 \times 2{,}500\ \text{kN} = 70.0\ \text{MN} \quad (\text{at } P_{\text{hyd}} = 315\ \text{bar})$$
   $$\Delta x(t) \in [0.00\ \text{m},\ 1.80\ \text{m}], \qquad V_{\text{ring}} = A_{\text{face}} \cdot L_{\text{ring}} = 78.54\ \text{m}^2 \times 1.80\ \text{m} = 141.37\ \text{m}^3$$

3. **Screw Conveyor Controlled Pressure Dissipation:**
   $$\Delta P_{\text{screw}} = P_{\text{face}} - P_{\text{atm}} = 2.80\ \text{bar} \rightarrow 0.00\ \text{bar}$$

### System Specifications

| Parameter | Symbol | Value | Unit | Notes / Assumptions |
| :--- | :---: | :---: | :---: | :--- |
| Shield / Cutterhead Outer Diameter | $D$ | $10.0$ | $\text{m}$ | Full-face rotary disc cutterhead ($A_{\text{face}} = 78.54\ \text{m}^2$) |
| Urban Overburden Cover Depth | $H_{\text{cover}}$ | $25.0$ | $\text{m}$ | Ground surface ($0.0\ \text{m}$) to tunnel crown ($-25.0\ \text{m}$) |
| Groundwater Table Elevation | $z_{\text{WT}}$ | $-8.0$ | $\text{m}$ | Hydrostatic + effective earth pressure $P_{\text{earth}} = 2.75\ \text{bar}$ |
| EPB Chamber Target Pressure | $P_{\text{face}}$ | $2.80$ | $\text{bar}$ | Foam-conditioned muck support ($F_{\text{face}} = 22.0\ \text{MN}$) |
| Controlled Surface Settlement | $\delta_{\text{surf}}$ | $3.2$ | $\text{mm}$ | Below $10.0\ \text{mm}$ urban building protection threshold |
| Cutterhead Rotational Speed | $\omega_{\text{ch}}$ | $1.8$ | $\text{rpm}$ | Disc cutters + intake slots + foam conditioning nozzles |
| Perimeter Thrust Jack Battery | $N_{\text{jacks}} \times F_{\text{jack}}$ | $28 \times 2{,}500$ | $\text{kN}$ | Total thrust $F_{\text{thrust}} = 70.0\ \text{MN}$ at $315\ \text{bar}$ hydraulic pressure |
| Ring Advance Stroke / Width | $\Delta x_{\max} / L_{\text{ring}}$ | $1.80$ | $\text{m}$ | Blue extension (`2.2–8.4 s`); Red retraction (`8.4–12.2 s`) |
| Precast Concrete Segment Lining | $t_{\text{seg}}$ | $400$ | $\text{mm}$ | $1.80\ \text{m}$ ring width, $6$ segments $+ 1$ key, tail grease seals |
| Screw Conveyor Pressure Drop | $P_{\text{screw}}$ | $2.80 \rightarrow 0.00$ | $\text{bar}$ | Helical discharge from pressurized chamber to belt conveyor |
| Simulation Cycle & Time Scale | $T_{\text{cycle}} / \tau$ | $14.0\ \text{s} \cdot 300\times$ | — | Deterministic offline H.264 MP4 export at $60\ \text{fps}$ |

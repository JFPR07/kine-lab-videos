## (A) YouTube Shorts (Vertical 9:16)

**Title:**
How a 50,000 m³ Floating Roof Tank Cuts Vapor Loss by 97%

**Description:**
Instead of leaving a volatile vapor headspace beneath a fixed cone roof, an API 650 Annex C external floating roof tank rides directly on the crude oil surface using an annular hollow rim pontoon and dual rim seals. Watch how the 2,400 kN deck lifts off its 2.2 m maintenance support legs at 2.5 m liquid level, rises to 18.2 m with zero vapor space (−97% VOC evaporative loss), and articulates its submerged swivel-joint rainwater drain and rolling ladder across a 14-second fill-and-drain cycle (shown 1,800× slower).

#Shorts #Engineering #KINElab #MechanicalEngineering #FluidMechanics

**Tags:**
external floating roof tank, API 650 storage tank, crude oil storage tank, floating roof pontoon, swivel joint roof drain, rolling ladder tank, mechanical engineering animation, VOC emissions reduction, civil and structural engineering, industrial process simulation, telemetry animation, KINE lab

**Pinned Comment:**
Why must the roof rainwater drain pipe articulate through sealed swivel joints submerged inside the crude oil instead of draining through an open standpipe? Share your engineering take below.

---

## (B) YouTube Long-form (16:9 Chapter Breakdown)

**Title:**
External Floating Roof Tank (API 650 Annex C): Buoyant Pontoon, Swivel Drain & Support Legs

**Description:**
A quantitative engineering cutaway of a Ø56 m × 20 m (50,000 m³ nominal) external floating roof storage tank built on a concrete ringwall foundation with an 8-course staggered steel shell. This simulation tracks liquid elevation h(t) from 2.2 m to 18.2 m, buoyancy liftoff at 2.5 m, axial load transfer across the 2.2 m tubular support legs (2,400 kN landed vs. 0 kN buoyant), articulated swivel-joint rainwater drainage from the central roof sump, and rolling ladder kinematics across a 14.0-second cycle (shown 1,800× slower).

**Chapters:**
- `00:00` — Pos 1 (2.2 m Level): Roof landed on 2.2 m tubular support legs (2,400 kN axial load; lower shell manhole clear below deck)
- `00:02` — Filling & Liftoff (2.5 → 18.2 m): Buoyancy unloads legs to 0 kN; pontoon deck eliminates vapor headspace (−97% VOC loss)
- `00:07` — Draining & Pos 3 Touchdown (18.2 → 2.2 m): Swivel-joint drain folds cleanly as support legs land back on floor bearing pads

**Thumbnail Brief:**
Cutaway cross-section of the Ø56 m external floating roof tank showing the buoyant blue pontoon deck at 18.2 m, submerged swivel-joint roof drain, and bold callout "Zero Vapor Space · −97% VOC Loss".

**End-Screen CTA:**
Watch LAB-006-02 next to see how an internal floating roof tank adds a fixed geodesic dome and perimeter vents to shield fuel from rainwater and wind.

---

## (C) Instagram Reels (Vertical 9:16)

**Caption:**
Storing 50,000 m³ of crude oil without an explosive vapor headspace: a fixed cone roof, or a buoyant pontoon deck that rides the liquid level? ⚙️

In an API 650 Annex C external floating roof tank (Ø56 m × 20 m), an annular hollow rim pontoon and primary/secondary rim seals float directly on the crude oil surface—eliminating the vapor space above the liquid and cutting volatile organic compound (VOC) evaporative losses by 97%.

During maintenance at 2.2 m liquid level, the 2,400 kN roof rests on tubular support legs above the lower shell manhole. As crude enters the tank, hydrostatic buoyancy lifts the deck off its legs at 2.5 m (dropping leg load to 0 kN) and carries it up to 18.2 m (44,827 m³ stored). Throughout the entire stroke, a wheeled rolling ladder tracks along the roof runway while a 3-segment swivel-joint drain pipe routes rainwater from the central roof sump through the crude without mixing.

Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #MechanicalEngineering #StructuralEngineering #ChemicalEngineering #OilAndGasEngineering #StorageTank #API650 #FluidMechanics #IndustrialEngineering #ProcessEngineering #EngineeringAnimation #TechnicalDrawing #CADDesign #Hydraulics #Buoyancy #CivilEngineering #EnergyInfrastructure #RefineryEngineering #STEMEducation #PhysicsSimulation #MechanismDesign #PipingEngineering #IndustrialDesign #EngineeringStudent

**Cover Text:**
Floating Roof Tank: −97% Vapor Loss

**Alt Text:**
Technical cutaway animation of an API 650 external floating roof storage tank showing a Ø56 m steel shell on a concrete ringwall, a buoyant pontoon deck rising from 2.2 m to 18.2 m with zero vapor headspace, an articulated swivel-joint roof drain, a rolling ladder, and tubular support legs unloading from 2,400 kN to 0 kN.

---

## (D) Technical Parameters

### Modeling Mode Declaration
- **Calibrated Real-World Design:** Tank geometry ($\varnothing 56.0\text{ m} \times 20.0\text{ m}$, $8$ staggered shell courses of $2.5\text{ m}$, $50{,}000\text{ m}^3$ nominal capacity), $2.2\text{ m}$ maintenance support-leg clearance, $0.30\text{ m}$ pontoon draft ($2.5\text{ m}$ liftoff), $2{,}400\text{ kN}$ floating roof deadweight, and $-97\%$ evaporative VOC reduction represent standard API 650 Annex C bulk storage specifications, animated across a deterministic $14.0\text{ s}$ cycle ($1{,}800\times$ slower).

### Governing Physical Equations

1. **Hydrostatic Buoyancy & Support Leg Load Transfer:**
   $$F_{\text{legs}}(h) = \begin{cases} W_{\text{roof}} = 2{,}400\text{ kN}, & h \le h_{\text{landed}} = 2.2\text{ m} \\[6pt] W_{\text{roof}} \left(1 - \dfrac{h - h_{\text{landed}}}{\Delta h_{\text{draft}}}\right), & 2.2\text{ m} < h < 2.5\text{ m} \\[8pt] 0\text{ kN}, & h \ge h_{\text{liftoff}} = 2.5\text{ m} \end{cases}$$
   where $\Delta h_{\text{draft}} = h_{\text{liftoff}} - h_{\text{landed}} = 0.30\text{ m}$ is the equilibrium immersion draft of the annular pontoon deck.

2. **Floating Deck Elevation & Stored Crude Volume:**
   $$z_{\text{deck}}(h) = \max\!\left(h_{\text{landed}},\, h - \Delta h_{\text{draft}}\right), \qquad V(h) = \frac{\pi D^2}{4}\, h$$
   For $D = 56.0\text{ m}$ ($A = 2{,}463.0\text{ m}^2$), stored crude volume scales from $V(2.2\text{ m}) = 5{,}419\text{ m}^3$ at leg touchdown to $V(18.2\text{ m}) = 44{,}827\text{ m}^3$ at maximum operating level ($z_{\text{deck}} = 17.9\text{ m}$).

3. **3-Segment Swivel-Joint Roof Drain Kinematics:**
   $$\left\|\mathbf{J}_2(\theta) - \mathbf{J}_1(\theta)\right\| = L_2, \qquad \mathbf{J}_1 = \mathbf{A}(z_{\text{deck}}) + L_1\begin{bmatrix}\cos\theta \\ \sin\theta\end{bmatrix}, \quad \mathbf{J}_2 = \mathbf{B} - L_3\begin{bmatrix}\cos\theta \\ \sin\theta\end{bmatrix}$$
   preserving rigid steel pipe segment lengths ($L_1, L_2, L_3$) between the moving central roof sump $\mathbf{A}(z_{\text{deck}})$ and the fixed lower shell drain nozzle $\mathbf{B}$ without buckling at $h = 2.2\text{ m}$.

### System Parameter Table

| Parameter | Symbol | Value | Unit | Notes / Standards |
| :--- | :---: | :---: | :---: | :--- |
| Tank Nominal Diameter | $D$ | 56.0 | m | Cylindrical vertical steel shell ($A = 2{,}463\text{ m}^2$) |
| Tank Shell Height | $H$ | 20.0 | m | 8 staggered butt-welded courses ($2.5\text{ m}$ each) |
| Nominal Geometric Capacity | $V_{\text{nom}}$ | 50,000 | $\text{m}^3$ | $44{,}827\text{ m}^3$ working capacity at $h_{\max} = 18.2\text{ m}$ |
| Landed Roof Maintenance Elevation | $h_{\text{landed}}$ | 2.2 | m | Tubular support legs bearing on floor pads; shell manhole clear |
| Buoyant Liftoff Liquid Level | $h_{\text{liftoff}}$ | 2.5 | m | Pontoon immersion draft $\Delta h_{\text{draft}} = 0.30\text{ m}$ |
| Maximum Operating Liquid Level | $h_{\max}$ | 18.2 | m | Deck bottom at $17.9\text{ m}$ with top wind-girder freeboard |
| Floating Roof Deadweight / Leg Load | $W_{\text{roof}}$ | 2,400 | kN | Carried by support legs when landed; $0\text{ kN}$ when buoyant |
| Evaporative VOC Loss Reduction | $\Delta\dot{m}_{\text{VOC}}$ | $-97\%$ | — | Eliminates vapor headspace vs. fixed cone roof tank |
| Animation Time Scale | $\tau$ | $1{,}800\times$ slower | — | $14.0\text{ s}$ deterministic loop ($60\text{ fps}$) |

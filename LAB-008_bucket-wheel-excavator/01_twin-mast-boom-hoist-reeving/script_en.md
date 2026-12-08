# LAB-008-01 — Social Media Copy & Metadata

- **Episode ID:** `LAB-008-01`
- **Topic:** Bucket-Wheel Excavator — Twin-Mast 16-Part Boom Hoist Reeving
- **Format:** `1080×1920` (9:16), `60 fps`, `14 Mbps`, `14.0 s` cycle (`8×` slower time scale)
- **Cover / Thumbnail Frame:** `0:05 – 0:06` (Pos 2: `+5.0°` mid-bench hoist pass, `v_rope = +0.48 m/s`, `16-fall` sheaves rotating)

---

## YouTube Shorts

### Title
```text
Lifting a 450-Ton Bucket-Wheel Boom ⚙️ | 16-Part Twin-Mast Hoist Reeving
```

### Description
```text
Lifting a 450-ton bucket-wheel boom across a 28-meter mine face: giant hydraulic rams, or a twin-mast 16-part wire-rope hoist? ⚙️ On a continuous mining bucket-wheel excavator fitted with a 46.5 m lattice wheel boom (−12° to +22°) and an Ø16.5 m 18-bucket wheel, an 82 m fixed rear mast and a 38 m pivoting front gantry carry a 16-fall Ø52 mm wire-rope hoist across three stepped mine benches.

• Lower Bench Cut (Pos 1 — −12.0°, H = 4.2 m): At maximum horizontal reach on the 0–9 m lower bench, gravity moment and digging reaction peak at F_hoist = 4,320 kN—distributed across 16 parallel Ø52 mm IWRC wire-rope falls to just 270 kN per line (vs. a 2,140 kN minimum breaking load).
• 16-Fall Hoisting & Sheave Kinematics (Pos 2 — +5.0°, H = 14.5 m): Hauling in wire rope at v_rope = 0.48 m/s spins the twin 8-sheave Ø1,400 mm blocks, drawing the articulated front gantry inward toward the rear masthead by ΔL = −11.4 m of total rope travel as the wheel sweeps through the 9–19 m mid bench.
• Upper Bench Peak & Controlled Lowering (Pos 3 — +22.0°, H = 28.0 m): At the top of the 19–28 m upper bench, reduced horizontal lever arm drops total hoist load to F_hoist = 2,850 kN (178 kN/line) before controlled winch braking pays out cable smoothly back to −12.0° across a 14.0 s cycle shown 8× slower.

Bucket-wheel excavator model with assumed physical parameters; illustrative reference case only · 14.0 s simulation cycle · 8× slower time scale — subscribe to KINE lab | by KINETIA (@kinelab.kinetia) for more engineering & physics simulations.

#KINElab #KINETIA #MechanicalEngineering #MiningEngineering #HeavyMachinery #StructuralEngineering #Kinematics #WireRope #PhysicsSimulation
```

---

## Instagram Reels

### Caption
```text
Lifting a 450-ton bucket-wheel boom across a 28-meter mine face: giant hydraulic rams, or a twin-mast 16-part wire-rope hoist? ⚙️ On a continuous mining bucket-wheel excavator fitted with a 46.5 m lattice wheel boom (−12° to +22°) and an Ø16.5 m 18-bucket wheel, an 82 m fixed rear mast and a 38 m pivoting front gantry carry a 16-fall Ø52 mm wire-rope hoist across three stepped mine benches.

• Lower Bench Cut (Pos 1 — −12.0°, H = 4.2 m): At maximum horizontal reach on the 0–9 m lower bench, gravity moment and digging reaction peak at F_hoist = 4,320 kN—distributed across 16 parallel Ø52 mm IWRC wire-rope falls to just 270 kN per line (vs. a 2,140 kN minimum breaking load).
• 16-Fall Hoisting & Sheave Kinematics (Pos 2 — +5.0°, H = 14.5 m): Hauling in wire rope at v_rope = 0.48 m/s spins the twin 8-sheave Ø1,400 mm blocks, drawing the articulated front gantry inward toward the rear masthead by ΔL = −11.4 m of total rope travel as the wheel sweeps through the 9–19 m mid bench.
• Upper Bench Peak & Controlled Lowering (Pos 3 — +22.0°, H = 28.0 m): At the top of the 19–28 m upper bench, reduced horizontal lever arm drops total hoist load to F_hoist = 2,850 kN (178 kN/line) before controlled winch braking pays out cable smoothly back to −12.0° across a 14.0 s cycle shown 8× slower.

Bucket-wheel excavator model with assumed physical parameters; illustrative reference case only · 14.0 s simulation cycle · 8× slower time scale — KINE lab | by KINETIA.
Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #MechanicalEngineering #MiningEngineering #HeavyMachinery #StructuralEngineering #Kinematics #WireRope #PhysicsSimulation
```

---

## Technical Parameters & Simulation Notes

### Governing Physical Equations

1. **16-Fall Mechanical Advantage & Unit Wire-Rope Tension:**
   $$T_{\text{line}}(t) = \frac{F_{\text{hoist}}(\theta)}{N_{\text{falls}}} = \frac{F_{\text{hoist}}(\theta)}{16}$$
   where $N_{\text{falls}} = 16$ ($8 + 8$ grooved sheaves of $\varnothing 1{,}400\text{ mm}$) reduces the $2{,}850\text{–}4{,}320\text{ kN}$ total hoist load to $178\text{–}270\text{ kN/line}$ on $\varnothing 52\text{ mm}$ IWRC wire rope ($\text{MBL} = 2{,}140\text{ kN/line}$, safety factor $\text{SF} \ge 7.9$).

2. **Winch Rope Haul-In vs. Masthead-to-Gantry Closure:**
   $$\Delta L_{\text{rope}}(t) = N_{\text{falls}} \cdot \Delta s_{\text{head}}(t) = 16\,\Delta s_{\text{head}}(t)$$
   with full-stroke haul-in $\Delta L_{\text{rope}} = -11.4\text{ m}$ ($\Delta s_{\text{head}} = -0.713\text{ m}$ head closure) across $\theta \in [-12.0^\circ, +22.0^\circ]$.

3. **Bucket-Wheel Center Elevation Across 3 Stepped Benches:**
   $$H(\theta) \in [4.2\text{ m},\, 28.0\text{ m}] \qquad (\text{Lower: } 0\text{–}9\text{ m},\ \text{Mid: } 9\text{–}19\text{ m},\ \text{Upper: } 19\text{–}28\text{ m})$$

### System Parameter Table

| Parameter | Symbol | Value | Unit | Notes / Assumptions |
| :--- | :---: | :---: | :---: | :--- |
| Wheel Boom Length & Mass | $L_{\text{boom}} / m_{\text{boom}}$ | $46.5\text{ / }450$ | $\text{m / t}$ | Lattice steel boom with internal belt conveyor |
| Boom Elevation Range | $\theta$ | $-12.0^\circ \text{ to } +22.0^\circ$ | deg | Covers $28.0\text{ m}$ stepped mine face ($3$ benches) |
| Bucket Wheel Diameter & Count | $D_{\text{wheel}} / n_b$ | $16.5\text{ / }18$ | $\text{m / —}$ | Continuous rotary cutting wheel |
| Fixed Rear Vertical Mast Height | $H_{\text{mast}}$ | $82.0$ | m | Rear lattice mast + upper service crane jib |
| Rear Counterweight Truss Length | $L_{\text{cw}}$ | $34.0$ | m | Houses main hoist winch drum & fixed stay anchors |
| Pivoting Front Gantry Length | $L_{\text{gantry}}$ | $38.0$ | m | Articulated on slewing deck; carries upper sheave yoke |
| Hoist Reeving Configuration | $N_{\text{falls}}$ | $16$ | falls | $8 + 8$ grooved sheaves ($\varnothing 1{,}400\text{ mm}$) |
| Wire Rope Spec & Breaking Load | $d_{\text{rope}} / \text{MBL}$ | $52\text{ / }2{,}140$ | $\text{mm / kN}$ | Steel core wire rope ($\text{IWRC}$) |
| Total Hoist Load Envelope | $F_{\text{hoist}}$ | $2{,}850\text{–}4{,}320$ | kN | Peak at $-12.0^\circ$ lower bench; min at $+22.0^\circ$ upper bench |
| Single-Line Wire Tension | $T_{\text{line}}$ | $178\text{–}270$ | kN | $F_{\text{hoist}} / 16$ across parallel reeving falls |
| Total Rope Shortening & Haul Speed | $\Delta L / v_{\text{rope}}$ | $-11.4\text{ / }0.48$ | $\text{m / m/s}$ | Hauls in during Blue lift ($2.4\text{–}6.8\text{ s}$); pays out in Red ($10.4\text{–}14.0\text{ s}$) |
| Simulation Time Scale | $\tau$ | $8\times$ slower | — | $14.0\text{ s}$ deterministic cycle ($60\text{ fps}$) |

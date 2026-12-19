# LAB-023-01 — Social Media Copy & Technical Documentation

- **Episode ID:** `LAB-023-01`
- **Topic:** Planetary Gear Transmission - Epicyclic Ratios, Direct Lock & Reverse (24/24/72, B1/C1/B2)
- **Format:** `1080×1920` (9:16), `60 fps`, `14.0 s` cycle (`40×` slower time scale, `840` frames)
- **Repository Path:** `LAB-023_planetary-gear-transmission/01_epicyclic-clutch-ratios-reverse/script_en.md`
- **Cover / Thumbnail Frame:** `0:10 – 0:11` (`Pos 3` — B2 Reverse Brake at key hold `[3]` `t = 10.6 s`: `i = −3.00:1`, output speed `−400 rpm`, ideal output torque `−300.0 N·m`, B2 reaction `400.0 N·m`, `Phyd = 12.0 bar`)

---

## YouTube Shorts

### Title
```text
One 24/24/72 Planetary Gearset: 4.00:1, 1.00:1 & −3.00:1 Reverse
```

### Description
```text
Multiple gear ratios & reverse from one drum: sliding shafts, or selective planetary braking? Inside this 24/24/72 epicyclic set (m = 3.0 mm, α = 20°, x = 0, +1,200 rpm sun input), three wet multi-plate packs pressurized to 12.0 bar switch smoothly between 4.00:1 reduction (B1 ring brake: +300 rpm, +400.0 N·m), 1.00:1 direct lock (C1 sun–carrier clutch: +1,200 rpm, +100.0 N·m), and −3.00:1 reverse (B2 carrier brake: −400 rpm, −300.0 N·m, 400.0 N·m reaction).
Calibrated Representative Design using exact Willis kinematics and an ideal 100% lossless torque balance (real single-stage planetary efficiency reference: 95–98%) with illustrative clutch sizing (Tcap = 547.2 N·m at μ = 0.12) across a 14.0 s loop shown 40× slower — subscribe to KINE lab | by KINETIA (@kinelab.kinetia) for more engineering simulations.

#Shorts #Engineering #KINElab #PlanetaryGearbox #MechanicalEngineering #EpicyclicGears #GearRatio #Powertrain
```

### Tags
```text
planetary gearset, epicyclic transmission, Willis equation, planetary gearbox reverse, wet multi-plate clutch, involute gears, gear ratio calculation, mechanical engineering, automatic transmission physics, torque multiplication, telemetry simulation, KINE lab
```

### Pinned Comment
```text
If you kept the 24-tooth sun and 72-tooth ring fixed but switched to a different member as input or ground (like holding the sun gear instead of the ring), what ratio would you get — and why does the B2 carrier brake carry 400.0 N·m of reaction torque in reverse while B1 carries only 300.0 N·m in 4.00:1 reduction?
```

---

## Instagram Reels

### Caption
```text
Multiple gear ratios & reverse from one drum: sliding shafts, or selective planetary braking?

Inside one coaxial 24/24/72 epicyclic gearset (m = 3.0 mm, α = 20°, x = 0) fed with +1,200 rpm and +100.0 N·m (12.57 kW) on the sun gear, three wet multi-plate packs pressurized to 12.0 bar lock one member at a time—no sliding shafts needed:

• Pos 1 — B1 Ring Brake (0.0–3.8 s, Blue): Grounding the 72-tooth internal ring (nr = 0) drives the planet carrier at +300 rpm and +400.0 N·m (i = +4.00:1). B1 absorbs 300.0 N·m of reaction torque while each 24-tooth planet orbits forward and spins at −600 rpm absolute.
• Pos 2 — C1 Direct Lock (4.8–8.2 s, Blue): Engaging C1 locks the sun and carrier together (i = +1.00:1). All three members turn as a solid block at +1,200 rpm and +100.0 N·m with 0 rpm relative tooth spin between meshing gears.
• Pos 3 — B2 Reverse Brake (9.4–12.6 s, Red): Grounding the carrier (nc = 0) turns the three planets into fixed-axis idlers spinning at −1,200 rpm, driving the internal ring gear backward at −400 rpm and −300.0 N·m (i = −3.00:1). B2 carries the peak 400.0 N·m reaction against an illustrative clutch capacity of 547.2 N·m (1.37× margin, 8 faces, Ap = 50 cm², μ = 0.12, rm = 95 mm).

Because output switches from the planet carrier (Pos 1–2) to the internal ring gear (Pos 3), the axial cutaway explicitly tracks both concentric output hubs. Calibrated Representative Design: exact Willis kinematics and 100% ideal torque balance in live telemetry (real single-stage planetary efficiency reference: 95–98%); 14.0 s cycle shown 40× slower.

Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #PlanetaryGearbox #EpicyclicGears #MechanicalEngineering #Gearbox #TransmissionDesign #Powertrain #GearRatio #InvoluteGears #WillisEquation #Hydraulics #WetClutch #Kinematics #EngineeringSimulation #CADAnimation #MachineDesign #TorqueMultiplication #FluidPower #AutomotiveEngineering #STEM #EngineeringEducation #PhysicsSimulation #TechnicalAnimation
```

### Cover Text
```text
4.00:1 to −3.00:1 From One Drum
```

### Alt Text
```text
Clean white technical animation showing a 2D axial cutaway of a planetary gearbox with B1, C1, and B2 hydraulic clutch packs and two concentric output hubs at the top, a circular frontal view of a meshing 24/24/72 involute gearset in the center with locking jaws and speed labels, live ratio, speed, torque, and hydraulic pressure readouts below it, and a bottom dual-axis time graph sharing a common zero line for output speed in rpm (blue) and ideal output torque in N·m (red).
```

---

## Technical Parameters

**Modeling Mode:** **Calibrated Representative Design** — standard $20^\circ$ involute gear geometry with zero profile shift ($x = 0$), exact Willis epicyclic kinematics, lossless ideal torque/power balance ($100\%$ in live telemetry vs. $95\text{--}98\%$ real single-stage planetary efficiency reference), and illustrative wet multi-plate clutch/brake sizing at $P_{\text{hyd}} = 12.0\text{ bar}$. Generic technical nomenclature only; zero commercial brands or manufacturer references.

### Governing Equations

1. **Willis Epicyclic Equation:**
   $$Z_s\,n_s + Z_r\,n_r = (Z_s + Z_r)\,n_c \qquad \Longleftrightarrow \qquad \frac{n_s - n_c}{n_r - n_c} = -\frac{Z_r}{Z_s} = -3.0$$

2. **Absolute & Relative Planet Rotational Speed:**
   $$n_p = n_c - (n_s - n_c)\frac{Z_s}{Z_p} = 2n_c - n_s, \qquad n_{p,\text{rel}} = n_p - n_c = -(n_s - n_c)\frac{Z_s}{Z_p}$$

3. **Ideal Torque & Power Balance (External Torques on Gearset):**
   $$T_s + T_r + T_c = 0, \qquad T_s\,\omega_s + T_r\,\omega_r + T_c\,\omega_c = 0, \qquad \omega = \frac{2\pi n}{60}$$
   with delivered shaft output torque $T_{\text{out}} = -T_{\text{load}}$.

4. **Wet Multi-Plate Clutch / Brake Static Torque Capacity (Illustrative Sizing):**
   $$T_{\text{cap}} = N_f \cdot \mu \cdot P_{\text{hyd}} \cdot A_p \cdot r_m$$
   Evaluated in SI units ($N_f = 8$, $\mu = 0.12$, $P_{\text{hyd}} = 12.0\text{ bar} = 1.20 \times 10^6\text{ Pa}$, $A_p = 50\text{ cm}^2 = 5.0 \times 10^{-3}\text{ m}^2$, $r_m = 95\text{ mm} = 0.095\text{ m}$):
   $$T_{\text{cap}} = 547.2\text{ N}\cdot\text{m} \qquad \left(\text{SF} = \frac{547.2}{400.0} = 1.37\times\text{ over peak reaction}\right)$$

5. **Basic Involute Gear Geometry & Planet Clearance:**
   $$d = m\,Z, \qquad a = \frac{d_s + d_p}{2} = m\frac{Z_s + Z_p}{2}$$
   $$d_{r,\text{tip}} = m(Z_r - 2), \qquad d_{r,\text{root}} = m(Z_r + 2.5)$$
   $$M = (Z_s + Z_p)\sin\!\left(\frac{\pi}{N}\right) - Z_p, \qquad c = (M - 2)\,m$$

### Synchronized Parameter Table (`CFG` — Single Source of Truth)

| Group | Parameter / Verification | Symbol | Value | Notes / Verification |
| :--- | :--- | :---: | :---: | :--- |
| **Gear Tooth Geometry** | Module / pressure angle / profile shift | $m, \alpha, x$ | $3.0\text{ mm},\ 20^\circ,\ 0$ | Standard full-depth involute |
| **Tooth Counts** | Sun / $N = 3$ Planets / Internal Ring | $Z_s / Z_p / Z_r$ | $24 / 24 / 72$ | Planets equally spaced at $120^\circ$ |
| **Pitch Diameters** | Sun / Planet / Internal Ring | $d_s / d_p / d_r$ | $72.0 / 72.0 / 216.0\text{ mm}$ | Center distance $a = 72.0\text{ mm}$ |
| **Ring Radial Limits** | Inner tip / Root diameter | $d_{r,\text{tip}} / d_{r,\text{root}}$ | $210.0 / 223.5\text{ mm}$ | $m(72 - 2)$ and $m(72 + 2.5)$ |
| **Assembly & Clearance** | Coaxiality condition | $Z_s + 2Z_p = Z_r$ | $24 + 48 = 72$ | Exact match |
| **Assembly & Clearance** | Planet distribution index | $(Z_s + Z_r)/N$ | $(24 + 72)/3 = 32$ | Exact integer |
| **Assembly & Clearance** | Tip clearance index & gap | $M,\ c$ | $M = 17.57 > 2$ ($c = 46.7\text{ mm}$) | $48\sin 60^\circ - 24 = 17.57$; no clash |
| **Interference Checks** | Undercut & trochoid checks | $Z_s, Z_p, Z_r$ | $Z_s = Z_p = 24 \ge 17$, $Z_r = 72 \ge 34$, $Z_r - Z_p = 48 > 9$ | $Z_p \in [20, 63]$; zero interference |
| **Reference Input (Sun)** | Input speed / torque / power | $n_s,\ T_s,\ P_{\text{in}}$ | $+1{,}200\text{ rpm}$, $+100.0\text{ N}\cdot\text{m}$, $12.57\text{ kW}$ | Calibrated illustrative input |
| **Efficiency Reference** | Single-stage real vs. live telemetry | $\eta_{\text{real}} / \eta_{\text{sim}}$ | $95\text{--}98\%$ vs. $100\%$ | Real range vs. ideal live display |
| **Wet Clutches (B1/C1/B2)** | Actuation hydraulic pressure | $P_{\text{hyd}}$ | $12.0\text{ bar}$ | Automatic gearbox ref.: $12\text{--}18\text{ bar}$, $\mu = 0.10\text{--}0.15$ |
| **Wet Clutches (B1/C1/B2)** | Piston area / faces / $\mu$ / mean radius | $A_p, N_f, \mu, r_m$ | $50\text{ cm}^2,\ 8,\ 0.12,\ 95\text{ mm}$ | Illustrative multi-plate sizing |
| **Wet Clutches (B1/C1/B2)** | Static holding capacity & margin | $T_{\text{cap}}$, SF | $547.2\text{ N}\cdot\text{m}$ ($1.37\times$) | Over $400.0\text{ N}\cdot\text{m}$ peak reaction (B2) |
| **Canvas Lens Scale** | Radial CAD scale (`R = 338 px`) | $m_{\text{px}}$ | $5.5\text{ px/module}$ | $r_s = 66.0$, $a_{\text{px}} = 132.0$, $r_r = 198.0$, collar $256\text{ px}$ ($82\text{ px}$ margin) |
| **Cycle & Time Scale** | Loop duration / FPS / speed factor | $T_{\text{cycle}}$ | $14.0\text{ s}$ ($60\text{ fps}$, $840$ frames), $40\times$ slower | Sun rendered at $30.0\text{ rpm} = 0.50\text{ rev/s}$ ($12.0\text{ teeth/s}$) |

### Operating States & Deterministic `14.0 s` Cycle Timeline

| Phase | Time Window (Key Hold) | Active Pack & Hub | Ratio $i$ | Output $n_{\text{out}}$ | Ideal $T_{\text{out}}$ | Reaction Torque | Planet $n_p$ ($n_{p,\text{rel}}$) | Color |
| :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Pos 1 — Reduction** | `0.0 – 3.8 s` (`[1]` @ `1.6 s`) | **B1 Ring Brake** ($n_r = 0$, $12.0\text{ bar}$) · Carrier hub | $+4.00:1$ | $+300\text{ rpm}$ | $+400.0\text{ N}\cdot\text{m}$ | B1: $300.0\text{ N}\cdot\text{m}$ | $-600\text{ rpm}$ ($-900\text{ rpm}$) | Blue (`#246BCE`) |
| **Transition 1 → 2** | `3.8 – 4.8 s` (pulse `3.70 s`) | B1 `12 → 0 bar`, C1 `0 → 12 bar` | — | Smooth ramp | Smooth ramp | — | Smooth sync | — |
| **Pos 2 — Direct Drive** | `4.8 – 8.2 s` (`[2]` @ `6.2 s`) | **C1 Direct Lock** (sun–carrier, $12.0\text{ bar}$) · Carrier hub | $+1.00:1$ | $+1{,}200\text{ rpm}$ | $+100.0\text{ N}\cdot\text{m}$ | Rigid block | $+1{,}200\text{ rpm}$ ($0\text{ rpm}$) | Blue (`#246BCE`) |
| **Transition 2 → 3** | `8.2 – 9.4 s` (pulse `8.10 s`) | C1 `12 → 0 bar`, B2 `0 → 12 bar` | — | Crosses `0 rpm` | Crosses `0 N·m` | — | Reverses sign | — |
| **Pos 3 — Reverse** | `9.4 – 12.6 s` (`[3]` @ `10.6 s`) | **B2 Reverse Brake** ($n_c = 0$, $12.0\text{ bar}$) · Ring hub | $-3.00:1$ | $-400\text{ rpm}$ | $-300.0\text{ N}\cdot\text{m}$ | B2: $400.0\text{ N}\cdot\text{m}$ | $-1{,}200\text{ rpm}$ ($-1{,}200\text{ rpm}$) | Red (`#C83228`) |
| **Loop Return** | `12.6 – 14.0 s` (pulse `12.50 s`) | B2 releases, B1 reapplies to Pos 1 | — | Returns to Pos 1 | Returns to Pos 1 | — | Seamless loop | — |

**Shared-Zero Chart Axes (`gx = 178, gy = 1380, gw = 710, gh = 335`):** Left blue axis $n_{\text{out}}(t) \in [-600,\ +1{,}200]\text{ rpm}$; right red axis $T_{\text{out}}(t) \in [-400,\ +800]\text{ N}\cdot\text{m}$, both pinned to a common horizontal zero line located at $1/3$ height from the base.


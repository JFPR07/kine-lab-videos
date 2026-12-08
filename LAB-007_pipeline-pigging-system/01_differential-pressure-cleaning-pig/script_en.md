# LAB-007-01 — Social Media Copy & Metadata

- **Episode ID:** `LAB-007-01`
- **Topic:** Pipeline Pigging System — Differential-Pressure Multi-Disc Scraper Pig & Intrusive Signaller
- **Format:** `1080×1920` (9:16), `60 fps`, `14 Mbps`, `14.0 s` cycle (`4,000×` slower time scale)
- **Cover / Thumbnail Frame:** `0:06 – 0:07` (`Pos 2`: `54.0 km` dense wax surge, `ΔP = 2.4 bar`, `F = 116.9 kN`, `4%` front bypass jets active)

---

## YouTube Shorts

### Title
```text
Cleaning 100 km of Crude Pipeline Without Stopping Flow ⚙️ | Scraper Pig & Bypass Jets
```

### Description
```text
Cleaning 100 km of crude oil pipeline without shutting down flow: cutting pipe sections open, or launching a differential-pressure scraper pig? ⚙️ Inside a 32-in (DN800, Di = 787.4 mm) API 5L X65 crude trunkline running at 65.0 bar, a multi-disc scraper pig travels at 1.8 m/s propelled solely by hydraulic pressure differential across its polyurethane sealing cups.

• Launcher Injection & Sealing Cups (Pos 1 — 5.0 km, ΔP = 0.6 bar): Fed from the 36" → 32" Pig Launcher and rear kicker line under continuous 65.0 bar pumping, twin polyurethane cups with a 4% radial interference fit seal the upstream drive chamber against the lower-pressure line ahead (F_drive = 29.2 kN).
• Wax Scraping & 4% Front Bypass Jets (Pos 2 — 54.0 km, ΔP = 2.4 bar): When carbide-tipped steel scraper discs shear through a dense 18.0 mm radial paraffin deposit (which narrows open bore area to 91.0%), differential pressure surges to 2.4 bar (116.9 kN axial thrust) while 4% front bypass jets shoot through the hollow mandrel nose to keep scraped wax flakes suspended in turbulent flow—preventing a solid plug ahead of the pig.
• Intrusive Pig Signaller & −21% Head Loss (Pos 3 — 96.0 km → 100.0 km): Approaching the industrial receiving terminal at km 96.0, the front cup trips an intrusive mechanical pig signaller flag upright, confirming a restored 100% internal bore that cuts pipeline frictional head loss by 21% (100% → 79%) across a 14.0 s cycle shown 4,000× slower.

API 5L X65 pipeline scraper pig model with calibrated engineering parameters; illustrative reference case only · 14.0 s simulation cycle · 4,000× slower time scale — subscribe to KINE lab | by KINETIA (@kinelab.kinetia) for more engineering & physics simulations.

#KINElab #KINETIA #PipelineEngineering #MechanicalEngineering #FluidMechanics #OilAndGasEngineering #PipingEngineering #IndustrialEngineering #PhysicsSimulation
```

---

## Instagram Reels

### Caption
```text
Cleaning 100 km of crude oil pipeline without shutting down flow: cutting pipe sections open, or launching a differential-pressure scraper pig? ⚙️ Inside a 32-in (DN800, Di = 787.4 mm) API 5L X65 crude trunkline running at 65.0 bar, a multi-disc scraper pig travels at 1.8 m/s propelled solely by hydraulic pressure differential across its polyurethane sealing cups.

• Launcher Injection & Sealing Cups (Pos 1 — 5.0 km, ΔP = 0.6 bar): Fed from the 36" → 32" Pig Launcher and rear kicker line under continuous 65.0 bar pumping, twin polyurethane cups with a 4% radial interference fit seal the upstream drive chamber against the lower-pressure line ahead (F_drive = 29.2 kN).
• Wax Scraping & 4% Front Bypass Jets (Pos 2 — 54.0 km, ΔP = 2.4 bar): When carbide-tipped steel scraper discs shear through a dense 18.0 mm radial paraffin deposit (which narrows open bore area to 91.0%), differential pressure surges to 2.4 bar (116.9 kN axial thrust) while 4% front bypass jets shoot through the hollow mandrel nose to keep scraped wax flakes suspended in turbulent flow—preventing a solid plug ahead of the pig.
• Intrusive Pig Signaller & −21% Head Loss (Pos 3 — 96.0 km → 100.0 km): Approaching the industrial receiving terminal at km 96.0, the front cup trips an intrusive mechanical pig signaller flag upright, confirming a restored 100% internal bore that cuts pipeline frictional head loss by 21% (100% → 79%) across a 14.0 s cycle shown 4,000× slower.

API 5L X65 pipeline scraper pig model with calibrated engineering parameters; illustrative reference case only · 14.0 s simulation cycle · 4,000× slower time scale — KINE lab | by KINETIA.
Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #PipelineEngineering #MechanicalEngineering #FluidMechanics #OilAndGasEngineering #PipingEngineering #IndustrialEngineering #PhysicsSimulation
```

---

## Technical Parameters & Simulation Notes

### Governing Physical Equations

1. **Axial Hydraulic Driving Force Across Sealing Cups:**
   $$F_{\text{drive}}(t) = \Delta P(t) \cdot A_{\text{pipe}}, \qquad \Delta P(t) = P_{\text{up}} - P_{\text{down}}(t), \qquad A_{\text{pipe}} = \frac{\pi D_i^2}{4}$$
   With $D_i = 787.4\text{ mm}$ ($A_{\text{pipe}} = 0.4869\text{ m}^2$), cruise differential pressure $\Delta P = 0.6\text{ bar}$ yields $F_{\text{drive}} = 29.2\text{ kN}$, rising to $F_{\text{drive}} = 116.9\text{ kN}$ during a $\Delta P = 2.4\text{ bar}$ dense wax surge.

2. **Effective Flow Area & Darcy–Weisbach Head Loss Recovery:**
   $$\frac{A_{\text{fouled}}}{A_{\text{pipe}}} = \left(\frac{D_i - 2\delta_{\text{wax}}}{D_i}\right)^2 = \left(\frac{751.4}{787.4}\right)^2 = 91.0\%$$
   $$\frac{\Delta P_{\text{line, clean}}}{\Delta P_{\text{line, fouled}}} = \left(\frac{D_{\text{fouled}}}{D_i}\right)^5 = \left(\frac{751.4}{787.4}\right)^5 = 0.791 \implies -21\% \text{ frictional head loss}$$

### System Parameter Table

| Parameter | Symbol | Value | Unit | Notes / Assumptions |
| :--- | :---: | :---: | :---: | :--- |
| Trunkline Length | $L$ | $100.0$ | km | Foreground Pig Launcher (`0 km`) to Industrial Receiver (`100 km`) |
| Pipe Specification & Nominal Size | $\text{DN} / D_o$ | $32\text{ in} / 812.8$ | mm | Carbon steel API 5L X65 ($e = 12.7\text{ mm}$ wall thickness) |
| Clean Internal Bore Diameter | $D_i$ | $787.4$ | mm | Full cross-sectional area $A_{\text{pipe}} = 0.4869\text{ m}^2$ |
| Radial Paraffin Deposit Thickness | $\delta_{\text{wax}}$ | $18.0$ | mm | Narrows bore to $751.4\text{ mm}$ ($91.0\%$ open area) |
| Upstream Line Pressure | $P_{\text{up}}$ | $65.0$ | bar | Continuous crude pumping without flow shutdown |
| Differential Pressure Across Pig | $\Delta P$ | $0.6 \rightarrow 2.4 \rightarrow 0.2$ | bar | Cruise (`0.6`), dense wax surge (`2.4`), receiver barrel (`0.2`) |
| Axial Hydraulic Driving Force | $F_{\text{drive}}$ | $29.2 \rightarrow 116.9$ | kN | $F_{\text{drive}} = \Delta P \cdot A_{\text{pipe}}$ |
| Pig Cruise Velocity | $v_{\text{pig}}$ | $1.8$ | m/s | $6.48\text{ km/h}$ nominal liquid cleaning speed |
| Polyurethane Cup Interference | — | $4$ | % | Radial interference seal against inner steel pipe wall |
| Front Mandrel Bypass Flow | $Q_{\text{bypass}}$ | $4$ | % | Turbulent nose jets suspend scraped wax flakes |
| Intrusive Pig Signaller Location | $x_{\text{sig}}$ | $96.0$ | km | Trips external mechanical flag upright (`Pos 3`, `t = 10.8 s`) |
| Line Frictional Head Loss Change | $\Delta(\Delta P_{\text{line}})$ | $-21\%$ | — | Restores $100\%$ bore ($100\% \rightarrow 79\%$ head loss) |
| Simulation Time Scale | $\tau$ | $4{,}000\times$ slower | — | $14.0\text{ s}$ deterministic cycle ($60\text{ fps}$) |

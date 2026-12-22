# LAB-025-01 — Social Media Copy & Metadata

- **Episode ID:** `LAB-025-01`
- **Topic:** Motorcycle Wet Multi-Plate Clutch — Torque Transfer, Slip Heat & Oil-Bath Cutaway (6 Friction / 5 Steel Plates)
- **Format:** `1080×1920` (9:16), `60 fps`, `12 Mbps`, `14.0 s` continuous loop (`verify time-scale label in CFG`)
- **Cover / Thumbnail Frame:** `0:05 - 0:06` (Pos 2: Slipping `4.48 kW` peak slip heat, `1,800 rpm` input, `142.6 N·m` capacity, axial oil-bath cutaway active — verify exact peak frame in `CFG`)

---

## YouTube Shorts (9:16, ≤ 60 s)

**Title:**
```text
How a Motorcycle Wet Multi-Plate Clutch Works Under Load
```

**Description:**
```text
How does a motorcycle clutch slip in stop-and-go traffic without instantly burning up?

This CAD cutaway breaks down a representative wet multi-plate motorcycle clutch operating in an oil bath: 6 friction plates alternating with 5 steel separator plates, driven at a constant 1,800 rpm input (188.50 rad/s).

Inside this 14.0 s deterministic simulation:
• 0.0–3.0 s | Disengaged — lever pulled toward the grip (shown in side foreshortening and top-view plan inset), plate stack unloaded, zero torque transfer.
• 3.0–8.5 s | Slipping — progressive clamping spins up the output shaft while circulating oil carries away a peak slip heat of 4.48 kW.
• 8.5–12.5 s | Locked — full clamping seats all plates together, matching input and output speed at 142.6 N·m torque capacity (26.88 kW reference power at 1,800 rpm; peak slip heat is 16.67% of reference power).
• 12.5–14.0 s | Reset back to disengaged for a seamless loop.

Color key:
• Blue — output shaft speed & locked engagement
• Red — clutch lever pull, actuator load & thermal dissipation
• Amber — circulating oil bath (JASO T 903:2023 MA2 wet-clutch reference)

Modeling note: Calibrated Representative Design (generic, non-trademarked geometry). Visualized in a clean CAD cross-section with live equations and synchronized speed/heat telemetry.

Full engineering simulation library: @kinelab.kinetia

#Shorts #Engineering #KINElab #MotorcycleClutch
```

**Tags:**
```text
wet clutch, multi-plate clutch, motorcycle clutch, clutch animation, mechanical engineering, CAD cutaway, friction plates, slip heat, JASO MA2, powertrain engineering, KINE lab, KINETIA
```

**Pinned comment:**
```text
Notice how the clutch lever actually sweeps horizontally toward the grip (shown in the top-view inset) while the oil bath absorbs 4.48 kW of peak slip heat. What drivetrain mechanism should KINE lab dissect next?
```
---

## Instagram Reels (9:16)

**Caption:**
```text
Why doesn’t a motorcycle clutch burn up every time you slip it in traffic?

Inside this wet multi-plate assembly, 6 friction plates alternate with 5 steel separator plates submerged in an oil bath. Instead of relying on dry air alone, circulating oil cushions engagement and carries slip heat away from the friction stack.

Over a calibrated 14.0 s cycle at 1,800 rpm input (188.50 rad/s):
• 0.0–3.0 s · Disengaged: lever pulled, pack unloaded, zero power transfer.
• 3.0–8.5 s · Slipping: partial clamping spins up the output shaft while peak slip heat hits 4.48 kW.
• 8.5–12.5 s · Locked: full clamping seats the pack for 142.6 N·m torque capacity and matched speeds.
• 12.5–14.0 s · Transition back to the start of the 14.0 s loop.

Blue marks output speed and locked engagement; red marks lever pull and thermal dissipation; amber marks the oil bath.

Calibrated Representative Design (non-trademarked geometry).

Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #MotorcycleEngineering #WetClutch #MultiPlateClutch #MechanicalEngineering #Powertrain #ClutchMechanism #FrictionEngineering #ThermalManagement #Tribology #EngineeringAnimation #CADDesign #TechnicalIllustration #CutawayDiagram #EngineeringSimulation #MotorcycleMechanics #Transmission #Drivetrain #JASOMA2 #MachineDesign #PhysicsOfMachines #EngineeringEducation #STEM #HowItWorks
```

**Cover text:**
```text
Wet Multi-Plate Clutch: Heat to Lock
```

**Alt text:**
```text
White-background CAD cutaway animation showing a motorcycle side profile with horizontal clutch lever motion and top-view inset above an axial multi-plate wet clutch cross-section, live equations, and speed and heat telemetry curves.
```
---

## Technical Parameters (GitHub)

**Modeling Mode:** **Calibrated Representative Design** (non-trademarked generic motorcycle wet multi-plate clutch geometry).

### Governing Equations

Input angular velocity from constant shaft speed $N_{\text{in}}$:

$$\omega_{\text{in}} = \frac{2\pi \, N_{\text{in}}}{60} = \frac{2\pi \cdot 1800}{60} \approx 188.50\;\text{rad/s}$$

Multi-plate clutch torque capacity across $z$ active friction interfaces under clamping force $F_a$ and coefficient of friction $\mu$:

- Uniform wear model (mean radius $r_m$):

$$T_c = z\,\mu\,F_a\,r_m, \qquad r_m = \frac{R_o + R_i}{2}$$

- Uniform pressure model (effective radius $r_{\text{eff}}$):

$$T_c = z\,\frac{2}{3}\,\mu\,F_a\,\frac{R_o^3 - R_i^3}{R_o^2 - R_i^2}$$

Instantaneous slip heat dissipation power during relative angular velocity $\Delta\omega = |\omega_{\text{in}} - \omega_{\text{out}}|$:

$$P_{\text{heat}}(t) = T(t)\,|\omega_{\text{in}} - \omega_{\text{out}}(t)|$$

Full-speed torque-equivalent reference power (locked limit at $T_c = 142.6\;\text{N}\cdot\text{m}$ and $\omega_{\text{in}} = 188.50\;\text{rad/s}$):

$$P_{\text{ref}} = T_c\,\omega_{\text{in}} = 142.6 \times 188.50 \approx 26.88\;\text{kW}$$

(Peak slip heat $4.48\;\text{kW}$ corresponds to $16.67\%$ of $P_{\text{ref}}$.)

### Physical & Simulation Parameters

| Parameter | Symbol | Value | Unit | Notes / Source Status |
| :--- | :---: | :---: | :---: | :--- |
| Episode code | — | `LAB-025-01` | — | Confirmed |
| Format / export | — | `1080×1920` / `60 fps` / `840` frames | — | Confirmed (`9:16`, Zero-UI, `x = 135..945`) |
| Simulation duration | $T_{\text{sim}}$ | `14.0` | s | Confirmed deterministic cycle |
| Phase 1 — Disengaged | $t_1$ | `0.0–3.0` | s | Confirmed |
| Phase 2 — Slipping | $t_2$ | `3.0–8.5` | s | Confirmed |
| Phase 3 — Locked | $t_3$ | `8.5–12.5` | s | Confirmed (`12.5–14.0 s` loop wrap) |
| Keyframe holds (`1 / 2 / 3`) | `holdTimes` | Verify in `CFG` | s | Match `CFG.holdTimes` in `LAB-025-01_9x16_8.html` |
| Friction plates / steel plates | $n_f / n_s$ | `6 / 5` | plates | Confirmed (oil-bath stack) |
| Active friction interfaces | $z$ | Verify in `CFG` | interfaces | Confirm `10`, `11`, or `12` in `CFG` |
| Input speed | $N_{\text{in}}$ | `1,800` | rpm | Confirmed (`188.50 rad/s`) |
| Torque capacity | $T_c$ | `142.6` | N·m | Confirmed |
| Peak slip heat | $P_{\text{heat,max}}$ | `4.48` | kW | Confirmed |
| Outer / inner friction radius | $R_o / R_i$ | Verify in `CFG` | mm | Pull exact values from `const CFG` |
| Axial spring clamping force | $F_a$ | Verify in `CFG` | N | Pull exact value (and spring count) from `const CFG` |
| Friction coefficient | $\mu$ | Verify in `CFG` | — | Oil-bath wet clutch rating |
| Lubricant standard / grade | — | JASO T 903:2023 MA2 (verify grade in `CFG`) | — | Higher-friction wet-clutch standard; no brand names |
| Color coding | — | `#246BCE` / `#C83228` / Amber | — | Output & lock / lever pull & slip heat / oil bath |

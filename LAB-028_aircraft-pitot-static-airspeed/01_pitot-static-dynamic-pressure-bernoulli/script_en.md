# LAB-028-01 — Pitot-Static Airspeed Probe

- **Episode ID:** LAB-028-01
- **Topic:** Pitot-Static Airspeed Probe - Bernoulli Stagnation Pressure, Static Ports & Aneroid Capsule (ISA Sea Level, 30-90 m/s)
- **Format:** 1080x1920 (9:16), 60 fps, 14.0 s cycle (time-compressed flight profile)
- **Cover / Thumbnail Frame:** 0:09 – 0:11 (Pos 3 Fast Cruise, CFG plateau 8.7–12.0 s, marker `[3]` at 10.0 s; pitch 0.0° | v = 90.0 m/s | 324.0 km/h | 174.9 kt | M = 0.264 | Pₛ = 101.33 kPa [101.325 kPa exact] | P₀ = 106.29 kPa [106.286 kPa exact] | ΔP = 4,961 Pa [4.96 kPa exact: 4,961.25 Pa] | 9× | 505.9 mm H₂O)

---

## YouTube Shorts (vertical 9:16, ≤ 60 s)

**Title:**
```text 
Pitot-Static Probe: Why 3× Airspeed = 9× Dynamic Pressure
```

**Description:**
```text 
No spinning vanes, no rotor cups, no external moving parts—just two coaxial pressure ports under the nose turning airflow into airspeed.

A Prandtl Pitot-static probe subtracts ambient static pressure (Pₛ) from total stagnation pressure (P₀) to isolate dynamic pressure:
ΔP = P₀ − Pₛ = ½ · ρ · v²
v = √(2 · ΔP / ρ)

Because velocity is squared, doubling airspeed quadruples ΔP, and tripling airspeed multiplies ΔP by 9×.

ISA sea-level flight profile (0 m, ρ = 1.225 kg/m³, Pₛ = 101.325 kPa, T = 288.15 K, a = 340.3 m/s):
• [1] Approach (0.0–3.0 s, pitch −2.2°): 30.0 m/s | 108.0 km/h | 58.3 kt | M = 0.088 → P₀ = 101.88 kPa | ΔP = 551 Pa (0.55 kPa · 1× · 56.2 mm H₂O)
• [2] Climb (4.2–7.5 s, pitch +2.8°): 60.0 m/s | 216.0 km/h | 116.6 kt | M = 0.176 → P₀ = 103.53 kPa | ΔP = 2,205 Pa (2.21 kPa · 4× · 224.8 mm H₂O)
• [3] Fast Cruise (8.7–12.0 s, pitch 0.0°): 90.0 m/s | 324.0 km/h | 174.9 kt | M = 0.264 → P₀ = 106.29 kPa | ΔP = 4,961 Pa (4.96 kPa · 9× · 505.9 mm H₂O)

Inside the cutaway lens (nose-left under the fuselage skin):
• Total port (P₀, red): stagnation point (v = 0) feeding the coaxial bore.
• Moisture baffle & gravity drain: deflects rain/condensation downward away from the pneumatic line.
• Electric de-icing heater: protects the tip and drain without crossing the P₀ passage.
• Welded bulkhead + O-ring seal: isolates P₀ from the annular static gallery Pₛ.
• Radial static ports (Pₛ, blue): sample undisturbed static pressure perpendicularly along the barrel.
• Differential aneroid capsule & ASI dial: P₀ expands a 3-pleat capsule inside a sealed Pₛ fuselage bay, driving a pushrod, crank, hairspring, and 0–200 kt ASI needle.

Compressibility note: plots follow incompressible Bernoulli (M < 0.30). At 90.0 m/s (M = 0.2645 exact), M²/4 ≈ +1.75% (exact isentropic error +1.76%, rounded as ≈ +1.7% at M = 0.26 on the lens note).

Calibrated Representative Design — generic twin-turboprop profile and Prandtl probe (no commercial brands or real models).
Simulation by KINE lab | by KINETIA

#Shorts #Engineering #KINElab #Aerodynamics #PitotTube #FluidMechanics #AviationEngineering #Bernoulli
```

**Tags:**
```text 
pitot static probe, pitot tube explained, airspeed indicator, bernoulli equation, dynamic pressure, aneroid capsule, prandtl tube, aerodynamics, aviation engineering, fluid mechanics, mach number, kine lab
```

**Pinned comment:**
```text 
At 90.0 m/s (M = 0.264), compressibility adds only ≈ +1.76% to stagnation pressure—but what happens if ice blocks the P₀ tip port or drain hole in flight? Would you prioritize a higher-wattage anti-icing heater, redundant dual probes, or digital air-data cross-checking?
```
---

## Instagram Reels (vertical 9:16)

**Caption:**
```text 
Triple the airspeed, and the pressure inside this tube jumps 9×—with zero moving parts in the airflow.

Under ISA sea-level conditions (ρ = 1.225 kg/m³, Pₛ = 101.325 kPa), a Prandtl Pitot-static probe isolates two pressures in one coaxial housing:
• P₀ (total/stagnation, red): brings oncoming air to rest (v = 0) at the nose port.
• Pₛ (static, blue): samples ambient airflow perpendicularly through radial barrel ports.

Subtract them and you isolate dynamic pressure: ΔP = P₀ − Pₛ = ½·ρ·v².
• [1] Approach: 30.0 m/s (58.3 kt, M = 0.088) → ΔP = 551 Pa (0.55 kPa · 1× · 56.2 mm H₂O)
• [2] Climb: 60.0 m/s (116.6 kt, M = 0.176) → ΔP = 2,205 Pa (2.21 kPa · 4× · 224.8 mm H₂O)
• [3] Fast Cruise: 90.0 m/s (174.9 kt, M = 0.264) → ΔP = 4,961 Pa (4.96 kPa · 9× · 505.9 mm H₂O)

Inside the fuselage bay, P₀ inflates a corrugated aneroid capsule suspended inside a sealed Pₛ chamber, turning tiny pressure differentials into the ASI dial reading—protected by an internal moisture baffle, gravity drain, O-ring cross-flow bulkhead seal, and electric de-icing heater.

Calibrated Representative Design by KINE lab | by KINETIA (incompressible law plotted; M²/4 ≈ +1.7% comp. at M = 0.26, exact +1.76% at M = 0.264).

Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #Aerodynamics #PitotTube #PitotStatic #BernoulliEquation #FluidMechanics #AviationEngineering #AerospaceEngineering #MechanicalEngineering #EngineeringSimulation #FlightInstrumentation #AirspeedIndicator #DynamicPressure #StagnationPressure #PhysicsExplained #CADCutaway #TechnicalIllustration #EngineeringReels #STEMEducation #CompressibleFlow #AneroidCapsule #PrandtlTube #AircraftSystems
```

**Pinned comment:**
```text 
🧊 If ice plugs the P₀ port in flight, what do you trust more: higher-wattage heating, dual probes, or GPS/AoA cross-check?
```

**Cover text:**
```text 
3× Airspeed, 9× Pressure: Inside the Pitot Probe
```

**Alt text:**
```text 
Technical cutaway animation showing a generic twin-turboprop aircraft flying in a daytime sky above, a circular lens cross-section of a coaxial Pitot-static probe pointing left under the fuselage skin with a red P₀ front stagnation port, moisture baffle and gravity drain, amber electric de-icing heater, O-ring bulkhead seal, blue radial Pₛ static ports, a differential aneroid capsule with mechanical linkage and ASI dial gauge inside the upper-right fuselage bay, and a red equivalent ΔP water-column bar upper-left, above live Bernoulli equations and a dual-curve chart comparing linear airspeed v against quadratic dynamic pressure ΔP across a 14.0 s cycle.
```
---

## Technical Parameters (GitHub Documentation)

### 1. Modeling Declaration
**Calibrated Representative Design.** All atmospheric constants correspond to the International Standard Atmosphere (ISA) at sea level (0 m). Geometry uses generic, non-proprietary Prandtl Pitot-static probe architecture mounted beneath a generic pressurized twin-turboprop fuselage—zero commercial brands, aircraft models, or avionics manufacturers are referenced.

### 2. Governing Equations

Incompressible Bernoulli stagnation relation ($M < 0.30$):

$$P_0 = P_s + \frac{1}{2}\rho v^2$$

Dynamic pressure (differential signal measured across the aneroid capsule):

$$\Delta P = q = P_0 - P_s$$

Indicated/equivalent incompressible airspeed inversion:

$$v = \sqrt{\frac{2\,\Delta P}{\rho}}$$

Equivalent manometric water-column head ($\rho_w = 1{,}000.0\ \text{kg/m}^3$, $g_0 = 9.80665\ \text{m/s}^2$):

$$h = \frac{\Delta P}{\rho_w\,g_0}$$

Isentropic compressible impact pressure $q_c$ (air, $\gamma = 1.40$) and binomial expansion showing the compressibility deviation from incompressible Bernoulli dynamic pressure:

$$q_c = P_s \left[\left(1 + \frac{\gamma - 1}{2}M^2\right)^{\frac{\gamma}{\gamma - 1}} - 1\right] \approx \frac{1}{2}\rho v^2 \left(1 + \frac{M^2}{4} + \frac{2 - \gamma}{24}M^4 + \dots\right)$$

At Pos 3 Fast Cruise ($v = 90.0\ \text{m/s}$, $a = 340.3\ \text{m/s}$), $M = 0.2645$ (HUD displays `M = 0.264`):
- Leading compressibility term: $\frac{M^2}{4} = \frac{0.2645^2}{4} \approx +1.75\%$ (displayed rounded as `M²/4 ≈ +1.7% comp. at M = 0.26` on the cutaway lens note).
- Exact isentropic impact pressure: $q_c = 5{,}048.43\ \text{Pa}$ vs. incompressible $\Delta P = 4{,}961.25\ \text{Pa}$ ($+1.76\%$).

### 3. `CFG` Constants & Cycle Schedule (ISA 0 m)

| Parameter | Symbol | `CFG` Value | Unit | Notes |
| :--- | :--- | :---: | :---: | :--- |
| Air density | $\rho$ | `1.225` | $\text{kg/m}^3$ | ISA sea level (0 m) |
| Ambient static pressure | $P_s$ | `101,325.0` | $\text{Pa}$ | `101.325 kPa` (HUD: `101.33 kPa`) |
| Static temperature | $T$ | `288.15` | $\text{K}$ | `15.0 °C` |
| Specific heat ratio | $\gamma$ | `1.40` | — | Diatomic air |
| Speed of sound | $a$ | `340.3` | $\text{m/s}$ | Reference for $M = v/a$ |
| Water density | $\rho_w$ | `1,000.0` | $\text{kg/m}^3$ | Standard manometric $\text{H}_2\text{O}$ |
| Standard gravity | $g_0$ | `9.80665` | $\text{m/s}^2$ | Exact SI standard |
| Knot conversion factor | `msToKt` | `3600 / 1852` | $\text{kt/(m/s)}$ | Exact international nautical mile |
| Cycle duration | `duration` | `14.0` | $\text{s}$ | Seamless cyclic smoothstep profile |
| Hold markers `[1] / [2] / [3]` | `holdTimes` | `[1.5, 5.5, 10.0]` | $\text{s}$ | Keys `1`, `2`, `3` |
| Analytical cycle distance | `TOTAL_CYCLE_DIST` | `849.0` | $\text{m}$ | Exact integral of $v(t)$ over `[0, 14.0 s]` |

Phase timing breakpoints: Pos 1 (`0.0–3.0 s`, pitch `−2.2°`) → Ramp `1→2` (`3.0–4.2 s`) → Pos 2 (`4.2–7.5 s`, pitch `+2.8°`) → Ramp `2→3` (`7.5–8.7 s`) → Pos 3 (`8.7–12.0 s`, pitch `0.0°`) → `DECEL → LOOP` (`12.0–14.0 s`).

### 4. Operating-State Telemetry Table (Synced 1:1 with `CFG`)

| State (`[idx]` Label) | Plateau (s) | Pitch | $v$ (m/s) | $v$ (km/h) | $v$ (kt) | Mach $M$ | $P_s$ (kPa) | $P_0$ (kPa) | $\Delta P$ (Pa) | $\Delta P$ (kPa) | Factor $\Delta P/\Delta P_1$ | Head $h$ ($\text{mm H}_2\text{O}$) | $q_c$ (Pa) / Comp. Error |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Pos 1** (`[1] APPROACH`) | `0.0–3.0` | `−2.2°` | `30.0` | `108.0` | `58.3` | `0.088` (`0.0882`) | `101.325` (`101.33`) | `101.876` (`101.88`) | `551.25` (`551`) | `0.55125` (`0.55`) | **`1×`** | `56.21` (`56.2`) | `552.30` (`+0.19%`) |
| **Pos 2** (`[2] CLIMB`) | `4.2–7.5` | `+2.8°` | `60.0` | `216.0` | `116.6` | `0.176` (`0.1763`) | `101.325` (`101.33`) | `103.530` (`103.53`) | `2,205.00` (`2,205`) | `2.20500` (`2.21`) | **`4×`** | `224.85` (`224.8`) | `2,222.11` (`+0.78%`) |
| **Pos 3** (`[3] FAST CRUISE`) | `8.7–12.0` | `0.0°` | `90.0` | `324.0` | `174.9` | `0.264` (`0.2645`) | `101.325` (`101.33`) | `106.286` (`106.29`) | `4,961.25` (`4,961`) | `4.96125` (`4.96`) | **`9×`** | `505.91` (`505.9`) | `5,048.43` (`+1.76%`) |

*Values in parentheses match the exact rounded strings displayed on the canvas HUD, live equations, and manometric bar ticks (`56.2`, `224.8`, `505.9 mm H₂O`).*

### 5. Aeronautical Engineering Notes
- **Prandtl Static Port Placement:** In physical Prandtl Pitot-static probes, the circumferential ring of static ports is positioned approximately **6–8 tube diameters ($D$)** aft of the nose tip (where streamline acceleration around the stagnation nose has decayed back to ambient $P_s$) and roughly **4 $D$** forward of the supporting mast (ahead of the mast bow-pressure field). In the circular lens cutaway, barrel length is schematically compressed so tip, baffle, heater, seal, static ports, and mast remain legible inside $R = 338\ \text{px}$.
- **Moisture Baffle & Gravity Drain:** An internal baffle deflects ingested rain and condensation out of the direct $P_0$ pneumatic column while a lower micro-tube drain purges water by gravity, preserving signal fidelity without dropping stagnation pressure excessively.
- **Anti-Icing / De-Icing Heater:** An embedded electrical heater cartridge surrounds the forward coaxial body (drawn in amber with rear-routed wiring that never crosses the $P_0$ passage) to prevent supercooled droplets from blocking either the nose port or the gravity drain.
- **Cross-Flow Isolation:** A welded bulkhead with elastomeric O-rings isolates the internal red $P_0$ line from the annular blue $P_s$ gallery, rising through separate mast passages and hex AN fittings above the fuselage skin without cross-over or leakage.
- **Differential Aneroid Capsule & ASI:** Inside the upper fuselage bay, internal $P_0$ pressurizes a corrugated metal aneroid capsule housed inside a sealed $P_s$ chamber. Expansion scales linearly with $\Delta P = P_0 - P_s$, driving a pushrod, rocking linkage, hairspring, and calibrated ASI pointer in knots.
- **Incompressible Regime Limit ($M < 0.30$):** Bernoulli's incompressible equation tracks true compressible impact pressure within $< 2\%$ up to $M \approx 0.28$. Above $M = 0.30$, air-data instrumentation switches to compressible isentropic calibration (and normal-shock Rayleigh Pitot relations for $M > 1.0$).

### 6. On-Canvas Cutaway Callouts (`renderDetailCutaway`)
`stagnation (v = 0)` · `drain + baffle` · `static ports Pₛ` · `total port P₀` · `de-icing heater` · `O-ring seal` · `mast + AN fittings` · `aneroid capsule` · `EQUIV. ΔP HEAD` · `ASI / KNOTS` · `inside fuselage ↑` · `outside airflow ↓`

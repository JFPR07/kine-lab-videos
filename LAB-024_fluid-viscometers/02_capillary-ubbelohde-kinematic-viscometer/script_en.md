# LAB-024-02 — Ubbelohde Capillary Kinematic Viscometer (EN)

---

## YouTube Shorts (9:16, 14.0 s)

**Title:**
```text
How Ubbelohde Viscometers Measure Viscosity Without Density
```

**Description:**
```text
Why use stirring paddles—and a separate density test—when a precision glass capillary cancels fluid density automatically?

In standard rotational viscometers, torque gives dynamic viscosity (η). To turn that into kinematic viscosity (ν = η/ρ), you still have to measure the fluid's density (ρ). A suspended-level Ubbelohde capillary viscometer eliminates that extra step by letting gravity drive the flow through a calibrated borosilicate tube.

WHY GRAVITY CANCELS DENSITY (HAGEN–POISEUILLE PHYSICS)
Inside a vertical capillary undergoing steady, laminar Newtonian flow:
- Hydrostatic driving pressure: ΔP = ρ·g·h
- Hagen–Poiseuille flow rate: Q = V / t = (π·R⁴·ΔP) / (8·η·L)

Substitute ΔP = ρ·g·h into the flow equation and rearrange for viscosity:
- ν = η / ρ = [ (π·g·h·R⁴) / (8·L·V) ] · t = C · t

Because gravity supplies the driving pressure, fluid density ρ appears in both the numerator and denominator and cancels out directly. Every fixed geometric constant of the glass tube—radius R, capillary length L, bulb volume V, and driving head h—along with gravity g collapses into one single calibration constant: C = 0.100 mm²/s² (0.100 cSt/s) for this Size 2 tube.

WHY THREE TUBES? THE SUSPENDED-LEVEL ADVANTAGE
Look closely at the cutaway lens. An Ubbelohde viscometer isn't just a U-tube—it uses three parallel glass necks connected to a lower receiving chamber:
1. Filling leg — feeds the sample into the lower reservoir and lets you draw fluid up above the upper mark (M₁) by vacuum.
2. Measuring bulb & thick-walled capillary — holds the calibrated volume V between etched marks M₁ (start) and M₂ (stop) above a precision bore of radius R.
3. Atmospheric vent tube — equalizes ambient pressure Patm above the descending meniscus AND directly inside the air cavity underneath the capillary exit.

That third tube creates the "suspended-level" air gap. As oil exits the flared capillary tip, it runs down the outer walls of the lower chamber as a thin clinging film, completely detached from the bulk liquid pool below. Even with different oil levels sitting in the left and right lower chambers, the hydrostatic head h stays strictly fixed—making the measurement independent of total sample volume.

INSIDE THE CAPILLARY: PARABOLIC LAMINAR FLOW
Zoom into the capillary bore to watch the Hagen–Poiseuille velocity distribution:
- v(r) = vmax · [1 − (r / R)²]
- No-slip condition at the glass walls: v(R) = 0
- Peak velocity on the centerline (r = 0) scales inversely with kinematic viscosity: vmax,B / vmax,A = tA / tB = 220.0 / 460.0 ≈ 0.478 (shown as A: 1.00 vs. B: 0.48 inside the lens).

EXACT TIMELINE & SIDE-BY-SIDE COMPARISON (46× FASTER)
Both fluids run inside identical Size 2 tubes immersed in a 40.0 °C ± 0.01 °C bath. Across the timing window, real efflux time maps linearly to screen time as t(real) = 46.0 × (t(screen) − 2.0):
- 0:00 – 0:01 (Pos 1) — Bath equilibrium at 40.0 °C, fluid held above M₁, PTFE vent stopcock opens to establish the Patm suspended level.
- 0:01 – 0:02 — Both menisci descend under gravity toward M₁.
- 0:02 – 0:06.8 (Pos 2) — Timing starts at M₁. Blue Fluid A (νA = 22.0 cSt) crosses M₂ at 220.0 s real time (6.78 s on screen) and locks at (220 s, 22.0 cSt).
- 0:06.8 – 0:12.0 (Pos 3) — Red Fluid B (νB = 46.0 cSt) continues draining 2.09× slower and crosses M₂ at 460.0 s real time (12.00 s on screen), locking at (460 s, 46.0 cSt).
- 0:12.0 – 0:13.6 — Hold comparing both locked calibration points and the tB / tA = 2.09× span.
- 0:13.6 – 0:14.0 — Vacuum refill resets both tubes cleanly for the seamless loop.

ASTM D445 CALIBRATION PLOT & PRACTICAL LIMITS
- Calibration line: ν = 0.100 · t (Size 2 typical working range: 20 – 100 cSt).
- Manual efflux window: 200 – 900 s under ASTM D445 / ISO 3104.
- Amber shaded region (under 200 s): Below 200 s manual efflux time, kinetic-energy corrections become mandatory because inertial acceleration losses at the capillary entry can no longer be ignored relative to viscous friction.
- Bath precision (± 0.01 °C): Small temperature drifts shift kinematic viscosity significantly, so tight isothermal control is critical for repeatability.

MODELING NOTE
Calibrated representative engineering simulation anchored to ASTM D445 / ISO 3104 test procedures and ASTM D446 Size 2 dimensional standards (14.0 s deterministic loop, 60 fps, 840 frames). No commercial viscometers or bath brands are depicted or referenced.

More calibrated engineering simulations: @kinelab.kinetia

#Shorts #Engineering #KINElab #FluidMechanics #Viscosity #ASTMD445 #ISO3104 #PoiseuilleFlow #Rheology #Tribology #MechanicalEngineering
```

**Tags:**
```text
ubbelohde viscometer, kinematic viscosity, astm d445, iso 3104, hagen poiseuille, laminar flow, parabolic velocity profile, suspended level viscometer, capillary viscometer, fluid mechanics, rheology, engineering simulation
```

**Pinned comment:**
```text
Notice the third tube venting atmospheric pressure Patm right below the capillary exit: that suspended-level air gap keeps the driving head h fixed regardless of how much oil sits in the lower reservoir. Below 200 s manual efflux time, kinetic-energy corrections become mandatory under ASTM D445. Which fluid property should we isolate next?
```

---

## Instagram Reels (9:16)

**Caption:**
```text
How do you measure viscosity accurately without knowing the fluid's density?

A Size 2 Ubbelohde capillary viscometer lets gravity do the algebra. Because gravity drives the flow (ΔP = ρ·g·h), density ρ cancels right out of the Hagen-Poiseuille equation—leaving kinematic viscosity directly proportional to efflux time: ν = η/ρ = C·t.

Even better, the third atmospheric vent tube equalizes Patm directly beneath the capillary exit. That suspended-level air gap detaches the falling film from the bulk reservoir below, locking the hydrostatic head h independently of total sample volume.

Side-by-side in identical ASTM D445 / ISO 3104 tubes (C = 0.100 cSt/s at 40.0 °C ± 0.01 °C, shown 46× faster):
• Blue — Fluid A: νA = 22.0 cSt → tA = 220.0 s
• Red — Fluid B: νB = 46.0 cSt → tB = 460.0 s (2.09× slower)

The shaded amber zone below 200 s flags the ASTM D445 manual window boundary, where kinetic-energy corrections start to matter.

Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #FluidMechanics #Viscosity #KinematicViscosity #Ubbelohde #Viscometer #PoiseuilleFlow #ASTMD445 #ISO3104 #Rheology #Tribology #LaminarFlow #LubricationEngineering #PetroleumEngineering #ChemicalEngineering #MechanicalEngineering #LabTesting #EngineeringEducation #TechnicalDrawing #CADAnimation #FluidDynamics #PhysicsExplained #AnalyticalChemistry #EngineeringSimulation
```
**Pinned comment:**
```text
Density cancels out—so what about gravity? Run this exact tube in a pressurized Moon lab (1/6 g): same efflux time or 6× slower?
```

**Cover text:**
```text
Viscosity Without Density: Ubbelohde Capillary
```

**Alt text:**
```text
Technical cutaway animation comparing blue 22.0 cSt and red 46.0 cSt fluids draining side by side inside identical borosilicate Ubbelohde Size 2 capillary viscometers at 40.0 °C, showing animated Poiseuille parabolic velocity profiles and a synchronized ASTM D445 calibration plot.
```

---

## Technical Parameters (GitHub)

### Modeling Mode Declaration
* **Mode:** **Calibrated Representative Design** anchored to **ASTM D445 / ISO 3104** test procedures and **ASTM D446** Size 2 suspended-level Ubbelohde glass capillary specifications. No commercial viscometer or thermostatic bath brands are depicted or referenced.

### Governing Equations

1. **Hydrostatic Driving Pressure:**
   $$\Delta P = \rho \cdot g \cdot h$$

2. **Hagen-Poiseuille Volumetric Flow Rate (Laminar Newtonian Flow):**
   $$Q = \frac{V}{t} = \frac{\pi R^4 \Delta P}{8 \eta L}$$

3. **Density Cancellation & Viscometer Calibration Constant:**
   $$\nu = \frac{\eta}{\rho} = \left(\frac{\pi g h R^4}{8 L V}\right) t = C \cdot t$$

4. **Laminar Parabolic Velocity Profile Inside Capillary Bore:**
   $$v(r) = v_{\max}\left[1 - \left(\frac{r}{R}\right)^2\right], \qquad v(R) = 0, \qquad \frac{v_{\max,B}}{v_{\max,A}} = \frac{t_A}{t_B} = \frac{220.0}{460.0} \approx 0.478$$

5. **Temporal Compression Mapping (Timing Window):**
   $$t_{\text{real}} = 46.0 \cdot (t_{\text{anim}} - 2.0) \quad \text{for } 2.0\,\text{s} \le t_{\text{anim}} \le 12.0\,\text{s}$$

### Physical & Simulation Parameters (`const CFG`)

| Parameter | Symbol / Key | Value | Unit / Note |
| :--- | :--- | :--- | :--- |
| Reference Standards | — | ASTM D445 / ISO 3104 / ASTM D446 | Size 2 suspended-level Ubbelohde |
| Calibration Constant | `C` | `0.100` | $\text{mm}^2/\text{s}^2$ ($\text{cSt/s}$) |
| Typical Size 2 Range | — | `20 – 100` | $\text{cSt}$ |
| Thermostatic Bath | `bathTempC ± bathTolC` | `40.0 ± 0.01` | $^\circ\text{C}$ |
| Manual Valid Window | `keLimitS .. manualMaxS` | `200 – 900` | $\text{s}$ ($<200\,\text{s}$ requires KE correction) |
| Fluid A (Blue `#246BCE`) | `fluidA.nu` / `fluidA.tFlow` | `22.0` cSt / `220.0` s | Locks at $t_{\text{anim}} = 2 + 220/46 \approx 6.78\,\text{s}$ |
| Fluid B (Red `#C83228`) | `fluidB.nu` / `fluidB.tFlow` | `46.0` cSt / `460.0` s | Locks at $t_{\text{anim}} = 12.00\,\text{s}$ |
| Efflux Time Ratio | $t_B / t_A$ | `2.09×` | Exact: $460/220 = 2.0909\ldots$ |
| Loop Duration / FPS | `duration` / FPS | `14.0` s / `60` fps | `840` deterministic frames |
| Time Compression | `timeScale` | `46× faster` | Active across $t_{\text{anim}} \in [2.0, 12.0]\,\text{s}$ |
| Hold Keys (`1` / `2` / `3`) | `holdTimes` | `[1.0, 6.7826, 12.0]` | $\text{s}$ (animation timeline) |

### Animation Timeline & Keyframes

| Interval ($t_{\text{anim}}$) | Key / Marker | Real Time ($t_{\text{real}}$) | Physical State |
| :--- | :--- | :--- | :--- |
| `0.00 – 1.00 s` | `Pos 1` (`1.00 s`) | `0.0 s` | Priming above $M_1$, $40.0\,^\circ\text{C}$ equilibrium, vent stopcock opens to establish suspended level ($P_{\text{atm}}$ equalized above and below capillary exit). |
| `1.00 – 2.00 s` | — | `0.0 s` | Menisci descend toward $M_1$ trigger mark under gravity. |
| `2.00 – 6.78 s` | `Pos 2` (`6.78 s`) | `0.0 → 220.0 s` | Stopwatch starts at $M_1$. Blue Fluid A crosses $M_2$ at `220.0 s`, locking **`(220 s, 22.0 cSt)`**. |
| `6.78 – 12.00 s` | `Pos 3` (`12.00 s`) | `220.0 → 460.0 s` | Red Fluid B continues draining at $1/2.09$ peak velocity and crosses $M_2$ at `460.0 s`, locking **`(460 s, 46.0 cSt)`**. |
| `12.00 – 13.55 s` | — | `460.0 s` | Comparative hold showing fixed lock points and $t_B / t_A = 2.09\times$ span. |
| `13.55 – 14.00 s` | — | Reset | Smooth vacuum refill returning seamlessly to `t = 0.00 s`. |

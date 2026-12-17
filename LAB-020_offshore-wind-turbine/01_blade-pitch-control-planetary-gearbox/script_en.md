# LAB-020-01 — Offshore Wind Turbine Drivetrain (Active Blade Pitch Feathering & 1:100 Planetary Gearbox)

---

## YouTube Shorts (9:16, ≤ 60 s)

**Title:**
```text
How a 15 MW Wind Turbine Survives 32 m/s Gusts: 88° Blade Pitch
```

**Description:**
```text
Locking a Ø236 m rotor with friction brakes in a 32 m/s storm means fighting 878.0 MW of raw kinetic wind power and 20.1 MN·m of rated shaft torque. Instead, active servo pitch bearings rotate all three 115 m blades from 0° → +21.5° (holding electrical output at 15.0 MW) and finally to +88.0° feathering past the 25.0 m/s cut-out limit—shedding torque down to 0.0 MW and a 0.40 rpm idle. Calibrated Real-World Design (IEC 61400-1 / IEC 61400-3), shown 2.5× slower in a seamless 14.0 s loop.

#Shorts #Engineering #KINElab #WindTurbine #OffshoreWind #MechanicalEngineering #Aerodynamics #PlanetaryGearbox
```

**Tags:**
```text
offshore wind turbine, 15 MW wind turbine, blade pitch feathering, planetary gearbox, wind turbine drivetrain, active pitch control, storm cut-out wind speed, IEC 61400, mechanical engineering, aerodynamics, renewable energy engineering, KINE lab
```
**Pinned comment:**
```text
At 32 m/s, the wind carries nearly 25× more power across the rotor than at 11 m/s—yet the blades still keep creeping at 0.40 rpm instead of locking dead still at 0. Why do offshore turbines allow that slow idle in storm feathering?
```
---

## Instagram Reels (9:16)

**Caption:**
```text
How do you keep a 15 MW offshore wind turbine safe in 32 m/s storm gusts?

Not by locking the rotor with a giant friction brake. At Ø236 m (43,744 m² swept area), the wind carries 878.0 MW of raw kinetic power at 32 m/s—nearly 25× the power available at rated speed (35.7 MW at 11.0 m/s). Trying to arrest 20.1 MN·m of shaft torque purely by friction would overload the drivetrain.

Instead, each 115 m composite blade rotates on its own slewing pitch bearing inside the hub, driven by a servo pinion:

→ Pos 1 · 11.0 m/s (Rated): β = 0.0°, Cp = 0.443 → 15.8 MW aero / 15.0 MW electrical (7.50 rpm rotor → 750 rpm generator via 1:100 planetary gearbox, η = 94.9%).
→ Pos 2 · 22.0 m/s (Active Pitch Reg.): Wind power jumps 8× to 285.3 MW, so the blades pitch to β = +21.5° (Cp drops to 0.055), holding electrical output flat at 15.0 MW and torque at 20.1 MN·m.
→ Pos 3 · 32.0 m/s (Storm Feathering): Past the 25.0 m/s cut-out limit, blades feather to β = +88.0° edge-on to the wind (lift force → 0, Cp = 0.000). Electrical output cuts to 0.0 MW and the rotor coasts at a safe 0.40 rpm idle (40 rpm generator).

Calibrated Real-World Design aligned with IEC 61400-1 / IEC 61400-3, shown 2.5× slower in a seamless 14.0 s loop.

Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #WindTurbine #OffshoreWind #RenewableEnergy #MechanicalEngineering #Aerodynamics #PlanetaryGearbox #BladePitch #WindPower #Drivetrain #CleanEnergy #EngineeringAnimation #CADAnimation #TechnicalIllustration #Physics #FluidDynamics #IEC61400 #EnergyEngineering #PowerGeneration #MechanicalDesign #EngineeringShorts #STEM #TurbineEngineering #OffshoreEngineering
```

**Cover text:**
```text
How a 15 MW Turbine Survives Storm Gusts
```

**Alt text:**
```text
Technical blueprint animation of a 15 MW offshore wind turbine with a cutaway circular lens showing the blade pitch slewing bearing, servo pinion, airfoil feathering vectors, and planetary gearbox synchronized to a live power-and-pitch curve from 11.0 m/s to 32.0 m/s.
```
---

## Technical Parameters (GitHub Documentation)

### Modeling Mode
**Calibrated Real-World Design** — Generic 15 MW offshore reference turbine anchored to **IEC 61400-1 / IEC 61400-3** operational regimes (no OEM proprietary data). Cycle duration is **14.0 s** (`60 fps`, `840` frames), visualized **2.5× slower** than physical rotor speed with a pre-integrated seamless loop (`KIN_LUT`).

### Governing Equations
Available kinetic power in the wind across the rotor swept area $A$:
$$P_{\text{wind}} = \frac{1}{2}\,\rho\,A\,v_{\text{wind}}^{3}$$

Aerodynamic power captured by the rotor and electrical power delivered after drivetrain losses:
$$P_{\text{aero}} = \frac{1}{2}\,\rho\,A\,v_{\text{wind}}^{3}\,C_{p}(\beta), \qquad P_{\text{elec}} = \min\!\left(P_{\text{rated}},\; \eta_{\text{drive}}\,P_{\text{aero}}\right)$$

Drivetrain speed step-up (1:100 planetary gearbox) and low-speed main-shaft torque:
$$n_{\text{gen}} = i_{\text{gb}}\,n_{\text{rotor}}, \qquad \omega_{\text{rotor}} = \frac{2\pi\,n_{\text{rotor}}}{60}, \qquad T_{\text{rotor}} = \frac{P_{\text{aero}}}{\omega_{\text{rotor}}}$$
*(Note: In the simulation solver, `torqueMnm` drops to `0.0 MN·m` for `ω_rotor ≤ 0.12 rad/s` during feathered idling at `0.40 rpm`, `ω_rotor = 0.0419 rad/s`.)*

### Physical Parameters (`CFG` Single Source of Truth)

| Parameter | Symbol | Value | Unit | Notes |
| --- | --- | ---: | --- | --- |
| Rated electrical power | $P_{\text{rated}}$ | 15.0 | MW | Capped across $11.0$–$25.0\text{ m/s}$ |
| Rotor diameter | $D$ | 236.0 | m | $2 \times (115.0 + 3.0)\text{ m}$ |
| Blade length / hub radius | $L_b / r_h$ | 115.0 / 3.0 | m | 3 composite blades |
| Hub height | $H_{\text{hub}}$ | 150.0 | m | Above sea level |
| Swept area | $A$ | 43,744.0 | m² | Exact $\pi \cdot 118^2 = 43{,}743.5\text{ m}^2$ |
| Air density (sea level) | $\rho$ | 1.225 | kg/m³ | Standard marine atmosphere |
| Cut-in wind speed | $v_{\text{in}}$ | 3.0 | m/s | Steady curve start |
| Rated wind speed | $v_{\text{rated}}$ | 11.0 | m/s | $\beta = 0.0^\circ$, $C_p = 0.443$ |
| Gale test point (Pos 2) | $v_{\text{gale}}$ | 22.0 | m/s | $\beta = +21.5^\circ$ |
| Cut-out wind speed | $v_{\text{out}}$ | 25.0 | m/s | $\beta \approx +26.5^\circ$ prior to feathering trip |
| Storm gust (Pos 3) | $v_{\text{storm}}$ | 32.0 | m/s | Feathered at $\beta = +88.0^\circ$ |
| Gearbox step-up ratio | $i_{\text{gb}}$ | 1:100 | — | 3-stage planetary representation |
| Rated rotor / generator speed | $n_{\text{rotor}} / n_{\text{gen}}$ | 7.50 / 750.0 | rpm | Rated tip speed $92.7\text{ m/s}$ |
| Idle rotor / generator speed | $n_{\text{idle}} / n_{\text{gen,idle}}$ | 0.40 / 40.0 | rpm | Idle tip speed $4.94\text{ m/s}$ |
| Rated main-shaft torque | $T_{\text{rated}}$ | 20.12 | MN·m | $15.806\text{ MW} / 0.7854\text{ rad/s}$ |
| Drivetrain efficiency | $\eta_{\text{drive}}$ | 94.9 | % | $0.949$ mechanical-to-electrical |

### Key State Snapshots & Cycle Timeline (`evalRawAtTime`, 14.0 s Loop)

| Phase | Time Window (s) | Hold Key (`t`) | $v_{\text{wind}}$ (m/s) | $P_{\text{wind}}$ (MW) | $\beta$ (°) | $C_p$ | $P_{\text{aero}}$ (MW) | $P_{\text{elec}}$ (MW) | $n_{\text{rotor}}$ / $n_{\text{gen}}$ (rpm) | $T_{\text{rotor}}$ (MN·m) |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: |
| **Pos 1: Rated Power** | `0.00–3.20` | `[1]` (`2.0 s`) | 11.0 | 35.7 | +0.0° | 0.443 | 15.8 | 15.0* | 7.50 / 750 | 20.1 |
| **Transition 1→2** | `3.20–4.70` | — | 11.0 → 22.0 | 35.7 → 285.3 | +0.0° → +21.5° | 0.443 → 0.055 | 15.8 | 15.0 | 7.50 / 750 | 20.1 |
| **Pos 2: Active Pitch Reg.** | `4.70–8.00` | `[2]` (`6.8 s`) | 22.0 | 285.3 | +21.5° | 0.055** | 15.8 | 15.0 | 7.50 / 750 | 20.1 |
| **Transition 2→3 (Trip)** | `8.00–9.60` | — | 22.0 → 32.0 | 285.3 → 878.0 | +21.5° → +88.0° | → 0.000 | → 0.0 | → 0.0 | 7.50 → 0.40 / 750 → 40 | → 0.0 |
| **Pos 3: Storm Feathering** | `9.60–12.40` | `[3]` (`11.4 s`) | 32.0 | 878.0 | +88.0° | 0.000 | 0.0 | 0.0 | 0.40 / 40 | 0.0 |
| **Loop Reset 3→1** | `12.40–14.00` | — | 32.0 → 11.0 | 878.0 → 35.7 | +88.0° → +0.0° | → 0.443 | → 15.8 | → 15.0 | 0.40 → 7.50 / 40 → 750 | → 20.1 |

*\*At $v_{\text{wind}} = 11.0\text{ m/s}$, unrounded values are $P_{\text{aero}} = 15.798\text{ MW}$, $P_{\text{elec}} = 14.992\text{ MW}$ (displayed as `15.0 MW`), and $T_{\text{rotor}} = 20.115\text{ MN·m}$ (displayed as `20.1 MN·m`).*  
*\*\*At $v_{\text{wind}} = 22.0\text{ m/s}$, exact $C_p = 15.806 / 285.294 = 0.0554$ (displayed as `0.055` in the equation line and rounded to `0.06` in the lens readout). Cut-out ($25.0\text{ m/s}$) is crossed upward at `t = 8.58 s` (feathering `8.35–9.45 s`, braking `8.50–9.60 s`) and downward at `t = 13.02 s`.*

### Lens Kinematic Representation & Export Notes
- **Schematic Lens Ratios:** Inside the circular detail lens (`R = 204 px`), the blade slewing ring uses `zBladeRing = 24` meshed with a `zPinion = 10` servo drive pinion (`2.4:1`), and the planetary gearbox is drawn as one representative epicyclic stage (`zSun = 18`, `zPlanet = 18`, `zRing = 54`, `1:4` visual kinematics) standing in for the full 3-stage `1:100` drivetrain.
- **Audio & Keyboard Controls:** `R` exports `LAB-020-01_9x16_en.mp4` (`1080×1920`, `60 fps`, `840` frames, H.264 High `avc1.64002A` at `12 Mbps`, AAC-LC/Opus `48 kHz` stereo at `128 kbps` via WebCodecs + `MiniMp4Muxer`); `M` mute/unmute; `Space` pause/resume; `1`/`2`/`3` freeze key states; `0` resume loop.
- **Browser Fallback:** If WebCodecs H.264/AAC encoding is unavailable, `start14sRecording()` falls back to real-time `MediaRecorder`, which can drop initial frames. Export from desktop Chrome or Edge for frame-accurate output.

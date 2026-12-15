# LAB-017_marine-loading-arm/01_manifold-qcdc-connection-sequence/script_en.md

## YouTube Shorts

**Title:**
```text
Unloading a Heaving Crude Tanker: Counterweighted Pantograph & QCDC Arm
```

**Description:**
```text
How do marine terminals offload 4,500 m³/h of crude oil from a tanker that constantly heaves on harbor waves? Instead of rigid pipes or slow manual flange bolting, a counterweighted pantograph Marine Loading Arm (MLA) balances its steel booms across a 320 mm gap, locks onto the ship manifold with 140 bar hydraulic QCDC jaws (480 kN), and tracks wave motion through articulated swivels.

#Shorts #Engineering #KINElab #MarineEngineering #Hydraulics #OilAndGas #MechanicalEngineering
```

**Tags:**
```text
marine loading arm, QCDC coupler, crude oil tanker, pantograph counterweight, hydraulic clamping, port terminal engineering, DN400 pipeline, marine fender, mechanical engineering, KINE lab
```
**Pinned comment:**
```text
What do you think happens if a tanker drifts beyond the loading arm's safe envelope during a storm while pumping at 16 bar?
```

---


## Instagram Reels

**Caption:**
```text
Unloading 4,500 m³/h of crude oil from a ship that never stops moving on the waves.

A fixed steel pipe would snap under tidal and wave heave, and bolting a DN400 flange by hand wastes critical terminal time. Instead, a counterweighted pantograph Marine Loading Arm (MLA) keeps its 11.0 m inboard and 10.5 m outboard booms in static equilibrium, closes a 320 mm presentation gap, and locks onto the ship manifold using hydraulic QCDC jaws at 140 bar (480 kN). Once sealed, articulated swivels follow the vessel's heave against the MCS 1600 fender while pumping crude to shore at 16.0 bar.

Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #MarineEngineering #MechanicalEngineering #Hydraulics #NavalArchitecture #PortEngineering #OilAndGas #ProcessEngineering #FluidMechanics #Kinematics #EngineeringExplained #STEM #IndustrialDesign #OffshoreEngineering #PipelineEngineering #TechnicalIllustration #Simulation #Physics #HeavyMachinery
```

**Cover text:**
```text
How a Marine Loading Arm Offloads a Tanker
```

**Alt text:**
```text
Technical elevation animation of a counterweighted pantograph marine loading arm deploying from a concrete jetty, clamping onto a crude oil tanker manifold with a hydraulic QCDC coupler, and transferring crude oil to shore while the ship heaves on harbor waves.
```
---

## Technical Parameters

- **Modeling Mode:** Calibrated Illustrative Design (DN400 / 16-inch ANSI Class 150 crude oil marine loading arm).
- **Governing Physical Equations:**
  - Pipe cross-sectional area and mean crude oil flow velocity:
    $$A_{\text{pipe}} = \frac{\pi D_i^2}{4} = 0.1179\text{ m}^2, \qquad v_{\text{flow}} = \frac{Q}{A_{\text{pipe}}} \approx 10.6\text{ m/s}$$
  - Planar two-link inverse kinematics tracking ship manifold heave $\Delta z_{\text{heave}}(t)$:
    $$\theta_{\text{in}} = \operatorname{atan2}(\Delta y, \Delta x) - \arccos\!\left(\frac{L_{\text{in}}^2 + r^2 - L_{\text{out}}^2}{2 L_{\text{in}} r}\right), \qquad r = \sqrt{\Delta x^2 + \Delta y^2}$$
- **Kinematic & Structural Geometry:**
  - Riser elevation height: $H_{\text{riser}} = 9.5\text{ m}$
  - Inboard boom length: $L_{\text{in}} = 11.0\text{ m}$
  - Outboard boom length: $L_{\text{out}} = 10.5\text{ m}$
  - Combined counterweight balance assembly: $m_{\text{cw}} = 22.7\text{ t}$ ($14.5\text{ t}$ primary + $8.2\text{ t}$ secondary equivalent)
  - Initial manifold presentation gap: $\Delta s_0 = 320\text{ mm} \rightarrow 0\text{ mm}$
- **Hydraulic QCDC & Transfer Telemetry:**
  - QCDC hydraulic operating pressure: $P_{\text{QCDC}} = 140\text{ bar}$ ($6$ locking jaws)
  - Total axial clamping force: $F_{\text{clamp}} = 480\text{ kN}$
  - Pipe nominal diameter / internal diameter: $\text{DN}400$ ($D_i = 387.4\text{ mm}$)
  - Crude offloading pressure: $P_{\text{manifold}} = 16.0\text{ bar}$
  - Volumetric flow rate & velocity: $Q = 4{,}500\text{ m}^3/\text{h}$ ($v \approx 10.6\text{ m/s}$)
  - Simulation cycle duration: $T = 14.0\text{ s}$ ($4\times$ faster than a $\sim 56\text{ s}$ real-world connection cycle)

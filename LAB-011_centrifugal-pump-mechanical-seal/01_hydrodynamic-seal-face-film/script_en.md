# LAB-011-01 — Social Media Copy & Metadata

- **Episode ID:** `LAB-011-01`
- **Topic:** Centrifugal Pump Mechanical Seal — API 682 Hydrodynamic Seal Face Film
- **Format:** `1080×1920` (9:16), `60 fps`, `12 Mbps` H.264 MP4, `14.0 s` cycle (`1,200×` slower time scale)
- **Cover / Thumbnail Frame:** `0:05 – 0:06` (`Pos 2`: `3,000 rpm`, `P_seal = 28.0 bar`, `h = 1.80 μm` hydrodynamic fluid film, `Q = 1.4 mL/h`, `−99.7%` leakage vs. packing)

---

## YouTube Shorts

### Title
```text
Sealing a 3,000 rpm High-Pressure Pump Shaft | 1.8 μm Mechanical Seal Film
```

### Description
```text
Sealing a high-pressure centrifugal pump shaft at 3,000 rpm: compressed rope packing, or a spring-loaded mechanical seal? Inside an API 682 / ISO 21049 balanced cartridge mechanical seal (d_i = 72.5 mm, d_o = 79.5 mm, balance ratio B = 0.72, 28.0–42.0 bar, shown 1,200× slower), lapped Silicon Carbide (SiC) and Carbon Graphite faces ride on a 1.80 μm hydrodynamic fluid film—cutting leakage to 1.4 mL/h (−99.7% vs. braided packing) without solid wear.
#Shorts #Engineering #KINElab #MechanicalEngineering #FluidMechanics
```

### Tags
```text
mechanical seal, centrifugal pump seal, API 682, ISO 21049, hydrodynamic film, silicon carbide seal face, carbon graphite face, balanced cartridge seal, API Plan 11, tribology, fluid mechanics, mechanical engineering, KINE lab, KINETIA
```

### Pinned Comment
```text
At 3,000 rpm (12.0 m/s sliding speed), a 1.8 μm fluid film keeps the lapped SiC and carbon faces from touching while limiting leakage to 1.4 mL/h—and even when discharge pressure spikes from 28 bar to 42 bar, the film compresses to 0.9 μm without opening. What is the fastest way a mechanical seal fails in real pump service: dry running, abrasive solids in the flush line, or shaft misalignment?
```

---

## Instagram Reels

### Caption
```text
Sealing a high-pressure centrifugal pump shaft at 3,000 rpm: compressed rope packing, or a spring-loaded mechanical seal?

Conventional braided rope packing requires continuous sacrificial leakage (~450 mL/h) just to cool the stuffing box and still scores the shaft sleeve. Inside an API 682 / ISO 21049 balanced cartridge mechanical seal (shown 1,200× slower), precision-lapped Silicon Carbide (SiC) and Carbon Graphite faces achieve zero-wear sealing across three operating regimes:

• Boundary Startup (Pos 1 — 0 → 3,000 rpm, 28.0 bar): Before full shaft speed builds hydrodynamic lift, 420 N of calibrated coil-spring preload plus hydraulic closing force (F_close = 2.11 kN at balance ratio B = 0.72) holds the lapped faces tightly closed at h = 0.05 → 0.40 μm.
• Hydrodynamic Regime (Pos 2 — 3,000 rpm, 12.0 m/s, 28.0 bar): Shaft rotation and API Plan 11 flush pressure establish a stable 1.80 μm lubricating fluid film between the faces—eliminating solid contact while restricting radial laminar leakage to just 1.4 mL/h (−99.7% vs. braided packing).
• Discharge Pressure Surge (Pos 3 — 3,000 rpm, 42.0 bar): When pump discharge pressure spikes to 42.0 bar, hydraulic closing force rises to 2.95 kN, compressing the coil springs and thinning the film to 0.90 μm without blowing the faces open.

API 682 / ISO 21049 balanced cartridge mechanical seal model with calibrated engineering parameters; illustrative reference case only · 14.0 s simulation cycle · 1,200× slower time scale — KINE lab | by KINETIA.
Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #MechanicalEngineering #FluidMechanics #Tribology #CentrifugalPump #MechanicalSeal #API682 #RotatingEquipment #ProcessEngineering #PumpEngineering #IndustrialEngineering #ChemicalEngineering #RefineryEngineering #PipingEngineering #CADDesign #TechnicalDrawing #MachineDesign #Hydraulics #PhysicsSimulation #EngineeringAnimation #STEM #ReliabilityEngineering
```

### Cover Text
3,000 rpm Seal: 1.8 μm Fluid Film

### Alt Text
Vertical 2D orthogonal CAD cutaway animation of an API 682 balanced cartridge mechanical seal on a 3,000 rpm centrifugal pump, showing a circular detail lens with Silicon Carbide and Carbon Graphite lapped faces, calibrated coil springs, FKM O-rings, API Plan 11 flush, and a 1.8 μm hydrodynamic fluid film compressing to 0.9 μm during a 42 bar pressure surge.

---

## Technical Parameters

### Modeling Mode Declaration

- **Calibrated Real-World Design (`API 682 / ISO 21049`):** Seal ring diameters ($d_i = 72.5\text{ mm}$, $d_o = 79.5\text{ mm}$, radial face width $w = 3.5\text{ mm}$, contact area $A_{\text{face}} = 8.36\text{ cm}^2$), hydraulic balance ratio ($B = 0.72$, balance diameter $d_b = 74.53\text{ mm}$), coil spring preload ($F_{\text{spring}} = 420\text{ N}$), shaft speed ($N = 3{,}000\text{ rpm}$, $v_m = 12.0\text{ m/s}$), seal chamber pressures ($28.0\text{ bar}$ nominal, $42.0\text{ bar}$ surge), hydrodynamic film thickness ($1.80\ \mu\text{m}$ nominal, $0.90\ \mu\text{m}$ surge), and laminar radial leakage ($1.4\text{ mL/h}$, $-99.7\%$ vs. $450\text{ mL/h}$ braided rope packing) reflect standard API 682 single balanced cartridge mechanical seal practice, animated across a deterministic $14.0\text{ s}$ cycle ($60\text{ fps}$, $1{,}200\times$ slower).

### Governing Physical Equations

1. **Balanced Hydraulic Closing Force ($F_{\text{close}}$):**
   $$B = \frac{A_{\text{hyd}}}{A_{\text{face}}} = \frac{d_o^2 - d_b^2}{d_o^2 - d_i^2} = 0.72, \qquad F_{\text{close}}(t) = P_{\text{seal}}(t) \cdot A_{\text{face}} \cdot B + F_{\text{spring}}$$
   with $A_{\text{face}} = \frac{\pi}{4}(d_o^2 - d_i^2) = 8.36\text{ cm}^2$ and $F_{\text{spring}} = 420\text{ N}$, yielding $F_{\text{close}} = 2.11\text{ kN}$ at $P_{\text{seal}} = 28.0\text{ bar}$ and $F_{\text{close}} = 2.95\text{ kN}$ at $P_{\text{seal}} = 42.0\text{ bar}$.

2. **Mean Sliding Velocity ($v_m$) & Hydrodynamic Film Thickness ($h_{\text{film}}$):**
   $$v_m = \omega \cdot r_m = \left(\frac{2\pi N}{60}\right)\left(\frac{d_i + d_o}{4}\right) = 12.0\text{ m/s at } N = 3{,}000\text{ rpm}$$
   maintaining a full-fluid-film separation of $h_{\text{film}} = 1.80\ \mu\text{m}$ at $28.0\text{ bar}$ (`Pos 2`) and $h_{\text{film}} = 0.90\ \mu\text{m}$ under a $42.0\text{ bar}$ pressure surge (`Pos 3`).

3. **Radial Laminar Slot Leakage Rate ($Q_{\text{leak}}$):**
   $$Q_{\text{leak}}(t) = \frac{\pi \, d_m \, h_{\text{film}}(t)^3 \, \big(P_{\text{seal}}(t) - P_{\text{atm}}\big)}{12 \, \mu \, w} \approx 1.4\text{ mL/h at } h_{\text{film}} = 1.80\ \mu\text{m},\; P_{\text{seal}} = 28.0\text{ bar}$$
   representing a $-99.7\%$ leakage reduction relative to conventional braided rope packing ($\approx 450\text{ mL/h}$).

### System Parameter Table

| Parameter | Symbol | Value | Unit | Notes / Standards |
| :--- | :---: | :---: | :---: | :--- |
| Seal Standard & Configuration | — | $\text{API 682 / ISO 21049}$ | — | Single balanced cartridge seal, $\text{API Plan 11}$ flush |
| Seal Face Inner / Outer Diameter | $d_i / d_o$ | $72.5 / 79.5$ | mm | Radial face width $w = 3.5\text{ mm}$; mean $d_m = 76.0\text{ mm}$ |
| Lapped Seal Face Contact Area | $A_{\text{face}}$ | $8.36$ | $\text{cm}^2$ | Reaction-bonded $\text{SiC}$ vs. Carbon Graphite |
| Hydraulic Balance Ratio | $B$ | $0.72$ | — | Stepped sleeve balance diameter $d_b = 74.53\text{ mm}$ |
| Calibrated Spring Preload | $F_{\text{spring}}$ | $420$ | N | Multi-spring stationary retainer assembly |
| Pump Shaft Speed & Sliding Velocity | $N / v_m$ | $3{,}000 / 12.0$ | $\text{rpm} / \text{m/s}$ | Ramps $0 \rightarrow 3{,}000\text{ rpm}$ during `Pos 1` startup |
| Seal Chamber Pressure | $P_{\text{seal}}$ | $28.0 \rightarrow 42.0$ | bar | $28.0\text{ bar}$ nominal (`Pos 2`); $42.0\text{ bar}$ surge (`Pos 3`) |
| Total Closing Force | $F_{\text{close}}$ | $2.11 \rightarrow 2.95$ | kN | $F_{\text{close}} = P_{\text{seal}} \cdot A_{\text{face}} \cdot 0.72 + F_{\text{spring}}$ |
| Hydrodynamic Fluid Film Thickness | $h_{\text{film}}$ | $0.05 \rightarrow 1.80 \rightarrow 0.90$ | $\mu\text{m}$ | Boundary (`Pos 1`), nominal (`Pos 2`), surge (`Pos 3`) |
| Laminar Radial Leakage Rate | $Q_{\text{leak}}$ | $1.4$ ($-99.7\%$) | $\text{mL/h}$ | vs. $450\text{ mL/h}$ braided rope packing baseline |
| Simulation Cycle & Time Scale | $\tau$ | $14.0\text{ s} \cdot 1{,}200\times$ | — | Deterministic offline H.264 MP4 export at $60\text{ fps}$ |

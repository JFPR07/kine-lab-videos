# LAB-012-01 — Social Media Copy & Technical Documentation

- **Episode ID:** `LAB-012-01`
- **Topic:** Ultrasonic Weld Inspection — Phased-Array Flaw Detection (`AWS D1.1` / `ISO 17640`)
- **Format:** `1080×1920` (9:16), `60 fps`, `12 Mbps`, `14.0 s` cycle (`250,000×` slower time scale)
- **Cover / Thumbnail Frame:** `0:06` (`Pos 2`: planar bevel crack at `d = 14.0 mm`, `TOF = 17.3 μs`, `94% FSH > 80% DAC` → `REJECT`)

---

## YouTube Shorts (Vertical 9:16)

### Title
```text
How 60° Ultrasonic Shear Waves Find Hidden Weld Cracks (94% FSH)
```

### Description
```text
Detecting hidden cracks inside a structural steel weld without cutting it open: surface penetrant dye alone, or angled ultrasonic wave reflection? Liquid penetrants only reveal flaws open to the outer surface, leaving embedded lack-of-fusion cracks and internal gas pores completely undetected.

Using a 5 MHz phased-array ultrasonic probe on a 60° shear-wave wedge (c_T = 3,240 m/s) across a 25.0 mm structural steel V-groove weld under AWS D1.1 / ISO 17640:
• Sound weld (x = 43.3 mm stand-off): the 60° shear wave clears the weld volume to the bottom back wall (S = 50.0 mm, TOF = 30.9 μs, 82% FSH back-wall echo, 0% flaw echo → PASS).
• Planar bevel crack (d = 14.0 mm): a 4.2 mm lack-of-fusion crack on the 30° bevel reflects an early high-energy echo at S = 28.0 mm (TOF = 17.3 μs, 94% FSH > 80% DAC limit → REJECT).
• Gas porosity cluster (d = 8.5 mm): trapped spherical pores (Ø1.2–1.8 mm) scatter a lower-amplitude early echo at S = 17.0 mm (TOF = 10.5 μs, 46% FSH → MONITOR).

Calibrated real-world acoustic model (AWS D1.1 / ISO 17640, 25.0 mm steel plate, 5 MHz, 60° shear wave, 3,240 m/s) · 14.0 s simulation cycle · shown 250,000× slower — subscribe to KINE lab | by KINETIA (@kinelab.kinetia) for more engineering & physics simulations.

#Shorts #Engineering #KINElab #KINETIA #NonDestructiveTesting #UltrasonicTesting #WeldingInspection #StructuralEngineering
```

### Tags
```text
ultrasonic testing, phased array ultrasonic testing, PAUT weld inspection, non destructive testing, NDT engineering, AWS D1.1 weld inspection, ISO 17640, shear wave ultrasound, A-scan oscillogram, structural steel welding, lack of fusion crack, KINE lab
```

### Pinned Comment
```text
Why does a 60° refracted shear wave produce such a strong 94% FSH reflection from a lack-of-fusion crack on a standard 60° V-groove weld bevel? Drop your geometric explanation below.
```

---


## Instagram Reels (Vertical 9:16)

### Caption
```text
How do you catch a hidden crack inside a 25 mm structural steel weld without cutting it open? ⚙️📡

Surface penetrant dye only finds cracks open to the outside face—meaning an embedded lack-of-fusion defect along the weld bevel passes a surface check completely unnoticed.

By sliding a 5 MHz phased-array ultrasonic probe on a 60° shear-wave wedge across the plate (c_T = 3,240 m/s, governed by AWS D1.1 / ISO 17640), sound pulses travel diagonally through the weld volume and time-of-flight (TOF) pinpoints every reflector:
• Sound weld (43.3 mm stand-off): the 60° shear wave clears the weld cleanly and hits the bottom back wall at S = 50.0 mm (TOF = 30.9 μs, 82% FSH back-wall echo → PASS).
• Planar bevel crack (d = 14.0 mm): a 4.2 mm lack-of-fusion crack sits perpendicular to the 60° wavefront, reflecting an early 94% FSH spike at TOF = 17.3 μs—breaching the 80% DAC rejection limit (→ REJECT).
• Gas porosity cluster (d = 8.5 mm): trapped spherical pores (Ø1.2–1.8 mm) scatter a smaller 46% FSH echo at TOF = 10.5 μs (→ MONITOR).

Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #NonDestructiveTesting #UltrasonicTesting #WeldingInspection #StructuralEngineering #MechanicalEngineering #EngineeringDesign #SteelStructures #PhysicsInAction #NDT #PAUT #Metallurgy #QualityControl #CivilEngineering #IndustrialEngineering #STEM #EngineeringStudent #WeldQuality #Acoustics #WavePhysics #MaterialsScience #InspectionTechnology
```

### Cover Text
```text
Finding Hidden Weld Cracks With 60° Ultrasound
```

### Alt Text
```text
Technical cross-section animation of a 25 millimeter structural steel V-groove weld inspected by a 5 megahertz phased-array ultrasonic probe, showing 60 degree shear wavefronts reflecting off an internal bevel crack at 14 millimeters depth alongside a synchronized A-scan oscillogram reaching 94 percent full screen height.
```

---

## Technical Parameters & Modeling Specification

### Governing Acoustic Equations
1. **Half-Path Sonic Distance ($S$):**
   $$S = \frac{c_T \cdot \text{TOF}}{2}$$
2. **Reflector Depth ($d$) and Surface Stand-Off Projection ($x$):**
   $$d = S \cdot \cos(\theta) = \left(\frac{c_T \cdot \text{TOF}}{2}\right) \cos(\theta), \qquad x = S \cdot \sin(\theta) = d \cdot \tan(\theta)$$
3. **Shear-Wave Wavelength ($\lambda$):**
   $$\lambda = \frac{c_T}{f} = \frac{3{,}240\text{ m/s}}{5.0 \times 10^6\text{ Hz}} = 0.648\text{ mm}$$

### Physical & Simulation Parameters Table

| Parameter | Symbol | Value | Unit | Notes / Standard Reference |
| :--- | :---: | :---: | :---: | :--- |
| Structural Steel Plate Thickness | $t$ | `25.0` | `mm` | Complete joint penetration (`CJP`) butt joint |
| Single-V Groove Included Angle | $\alpha_{\text{groove}}$ | `60.0` | `deg` | `30.0°` bevel face angle (`2.0 mm` root gap) |
| Transducer Center Frequency | $f$ | `5.0` | `MHz` | Multi-element piezoelectric phased-array probe |
| Shear-Wave Velocity in Steel | $c_T$ | `3,240` | `m/s` | `3.240 mm/μs` transverse acoustic mode |
| Refracted Shear-Wave Angle | $\theta$ | `60.0` | `deg` | Normal (`90°`) incidence to `30°` bevel wall |
| Acceptance / Rejection Threshold | $\text{DAC}_{\text{limit}}$ | `80` | `% FSH` | Distance-Amplitude Correction limit (`AWS D1.1`) |
| **Pos 1 — Sound Weld (Back Wall)** | $x_1,\, d_1,\, S_1,\, \text{TOF}_1$ | `43.3 / 25.0 / 50.0 / 30.9` | `mm / mm / mm / μs` | `82% FSH` back-wall echo, `0% FSH` flaw → `PASS` |
| **Pos 2 — Planar Bevel Crack** | $x_2,\, d_2,\, S_2,\, \text{TOF}_2$ | `24.2 / 14.0 / 28.0 / 17.3` | `mm / mm / mm / μs` | `4.2 mm` lack of fusion, `94% FSH > 80% DAC` → `REJECT` |
| **Pos 3 — Gas Porosity Cluster** | $x_3,\, d_3,\, S_3,\, \text{TOF}_3$ | `14.7 / 8.5 / 17.0 / 10.5` | `mm / mm / mm / μs` | `Ø1.2–1.8 mm` pores, `46% FSH < 80% DAC` → `MONITOR` |
| Simulation Cycle & Time Scale | $T_{\text{cycle}}$ | `14.0` | `s` | `60 fps` (`840` frames), shown `250,000×` slower |

### Modeling Mode Declaration
- **Calibrated Real-World Design (`AWS D1.1` / `ISO 17640`):** All acoustic wave velocities ($c_T = 3{,}240\text{ m/s}$), refracted beam angles ($\theta = 60^\circ$), pulse-echo time-of-flight values ($\text{TOF} = 2S / c_T$), geometric trigonometric projections, and `80% DAC` amplitude evaluation thresholds are anchored 1:1 to standard structural ultrasonic weld inspection physics and generic nomenclature without proprietary manufacturer references.

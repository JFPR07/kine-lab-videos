# LAB-029-04 — Social Media Copy & Metadata

- **Episode ID:** `LAB-029-04`
- **Topic:** Prime-Focus Parabolic Dish & Horn Feed — Spherical-to-Plane Wavefront Collimation (10.0 GHz X-band, Ø600 mm, F/D = 0.40, 100 W, 33.8 dBi)
- **Format:** `1080×1920` (9:16), `60 fps`, `12 Mbps`, `14.0 s` cycle = `2.00 ns` RF (`7×10⁹× slower`)
- **Cover / Thumbnail Frame:** `0:11 – 0:12` (Pos 3: all three rays crossing the z = F = 240.0 mm focal plane simultaneously, L = 480.0 mm, Δφ = 0°)

## YouTube Shorts

### Title
```text
10.0 GHz Parabolic Dish vs Bare Horn: +24.8 dB by Geometry
```

### Description
```text
Beaming microwave signals across 1,000 km: a bare horn feed, or a parabolic dish? At 10.0 GHz (λ = 29.98 mm), a bare WR-90 conical horn spreads 100 W into a wide 77° beam (9.0 dBi). Mounting that same feed at F = 240.0 mm inside a Ø600 mm parabolic dish (F/D = 0.40) turns spherical radiation into a tight 3.5° beam with zero moving parts.

• Equal-path proof: vertex (240.0 mm), mid (263.44 mm), and rim (333.75 mm) rays all travel L = 2F = 480.0 mm to the z = F plane (Δφ = 0°) after π phase inversion at the conducting dish.
• Calibrated efficiency: taper (0.78) × Ruze surface error (0.957 at σ = 0.50 mm RMS) × blockage (0.86) × ohmic (0.935) = 60% → 33.8 dBi (+24.8 dB, 299× power, 17.3× E-field vs. bare horn).
• Far field (r = 100.0 m, Rff = 24.02 m): 1.89 W/m² (37.7 V/m, 100.1 mA/m, 125.8 nT) vs. 6.32 mW/m² for the horn alone; symmetric 1,000 km free-space orbital link (FSPL 172.45 dB): −55.0 dBm (3.2 nW) vs. −104.5 dBm (36 fW).

Calibrated Aperture-Theory Model · 14.0 s cycle = 2.00 ns RF (7×10⁹× slower; illustrative sonification since 10.0 GHz is inaudible) — subscribe to KINE lab | by KINETIA (@kinelab.kinetia) for more engineering & physics simulations.

#Shorts #Engineering #KINElab #Antennas #RF #ParabolicDish #Electromagnetics #Waveguide
```

### Tags
```text
parabolic dish antenna, X-band 10 GHz, horn feed antenna, WR-90 waveguide, microwave engineering, RF engineering, antenna gain, phase collimation, far field radiation, Poynting vector, electromagnetics simulation, KINE lab
```

### Pinned comment
```text
Moving the horn slightly off F = 240.0 mm destroys the L = 480.0 mm equal-path condition — at 10.0 GHz (λ = 29.98 mm), how small an axial feed shift do you think it takes before beam gain starts collapsing?
```

---

## Instagram Reels

### Caption
```text
Beaming microwave signals across 1,000 km: a bare horn feed, or a parabolic dish?

At 10.0 GHz (λ = 29.98 mm), a bare WR-90 horn feed spreads 100 W into a wide 77° beam with 9.0 dBi gain. Place that same horn at the focus F = 240.0 mm of a Ø600 mm parabolic dish (F/D = 0.40) and pure geometry flattens the spherical wavefront into a tight 3.5° beam.

• Equal-path proof: vertex (240.0 mm), mid (263.44 mm), and rim (333.75 mm) rays all travel L = 2F = 480.0 mm to the z = F plane (Δφ = 0°).
• Real efficiency: taper (0.78) × Ruze roughness (0.957, σ = 0.50 mm) × blockage (0.86) × ohmic (0.935) = 60% → 33.8 dBi (+24.8 dB, 299× power).
• Far field at 100.0 m (Rff = 24.02 m): 1.89 W/m² (37.7 V/m, 125.8 nT) vs. 6.32 mW/m² for the bare horn.
• 1,000 km free-space orbital link (FSPL 172.45 dB, symmetric dishes): −55.0 dBm (3.2 nW) vs. −104.5 dBm (36 fW) for bare horns.

Calibrated Aperture-Theory Model · 14.0 s cycle = 2.00 ns RF (7×10⁹× slower; audio is illustrative sonification).

Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #Engineering #Antennas #RFEngineering #MicrowaveEngineering #ParabolicDish #Electromagnetics #PhysicsSimulation #XBand #Waveguide #WR90 #HornAntenna #ApertureTheory #PhaseCollimation #FarField #PoyntingVector #WirelessCommunications #TelecomEngineering #SatelliteCommunications #RadarEngineering #ElectricalEngineering #AppliedPhysics #STEMEducation #TechnicalIllustration
```
### Pinned comment
```text
33.8 dBi with a 3.5° beam, or 9.0 dBi covering 77° — would you aim the dish or keep the bare horn? 📡
```

### Cover text
```text
33.8 dBi From Pure Parabolic Geometry
```

### Alt text
```text
Technical cutaway illustration of a 600 millimeter prime-focus parabolic dish antenna fed by a 10.0 GHz WR-90 conical horn, showing spherical wavefronts flattening into an in-phase plane wave with aligned E-field, B-field, and Poynting vectors and a synchronized ray-position graph reaching 33.8 dBi gain.
```

---

## Technical Parameters

### Modeling Mode Declaration
- **Model:** **Calibrated Aperture-Theory Model** (single source of truth locked to `const CFG` in `LAB-029-04_9x16_en.html`).
- **Scope & Simplifications:** Uses exact paraboloid ray optics, PEC boundary phase inversion, rectangular waveguide $\mathrm{TE}_{10}$ dispersion, closed-form aperture efficiency budgeting (taper, Ruze RMS error, feed/strut blockage, ohmic loss), and far-field Friis free-space link scaling. The lens cutaway renders the central feed blockage corridor ($|r| \le 22.5\text{ mm}$ horn outer radius; choke flange $\pm 30.0\text{ mm}$) as an attenuated shadow rather than a full Physical Optics / Method of Moments diffraction solver, and ignores atmospheric absorption, rain fade, Earth curvature, and multipath.

### Governing Equations

1. **Parabolic Reflector Surface ($F = 240.0\text{ mm}$, $D = 600.0\text{ mm}$, $F/D = 0.40$):**
$$z(r) = \frac{r^2}{4F}, \qquad \psi_0 = \arctan\!\left(\frac{R}{F - z_{\mathrm{rim}}}\right) = 64.0108^\circ$$
Evaluating key radii: $z(0) = 0.0\text{ mm}$, $z(150.0\text{ mm}) = 23.4375\text{ mm}$, and $z_{\mathrm{rim}}(300.0\text{ mm}) = 93.75\text{ mm}$.

2. **Equal-Path Collimation Proof (Spherical → Plane Wavefront):**
$$\rho(\psi) = \frac{2F}{1 + \cos\psi}, \qquad \rho + (F - z) = 2F = 480.0\text{ mm}$$
- Vertex ray ($r = 0$): $\rho_v = 240.0\text{ mm}$, $F - z_v = 240.0\text{ mm} \;\Rightarrow\; L_v = 480.0\text{ mm}$.
- Mid ray ($r = 150.0\text{ mm}$): $\rho_m = 263.4375\text{ mm}$, $F - z_m = 216.5625\text{ mm} \;\Rightarrow\; L_m = 480.0\text{ mm}$.
- Rim ray ($r = 300.0\text{ mm}$): $\rho_r = 333.75\text{ mm}$, $F - z_r = 146.25\text{ mm} \;\Rightarrow\; L_r = 480.0\text{ mm}$.
*(Wavefront sag note: the physical dish depth is $z_{\mathrm{rim}} = 93.75\text{ mm}$, whereas the instantaneous axial wavefront sag between the unreflected rim ray at $z = 134.8\text{ mm}$ and the vertex at $z = 0.0\text{ mm}$ peaks at $134.8\text{ mm}$ at $t = 5.60\text{ s}$ and collapses to $0.0\text{ mm}$ at rim reflection $t = 7.79\text{ s}$; all three rays cross $z = F = 240.0\text{ mm}$ simultaneously at $t = 11.21\text{ s}$ with $\Delta\phi = 0^\circ$.)*

3. **PEC Boundary Phase Inversion ($\pi$ rad):**
$$\mathbf{E}_{\mathrm{tan}}\big|_{\mathrm{PEC}} = \mathbf{0} \;\Longrightarrow\; \mathbf{E}_r = -\mathbf{E}_i \quad (\Delta\phi_{\mathrm{refl}} = \pi\text{ rad} = 180^\circ)$$
Combined with propagation reversal ($-\hat{\mathbf{z}} \to +\hat{\mathbf{z}}$), the reflected wave preserves right-handed Poynting orientation ($\mathbf{E} \times \mathbf{B} \parallel +\hat{\mathbf{z}}$).

4. **WR-90 Rectangular Waveguide Feed ($\mathrm{TE}_{10}$ Mode, $a = 22.86\text{ mm}$, $b = 10.16\text{ mm}$):**
$$f_c = \frac{c}{2a} = 6.557\text{ GHz}, \qquad \lambda_g = \frac{\lambda}{\sqrt{1 - (f_c/f)^2}} = 39.71\text{ mm}, \qquad Z_{\mathrm{TE10}} = \frac{\eta_0}{\sqrt{1 - (f_c/f)^2}} = 499\;\Omega$$
with $\lambda = c/f = 29.9792458\text{ mm}$ and $\eta_0 = 376.7303\;\Omega$.

5. **Ideal Directivity, Ruze Surface-Error Factor, Efficiency Breakdown & Realized Gain:**
$$D_0 = \left(\frac{\pi D}{\lambda}\right)^2 = 3{,}953 \;\;(35.97\text{ dBi})$$
$$e_{\mathrm{Ruze}} = \exp\!\left[-\left(\frac{4\pi\sigma}{\lambda}\right)^2\right] = \exp\!\left[-\left(\frac{4\pi(0.50\text{ mm})}{29.9792458\text{ mm}}\right)^2\right] = 0.957 \quad (\sigma = 0.50\text{ mm RMS})$$
$$e_a = e_{\mathrm{taper}} \cdot e_{\mathrm{Ruze}} \cdot e_{\mathrm{block}} \cdot e_{\mathrm{ohmic}} = 0.78 \times 0.957 \times 0.86 \times 0.935 = 0.600 \;\;(60\%)$$
$$G = e_a \left(\frac{\pi D}{\lambda}\right)^2 = 2{,}372 \;\;(33.75\text{ dBi},\text{ displayed as }33.8\text{ dBi})$$

6. **Half-Power Beamwidth (HPBW) & Fraunhofer Far-Field Distance:**
$$\mathrm{HPBW}_0 \approx 1.028\,\frac{\lambda}{D}\;\mathrm{rad} \approx 2.95^\circ\;\text{(ideal uniform aperture)}, \qquad \mathrm{HPBW} \approx 70^\circ\,\frac{\lambda}{D} = 3.5^\circ\;\text{(tapered dish, }e_a = 60\%\text{)}$$
$$R_{\mathrm{ff}} = \frac{2D^2}{\lambda} = \frac{2(0.600\text{ m})^2}{0.0299792458\text{ m}} = 24.02\text{ m}$$

7. **Far-Field Radiation Quantities ($r = 100.0\text{ m} > R_{\mathrm{ff}}$, $P_{\mathrm{rad}} = 100.0\text{ W}$):**
$$S = \frac{P_{\mathrm{rad}}\,G}{4\pi r^2} = 1.89\text{ W/m}^2, \qquad |E|_{\mathrm{pk}} = \sqrt{2\eta_0 S} = 37.7\text{ V/m}$$
$$|H|_{\mathrm{pk}} = \frac{|E|_{\mathrm{pk}}}{\eta_0} = 100.1\text{ mA/m}, \qquad |B|_{\mathrm{pk}} = \frac{|E|_{\mathrm{pk}}}{c} = 125.8\text{ nT}$$

8. **Free-Space Path Loss & 1,000 km Space/Orbital Line-of-Sight Link Budget:**
$$\mathrm{FSPL} = 20\log_{10}\!\left(\frac{4\pi d}{\lambda}\right) = 172.45\text{ dB} \qquad (d = 1{,}000\text{ km, free-space orbital/space LOS only})$$
This $1{,}000\text{ km}$ link represents an unobstructed **space/orbital free-space line-of-sight** path (e.g., ground-to-LEO or spaceborne X-band propagation) excluding Earth curvature, terrain blockage, atmospheric gas/rain attenuation, and multipath. For a **symmetric link** ($P_t = 100.0\text{ W} = +50.0\text{ dBm}$, identical TX and RX antennas):
$$P_{r,\mathrm{dish}} = +50.0 + 33.75 + 33.75 - 172.45 = -55.0\text{ dBm} \;\;(3.2\text{ nW})$$
$$P_{r,\mathrm{horn}} = +50.0 + 9.0 + 9.0 - 172.45 = -104.5\text{ dBm} \;\;(36\text{ fW})$$
*(Single-ended advantage vs. bare horn at fixed RX: $+24.8\text{ dB}$, $299\times$ power density, $17.3\times$ $|E|_{\mathrm{pk}}$; double-ended symmetric link advantage: $+49.5\text{ dB}$.)*

### Complete Physical Parameter Table (`const CFG`)

| Group | Parameter | Value |
| :--- | :--- | :--- |
| **RF / Wave** | Operating frequency $f$ / period $T$ | `10.0 GHz` (X-band) / `0.100 ns` |
| **RF / Wave** | Free-space wavelength $\lambda$ / $c$ / $\eta_0$ | `29.9792458 mm` / `2.99792458×10⁸ m/s` / `376.7303 Ω` |
| **Power** | Radiated power $P_{\mathrm{rad}}$ | `100.0 W` (`+50.0 dBm`) |
| **WR-90 Feed** | Dimensions $a \times b$ / $f_c$ / $\lambda_g$ / $Z_{\mathrm{TE10}}$ | `22.86 × 10.16 mm` / `6.557 GHz` / `39.71 mm` / `499 Ω` |
| **Horn & Choke** | Inner $r$ / outer $r$ / choke $r$ / throat $z$ / WR-90 end $z$ | `18.0 mm` / `22.5 mm` / `30.0 mm` / `284.0 mm` / `326.0 mm` |
| **Reflector** | Diameter $D$ / radius $R$ / $F/D$ / focal length $F$ | `600.0 mm` / `300.0 mm` / `0.40` / `240.0 mm` |
| **Reflector** | $z_{\mathrm{mid}}$ ($r=150$) / $z_{\mathrm{rim}}$ ($r=300$) / $\psi_0$ | `23.4375 mm` / `93.75 mm` / `64.0108°` |
| **Path & Time** | $\rho_v$ / $\rho_m$ / $\rho_r$ / optical path $L = 2F$ | `240.0` / `263.4375` / `333.75` / `480.0 mm` |
| **Animation** | Cycle / RF span / slow-motion factor | `14.0 s` / `2.00 ns` (`1 ns = 7.00 s`) / `7×10⁹× slower` |
| **Key Events** | `[1]` vertex hit / mid hit / `[2]` rim hit / `[3]` $z=F$ merge | `5.60 s` / `6.15 s` / `7.79 s` / `11.21 s` |
| **Aperture Budget** | $e_{\mathrm{taper}}$ / $e_{\mathrm{Ruze}}$ ($\sigma=0.50\text{ mm}$) / $e_{\mathrm{block}}$ / $e_{\mathrm{ohmic}}$ / $e_a$ | `0.78` / `0.957` / `0.86` / `0.935` / `0.600` (`60%`) |

### Comparative Table — Dish vs. Bare Horn & `LAB-029` Series Ladder

| Configuration / Episode | $f$ | Geometry / Key Feature | Gain (Linear / dBi) | HPBW | $S$ at `100.0 m` (`100 W`) | $|E|_{\mathrm{pk}}$ / $|B|_{\mathrm{pk}}$ |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Bare WR-90 Horn (ref.)** | `10.0 GHz` | Conical horn (`r_in = 18.0 mm`, `r_out = 22.5 mm`) | `7.94` / `9.0 dBi` | `77°` | `6.32 mW/m²` | `2.18 V/m` / `7.28 nT` |
| **Ideal Uniform Aperture** | `10.0 GHz` | `Ø600 mm` dish ($e_a = 100\%$, lossless) | `3,953` / `35.97 dBi` | `2.95°` | — | — |
| **LAB-029-04 (This Dish)** | `10.0 GHz` | `Ø600 mm`, $F/D=0.40$, $e_a=60\%$ (`+24.8 dB` vs. horn) | `2,372` / `33.75 dBi` (`33.8`) | `3.5°` | `1.89 W/m²` (`299×`) | `37.7 V/m` (`17.3×`) / `125.8 nT` |
| **LAB-029-03** *(series ref.)* | `1.00 GHz` | 6-turn axial helix, RHCP (`D=95.4`, `S=74.7`, `L=448.5 mm`) | `13.5 dBi` (Kraus) | — | `17.9 mW/m²` | `2.59 V/m` / `8.65 nT` |
| **LAB-029-02** | *[TBD]* | *[Not present in attached sources — pending CFG]* | *[TBD]* | *[TBD]* | *[TBD]* | *[TBD]* |
| **LAB-029-01** | *[TBD]* | *[Not present in attached sources — pending CFG]* | *[TBD]* | *[TBD]* | *[TBD]* | *[TBD]* |

### Sonification Note
A `10.0 GHz` X-band carrier is far above human hearing, and even after applying the `7×10⁹×` slow-motion factor it translates to `1.43 Hz` (infrasonic). The Web Audio track embedded in the simulation is therefore a **declared illustrative sonification**: a continuous pure-fifth harmonic bed (`A3 = 220.0 Hz` sine + `E4 = 330.0 Hz` triangle) routed through a lowpass filter that opens from `480–720 Hz` to `920–1,160 Hz` upon collimation, paired with filtered-noise soft pulses at `[1]` (`5.60 s`: `329.63 → 220.0 Hz`) and `[2]` (`7.79 s`: `440.0 → 329.63 Hz`), plus an `A4–E5–A5` (`440.0 / 659.25 / 880.0 Hz`) phase-lock chord at `[3]` (`11.21 s`).

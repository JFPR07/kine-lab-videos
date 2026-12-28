# LAB-029-03 — Helical RHCP Antenna

- Episode ID: LAB-029-03
- Topic: 6-Turn Axial-Mode Helical Antenna (1.00 GHz, RHCP, C = λ, 13.5 dBi Kraus)
- Format: 1080×1920 (9:16), 60 fps, 14.0 s cycle (840 frames · 2.00 ns shown 7.00×10⁹× slower)
- Cover / Thumbnail Frame: 0:06.8 – 0:07.2 (Pos 2 · +x peak, t = 7.00 s, 1.00 ns, ωt = 360°: Ex = +2.59 V/m, Ey = 0.00 V/m, Bx = 0.00 nT, By = +8.65 nT, |E| = 2.59 V/m, S = 17.9 mW/m²)

---

## YouTube Shorts (9:16, ≤ 60 s)

### Title
```text
How a 6-Turn RHCP Helical Antenna Avoids 90° Signal Nulls (1.00 GHz)
```

### Description
```text
Maintaining a satellite link while tumbling: a linear dipole, or a 6-turn helical RHCP antenna? Across a 14.0 s cycle (1080×1920, 60 fps, 840 frames, 2.00 ns shown 7.00×10⁹× slower), this 1.00 GHz (100.0 W) axial-mode helical antenna simulation pairs an upper benchtop CAD layout (1.00 GHz RF generator, 50 Ω coax, 83.7 Ω λ/4 impedance transformer, rear mast, Ø240 mm aluminum ground plane, Ø16 mm dielectric core, and 6 PTFE standoffs) with a circular front-view receiver lens tracking rotating blue E, perpendicular red B, and outgoing green Poynting S vectors above a synchronized Ex / Ey quadrature chart.

• Helix Geometry & Hansen–Woodyard Traveling Wave: Wound with Ø4.0 mm copper conductor (OD 99.4 mm, total wire length 1.854 m), the 6-turn right-hand spiral uses one-wavelength circumference C = λ = 299.8 mm (mean diameter D = 95.4 mm), 14.0° pitch angle, 74.7 mm turn spacing S, and 448.5 mm axial length L (309.0 mm per turn) over a Ø240.0 mm × 3.0 mm circular aluminum ground plane. Driven at the eccentric rim (r = 47.7 mm), a continuous current pulse travels down the helix at 0.773c — adding −30° extra phase lag per turn (ψ = −390° total) to satisfy the Hansen–Woodyard end-fire condition and launch right-hand circular polarization (RHCP) along +z.
• Feed Impedance & 83.7 Ω λ/4 Matching: Axial-mode input resistance sits at Rin = 140 Ω (0.845 A rms / 1.20 A pk; 118 V rms / 167 V pk at 100.0 W). Connecting 50 Ω coax directly causes |Γ| = 0.474, an unmatched VSWR of 2.80:1, and 22.4% reflected power. Inserting an 83.7 Ω quarter-wave transformer (51.7 mm in PTFE at velocity factor 0.69; 74.9 mm in air) brings the feed into a smooth 50 Ω match.
• Pos 1 — Vertical Peak +y (t = 1.75 s, 0.25 ns, ωt = 90°): Viewed from the receiver (+z out), Ex passes through 0.00 V/m while Ey (−90° time lag) peaks at +2.59 V/m; B stays in phase temporally and +90° CCW spatially at Bx = −8.65 nT, By = 0.00 nT, keeping E × B aimed strictly along +z.
• Pos 2 — Horizontal Peak +x (t = 7.00 s, 1.00 ns, ωt = 360°): Electric field swings CCW back to Ex = +2.59 V/m (Ey = 0.00 V/m) while B rotates to By = +8.65 nT (Bx = 0.00 nT), tracing the constant ideal circular-polarization radius |E| = 2.59 V/m.
• Pos 3 — Inverted Peak −x (t = 10.50 s, 1.50 ns, ωt = 540°): Half a cycle later, Ex reverses to −2.59 V/m (Ey = 0.00 V/m) and By flips to −8.65 nT (Bx = 0.00 nT), with zero collapse in radiated power density.
• Constant Power, Gain & Polarization Loss Factor: Because |E|² = Ex² + Ey² = E₀² stays constant (no 1/2 factor in S = E₀²/η₀), far-field power density at r = 100.0 m stays flat at S = 17.9 mW/m² (17.86 exact), with |E| = 2.59 V/m, |B| = 8.65 nT, and |H| = 6.89 mA/m. Theoretical Kraus directivity reaches D₀ = 22.44 (13.5 dBi, 42.5° HPBW, AR = 1.083 / 0.70 dB) — +11.4 dB (13.7×) over a 2.15 dBi λ/2 dipole and +5.4 dB (3.46×) over an 8.12 dBi 3-element Yagi-Uda. Unlike cross-polarized linear dipoles that hit a −∞ dB null at 90°, RHCP→RHCP delivers 0.0 dB and RHCP→Linear holds steady at −3.0 dB at any roll angle (whereas RHCP→LHCP rejects completely).

Calibrated Kraus Axial-Mode Model (the central circular trace plots the ideal AR = 1.00 limit vs. AR = 0.70 dB Kraus; real-world 6-turn builds typically measure ~10.5–11.5 dBi with AR ~1.0–1.5 dB due to finite ground-plane diffraction and losses) · 14.0 s cycle · 7.00×10⁹× slower. Audio note: 1.00 GHz is inaudible — sound is a declared 220 Hz quadrature stereo sonification (cos/sin oscillators panned L/R at constant stereo energy tracking Ex and Ey) — subscribe to KINE lab | by KINETIA (@kinelab.kinetia) for more engineering & physics simulations.

#Shorts #Engineering #KINElab #Antennas #RF
```

### Tags
```text
helical antenna, axial mode helix, circular polarization, RHCP, antenna engineering, satellite communications, RF engineering, electromagnetism, Poynting vector, Hansen-Woodyard condition, impedance matching
```

### Pinned Comment
```text
At 1.00 GHz, feeding a 140 Ω helix straight from 50 Ω coax reflects 22.4% of your power (VSWR 2.80:1). Between an 83.7 Ω λ/4 transformer and a tapered feed strip, which matching method do you prefer for a real build — and why?
```

---

## Instagram Reels (9:16)

### Caption
```text
Why do tumbling satellites keep talking through a corkscrew antenna instead of a straight dipole?

Two cross-polarized linear dipoles drop to −∞ dB at 90°. This 1.00 GHz, 100 W, 6-turn right-hand axial-mode helical antenna (C = λ = 299.8 mm, D = 95.4 mm, α = 14.0°, S = 74.7 mm, L = 448.5 mm, Ø240 mm aluminum ground plane) sends a traveling current wave down the spiral at 0.773c (−30° extra lag per turn, −390° total) to launch right-hand circular polarization (RHCP).

• Matched Feed: 50 Ω coax enters an 83.7 Ω λ/4 transformer (51.7 mm in PTFE / 74.9 mm in air) to feed 140 Ω, fixing an unmatched 2.80:1 VSWR (22.4% reflected).
• Rotating Fields (Rx view, +z out): |E| = 2.59 V/m and |B| = 8.65 nT stay perpendicular (+90° CCW, in phase) with Ey (−90° lag vs. Ex) — constant S = 17.9 mW/m² at 100 m.
• Polarization Loss Factor: RHCP→RHCP is 0.0 dB and RHCP→Linear is −3.0 dB at any roll angle, avoiding the −∞ dB linear cross-pol null.
• Kraus vs. Real World: Ideal Kraus predicts 13.5 dBi (42.5° HPBW, AR = 0.70 dB; plotted at AR = 1.00 ideal limit); real 6-turn builds measure ~10.5–11.5 dBi and AR ~1.0–1.5 dB.

14.0 s cycle (2.00 ns shown 7×10⁹× slower) · Audio is a 220 Hz quadrature stereo sonification (1.00 GHz is inaudible).

Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #Antennas #HelicalAntenna #RFEngineering #CircularPolarization #RHCP #Electromagnetism #SatelliteComms #MicrowaveEngineering #MaxwellEquations #Physics #Engineering #STEM #WavePropagation #PoyntingVector #ImpedanceMatching #AntennaDesign #SpaceTech #ElectricalEngineering #ScienceVisualization #EngineeringSimulation #Telecommunications #UHF #PhysicsAnimation
```
### Pinned Comment
```text
What's the better way to match a 140 Ω helix to 50 Ω coax in a real build: an 83.7 Ω λ/4 transformer or a tapered feed strip?
```

### Cover Text
```text
Why Helical Antennas Avoid 90° Signal Nulls
```

### Alt Text
```text
Clean technical CAD engineering diagram on a white canvas showing an upper benchtop layout of a 1.00 GHz 100 W RF generator, 50 Ω coax, 83.7 Ω λ/4 transformer, Ø240 mm aluminum ground plane, and 6-turn copper helical antenna on a Ø16 mm dielectric core with 6 PTFE standoffs next to right-side telemetry, a central circular lens looking straight into the 3D 6-turn helix where rotating blue E and perpendicular red B vectors sweep an ideal circular-polarization circle around a green outgoing Poynting core beside a dashed linear dipole reference, live field and gain equations below, and a synchronized bottom dual-curve chart plotting Ex and Ey in 90° quadrature against a flat 2.59 V/m magnitude envelope over 14.0 s.
```
---

## Technical Parameters (GitHub)

### Modeling Mode Declaration
**Calibrated Kraus Axial-Mode Model** (free-space analytical axial-mode helix relations combined with the Hansen–Woodyard increased-directivity traveling-wave phase condition and physical CAD proportions).

* **Ideal CP Limit vs. Kraus Finite-Turn AR:** The circular trace rendered in the Band 3 lens represents the **ideal circular-polarization limit** ($\text{AR} = 1.00$, constant $|\vec{E}| = 2.59\text{ V/m}$ and $|\vec{B}| = 8.65\text{ nT}$), whereas Kraus's finite-turn formula for $N = 6$ gives $\text{AR}_{\text{Kraus}} = \frac{2N+1}{2N} = 1.083$ ($0.70\text{ dB}$).
* **Ideal Kraus vs. Real-World Hardware:** Kraus predicts a theoretical upper-bound directivity of $D_0 = 22.44$ ($13.5\text{ dBi}$) and $\text{AR}_{\text{Kraus}} = 0.70\text{ dB}$. Real-world measured 6-turn helical antennas typically deliver **~10.5–11.5 dBi** gain with **$\text{AR} \approx 1.0\text{–}1.5\text{ dB}$** due to finite ground-plane diffraction ($D_{\text{gp}} = 240.0\text{ mm} \approx 0.80\lambda$), conductor/dielectric losses, standoff loading, and open-end current reflections.
* **Audio Sonification Note:** A $1.00\text{ GHz}$ RF carrier is completely inaudible. The procedural Web Audio engine synthesizes a **declared lab sonification** using two $220.0\text{ Hz}$ quadrature oscillators (`PeriodicWave` $\cos$ and $\sin$) panned stereo left/right (`pan = −0.82 / +0.82`), summed with a subtle $220.0\text{ Hz}$ sine bed (`gain = 0.012`), routed through a $540.0\text{ Hz}$ low-pass filter (`Q = 0.7`). Envelope gains track $g_X = 0.042|\cos\omega t|$ and $g_Y = 0.042|\sin\omega t|$, preserving constant stereo energy ($g_X^2 + g_Y^2 = 0.042^2 = \text{const.}$), with `0.16 s` fade-in/fade-out ramps at loop boundaries. Live-only tactile detents (`520 Hz / 185 Hz`, `gain = 0.032`) mark keys `[1]`, `[2]`, and `[3]` (omitted inside `OfflineAudioContext`).
* **Intellectual Property & Nomenclature:** 100% generic engineering terms; zero commercial brands, equipment vendors, trademarked polymers (`PTFE` denotes generic polytetrafluoroethylene), or satellite operators.

### Governing Equations

**1. Kraus Helix Geometry (Right-Hand Axial Mode)**
$$C = \pi D = \lambda, \qquad S = C \tan\alpha, \qquad L_0 = \sqrt{C^2 + S^2} = \frac{C}{\cos\alpha}$$
$$L = N S, \qquad L_w = N L_0, \qquad OD = D + d_w, \qquad r_{\text{feed}} = \frac{D}{2}$$

**3D Right-Hand Helix Centerline (rendered in Band 2 & Band 3, $+\hat{z}$ radiation axis)**
$$\vec{r}(\phi) = \left(\frac{D}{2}\cos\phi,\; \frac{D}{2}\sin\phi,\; \frac{S}{2\pi}\phi\right), \qquad \phi \in \left[-\frac{\pi}{2},\; 2\pi N - \frac{\pi}{2}\right]$$

**2. Hansen–Woodyard Traveling-Wave Phase Condition**
$$\psi = 2\pi\left(\frac{S}{\lambda} - \frac{L_0}{p\,\lambda}\right) = -\left(2\pi + \frac{\pi}{N}\right) = -390^\circ \quad \left(-30^\circ/\text{turn extra lag for } N = 6\right)$$
$$p = \frac{v_p}{c} = \frac{L_0 / \lambda}{\frac{S}{\lambda} + 1 + \frac{1}{2N}} = 0.773, \qquad \lambda_g = p\,\lambda$$

**3. Feed Impedance & Quarter-Wave Transformer Matching**
$$R_{\text{in}} \approx 140\,\frac{C}{\lambda} = 140\ \Omega, \qquad |\Gamma| = \frac{|R_{\text{in}} - Z_0|}{R_{\text{in}} + Z_0} = 0.474, \qquad \text{VSWR} = \frac{1 + |\Gamma|}{1 - |\Gamma|} = 2.80:1$$
$$P_{\text{refl}}/P_{\text{inc}} = |\Gamma|^2 = 22.4\%, \qquad Z_t = \sqrt{Z_0 R_{\text{in}}} = 83.7\ \Omega$$
$$l_{\lambda/4,\text{air}} = \frac{\lambda}{4} = 74.9\text{ mm}, \qquad l_{\lambda/4,\text{PTFE}} = v_f\,\frac{\lambda}{4} = 51.7\text{ mm} \;\;(v_f = 0.69)$$
$$I_{\text{rms}} = \sqrt{\frac{P_{\text{rad}}}{R_{\text{in}}}}, \quad I_{\text{pk}} = \sqrt{2}\,I_{\text{rms}}, \qquad V_{\text{rms}} = \sqrt{P_{\text{rad}} R_{\text{in}}}, \quad V_{\text{pk}} = \sqrt{2}\,V_{\text{rms}}$$

**4. IEEE RHCP Field Convention (Viewed from Receiver, $+\hat{z}$ Out of Page)**
$$\vec{E}(t) = E_0\left[\cos(\omega t)\,\hat{x} + \sin(\omega t)\,\hat{y}\right] = E_0\left[\cos(\omega t)\,\hat{x} + \cos\!\left(\omega t - 90^\circ\right)\hat{y}\right]$$
In phasor form ($e^{+j\omega t}$), $\tilde{\mathbf{E}}(z) = E_0(\hat{x} - j\hat{y})e^{-jkz}$: component $E_y$ **lags $E_x$ by $-90^\circ$ in time**, producing counterclockwise (CCW) vector rotation ($+\hat{x} \to +\hat{y} \to -\hat{x} \to -\hat{y}$) as seen by the receiver.
$$\vec{B}(t) = \frac{1}{c}\left(\hat{z} \times \vec{E}(t)\right) = B_0\left[-\sin(\omega t)\,\hat{x} + \cos(\omega t)\,\hat{y}\right]$$
$\vec{B}(t)$ oscillates **in phase in time** with $\vec{E}(t)$ and sits **spatially $+90^\circ$ CCW** relative to $\vec{E}(t)$, preserving $\vec{E} \times \vec{B} = E_0 B_0\,\hat{z}$ at every instant and yielding the Band 5 component relations $E_x = +c\,B_y$ and $E_y = -c\,B_x$.

**5. Poynting Power Density (Ideal CP — No $\frac{1}{2}$ Factor)**
Because $|\vec{E}(t)|^2 = E_x^2 + E_y^2 = E_0^2\left(\cos^2\omega t + \sin^2\omega t\right) = E_0^2$ is constant in time (unlike linear polarization, where $\langle|\vec{E}|^2\rangle = \frac{1}{2}E_{\text{pk}}^2 \implies S_{\text{avg}} = \frac{E_{\text{pk}}^2}{2\eta_0}$), the average Poynting magnitude carries **no factor of $\frac{1}{2}$**:
$$S_{\text{avg}} = \frac{P_{\text{rad}}\,D_0}{4\pi r^2} = \frac{E_0^2}{\eta_0}, \qquad E_0 = \sqrt{\eta_0\,S_{\text{avg}}}, \qquad B_0 = \frac{E_0}{c}, \qquad H_0 = \frac{E_0}{\eta_0}$$

**6. Directivity, Beamwidth, Axial Ratio & Polarization Loss Factor (PLF)**
$$D_0 \approx 15 N \frac{C^2 S}{\lambda^3}, \qquad D_{0,\text{dBi}} = 10\log_{10}(D_0)$$
$$\text{HPBW} \approx \frac{52^\circ}{(C/\lambda)\sqrt{N S / \lambda}}, \qquad \text{AR}_{\text{Kraus}} = \frac{2N + 1}{2N}, \qquad \text{AR}_{\text{dB}} = 20\log_{10}(\text{AR}_{\text{Kraus}})$$
$$\text{PLF} = \left|\hat{\rho}_t \cdot \hat{\rho}_r^*\right|^2, \qquad \text{PLF}_{\text{dB}} = 10\log_{10}(\text{PLF})$$
* RHCP $\to$ RHCP: $\text{PLF} = 1.00$ ($0.0\text{ dB}$)
* RHCP $\to$ Linear (any roll angle $\chi$): $\text{PLF} = 0.50$ ($-3.0\text{ dB}$)
* Linear $\to$ Linear (roll angle $\Delta\chi$): $\text{PLF} = \cos^2(\Delta\chi)$ ($-\infty\text{ dB}$ null at $90^\circ$)
* RHCP $\to$ LHCP (orthogonal sense): $\text{PLF} = 0.00$ ($-\infty\text{ dB}$)

### Physical Parameters (Exact Match to `const CFG`)

| Group | Parameter | Symbol | Value | Notes |
| :--- | :--- | :---: | :---: | :--- |
| Carrier & Constants | Frequency | $f$ | `1.00 GHz` | Period $T = 1.000\text{ ns}$ |
| | Speed of light / Impedance | $c$ / $\eta_0$ | `2.99792458×10⁸ m/s` / `376.7303 Ω` | Free space |
| | Wavelength | $\lambda$ | `0.299792458 m` (`299.8 mm`) | $C = \lambda$ axial-mode target |
| Helix Geometry | Turns / Handedness | $N$ | `6` turns (RHCP) | Right-hand spiral |
| | Circumference | $C$ | `299.8 mm` | $1.00\,\lambda$ |
| | Mean diameter | $D$ | `95.4 mm` | $C / \pi$ |
| | Copper conductor / OD | $d_w$ / $OD$ | `4.0 mm` / `99.4 mm` | Outer coil diameter |
| | Pitch angle | $\alpha$ | `14.0°` | Optimal axial mode |
| | Turn spacing | $S$ | `74.7 mm` | $C\tan(14.0^\circ)$ |
| | Wire length per turn | $L_0$ | `309.0 mm` | $\sqrt{C^2 + S^2}$ |
| | Axial length | $L$ | `448.5 mm` | $6 \times S$ |
| | Total conductor length | $L_w$ | `1.854 m` | $6 \times L_0$ |
| Ground & Support | Aluminum ground plane | $D_{\text{gp}}$ / $t_{\text{gp}}$ | `240.0 mm` / `3.0 mm` | Circular ($\approx 0.80\,\lambda$) |
| | Dielectric core / Standoffs | $D_{\text{core}}$ / Qty | `16.0 mm` / `6` PTFE | Non-conductive central tube |
| Feed & Matching | Input resistance / Line | $R_{\text{in}}$ / $Z_0$ | `140 Ω` / `50 Ω` | Unmatched VSWR `2.80:1` |
| | Reflection / Power loss | $|\Gamma|$ / $|\Gamma|^2$ | `0.474` / `22.4%` | Without $\lambda/4$ section |
| | $\lambda/4$ transformer | $Z_t$ | `83.7 Ω` | $\sqrt{50 \times 140}$ |
| | $\lambda/4$ lengths (air / PTFE) | $l_{\lambda/4}$ | `74.9 mm` / `51.7 mm` | PTFE $v_f = 0.69$ |
| | Eccentric feed radius | $r_{\text{feed}}$ | `47.7 mm` | $D / 2$ ($\phi_0 = -\pi/2$) |
| | Radiated power | $P_{\text{rad}}$ | `100.0 W` | Lossless reference |
| | Feed current | $I_{\text{rms}}$ / $I_{\text{pk}}$ | `0.845 A` / `1.20 A` | At $R_{\text{in}} = 140\ \Omega$ |
| | Feed voltage | $V_{\text{rms}}$ / $V_{\text{pk}}$ | `118 V` / `167 V` | At $R_{\text{in}} = 140\ \Omega$ |
| Traveling Wave | Normalized phase velocity | $p = v_p / c$ | `0.773` | Hansen–Woodyard |
| | Extra lag / Total phase | $\Delta\psi$ / $\psi$ | `−30°/turn` / `−390°` | $-(360^\circ + 180^\circ/N)$ |
| Radiation | Directivity (Kraus) | $D_0$ | `22.44` (`13.5 dBi`) | Real measured: `~10.5–11.5 dBi` |
| | Gain vs. λ/2 dipole (2.15 dBi) | $\Delta G$ | `+11.4 dB` (`13.7×`) | Reference: LAB-029-01 |
| | Gain vs. 3-el Yagi (8.12 dBi) | $\Delta G$ | `+5.4 dB` (`3.46×`) | Reference: LAB-029-02 |
| | Half-power beamwidth | $\text{HPBW}$ | `42.5°` | Kraus axial estimate |
| | Axial ratio (Kraus) | $\text{AR}_{\text{Kraus}}$ | `1.083` (`0.70 dB`) | Real: `~1.0–1.5 dB`; plot: `1.00` |
| Far Field ($r = 100.0\text{ m}$) | Power density (no $\tfrac{1}{2}$) | $S_{\text{avg}}$ | `17.86 mW/m²` (`17.9` disp.) | $0.017857\text{ W/m}^2$ |
| | Electric field amplitude | $\|E\|$ | `2.59 V/m` (`2.594` unrounded) | Constant ideal CP radius |
| | Magnetic flux amplitude | $\|B\|$ | `8.65 nT` | $E_0 / c$ |
| | Magnetic field amplitude | $\|H\|$ | `6.89 mA/m` | `CFG` value (`6.885 mA/m` exact) |
| Polarization Loss | RHCP $\to$ RHCP / RHCP $\to$ Lin | PLF | `0.0 dB` / `−3.0 dB` | Lin $\to$ Lin: $-\infty\text{ dB}$ at $90^\circ$ |
| Time & Plot Scale | Video cycle / RF cycles | $T_{\text{vid}}$ / Cycles | `14.0 s` / `2` (`2.00 ns`) | `60 fps`, `840 frames` |
| | Time slowdown / Sweep rate | Scale / $\omega_{\text{vid}}$ | `7.00×10⁹× slower` / `51.43°/s` | Subtitle displays `7×10⁹×` |
| | Band 5 dual Y axes | $E$ / $B$ | `±3.0 V/m` / `±10.0 nT` | $3.0/c = 10.007\text{ nT}$ (err $< 0.07\%$) |

### Deterministic Keyframe States (`holdTimes`)

| Key | $t_{\text{vid}}$ (s) | $t_{\text{RF}}$ (ns) | $\omega t$ | State Label | $E_x$ (V/m) | $E_y$ (V/m) | $B_x$ (nT) | $B_y$ (nT) | $\|\vec{E}\|$ (V/m) |
| :---: | :---: | :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| `[1]` | `1.75` | `0.25` | `90°` | `POS 1 · +y` | `0.00` | `+2.59` | `−8.65` | `0.00` | `2.59` |
| `[2]` | `7.00` | `1.00` | `360°` | `POS 2 · +x` | `+2.59` | `0.00` | `0.00` | `+8.65` | `2.59` |
| `[3]` | `10.50` | `1.50` | `540°` (`180°`) | `POS 3 · −x` | `−2.59` | `0.00` | `0.00` | `−8.65` | `2.59` |

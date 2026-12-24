# LAB-029-01 — Social Media Copy & Technical Documentation

- **Episode ID:** `LAB-029-01`
- **Topic:** Half-Wave Dipole Antenna (100 MHz λ/2, Exact Balanis Fields & Standing Waves)
- **Format:** `1080×1920` (9:16), `60 fps`, `14.0 s` cycle (`20.0 ns` shown `7.00×10⁸×` slower; `840` frames, `51.43°/s`)
- **Cover / Thumbnail Frame:** `0:06.8 – 0:07.2` (Pos 2: **Pinch-Off** centered at `t = 7.00 s`, `ωt = 360°`, `10.00 ns`) — `I(0) = +1.65 A pk` ideal (`1.72 A pk` real tube), `V_sw = 0%`, `q = 0`, central red `Bφ` ring at peak (`×` right / `⊙` left), confocal `ΨE = 0` ellipse touching the dipole to detach closed blue `E` loops, and green `S` arrows radiating outward at `c = 3.00×10⁸ m/s` (window edges at `6.80 s` / `7.20 s`: `I(0) = +1.63 A`, `V_sw = ∓18%`).

---

## YouTube Shorts (vertical 9:16, ≤ 60 s)

### Title
```text
100 MHz Dipole Antenna: How Radio Waves Detach at Light Speed
```

### Description
```text
Launching radio waves into free space: steady DC current, or a 100.0 MHz half-wave dipole? Across a 14.0 s cycle (60 fps, 840 frames, 20.0 ns shown 7.00×10⁸× slower), exact analytical Balanis electric-field stream contours (ΨE) pair with a real CAD feed assembly—a 100 W CW RF generator, 50 Ω coax routed at 90°, a 1:1 toroidal current balun, a 20 mm PTFE feed gap, and a glass-fiber boom—to show how oscillating standing waves detach from bare metal and radiate at c = 3.00×10⁸ m/s.

• Why DC Doesn't Radiate (0 Hz): A closed wire carrying steady DC produces a static magnetic field with dB/dt = 0 and P_rad = 0 W; across an open dipole, DC current drops straight to 0 A.
• Charge Max (Pos 1 — 2.50 ns, ωt = 90°, t = 1.75 s): Center current pauses at I(0) = 0.00 A while reactive standing-wave voltage peaks at V_sw = +100% (+q top / −q bottom), stretching blue E loops outward from the tips.
• Pinch-Off (Pos 2 — 10.00 ns, ωt = 360°, t = 7.00 s): Charge drains to zero (V_sw = 0%) as current peaks at I(0) = +1.65 A pk ideal (1.72 A pk real tube). The central red Bφ ring hits maximum (× right / ⊙ left) while the confocal ΨE = 0 ellipse touches the dipole and cuts a closed blue electric loop free into space.
• Inverted Peak & Far-Field Wave (Pos 3 — 15.00 ns, ωt = 540°, t = 10.50 s): Current reverses to I(0) = −1.65 A pk, flipping Bφ (⊙ right / × left) as green Poynting S vectors carry radiated power outward every λ/2 (1.50 m) at light speed. At r = 100.0 m (33.4 λ, θ = 90°, D₀ = 1.641 / 2.15 dBi, HPBW 78.0°), peak fields reach Eθ = 0.992 V/m, Hφ = 2.63 mA/m, Bφ = 3.31 nT, and S_avg = 1.31 mW/m².
• Ideal Thin-Wire vs. Real Aluminum Tube: The ideal 0.500 λ model (1.500 m, 2 × 0.750 m) presents Z_in = 73.08 + j42.52 Ω (VSWR 2.18:1, 86.2% power transfer, 1.65 A pk / 1.17 A rms, 140 V pk at +30.2°). Trimming real Ø10 mm × 1 mm aluminum tubing 4.6% shorter to 0.477 λ (1.430 m: 2 × 0.705 m + 20 mm PTFE gap) cancels reactance to ~68 + j0 Ω (VSWR 1.36:1, 97.7% transfer, 1.72 A pk / 1.21 A rms, 117 V pk at 0°, est. ~0.96 kV pk at the tips).

Calibrated Thin-Wire Theory + Physical Tube Anatomy (lossless 100 W reference; near-field limit λ/2π = 0.48 m) · 14.0 s cycle · 7.00×10⁸× slower. Audio note: 100 MHz is inaudible — sound is a declared procedural lab sonification (110 Hz |I| and 220 Hz |V| quadrature tones with filtered λ/2 pinch-off sweeps every 3.50 s) — subscribe to KINE lab | by KINETIA (@kinelab.kinetia) for more engineering & physics simulations.

#Shorts #Engineering #KINElab #Antennas #Electromagnetism #Physics #MaxwellEquations #RFEngineering
```

### Tags
```text
half-wave dipole, 100 MHz antenna, radio wave radiation, electromagnetic fields, Maxwell equations, standing waves, Poynting vector, Balanis fields, RF engineering, VSWR, antenna physics, engineering simulation
```

### Pinned Comment
```text
A theoretical 100 MHz half-wave dipole is 1.500 m long, yet the real Ø10 mm aluminum tube is trimmed 4.6% shorter to 1.430 m — what happens to the feed reactance and VSWR if you leave it at 1.500 m (and why does an open dipole pass zero current at DC)?
```

---

### Thumbnail Brief
```text
Circular lens close-up at Pos 2 pinch-off (t = 7.00 s) showing blue ΨE electric contours pinching off from the vertical dipole, the red Bφ ring (× right / ⊙ left), and green Poynting S arrows propagating outward at c, anchored by "100 MHz" and "1.43 m real".
```

### End-screen CTA
```text
Next up: watch LAB-029-02 (Yagi-Uda Directional Array), where this exact 1.430 m driven element (DE) teams up with a parasitic reflector and director to steer the beam.
```

---

## Instagram Reels (vertical 9:16)

### Caption
```text
Radio waves do not just leak out of a wire — they literally pinch off every half-cycle.

A steady DC wire (0 Hz) builds a static magnetic field with dB/dt = 0 and P_rad = 0 W, and an open dipole stops DC current completely. Drive that same antenna with 100.0 MHz AC (100 W CW) and 90°-shifted standing waves take over:
• At 2.50 ns (Pos 1, Charge Max): I(0) = 0.00 A and V_sw hits +100% (+q top / −q bottom), stretching blue E loops outward.
• At 10.00 ns (Pos 2, Pinch-Off): I(0) peaks at +1.65 A, q drops to 0, Bφ hits max (× in / ⊙ out), and the ΨE = 0 contour cuts a closed electric loop free.
• At 15.00 ns (Pos 3, Inverted Peak): I(0) flips to −1.65 A, Bφ reverses, and green Poynting S arrows carry power outward at c = 3.00×10⁸ m/s.

Ideal thin-wire vs. real hardware:
• Ideal (0.500 λ = 1.500 m): 73.08 + j42.52 Ω, VSWR 2.18:1 (86.2% tx), 1.65 A pk, 140 V pk (+30.2°)
• Real Ø10 mm Al tube (0.477 λ = 1.430 m, 4.6% shorter): ~68 + j0 Ω, VSWR 1.36:1 (97.7% tx), 1.72 A pk, 117 V pk (0°)
• Far field at 100.0 m (D_0 = 2.15 dBi, HPBW 78.0°): Eθ = 0.992 V/m, Hφ = 2.63 mA/m, Bφ = 3.31 nT, S_avg = 1.31 mW/m²

20.0 ns shown 7.00×10⁸× slower (14.0 s @ 60 fps). Audio note: 100 MHz is inaudible — sound is a declared lab sonification. KINE lab | by KINETIA.

Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #Antennas #HalfWaveDipole #Electromagnetism #MaxwellEquations #RFEngineering #RadioWaves #AntennaDesign #Physics #Engineering #ElectricalEngineering #WavePropagation #PoyntingVector #StandingWaves #VHF #VSWR #ImpedanceMatching #Balun #AntennaTheory #FarField #NearField #PhysicsSimulation #STEM #CADDiagram
```

### Cover Text
```text
How a 100 MHz Dipole Detaches Radio Waves
```

### Alt Text
```text
Technical CAD diagram on a white canvas showing a 100.0 MHz RF generator, 50 Ω coax, 1:1 balun, and 1.430 m aluminum dipole on top, a circular lens in the center displaying blue ΨE electric field loops detaching around the vertical dipole alongside a red Bφ magnetic ring and green outward Poynting S power arrows, and a synchronized bottom graph of red current I(0,t) and blue voltage V_sw(+L/2,t) shifted 90° apart.
```

---

## Technical Parameters (GitHub Documentation)

### Governing Equations

1. **Standing-Wave Current Distribution** ($\vert{}z\vert{} \le \lambda/4$, $k = 2\pi/\lambda$, $\omega = 2\pi f$):
   $$I(z,t) = I_0 \cos(kz)\cos(\omega t)$$

2. **Exact Magnetic Field** (with $R_1 = \sqrt{\rho^2 + (z - \lambda/4)^2}$, $R_2 = \sqrt{\rho^2 + (z + \lambda/4)^2}$; on the equator $z = 0$, $R_1 = R_2 \implies H_\phi = -\frac{I_0}{2\pi\rho}\sin(\omega t - kR_1)$):
   $$H_\phi(\rho,z,t) = -\frac{I_0}{4\pi\rho}\left[\sin(\omega t - kR_1) + \sin(\omega t - kR_2)\right]$$

3. **Exact Electric-Field Stream Function** (contoured via deterministic marching squares at $\Psi_E \in \{\pm 0.35, \pm 0.85, \pm 1.40\}$ plus confocal nodal ellipses $\Psi_E = 0$, where $\mathbf{E} = \frac{\eta_0 I_0}{4\pi k\rho}\left(-\frac{\partial \Psi_E}{\partial z}\hat{\rho} + \frac{\partial \Psi_E}{\partial \rho}\hat{z}\right)$):
   $$\Psi_E(\rho,z,t) = \cos(\omega t - kR_1) + \cos(\omega t - kR_2)$$

4. **Normalized Elevation Radiation Pattern**:
   $$F(\theta) = \left\vert{}\frac{\cos\!\left(\frac{\pi}{2}\cos\theta\right)}{\sin\theta}\right\vert{}$$

5. **Radiated Power (lossless)**:
   $$P_{\text{rad}} = \frac{1}{2} I_0^2 R_r$$

6. **Reflection Coefficient & Voltage Standing Wave Ratio** ($Z_0 = 50\ \Omega$):
   $$\Gamma = \frac{Z_{\text{in}} - Z_0}{Z_{\text{in}} + Z_0}, \qquad \text{VSWR} = \frac{1 + \vert{}\Gamma\vert{}}{1 - \vert{}\Gamma\vert{}}, \qquad T_{\text{tx}} = 1 - \vert{}\Gamma\vert{}^2$$

7. **Far-Field Time-Average Power Density** ($r = 100.0\ \text{m}$, $\theta = 90^\circ$):
   $$S_{\text{avg}} = \frac{P_{\text{rad}}\,D_0}{4\pi r^2}$$

8. **Far-Field Peak Electric Field & Magnetic Field Strength** ($\eta_0 = 376.73\ \Omega$):
   $$E_\theta = \sqrt{2\,\eta_0\,S_{\text{avg}}}, \qquad H_\phi = \frac{E_\theta}{\eta_0}$$

9. **Far-Field Peak Magnetic Flux Density** ($c = 2.9979 \times 10^8\ \text{m/s}$):
   $$B_\phi = \frac{E_\theta}{c}$$

### Comparative System Specifications (`const CFG`)

| Parameter | Symbol | Ideal Thin-Wire Model ($0.500\lambda$) | Real Physical Tube ($\varnothing 10\text{ mm} \times 1\text{ mm}$ Al) | Notes |
| :--- | :---: | :---: | :---: | :--- |
| Operating Frequency / Period | $f / T$ | $100.0\ \text{MHz} / 10.00\ \text{ns}$ | $100.0\ \text{MHz} / 10.00\ \text{ns}$ | Generic VHF carrier, CW |
| Wavelength / Near-Field Limit | $\lambda / \frac{\lambda}{2\pi}$ | $2.9979\ \text{m} / 0.4771\ \text{m}$ | $2.9979\ \text{m} / 0.4771\ \text{m}$ | Displayed as $3.00\ \text{m}$ / $0.48\ \text{m}$ |
| Electrical / Physical Length | $L$ | $1.500\ \text{m}$ ($0.500\lambda$) | $1.430\ \text{m}$ ($0.477\lambda$) | Ideal: $2 \times 0.750\ \text{m}$; real: $2 \times 0.705\ \text{m} + 20\ \text{mm}$ PTFE gap ($4.6\%$ trim) |
| Feedpoint Impedance | $Z_{\text{in}}$ | $73.08 + j42.52\ \Omega$ | $\approx 68 + j0\ \Omega$ | Resonant real tube cancels inductive reactance |
| Reflection / VSWR ($50\ \Omega$) | $\|\Gamma\| / \text{VSWR}$ | $0.372 / 2.18{:}1$ | $0.153 / 1.36{:}1$ | Power transfer: $86.2\%$ ideal vs. $97.7\%$ real |
| Radiated Power | $P_{\text{rad}}$ | $100.0\ \text{W}$ | $100.0\ \text{W}$ | Lossless thin-wire reference; DC wire ($0\ \text{Hz}$): $P_{\text{rad}} = 0\ \text{W}$ |
| Center Current (pk / rms) | $I_0 / I_{\text{rms}}$ | $1.65\ \text{A pk} / 1.17\ \text{A rms}$ | $1.72\ \text{A pk} / 1.21\ \text{A rms}$ | Exact ideal $1.6543\ \text{A pk}$; strictly $0$ at open tips |
| Feedpoint Voltage (pk, phase) | $V_{\text{feed}}$ | $140\ \text{V pk}$ ($+30.2^\circ$) | $117\ \text{V pk}$ ($0^\circ$) | Phase measured relative to $I(0,t)$ |
| Tip Standing-Wave Voltage | $V_{\text{sw}}$ | Normalized $\pm 100\%$ | Est. $\sim 0.96\ \text{kV pk}$ | Reactive, $90^\circ$ shifted from $I(0,t)$ ($2.50\ \text{ns}$) |
| Directivity / Beamwidth | $D_0 / \text{HPBW}$ | $1.641$ ($2.15\ \text{dBi}$) / $78.0^\circ$ | $\approx$ identical | Nulls on dipole axis ($\theta = 0^\circ, 180^\circ$) |
| Far-Field Distance ($r / \lambda$) | $r$ | $100.0\ \text{m}$ ($33.4\lambda$) | $100.0\ \text{m}$ ($33.4\lambda$) | Equatorial plane ($\theta = 90^\circ$) |
| Far-Field Power Density | $S_{\text{avg}}$ | $1.31\ \text{mW/m}^2$ | $1.31\ \text{mW/m}^2$ | Propagates radially outward at $c$ |
| Far-Field $E_\theta / H_\phi / B_\phi$ (pk) | — | $0.992\ \text{V/m} / 2.63\ \text{mA/m} / 3.31\ \text{nT}$ | $\approx$ identical | Transverse, in-phase radiating wave |

### Key Cycle States (`14.0 s`, `2T = 20.0 ns`, `840 frames @ 60 fps`, `7.00×10⁸×` slower)

| Shortcut / Anchor | Video Time | RF Time ($t_{\text{ns}}$) | Phase ($\omega t$) | Active Label | $I(0,t)$ (ideal) | $V_{\text{sw}}(\pm L/2,t)$ | Visual State in Lens |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **[1]** / `00:00` | `1.75 s` | `2.50 ns` | `90°` | `CHARGE MAX` | `0.00 A` | `+100%` | Peak `+q` top / `−q` bottom; blue `E` loops anchored & expanded |
| **[2]** / `00:05` | `7.00 s` | `10.00 ns` | `360°` | `PINCH-OFF` | `+1.65 A` | `0%` | `q = 0`; red `Bφ` ring max (`×` right / `⊙` left); `ΨE = 0` cuts loop free |
| **[3]** / `00:09` | `10.50 s` | `15.00 ns` | `540°` ($\equiv 180^\circ$) | `INVERTED PEAK` | `−1.65 A` | `0%` | `q = 0`; `Bφ` inverted (`⊙` right / `×` left); alternating $\lambda/2$ train at $c$ |

### Modeling Mode, Audio & IP Declaration
- **Modeling Mode:** **Calibrated Thin-Wire Theory + Physical Tube Anatomy** — electric-field stream contours $\Psi_E(\rho,z,t)$ and waveforms use the exact analytical lossless thin-wire Balanis solution ($L = \lambda/2 = 1.500\ \text{m}$), paired with physically dimensioned CAD anatomy of a real trimmed $\varnothing 10\ \text{mm} \times 1\ \text{mm}$ aluminum dipole ($L = 1.430\ \text{m}$, $50\ \Omega$ coax at $90^\circ$, $1{:}1$ toroidal current balun, $20\ \text{mm}$ PTFE insulator, glass-fiber boom).
- **Sonification:** Declared procedural audio (`100.0 MHz` is inaudible): subtle low-pass (`460 Hz`) quadrature sine bed at `110 Hz` modulated by $|I|$ and `220 Hz` modulated by $|V|$, plus a deterministic bandpass-filtered noise sweep every $\lambda/2$ (`3.50 s`, at $\omega t = 0^\circ, 180^\circ, 360^\circ, 540^\circ$).
- **Intellectual Property:** Zero commercial brands, manufacturers, or broadcast station names are referenced.

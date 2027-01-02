# LAB-029-02 — Social Media Copy & Metadata

- **Episode ID:** `LAB-029-02`
- **Topic:** Yagi-Uda Antenna Array — 3-Element Parasitic Beamforming (100 MHz, 1.05 m boom, 8.1 dBi)
- **Format:** `1080×1920` (9:16), `60 fps`, `14.0 s` cycle (`840 frames`, `2T = 20.0 ns`, `7.00×10⁸×` slower)
- **Cover / Thumbnail Frame:** `0:07` (`6.8–7.2 s`, Pos `[2]` DE Peak at `7.00 s`: `I(DE) = +2.59 A`, `I(D1) = −1.35 A`, `I(R) = −0.62 A`, peak red magnetic ring and green `8.1 dBi` beam arrows; runner-up: `0:09–0:10`, Pos `[3]` D1 Peak at `9.68 s`: `I(D1) = +1.82 A`)

---

## YouTube Shorts (vertical 9:16, ≤ 60 s)

### Title
```text
Focusing Radio Waves Without a Dish: Yagi-Uda Array (8.1 dBi)
```

### Description
```text
Can three plain aluminum rods replace a parabolic dish and steer radio waves like a spotlight? Across a 14.0 s cycle (1080×1920, 60 fps, 840 frames, 20.0 ns shown 7.00×10⁸× slower), this 100.0 MHz Yagi-Uda antenna simulation pairs a side-view CAD boom assembly (100 W CW RF generator, 50 Ω coax, 1:1 balun, PTFE feed box, ~97 nH beta match hairpin, and rear non-conductive mast) with a circular top-down H-plane lens solving exact 2D electric wave-crest superposition, right-hand-rule magnetic rings, and Poynting beam arrows.

• Parasitic Array Architecture (1.05 m Boom): Only the center driven element (DE, 1.430 m at 0.00λ) connects to the RF source. Behind it sits a slightly longer, inductive reflector R (1.484 m, +3.8% at −0.20λ); ahead of it sits a slightly shorter, capacitive director D1 (1.338 m, −6.4% at +0.15λ). Mutual coupling across free space automatically induces a −138° per-step phase progression (+138° → 0° → −138°) so waves add constructively forward (+x) and cancel behind the reflector (−x).
• Pos 1 — Reflector Peak (t = 4.32 s, 6.17 ns, ωt = 222°): Induced current in R peaks at +0.83 A pk (0.59 A rms, ratio 0.322) while DE swings to −1.92 A and D1 crosses +0.19 A, launching a delayed wave that cancels backward radiation toward −x.
• Pos 2 — Driven Element Peak (t = 7.00 s, 10.00 ns, ωt = 360°): Feed current peaks at +2.59 A pk (1.83 A rms, ratio 1.000) while R sits at −0.62 A and D1 at −1.35 A. Without matching, the coupled array presents Z_in = 29.9 − j9.1 Ω (|Γ| = 0.274, VSWR 1.76:1, 92.5% power transfer); adding a ~97 nH U-shaped beta (hairpin) match plus ~4 mm micro-trim per DE arm transforms it to 50.0 + j0 Ω (VSWR 1.00:1).
• Pos 3 — Director Peak (t = 9.68 s, 13.83 ns, ωt = 498°): D1 peaks at +1.82 A pk (1.29 A rms, ratio 0.705) while R crosses +0.09 A and DE hits −1.92 A, reinforcing forward wave crests along +x.
• Focused Beam & Far Field at 100.0 m (+x, 33.4λ): Compared to the companion 1.430 m half-wave dipole (2.15 dBi), the 3-element Yagi focuses power forward to 8.1 dBi (+6.0 dB, 3.95× power density) within a ~100° H-plane beamwidth, ideal −11.2 dB sides, and a 31.5 dB ideal front-to-back ratio. At 100.0 m on boresight, peak fields reach Eθ = 1.97 V/m, Hφ = 5.23 mA/m, Bφ = 6.58 nT, and S_avg = 5.16 mW/m².

Calibrated Induced-EMF 3×3 matrix in lossless free space (100 W radiated; real-world Yagis with conductor, boom, and matching losses typically measure ~7.0–7.5 dBi and 12–20 dB F/B) · 14.0 s cycle · 7.00×10⁸× slower. Audio note: 100 MHz is inaudible — sound is a declared harmonic sonification (110 / 165 / 220 Hz sine triad panned L/C/R by element currents with subtle peak pulses) — subscribe to KINE lab | by KINETIA (@kinelab.kinetia) for more engineering & physics simulations.

#Shorts #Engineering #KINElab #YagiUda #AntennaDesign #Electromagnetics #RFEngineering
```

### Tags

```text
Yagi-Uda antenna, antenna array, electromagnetic waves, RF engineering, half-wave dipole, beamforming, phased parasitic elements, 100 MHz VHF, induced EMF method, Poynting vector, KINE lab, KINETIA
```
### Pinned Comment

```text
If you add a second director ahead of D1 (making it a 4-element Yagi), does the beam get narrower mainly in the H-plane, or does the boom spacing also reshape the back null? Drop your prediction below.
```
---

## Instagram Reels (vertical 9:16)

### Caption
```text
Three plain aluminum rods can steer radio waves like a spotlight—no dish required.

Add a reflector (+3.8%, 1.484 m, inductive) behind a 100 MHz half-wave dipole (1.430 m) and a director (−6.4%, 1.338 m, capacitive) in front along a 1.05 m boom. Only the center element (DE) is fed with RF power (100 W); the other two carry parasitic currents induced across free space:

• Reflector R (−0.20λ): 0.83 A pk at +138°
• Driven Element DE (0.00λ): 2.59 A pk at 0° (with 1:1 balun & ~97 nH β match → 50.0 Ω, VSWR 1.00:1)
• Director D1 (+0.15λ): 1.82 A pk at −138°

That −138° per-step phase progression makes electric wave crests (blue) add constructively forward (+x) and cancel behind the reflector (−x):
• Directivity: 8.1 dBi (+6.0 dB, 3.95× power vs. a 2.15 dBi dipole)
• Beamwidth (H-plane): ~100° · Ideal F/B: 31.5 dB
• Unmatched Zin: 29.9−j9.1 Ω (VSWR 1.76:1)
• Far field at 100 m (+x): 1.97 V/m, 6.58 nT, 5.16 mW/m²

Shown 7×10⁸× slower (2 RF cycles = 20.0 ns in 14.0 s @ 60 fps). Audio is a declared harmonic sonification (110 / 165 / 220 Hz) scaled to element currents because 100 MHz is inaudible. Lossless 3×3 Induced-EMF model; real Yagis with losses typically achieve ~7.0–7.5 dBi and 12–20 dB F/B.

Save this reference for your next RF or physics deep dive.

Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #YagiUda #AntennaEngineering #RFEngineering #Electromagnetics #RadioWaves #MaxwellEquations #Beamforming #AntennaDesign #HamRadioTech #VHF #PhysicsSimulation #EngineeringVisualization #TechnicalIllustration #CADAnimation #WaveInterference #ElectricalEngineering #Telecommunications #PoyntingVector #ImpedanceMatching #ScienceCommunication #LearnEngineering #StemEducation #ArrayAntenna
```

**Pinned comment**
```text
Honest debate: would you run this Yagi unmatched at 1.76:1 VSWR, or always add the ~97 nH β match for 1.00:1? 📡⚡ Drop your take 👇
```

### Cover Text

```text
3 Aluminum Rods Focus Radio Waves 3.95×
```

### Alt Text

```text
White technical animation showing a side view of a 100 MHz RF generator feeding a 3-element aluminum Yagi-Uda antenna (R, DE, and D1 on a 1.05 m boom with a 1:1 balun, PTFE box, beta match hairpin, and rear non-conductive mast) connected to a circular top-down H-plane lens displaying blue electric wave crests, red magnetic rings with right-hand-rule symbols around the three rods, a dashed gray dipole reference circle, a green 8.1 dBi Yagi lobe with Poynting beam arrows, live current equations above, and a synchronized three-curve current plot below.
```
---

## Technical Parameters (GitHub Documentation)

### Modeling Mode
**Calibrated Induced-EMF 3×3 Matrix (Lossless Free Space)** — Exact mutual-coupling current ratios, radiation pattern, impedance, and far-field values computed for a lossless 3-element 100.0 MHz array using the same `1.430 m` aluminum driven element as `LAB-029-01`. Practical Yagi-Uda antennas with finite conductor, matching, and boom losses typically measure **`~7.0–7.5 dBi`** gain and **`12–20 dB`** front-to-back ratio. Because 100 MHz is inaudible, the Web Audio track is a **declared harmonic sonification** (soft sine triad at `110 / 165 / 220 Hz` panned left/center/right in proportion to `|I_R|`, `|I_DE|`, `|I_D1|`, with subtle peak pulses at `148 / 196 / 247 Hz`).

### Governing Equations (LaTeX)

**1. 3×3 Induced-EMF Impedance Matrix (only DE is driven; `R` and `D1` are parasitic):**
$$\begin{bmatrix} Z_{RR} & Z_{RD} & Z_{R1} \\ Z_{DR} & Z_{DD} & Z_{D1} \\ Z_{1R} & Z_{1D} & Z_{11} \end{bmatrix} \begin{bmatrix} I_R \\ I_{DE} \\ I_{D1} \end{bmatrix} = \begin{bmatrix} 0 \\ V_{DE} \\ 0 \end{bmatrix}, \quad Z_{\text{in}} = \frac{V_{DE}}{I_{DE}}, \quad P_{\text{rad}} = \frac{1}{2}|I_{DE}|^2 \operatorname{Re}(Z_{\text{in}})$$

Calibrated matrix entries (`Ω`, lossless free space):
$$[Z] = \begin{bmatrix} 73.1+j33.0 & 51.4-j19.2 & 17.5-j37.4 \\ 51.4-j19.2 & 73.1+j0.0 & 60.4-j7.1 \\ 17.5-j37.4 & 60.4-j7.1 & 73.1-j55.0 \end{bmatrix}\ \Omega$$

**2. Harmonic Element Currents:**
$$I_n(t) = I_{n,\text{pk}}\cos(\omega t + \alpha_n), \quad n \in \{R, DE, D1\}, \quad \omega = 2\pi f$$

**3. H-Plane Array Factor & Far-Field (100.0 m along `+x`, `θ = 90°`, `φ = 0°`):**
$$|AF(\varphi)| = \left|\sum_{n \in \{R, DE, D1\}} I_n e^{j(k x_n \cos\varphi + \alpha_n)}\right|, \quad F_e(\theta) = \frac{\cos\!\left(\frac{\pi}{2}\cos\theta\right)}{\sin\theta}$$
$$S_{\text{avg}} = \frac{P_{\text{rad}}\,D_0}{4\pi r^2}, \quad E_\theta = \sqrt{2\eta_0 S_{\text{avg}}}, \quad H_\varphi = \frac{E_\theta}{\eta_0}, \quad B_\varphi = \frac{E_\theta}{c}$$

**4. 2D H-Plane Electric-Field Superposition (rendered inside the circular lens):**
$$E_z(x, y, t) = \sum_{n \in \{R, DE, D1\}} \frac{\eta_0\, I_{n,\text{pk}}}{2\pi R_{n,\text{soft}}} \sin(\omega t - k R_n + \alpha_n), \quad R_{n,\text{soft}} = \sqrt{(x - x_n)^2 + y^2 + (0.16\lambda)^2}$$
where the positive crest contour drawn via Marching Squares tracks $E_z = +72\text{ V/m}$ and the radial softening $0.16\lambda$ keeps field lines legible immediately around the rods.

**5. Beta (Hairpin) Impedance Match to 50 Ω Coax:**
$$X_L = \omega L_\beta = \sqrt{\frac{R_{\text{in}}\,Z_0^2}{Z_0 - R_{\text{in}}}} \approx 61.0\ \Omega \implies L_\beta \approx 97\text{ nH at } 100.0\text{ MHz}$$
*(paired with a capacitive micro-trim of ~4 mm on DE arms to bring the input reactance to the conjugate match condition for `50.0 + j0 Ω`, VSWR `1.00:1`).*

### Physical Parameters Table (Synced 1:1 with `CFG`)

| Parameter | Symbol | Value | Notes |
| :--- | :---: | :--- | :--- |
| Carrier frequency | $f$ | `100.0 MHz` | Generic VHF band; $T = 10.00\text{ ns}$ |
| Speed of light / wave impedance | $c,\ \eta_0$ | `2.9979×10⁸ m/s`, `376.73 Ω` | Free-space constants |
| Wavelength | $\lambda$ | `2.9979 m` | $k = 2\pi / \lambda \approx 2.096\text{ rad/m}$ |
| Radiated RF power | $P_{\text{rad}}$ | `100.0 W` | Lossless continuous wave (CW) |
| Tube / boom hardware | — | `Ø10 × 1 mm` Al tubes, `20 × 20 mm` boom | Rear non-conductive mast behind `R` |
| Reflector `R` position / length | $x_R,\ L_R$ | `−0.600 m` (`−0.20λ`), `1.484 m` | `+3.8%` vs. DE; continuous, inductive ($X_{RR} > 0$) |
| Driven element `DE` position / length | $x_{DE},\ L_{DE}$ | `0.000 m` (`0.00λ`), `1.430 m` | `2 × 0.705 m + 20 mm` PTFE gap (from `LAB-029-01`) |
| Director `D1` position / length | $x_{D1},\ L_{D1}$ | `+0.450 m` (`+0.15λ`), `1.338 m` | `−6.4%` vs. DE; continuous, capacitive ($X_{11} < 0$) |
| Boom span / total length | — | `1.050 m` (`0.35λ`) / `~1.15 m` | Center-to-center `R–D1` / incl. dielectric end caps |
| Element peak currents (ratio) | $I_R : I_{DE} : I_{D1}$ | `0.83 : 2.59 : 1.82 A pk` | Normalized ratio `0.322 : 1.000 : 0.705` |
| Element RMS currents | $I_{\text{rms}}$ | `0.59 / 1.83 / 1.29 A rms` | $I_{\text{pk}} / \sqrt{2}$ |
| Current phases | $\alpha_R,\ \alpha_{DE},\ \alpha_{D1}$ | `+138.0°`, `0.0°`, `−138.0°` | Progressive delay toward `+x` |
| Unmatched input impedance | $Z_{\text{in}}$ | `29.9 − j9.1 Ω` | $|\Gamma| = 0.274$, VSWR `1.76:1` (`92.5%` tx on `50 Ω`) |
| Matched input impedance | $Z_{\text{match}}$ | `50.0 + j0 Ω` | `~97 nH` U-shaped β match + `~4 mm` DE trim; VSWR `1.00:1` |
| Ideal directivity (vs. isotropic / dipole) | $D_0$ | `8.12 dBi` (`5.97 dBd`) | Displayed as `8.1 dBi (+6.0 dB)`; `3.95×` power vs. `2.15 dBi` dipole |
| H-plane beamwidth | $\text{HPBW}_H$ | `100°` | Single forward main lobe along `+x` |
| Front-to-back / side level (ideal) | $F/B$, side | `31.5 dB` ideal / `−11.2 dB` sides | Real lossy Yagi: `~7.0–7.5 dBi`, F/B `12–20 dB` |
| Far-field at `100.0 m` (`+x`, `33.4λ`) | $E_\theta,\ H_\varphi,\ B_\varphi,\ S_{\text{avg}}$ | `1.97 V/m`, `5.23 mA/m`, `6.58 nT`, `5.16 mW/m²` | Peak field amplitudes / time-avg Poynting flux |
| Video timing & slow-motion scale | — | `14.0 s`, `840 frames @ 60 fps` | `2` cycles (`20.0 ns`, `23.8 ps/frame`), `7.00×10⁸×` slower, `ω_vid = 51.43°/s` |

### Key Interactive Hold States (`[1]`, `[2]`, `[3]`)

| Key | Video Time (`t`) | RF Time (`t_ns`) | Phase (`ωt`) | `I_R` (A) | `I_DE` (A) | `I_D1` (A) | Active Label |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `[1]` | `4.32 s` (`4.316667`) | `6.17 ns` | `222°` | `+0.83` | `−1.92` | `+0.19` | `R PEAK` |
| `[2]` | `7.00 s` | `10.00 ns` | `360°` | `−0.62` | `+2.59` | `−1.35` | `DE PEAK` |
| `[3]` | `9.68 s` (`9.683333`) | `13.83 ns` | `498°` | `+0.09` | `−1.92` | `+1.82` | `D1 PEAK` |

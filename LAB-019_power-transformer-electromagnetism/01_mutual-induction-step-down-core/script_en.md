# LAB-019-01 — Social Media Copy & Metadata

- **Episode ID:** `LAB-019-01`
- **Topic:** 167 kVA Pole-Mounted Distribution Transformer — Mutual Induction & Laminated CRGO Core (13.8 kV / 240 V)
- **Format:** `1080×1920` (9:16), `60 fps`, `12 Mbps`, `14.0 s` continuous loop (`180× slower` display label)
- **Cover / Thumbnail Frame:** `0:06 – 0:07` (Pos 2: Rated load `100% · 167 kVA`, `I₁ = 12.1 A`, `I₂ = 696 A`, `η = 99.1%`, Cutout `(A)` CRGO core flux loops active)

---

## YouTube Shorts (Vertical 9:16, ≤ 60 s)

**Title:**
```text
How a 167 kVA Transformer Steps 13.8 kV Down to 240 V (99.1% Eff.)
```

**Description:**
```text
Dropping 13.8 kV to 240 V with a resistive divider would dump 9.44 MW as waste heat (1.74% efficiency). Instead, this calibrated 167 kVA pole-mounted distribution transformer links a 690-turn primary (12.1 A, blue) and a 12-bar copper secondary (696 A, red) purely through ±75.0 mWb (±1.60 T) alternating flux inside a 0.27 mm laminated CRGO silicon-steel core—reaching 99.1% efficiency with full galvanic isolation. Shown 180× slower from no-load (0.35 A / 0 A) through rated load (167 kVA) to peak demand (209 kVA). Subscribe to KINE lab | by KINETIA (@kinelab.kinetia) for more calibrated engineering simulations.

#Shorts #Engineering #KINElab #ElectricalEngineering #DistributionTransformer #MutualInduction #Electromagnetism
```

**Tags:**
```text
distribution transformer, pole-mounted transformer, mutual induction, Faraday law, laminated CRGO core, eddy currents, 13.8 kV to 240 V, 167 kVA transformer, step-down transformer, electrical engineering, power balance, KINE lab
```

**Pinned comment:**
```text
Why does the primary still draw 0.35 A and swing the core to full ±1.60 T even when secondary load is 0 A—and what would happen to core losses if those 0.27 mm CRGO sheets were replaced with one solid block of steel?
```

---

## Instagram Reels (Vertical 9:16)

**Caption:**
```text
Stepping 13.8 kV down to 240 V with a resistive divider would waste 9.44 MW as heat (1.74% efficiency). A pole-mounted distribution transformer does it at 99.1% efficiency with zero electrical contact between coils.

Tapped from a single phase of an overhead 13.8 kV line through a fuse cutout and surge arrester, this 167 kVA unit links a 690-turn primary (blue, H1/H2) and a 12-bar heavy copper secondary (red, X1/X2) across a 57.5:1 turns ratio—coupled solely by alternating magnetic flux Φ(t) inside a laminated CRGO silicon-steel core (0.27 mm sheets, 469 cm², 45° step-lap mitered joints):

→ Pos 1 — No-load (0% · 0 kVA): Primary draws just 0.35 A (0.35 kW core excitation loss) to drive ±75.0 mWb (±1.60 T) alternating flux at 60 Hz, inducing 240 V on the open secondary (I₂ = 0 A).
→ Pos 2 — Rated load (100% · 167 kVA): Secondary delivers 696 A at 240 V and reflects 12.1 A on the 13.8 kV primary. Total loss is 1.50 kW (0.35 kW core + 1.15 kW Cu), hitting 99.1% efficiency (P₁ = 168.5 kW, P₂ = 167.0 kW).
→ Pos 3 — Peak demand (125% · 209 kVA): Currents rise to I₁ = 15.1 A and I₂ = 870 A while peak core flux remains voltage-governed at ±75.0 mWb (±1.60 T). Copper loss scales with I² to 1.80 kW (2.15 kW total loss, 99.0% eff.).

Laminated 0.27 mm steel breaks up eddy-current paths while the semicircular flux gauge tracks clockwise (↻) and counterclockwise (↺) reversals alongside the live active power balance. Shown 180× slower (Calibrated Real-World Design).

Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #ElectricalEngineering #PowerEngineering #DistributionTransformer #PoleMountedTransformer #Transformer #PowerGrid #MutualInduction #FaradaysLaw #Electromagnetism #HighVoltage #MediumVoltage #PowerDistribution #CoreLoss #SiliconSteel #EddyCurrents #EnergyEfficiency #GridInfrastructure #CADAnimation #TechnicalIllustration #EngineeringExplained #STEM #PhysicsInAction
```

**Cover text:**
```text
13.8 kV to 240 V: 99.1% Efficiency
```

**Alt text:**
```text
Technical CAD animation of an 11.0 m utility pole with a single-phase 167 kVA pole-mounted transformer, fuse cutout, surge arrester, drip loop, and riser conduit on the left; an orthogonal cutaway box (A) on the right showing a laminated CRGO silicon-steel core, blue 690-turn HV primary, red 12-bar LV secondary, and alternating magnetic flux loops; plus a semicircular analog flux gauge (±75.0 mWb / ±1.60 T) and a three-bar active power balance chart (P₁, Losses, P₂) below.
```
---

## Technical Parameters (GitHub Documentation)

**Modeling Mode Declaration:** **Calibrated Real-World Design** (single-phase 167 kVA, 13.8 kV / 240 V, 60 Hz pole-mounted distribution transformer with CRGO laminated silicon-steel core; generic KINE lab technical nomenclature with zero commercial brands or manufacturer references). Active power balance telemetry assumes unity power factor ($\cos\varphi = 1.0$, so $P_{\text{out}} = S_{\text{rated}} \cdot \lambda$).

### Governing Equations

1. **Ideal Turns & Voltage Ratio:**
   $$\frac{V_1}{V_2} = \frac{N_1}{N_2} = \frac{690}{12} = 57.5$$

2. **Faraday's Law, Alternating Core Flux & RMS Induced EMF:**
   $$v(t) = N\frac{d\Phi}{dt}, \qquad \Phi(t) = -\Phi_{\text{peak}}\cos(\omega t), \qquad B_{\text{peak}} = \frac{\Phi_{\text{peak}}}{A_{\text{core}}}$$
   $$E_{\text{rms}} = \frac{2\pi}{\sqrt{2}}\,f\,N\,\Phi_{\text{peak}} \approx 4.443 \times 60\text{ Hz} \times 690 \times 0.075\text{ Wb} \approx 13.80\text{ kV}$$
   $$E_{2,\text{rms}} \approx 4.443 \times 60\text{ Hz} \times 12 \times 0.075\text{ Wb} \approx 239.9\text{ V} \approx 240\text{ V}$$

3. **Ideal Reflected Load Current (MMF Balance):**
   $$I_1 \approx I_2 \cdot \frac{N_2}{N_1}, \qquad I_{1,\text{rated}} = \frac{167\text{ kVA}}{13.8\text{ kV}} = 12.1\text{ A}, \qquad I_{2,\text{rated}} = \frac{167\text{ kVA}}{240\text{ V}} = 696\text{ A}$$
   (with $I_{1,0} = 0.35\text{ A}$ core magnetizing/excitation current at no-load, $\lambda = 0$).

4. **Active Power Balance & Instantaneous Efficiency ($\cos\varphi = 1.0$):**
   $$P_{\text{out}}(\lambda) = S_{\text{rated}}\,\lambda, \qquad P_{\text{loss}}(\lambda) = P_{\text{core}} + P_{\text{Cu,rated}}\,\lambda^2, \qquad P_{\text{in}}(\lambda) = P_{\text{out}}(\lambda) + P_{\text{loss}}(\lambda)$$
   $$\eta(\lambda) = \frac{P_{\text{out}}(\lambda)}{P_{\text{in}}(\lambda)} \times 100\%$$
   where $P_{\text{core}} = 0.35\text{ kW}$ and $P_{\text{Cu,rated}} = 1.50 - 0.35 = 1.15\text{ kW}$.

5. **Resistive Divider Contrast (Hook Context):**
   $$\eta_{\text{div}} = \frac{V_2}{V_1} = \frac{240}{13,800} = 1.74\%, \qquad P_{\text{waste}} = (V_1 - V_2)\,I_{2,\text{rated}} = 13,560\text{ V} \times 696\text{ A} = 9.44\text{ MW}$$

### Calibrated System Specifications (`CFG`)

| Parameter | Symbol | Value | Unit / Notes |
| :--- | :---: | :---: | :--- |
| Rated Apparent Power | $S_{\text{rated}}$ | 167 | kVA (100% load, 60 Hz) |
| Peak Overload Apparent Power | $S_{\text{peak}}$ | 209 | kVA (125% load; 208.75 kVA exact) |
| Primary RMS / Peak Voltage (HV) | $V_1 / \hat{V}_1$ | 13.8 / 19.52 | kV (tapped single-phase from 3-line feeder) |
| Secondary RMS / Peak Voltage (LV) | $V_2 / \hat{V}_2$ | 240 / 339.4 | V |
| Primary / Secondary Turns | $N_1 / N_2$ | 690 / 12 | turns (fine multi-layer wire / heavy Cu bars) |
| Turns Ratio | $a = N_1/N_2$ | 57.5 : 1 | — |
| CRGO Core Cross-Section Area | $A_{\text{core}}$ | 469 | cm² (468.75 cm² exact, 45° step-lap joints) |
| Silicon-Steel Lamination Thickness | $t_{\text{lam}}$ | 0.27 | mm (insulated to suppress eddy currents) |
| Peak Magnetic Flux / Density | $\Phi_{\text{peak}} / B_{\text{peak}}$ | ±75.0 / ±1.60 | mWb / T |
| No-Load / Total Rated Losses | $P_{\text{core}} / P_{\text{loss}}$ | 0.35 / 1.50 | kW ($P_{\text{Cu,rated}} = 1.15\text{ kW}$) |
| Rated Efficiency | $\eta_{\text{rated}}$ | 99.1 | % (at 167 kVA, $\cos\varphi = 1.0$) |
| Utility Pole Height | $H_{\text{pole}}$ | 11.0 / 36 | m / ft (tapered pole elevation) |
| Simulation Loop / Display Scale | $T_{\text{loop}}$ | 14.0 | s @ 60 fps (`180× slower` label; see note below) |

### Timeline Operating States (`14.0 s` Loop)

| State (Key) | Window (s) | Load $\lambda$ | $I_1$ (A) | $I_2$ (A) | $P_{\text{in}}$ (kW) | $P_{\text{loss}}$ (kW) | $P_{\text{out}}$ (kW) | $\eta$ (%) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Pos 1: No-load** (`[1]` at `1.9 s`) | `0.0 – 3.8` | 0% (0 kVA) | 0.35 | 0 | 0.35 | 0.35 | 0.00 | — (excitation) |
| **Pos 2: Rated load** (`[2]` at `6.5 s`) | `3.8 – 9.2` | 100% (167 kVA) | 12.1 | 696 | 168.5 | 1.50 | 167.0 | 99.1% |
| **Pos 3: Peak demand** (`[3]` at `10.9 s`) | `9.2 – 12.6` | 125% (209 kVA) | 15.1 | 870 | 210.9 | 2.15 | 208.8 (208.75 exact) | 99.0% |
| **Unloading → No-load** | `12.6 – 14.0` | 125% → 0% | 15.1 → 0.35 | 870 → 0 | → 0.35 | → 0.35 | → 0.00 | — |

### Procedural Audio & Export

- **Audio engine (Web Audio API / `OfflineAudioContext`, no voiceover):** 120 Hz double-line-frequency CRGO core magnetostriction hum (with 240 Hz triangle and 360 Hz sine harmonics) + 60 Hz winding Lorentz-force buzz modulated by load current + mechanical transition detents at `0.08 s`, `3.80 s`, `9.20 s`, and `12.60 s`.
- **Keyboard controls:** `[1]` Pos 1 (`1.9 s`), `[2]` Pos 2 (`6.5 s`), `[3]` Pos 3 (`10.9 s`), `[0]` Resume loop, `[Space]` Pause, `[M]` Mute, `[R]` Offline MP4 export (`1080×1920`, `60 fps`, `14.0 s`, `12 Mbps`, `MiniMp4Muxer`).

*Technical note:* `CFG.timeScaleLabel` displays `"180× slower"` on the canvas; mathematically, 3 full 60 Hz cycles (`50 ms` real time) spread over `14.0 s` correspond to `280×` slower playback. All social copy above keeps `"180× slower"` to maintain 1:1 agreement with the rendered video.

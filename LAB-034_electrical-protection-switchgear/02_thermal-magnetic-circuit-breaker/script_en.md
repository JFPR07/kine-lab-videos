# LAB-034-02 — Social Media Copy & Metadata

---

- **Episode ID:** `LAB-034-02`
- **Topic:** Thermal-Magnetic Miniature Circuit Breaker (MCB) — Bimetal Overload (1.45×) vs. Solenoid Short-Circuit Trip (10×) & 11-Plate Arc Chute (IEC 60898-1, 1P 230 V / 50 Hz, C16, 6 kA)
- **Format:** `1080×1920` (9:16), `60 fps`, `12 Mbps`, `14.0 s` continuous loop (`~39× faster` Pos 2 / `250× slower` Pos 3 display labels)
- **Cover / Thumbnail Frame:** `0:09 - 0:10` (peak at `9.8 s` / key `[3]`, `t_real = 6.4 ms` — Pos 3: Magnetic trip `10.0× · 160 A RMS`, `F_avg = 2.84 N`, `B_pk = 0.71 T`, `ΔT_SC = 0.82 K`, 12 sub-arcs active across 11 plates & bimetal bypassed at `0 A`)

---

## YouTube Shorts (9:16, ≤ 60 s)

**Title:**
```text
Thermal-Magnetic MCB: 1.45× Overload vs. 10× Short Circuit
```

**Description:**
```text
One IEC 60898-1 1P 230 V / 50 Hz C16 (6 kA) DIN-rail breaker handles two faults separated by four orders of magnitude in time: a 180.1 s thermal overload and a < 10 ms magnetic short circuit—all inside a single resettable module.

How both mechanisms operate across the 14 s cycle:
• Pos 1 — Rated load (1.00× = 16.0 A RMS): 1.02 W Joule heating inside the 4.0 mΩ Fe-36Ni / Ni-Mn-Fe bimetal strip (32.0 × 4.0 × 1.0 mm) holds ΔT = 51.2 K and tip deflection δ = 0.71 mm, well clear of the 1.35 mm trip bar. The 10-turn solenoid pulls just 0.03 N avg against the 1.50 N return spring.
• Pos 2 — Thermal overload (1.45× = 23.2 A RMS, ~39× faster): Joule power climbs to 2.15 W. Coupled to the molded housing (effective τ = 104.0 s, heat capacity 2.08 J/K), deflection reaches 1.35 mm (ΔT = 97.7 K) in 180.1 s from warm load (150.0 s from 1.13×; 247.2 s from 30.0 °C cold). Between 1.13× (18.1 A) and 1.45× (23.2 A), intermediate loads like 1.30× (20.8 A) sit inside the IEC tolerance band without guaranteeing a trip.
• Pos 3 — Magnetic short circuit (10.0× = 160 A RMS / 226.3 A peak, 250× slower): On a fresh cold test, 1,600 At across the Ø6.0 mm core and 4.0 mm air gap pushes peak flux to 0.71 T (0.50 T RMS) and electromagnetic pull to 2.84 N avg (5.68 N peak), snapping the hammer pin to release the trip-free latch in ~4.0 ms. Under adiabatic bare-strip heating (0.50 J/K), the bimetal warms just +0.82 K (0.01 mm) before clearing.

Arc quenching & bimetal bypass:
Once the contacts part, the arc transfers at ~5.0 ms onto the copper arc runners and splits across 11 ferromagnetic plates (12 air gaps × 20–30 V = 240–360 V, exceeding the 325.3 V peak supply with arc-column drops) to extinguish in < 10 ms. The lower arc runner routes fault current around the bimetal strip (0 A), protecting it from thermal destruction.

Why it differs from a fuse & other curves:
• IEC 60898-1 Types B (3–5×), C (5–10×), and D (10–20×) share the same thermal band and differ only in their magnetic pickup range.
• A single-use gG fuse follows a smooth inverse-time (I²t) melting curve with no magnetic knee and requires replacement after clearing.

Model note: Calibrated Real-World Design (IEC 60898-1 ratings; representative illustrative internal geometry). Dual time scale compresses Pos 2 (~39× faster) and slows Pos 3 (250× slower). Audio is illustrative sonification.

Full engineering simulation library: @kinelab.kinetia

#Shorts #Engineering #KINElab #ElectricalEngineering #CircuitBreaker #Switchgear

```

**Tags:**
```text
miniature circuit breaker, thermal magnetic breaker, IEC 60898-1, C16 circuit breaker, arc chute, bimetal strip, electrical protection, switchgear engineering, short circuit protection, KINE lab
```

**Pinned comment:**
```text
Quick engineering check: during the 10× short circuit (160 A RMS, 226.3 A peak), the arc jumps onto the lower arc runner at ~5.0 ms and drops bimetal current straight to 0 A. Why is routing fault current around the 4.0 mΩ bimetal strip critical—and why does a 1.30× (20.8 A) overload sit inside the IEC 60898-1 tolerance band without guaranteeing a trip? Drop your reasoning below.
```
---

## Instagram Reels (9:16)

**Caption:**
```text
One DIN-rail breaker solves two faults separated by four orders of magnitude in time: a 180.1 s overload and a < 10 ms short circuit.

Inside this IEC 60898-1 1P 230 V / 50 Hz C16 (6 kA) cutaway:

• Pos 1 — Rated load (1.00× = 16.0 A RMS): 1.02 W Joule heating bends the 4.0 mΩ Fe-36Ni / Ni-Mn-Fe bimetal to δ = 0.71 mm (ΔT = 51.2 K), safely below the 1.35 mm trip bar. Solenoid pull is 0.03 N avg vs. the 1.50 N spring.

• Pos 2 — Thermal overload (1.45× = 23.2 A RMS, ~39× faster): Joule power reaches 2.15 W. Coupled to the housing (effective τ = 104 s, heat capacity 2.08 J/K), deflection hits 1.35 mm (ΔT = 97.7 K) in 180.1 s warm (247.2 s cold). At 1.30× (20.8 A), current stays inside the IEC 1.13–1.45× tolerance band.

• Pos 3 — Magnetic short circuit (10.0× = 160 A RMS / 226.3 A peak, 250× slower): A fresh cold test sends 1,600 At through the 10-turn coil (Ø6.0 mm core, 4.0 mm gap). Peak flux hits 0.71 T and force leaps to 2.84 N avg (5.68 N peak). Under adiabatic heating (0.50 J/K), the bimetal rises just +0.82 K (0.01 mm) before the arc jumps to the lower arc runner—bypassing the strip—and splits across 11 plates (12 gaps × 20–30 V = 240–360 V, above 325.3 V peak with column drops).

Unlike a single-use gG fuse with a smooth melting curve, a Type C breaker adds a sharp 5×–10× magnetic knee and resets after clearing.

Calibrated Real-World Design (IEC 60898-1; illustrative internal geometry). Audio is illustrative sonification.

Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #ElectricalEngineering #CircuitBreaker #Switchgear #MCB #IEC60898 #ShortCircuit #OverloadProtection #PowerSystems #ElectricalProtection #DINRail #BimetalStrip #Solenoid #Electromagnetism #ArcChute #LowVoltage #ControlPanel #EngineeringSimulation #CADCutaway #PhysicsSimulation #MechanicalEngineering #EngineeringEducation #STEM
```
**Pinned comment**
```text
Honest debate: on a short-circuit fault, do you trust a resettable C-curve MCB or a single-use gG fuse more? ⚡🔥 Drop your take 👇
```

**Cover text:**
```text
C16 Breaker: Slow Overload vs. Instant Snap
```

**Alt text:**
```text
Technical cutaway diagram of a generic IEC 60898-1 C16 DIN-rail thermal-magnetic circuit breaker comparing slow 1.45× bimetal bending over 180.1 s against an instantaneous 10× solenoid hammer strike, 11-plate arc chute splitting into 12 sub-arcs, and a synchronized log-log time-current curve.
```
---

## Technical Parameters (GitHub)

**Modeling Mode Declaration:** **Calibrated Real-World Design.** Electrical ratings, conventional thermal bands, and Type C magnetic limits are anchored 1:1 to **IEC 60898-1** (1P, $230\text{ V} / 50\text{ Hz}$, C16, $I_{cn} = 6\text{ kA}$, reference ambient $30.0\,^\circ\text{C}$). Internal bimetal dimensions, solenoid geometry, contact carrier kinematics, and splitter-plate spacing are representative and **illustrative** for clear cross-sectional visualization. Zero manufacturer names, trademarks, or proprietary series are used.

**Dual Time-Scale Note:** Because thermal overloads unfold over minutes while magnetic short-circuit clearing completes in milliseconds, the $14.0\text{ s}$ cycle applies two explicit time-warping regimes:
- **Pos 2 (Thermal Overload, $3.6\text{–}8.2\text{ s}$):** **`~39× faster`** window average compressing the $180.1\text{ s}$ warm trip sequence into the $4.6\text{ s}$ phase (heating ramp $3.6\text{–}7.2\text{ s}$ runs at $\approx 50\times$ real speed).
- **Pos 3 (Magnetic Short Circuit, $8.2\text{–}10.7\text{ s}$):** **`250× slower`** expansion mapping $0.0\text{–}10.0\text{ ms}$ of real fault time across $2.5\text{ s}$ of animation (fresh cold $30.0\,^\circ\text{C}$ test cut).

### Governing Equations

1. **Timoshenko Bimetal Tip Deflection** (cantilever, $L = 32.0\text{ mm}$, $h = 1.0\text{ mm}$, $\Delta\alpha = 18.0 \times 10^{-6}\text{ K}^{-1}$):
   $$\delta = \frac{3}{4}\,\Delta\alpha\,\Delta T\,\frac{L^2}{h} = 0.013824\,\Delta T \quad [\text{mm}]$$

2. **Joule Heating & First-Order Thermal Balance:**
   $$P_J = I_{\text{rms}}^2\,R_{\text{bim}}, \qquad \Delta T_{\text{ss}} = \frac{P_J}{G_{\text{th}}}$$

3. **Two Distinct Thermal Regimes (never mixed):**
   - **Adiabatic Bare-Strip Short-Circuit Regime** ($10\times = 160.0\text{ A}_{\text{rms}}$, $t = 4.0\text{ ms}$):
     $$C_{\text{th,strip}} = 0.50\text{ J/K}, \qquad \Delta T_{\text{SC}} = \frac{I_{\text{rms}}^2\,R_{\text{bim}}\,\Delta t}{C_{\text{th,strip}}} = \frac{(160.0)^2 (0.004)(0.004)}{0.50} = +0.82\text{ K} \quad (\delta \approx +0.01\text{ mm})$$
   - **Coupled Enclosure Overload Regime** ($G_{\text{th}} = 0.020\text{ W/K}$):
     $$\tau_{\text{eff}} = 104.0\text{ s}, \qquad C_{\text{th,eff}} = \tau_{\text{eff}}\,G_{\text{th}} = 2.08\text{ J/K}$$
     $$t_{\text{trip}} = -\tau_{\text{eff}}\,\ln\!\left(\frac{\Delta T_{\text{ss}} - \Delta T_{\text{trip}}}{\Delta T_{\text{ss}} - \Delta T_0}\right)$$

4. **Solenoid Electromagnetic Pull Force** ($N = 10$, $\varnothing 6.0\text{ mm}$ core, $A_c = 2.827 \times 10^{-5}\text{ m}^2$, $g = 4.0\text{ mm}$):
   $$F_{\text{avg}} = \frac{\mu_0\,A_c\,(N I_{\text{rms}})^2}{2 g^2} = k_F\,I_{\text{rms}}^2, \qquad F_{\text{pk}} = 2\,F_{\text{avg}}$$
   with $k_F = 1.110 \times 10^{-4}\text{ N/A}^2$ and return spring preload $F_{\text{spring}} = 1.50\text{ N}$.

5. **Air-Gap Magnetic Flux Density** (at $10\times = 160.0\text{ A}_{\text{rms}}$, $NI = 1{,}600\text{ At}$):
   $$B_{\text{rms}} = \frac{\mu_0\,N I_{\text{rms}}}{g} = 0.50\text{ T}, \qquad B_{\text{pk}} = \sqrt{2}\,B_{\text{rms}} = 0.71\text{ T}$$

6. **Arc Chute Splitter-Plate Voltage** ($11$ ferromagnetic plates $\Rightarrow$ $12$ series air gaps):
   $$V_{\text{arc}} = 12 \times (20\text{–}30\text{ V}) = 240\text{–}360\text{ V} \quad (V_{\text{arc,nom}} = 300\text{ V};\text{ exceeds } U_{\text{pk}} = 325.3\text{ V with column drops})$$

### Complete Parameter Table (Synced 1:1 with `const CFG`)

| Group | `CFG` Key / Symbol | Value | Notes |
| --- | --- | --- | --- |
| Identity | `episodeCode` / `format` / `lang` | `LAB-034-02` / `9x16` / `en` | `1080×1920 px`, `exportFilename`: `LAB-034-02_9x16_en.mp4` |
| Cycle & Timing | `duration` / `holdTimes` | `14.0 s` / `[1.8, 6.2, 9.8] s` | `840` frames @ `60 fps`; keys `[1]`, `[2]`, `[3]` |
| Phase Windows | `tLoadEnd` / `tThermHeatEnd` / `tThermEnd` | `3.6 s` / `7.2 s` / `8.2 s` | Pos 1 (`0–3.6 s`); Pos 2 (`3.6–8.2 s`, `~39× faster`) |
| Phase Windows | `tMagActiveEnd` / `tMagEnd` / reset | `10.7 s` / `12.5 s` / `12.5–14.0 s` | Pos 3 (`8.2–10.7 s`, `250× slower`); latch closes at `13.73 s` |
| Electrical Ratings | `uRatedV` / `uPeakV` / `freqHz` | `230.0 V` / `325.3 V` / `50.0 Hz` | 1P AC ($230.0\sqrt{2}\text{ V}_{\text{pk}}$) |
| Electrical Ratings | `iRatedA` / `iCnA` / `tRefC` | `16.0 A` / `6,000 A` (`6 kA`) / `30.0 °C` | IEC 60898-1 rated current, breaking capacity, reference temp. |
| Trip Bands | `mInt` / `mMid` / `mIt` | `1.13×` (`18.1 A`) / `1.30×` (`20.8 A`) / `1.45×` (`23.2 A`) | Non-trip ($>1\text{ h}$), tolerance band, trip ($\le 1\text{ h}$) |
| Trip Bands | `mMagMin` / `mMagMax` | `5.0×` (`80.0 A`) / `10.0×` (`160.0 A` RMS) | Type C hold / guaranteed trip $<0.1\text{ s}$ (`226.3 A` pk) |
| Bimetal Geometry | `bimLenM` / `bimWidthM` / `bimThickM` | `32.0 mm` / `4.0 mm` / `1.0 mm` | Dual-alloy Fe-36Ni / Ni-Mn-Fe (illustrative) |
| Bimetal Props | `rBimOhm` / `dAlphaPerK` / `gThWPerK` | `4.0 mΩ` / `18.0×10⁻⁶ K⁻¹` / `0.020 W/K` | Effective steady-state conductance to ambient |
| Bimetal Trip | `deltaTripMm` / `deltaCoeffMmPerK` | `1.35 mm` / `0.013824 mm/K` | $\Delta T_{\text{trip}} = 97.7\text{ K}$; asymptote `1.381×` (`22.1 A`) |
| Thermal Regimes | `cThStripAdiabaticJPerK` | `0.50 J/K` | Bare-strip adiabatic short circuit (`+0.82 K` in `4 ms`) |
| Thermal Regimes | `tauEffSec` / `cThEffJPerK` | `104.0 s` / `2.08 J/K` | Overload regime coupled to molded enclosure |
| Trip Checkpoints | `tTrip145WarmSec` / `tTrip145From113Sec` | `180.1 s` / `150.0 s` | Warm start (`51.2 K → 97.7 K`) / from `1.13×` preheat |
| Trip Checkpoints | `tTrip145ColdSec` / `tTrip255ColdSec` / `tTrip500ColdSec` | `247.2 s` / `36.1 s` / `8.3 s` | Cold-start checks (`2.55×` verifies IEC `1–60 s` band) |
| Solenoid | `solTurns` / `solCoreDiamM` / `solCoreAreaM2` | `10` / `Ø6.0 mm` / `2.827×10⁻⁵ m²` | Illustrative coil and soft-iron pole geometry |
| Solenoid | `solAirGapM` / `fSpringN` / `solStrokeMm` | `4.0 mm` / `1.50 N` / `3.0 mm` | Return spring preload and hammer stroke |
| Solenoid | `solTripTimeMs` / `kForceNPerA2` | `4.0 ms` / `1.110×10⁻⁴ N/A²` | Plunger clears latch/contacts in `~4 ms` (`< 10 ms` total) |
| Arc Chute | `splitterPlates` / `arcGaps` | `11` plates / `12` gaps | Ferromagnetic plates in slotted melamine cheeks |
| Arc Chute | `vPerGapMin` / `vPerGapMax` / `vArcNom` | `20.0 V` / `30.0 V` / `300.0 V` | Total plate drop `240–360 V` (+ column drops `> 325.3 V` pk) |
| TCC Plot Axes | `tccMinMult`..`tccMaxMult` / `tccMinSec`..`tccMaxSec` | `0.9×–55.0×` / `0.005–7,200 s` | Log-log axes displaying `10 ms` to `1 h` (`3,600 s`) |

### Operating Point Verification

| Case | $I_{\text{rms}}$ | $P_J$ (strip) | $\Delta T$ | $\delta$ | $NI$ | $F_{\text{avg}}$ / $F_{\text{pk}}$ | $B_{\text{pk}}$ | Outcome |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `1.00×` Rated | `16.0 A` | `1.02 W` | `51.2 K` (ss) | `0.71 mm` | `160 At` | `0.03 N` / `0.06 N` | `0.07 T` | Continuous ON |
| `1.30×` Tolerance | `20.8 A` | `1.73 W` | `86.5 K` (ss) | `1.20 mm` | `208 At` | `0.05 N` / `0.10 N` | `0.09 T` | Inside IEC band (no model trip) |
| `1.45×` Overload | `23.2 A` | `2.15 W` | `97.7 K` trip (`107.6 K` ss) | `1.35 mm` trip (`1.49 mm` peak) | `232 At` | `0.06 N` / `0.12 N` | `0.10 T` | Thermal trip (`180.1 s` warm) |
| `5.0×` Mag. Hold | `80.0 A` | `25.6 W` | Thermal (`8.3 s` cold) | — | `800 At` | `0.71 N` / `1.42 N` | `0.36 T` | Below `1.50 N` spring preload |
| `10.0×` Short Ckt. | `160.0 A` (`226.3 A` pk) | `102.4 W` (pre-bypass) | `+0.82 K` (4 ms adiab.) | `+0.01 mm` | `1,600 At` | `2.84 N` / `5.68 N` | `0.71 T` | Magnetic trip + chute (`< 10 ms`) |

### IEC 60898-1 Magnetic Tripping Curves (Contrast)
All three curves share the same conventional thermal band ($I_{nt} = 1.13\,I_n$ non-tripping $>1\text{ h}$, $I_t = 1.45\,I_n$ tripping $\le 1\text{ h}$), differing only in their instantaneous magnetic pickup range:
- **Type B ($3\text{–}5\times I_n$):** Low-inrush resistive loads, lighting, and long branch runs requiring low fault-loop impedance pickup.
- **Type C ($5\text{–}10\times I_n$, *modeled here*):** General commercial and residential circuits with moderate inductive inrush.
- **Type D ($10\text{–}20\times I_n$):** High-inrush inductive loads such as transformers, motors, and heavy switched power supplies.

### Why a gG Fuse Differs
A **gG fuse** relies on a single sacrificial fusible element embedded in arc-quenching sand. It operates with a smooth inverse-time ($I^2 t$) melting curve—offering **no magnetic instantaneous knee**—and is strictly **single-use** (requiring cartridge replacement after clearing). The dashed `gG fuse` curve plotted in Band 5 is a qualitative, illustrative reference only.

### Bimetal Bypass via the Lower Arc Runner
During normal closed operation, current flows `L1 IN → bimetal (4.0 mΩ) → braided shunt → moving arm → fixed contact → solenoid (10 turns) → L2 OUT`. In Pos 3, once the contacts separate and the arc transfers onto the upper and lower copper arc runners ($t_{\text{real}} \approx 5.0\text{ ms}$), fault current commutates to `L1 IN → upper runner → 11 plates (12 sub-arcs) → lower runner → fixed contact block → solenoid → L2 OUT`. This completely bypasses the bimetal strip and flexible shunt ($I_{\text{bim}} \to 0\text{ A}$), preventing destructive thermal runaway in the thin strip during high-energy short circuits.

### Illustrative Audio Sonification
Synthesized deterministically via Web Audio API (`mulberry32` noise buffer, live and offline `48 kHz` stereo AAC-LC render): a `50 Hz / 100 Hz` magnetostrictive hum scaled to RMS current, a `1.8 kHz` bandpass thermal warming hiss during Pos 2, `1.65–3.1 kHz` bandpass arc crackle scaled by arc intensity and mode, and discrete edge-triggered mechanical detents for latch release, plunger strike, chute transfer, clearing, and toggle reset. Audio levels are **illustrative sonification only**, not calibrated dBA acoustic measurements.

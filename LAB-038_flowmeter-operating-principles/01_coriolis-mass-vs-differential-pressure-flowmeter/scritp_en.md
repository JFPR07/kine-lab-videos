# LAB-038-01 — Coriolis Mass Flowmeter vs. Venturi Differential-Pressure Meter
**Series:** Flowmeter Operating Principles (1/3) | **Format:** `9:16` (`1080×1920`, `14.0 s`, `840 frames @ 60 fps`) | **Language:** EN  
**Mode:** Calibrated Real-World Design (`ASME B36.10 DN100 Sch 40`, `ISO 5167-4:2022`, `ISO 10790`) | **Channel:** KINE lab | by KINETIA (`@kinelab.kinetia`)

---

## YouTube Shorts (9:16, ≤ 60 s)

**Title**
```text
Coriolis vs. Venturi: The +12.6% Density Trap in Mass Flow
```

**Description**
```text
Same 32.0 kg/s flowing through a single DN100 pipe — so why does a Venturi meter falsely jump +12.6% while a Coriolis meter stays dead-locked? Across a 14.0 s cycle (1080×1920, 60 fps, 840 frames; 85× slower with tube twist exaggerated), this CAD cutaway runs an ISO 10790 dual U-tube Coriolis mass flowmeter and an ISO 5167-4:2022 machined Venturi in series on an ASME B36.10 DN100 (4 in) Sch 40 line at 400.0 kPa abs and 25.0 °C.

• Geometry & Fluids: The carbon-steel line (OD = 114.3 mm, wall = 6.02 mm, D₁ = 102.26 mm, A₁ = 8.2130×10⁻³ m²) feeds twin 316L Coriolis U-tubes (d = 62.0 mm, t = 2.0 mm, 0D straight run, FCF = 1.00 kg/(s·µs)) in series with a 316L convergent Venturi (60.0 mm throat, β = 0.5867, 21°/12°, ~5D straight run, C = 0.995, Kv = 55,687 m⁻⁴, 12% ΔP permanent loss assumed). Fresh water (997.0 kg/m³) switches miscibly to methanol (787.0 kg/m³), while Reynolds number stays inside the valid ISO 5167-4 window (Re = 2.24×10⁵–7.34×10⁵) with zero cavitation (minimum throat pressure Pt = 327.5 kPa abs >> 16.9 kPa abs methanol vapor pressure).

• Pos 1 — Water at 16.0 kg/s (0.0–3.2 s, [1] at t = 1.8 s): At Q = 57.8 m³/h (v₁ = 1.95 m/s, vt = 5.68 m/s), Coriolis measures Δt = 16.0 µs (1.00×, Δφ = 0.49°) at f₀ = 85.00 Hz, and Venturi reads ΔP = 14.30 kPa (1.00×, 1.72 kPa permanent loss). Both report 16.00 kg/s.

• Pos 2 — Water Doubled to 32.0 kg/s (4.6–7.8 s, [2] at t = 6.2 s): At Q = 115.5 m³/h (v₁ = 3.91 m/s, vt = 11.35 m/s), Coriolis phase shift scales linearly to Δt = 32.0 µs (2.00×, Δφ = 0.98°), while Venturi ΔP climbs quadratically to 57.20 kPa (4.00×, 6.86 kPa loss). Both still report an exact 32.00 kg/s.

• Pos 3 — Methanol at Fixed 32.0 kg/s: The +12.6% Density Trap (9.2–12.6 s, [3] at t = 10.9 s): Switching to lighter methanol (787.0 kg/m³) at the exact same mass flow pushes volumetric flow +26.7% higher to Q = 146.4 m³/h (v₁ = 4.95 m/s, vt = 14.38 m/s). Coriolis holds Δt locked at 32.0 µs (2.00×) while its tube resonance climbs +5.52% (85.00 → 89.69 Hz, Δφ = 1.03°), detecting the density drop directly. Meanwhile, Venturi ΔP surges +26.7% to 72.46 kPa (5.07×, 8.69 kPa loss) — causing a fixed-density DP transmitter (calibrated to 997 kg/m³) to falsely report 36.02 kg/s, a +12.6% (+14.5 t/h) phantom mass error.

• Engineering Trade-off: A Venturi isn't stuck at volumetric reading — pairing it with an inline densitometer or live P–T compensation recovers true mass flow at lower capex and low permanent loss (~12% of ΔP assumed here). Coriolis eliminates straight runs (0D vs. ~5D) and delivers direct mass + density simultaneously at higher upfront cost.

Calibrated real-world design (ASME B36.10 DN100 Sch 40, ISO 5167-4:2022, ISO 10790; zero commercial brands; 85× slower · tube twist exaggerated for clarity) · 14.0 s cycle — subscribe to KINE lab | by KINETIA (@kinelab.kinetia) for more engineering & physics simulations.

#Shorts #Engineering #KINElab #Flowmeter #Coriolis #Venturi #ProcessEngineering #FluidMechanics
```

**Tags**
```text
Coriolis flowmeter, Venturi flowmeter, mass flow measurement, differential pressure flowmeter, ISO 5167-4, ISO 10790, density compensation, process engineering, flowmeter calibration, DN100 pipeline, chemical engineering
```

**Pinned comment**
```text
Without swapping this Venturi for a Coriolis meter, how would you compensate that +12.6% (+14.5 t/h) mass error in the plant when switching from water (997 kg/m³) to methanol (787 kg/m³) — inline densitometer, P-T lookup, or analyzer tie-in — and how does permanent pressure loss (~12% of ΔP) weigh into your call?
```

---

## Instagram Reels (9:16)

**Caption**
```text
Same 32.0 kg/s in one DN100 pipe — why does a Venturi jump +12.6% while a Coriolis stays locked?

Put an ISO 10790 dual U-tube Coriolis and an ISO 5167-4:2022 Venturi (β = 0.5867, 60.0 mm throat) in series on an ASME B36.10 DN100 Sch 40 line at 400.0 kPa abs and 25.0 °C:

• Pos 1 — Water (997 kg/m³), 16.0 kg/s (57.8 m³/h): Coriolis Δt = 16.0 µs (f₀ = 85.00 Hz) | Venturi ΔP = 14.30 kPa | Both read 16.00 kg/s.
• Pos 2 — Water doubled to 32.0 kg/s (115.5 m³/h): Coriolis doubles linearly to 32.0 µs (2.00×) | Venturi jumps quadratically to 57.20 kPa (4.00×) | Both read 32.00 kg/s.
• Pos 3 — Miscible switch to methanol (787 kg/m³) at fixed 32.0 kg/s (146.4 m³/h, +26.7% vol flow): Coriolis holds Δt = 32.0 µs (2.00×) while f₀ climbs +5.52% to 89.69 Hz, sensing the density drop directly. Venturi ΔP surges +26.7% to 72.46 kPa (5.07×) — so a fixed-density DP transmitter over-reads 36.02 kg/s (+12.6% / +14.5 t/h phantom error).

Visual note: 85× slower · tube twist exaggerated for clarity. A Venturi paired with an inline densitometer or P-T compensation recovers true mass flow at lower capex and low permanent loss (~12% of ΔP assumed here).

Which meter wins on your line — 0D Coriolis accuracy or low-loss Venturi + density compensation?

Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #Engineering #ProcessEngineering #ChemicalEngineering #Flowmeter #Coriolis #Venturi #MassFlow #DifferentialPressure #FluidMechanics #Instrumentation #AutomationEngineering #IndustrialEngineering #ISO5167 #ISO10790 #ASME #PipelineEngineering #FlowMeasurement #ControlEngineering #MechanicalEngineering #STEM #Physics #Simulation
```
**Pinned comment**
```text
Same 32.0 kg/s — yet switching water to methanol makes a Venturi over-read by +12.6% (+14.5 t/h) while Coriolis stays locked 📊💧 In your plant, which call wins: pay up for 0D Coriolis accuracy, or keep the Venturi + add inline density compensation? 👇
```

**Cover text**
```text
Same Mass Flow: Why Venturi Reads +12.6%
```

**Alt text**
```text
Clean CAD technical animation on a white background comparing a dual U-tube Coriolis mass flowmeter in a cutaway matte-gray 316L housing against an ISO 5167-4:2022 Venturi meter on a DN100 pipeline, showing locked 32.0 µs Coriolis phase shift versus a +26.7% Venturi differential-pressure spike and +12.6% mass error when water switches to methanol at 32.0 kg/s.
```
---

## Technical Parameters (GitHub)

### Modeling Mode & Declared Assumptions

* **Mode:** **Calibrated Real-World Design** anchored 1:1 to `ASME B36.10` (`DN100` / 4 in Sch 40), `ISO 5167-4:2022` (machined convergent classical Venturi), and `ISO 10790` (Coriolis dual U-tube mass meter), using generic nomenclature with zero manufacturer names or commercial trademarks.
* **Three explicitly declared assumptions:**
  1. **Coriolis calibration factor:** $\mathrm{FCF} = 1.00\ \mathrm{kg/(s\cdot\mu s)}$ (linear sensitivity $\Delta t = \dot{m}/\mathrm{FCF}$).
  2. **Natural resonance frequency in water:** $f_{0,w} = 85.00\ \mathrm{Hz}$ ($T_w = 11.765\ \mathrm{ms}$), yielding empty-tube frequency $f_{0,\text{empty}} = 118.26\ \mathrm{Hz}$ ($T_0 = 8.456\ \mathrm{ms}$) for twin 316L tubes ($\rho_s = 8{,}000\ \mathrm{kg/m^3}$, $d_c = 62.0\ \mathrm{mm}$, $t_c = 2.0\ \mathrm{mm}$).
  3. **Venturi permanent pressure loss:** $f_{\text{loss}} = 12\%$ of measured differential pressure ($\Delta\omega = 0.12\,\Delta P$), with discharge coefficient $C = 0.995$ and incompressible liquid expansibility $\varepsilon = 1.000$.
* **Visual scale note:** Displayed **`"85× slower · twist exaggerated"`** — the $85.00 \to 89.69\ \mathrm{Hz}$ tube oscillation is slowed to $1.00 \to 1.055\ \mathrm{Hz}$ inside the $14.0\ \mathrm{s}$ deterministic loop, and tube torsional twist is exaggerated for visual clarity. The final visual uses a matte neutral-gray palette, dual overview zoom reticles over both meters, and a cutaway 316L secondary containment housing around the Coriolis U-tubes.
* **Audio / sonification note (illustrative):** Procedural Web Audio API synthesis maps Coriolis tube frequency $f_0 = 85.00 \to 89.69\ \mathrm{Hz}$ onto a low-passed triangle wave at $170.0 \to 179.4\ \mathrm{Hz}$ (`+5.52%` pitch step during the methanol switch), paired with bandpass-filtered white noise (`480–1,200 Hz`, $Q = 1.1$) scaled to Venturi throat velocity $v_t = 5.68 \to 14.38\ \mathrm{m/s}$.

### Governing Equations

1. **Coriolis Force & Phase Shift (ISO 10790):**
   $$\vec{F}_c = -2\,m\,(\vec{\omega} \times \vec{v})$$
   Opposite Coriolis forces on inlet and outlet U-tube legs introduce a phase lag $\Delta\phi$ and time delay $\Delta t$ strictly proportional to true mass flow $\dot{m}$ (independent of $\rho$):
   $$\Delta t = \frac{\Delta\phi}{2\pi f_0} = \frac{\dot{m}}{\mathrm{FCF}}$$
   Notice that at constant $\dot{m} = 32.0\ \mathrm{kg/s}$, $\Delta t$ stays locked at $32.0\ \mu\mathrm{s}$ while $\Delta\phi = 360^\circ f_0 \Delta t$ shifts from $0.98^\circ$ (water, $85.00\ \mathrm{Hz}$) to $1.03^\circ$ (methanol, $89.69\ \mathrm{Hz}$).

2. **Density Measurement via Tube Resonance:**
   $$f_0 = \frac{1}{2\pi}\sqrt{\frac{k}{\lambda_{\text{steel}} + \rho A_c}} \implies \rho(T) = A\,T^2 + B \quad \left(T = \frac{1}{f_0},\; T_0 = \frac{1}{f_{0,\text{empty}}}\right)$$
   Exact verification against `const CFG`:
   $$\frac{T_w^2 - T_0^2}{T_m^2 - T_0^2} = \frac{(11.765\ \mathrm{ms})^2 - (8.456\ \mathrm{ms})^2}{(11.150\ \mathrm{ms})^2 - (8.456\ \mathrm{ms})^2} = \frac{66.90\ \mathrm{ms}^2}{52.81\ \mathrm{ms}^2} = 1.2668 = \frac{997.0}{787.0} = \frac{\rho_w}{\rho_m}$$

3. **Venturi Differential Pressure (ISO 5167-4:2022):**
   $$\dot{m} = \frac{C}{\sqrt{1 - \beta^4}}\,\varepsilon\,A_t\,\sqrt{2\,\rho\,\Delta P} = C\,E\,\varepsilon\,A_t\,\sqrt{2\,\rho\,\Delta P}$$
   $$\Delta P = K_v\,\frac{\dot{m}^2}{\rho}, \qquad K_v = \frac{1 - \beta^4}{2\,C^2\,A_t^2} = \frac{1 - 0.5867^4}{2\,(0.995)^2\,(2.8274\times 10^{-3}\ \mathrm{m^2})^2} = 55{,}687\ \mathrm{m}^{-4}$$
   $$\Delta\omega = f_{\text{loss}}\,\Delta P = 0.12\,\Delta P$$

4. **Fixed-Density Calibration Error (Density Trap):**
   $$\dot{m}_{\mathrm{DP}} = \dot{m}\sqrt{\frac{\rho_{\mathrm{cal}}}{\rho}} = 32.0\sqrt{\frac{997.0}{787.0}} = 36.02\ \mathrm{kg/s}\;\;(129.7\ \mathrm{t/h})$$
   $$\text{Error}_{\dot{m}} = \sqrt{\frac{\rho_{\mathrm{cal}}}{\rho}} - 1 = +12.6\% \quad (+14.5\ \mathrm{t/h}), \qquad \text{Error}_{\Delta P} = \frac{\rho_{\mathrm{cal}}}{\rho} - 1 = +26.7\%\;\;(57.20 \to 72.46\ \mathrm{kPa})$$

5. **Reynolds Number & Cavitation Margin:**
   $$\mathrm{Re}_D = \frac{4\,\dot{m}}{\pi\,D_1\,\mu} \in [2.24\times 10^5,\; 7.34\times 10^5] \subset [2\times 10^5,\; 1\times 10^6]\;\;(\text{ISO 5167-4:2022 valid window})$$
   $$P_t = P_1 - \Delta P \ge 400.0 - 72.46 = 327.5\ \mathrm{kPa\ abs} \gg P_{v,\mathrm{CH_3OH}} = 16.9\ \mathrm{kPa\ abs}$$
   Minimum margin above methanol vapor pressure at Pos 3 is $310.6\ \mathrm{kPa}$ (no flashing or cavitation anywhere in the cycle).

### Configuration & Constants Table (Synchronized 1:1 with `const CFG`)

| Group | Symbol / Key | Value | Notes |
| --- | --- | --- | --- |
| **Episode / Cycle** | `episodeCode` / `duration` | `LAB-038-01` / `14.0 s` | `840 frames @ 60 fps`, `format: "9x16"`, `lang: "en"` |
| **Hold Timestamps** | `holdTimes` (`[1]`, `[2]`, `[3]`) | `1.8 s`, `6.2 s`, `10.9 s` | Ramps: `3.2–4.6 s` (1→2), `7.8–9.2 s` (2→3), `12.6–14.0 s` (reset) |
| **Chart Bounds** | `gx`, `gy`, `gw`, `gh` / `yLeftMax` | `192`, `1380`, `696`, `335` / `5.5×` | `yTicks: [0, 1, 2, 3, 4, 5]`, normalized to Pos 1 |
| **Pipe (ASME B36.10)** | `OD` / `t_wall` / `D1` / `A1` | `114.3 mm` / `6.02 mm` / `102.26 mm` / `8.2130×10⁻³ m²` | DN100 (4 in) Sch 40; inlet `P1_kPa = 400.0 kPa abs` (~3.0 bar(g)) |
| **Water (25.0 °C)** | `rhoW` / `muW` / `pvW_kPa` | `997.0 kg/m³` / `0.890 mPa·s` / `3.17 kPa abs` | `rhoCal = 997.0 kg/m³` (fixed DP reference) |
| **Methanol (25.0 °C)** | `rhoM` / `muM` / `pvM_kPa` | `787.0 kg/m³` / `0.543 mPa·s` / `16.9 kPa abs` | Miscible product switch at fixed `32.0 kg/s` |
| **Venturi (ISO 5167-4:2022)** | `dThroat` / `At` / `β` / `β⁴` / `E` | `60.0 mm` / `2.8274×10⁻³ m²` / `0.5867` / `0.1185` / `1.0651` | 316L, 21° conv / 12° div, ~5D straight run |
| **Venturi Coeffs** | `C_vent` / `eps_vent` / `Kv` / `fLoss` | `0.995` / `1.000` / `55,687 m⁻⁴` / `0.12` | Permanent loss = 12% of ΔP (assumed) |
| **Coriolis (ISO 10790)** | `dCor` / `tCor` / `Ac` / `2Ac` | `62.0 mm` / `2.0 mm` / `3.0191×10⁻³ m²` / `6.0381×10⁻³ m²` | Twin U-tube 316L (OD 66.0 mm), `rhoSteel = 8,000 kg/m³`, 0D straight run |
| **Coriolis Linear Mass** | `λ_steel` / `λ_tot,w` / `λ_tot,m` | `3.217` / `6.227` / `5.593 kg/m` | Per-tube steel + fluid mass |
| **Coriolis Resonance** | `FCF` / `f0W` / `f0Empty` / `f0M` | `1.00 kg/(s·µs)` / `85.00 Hz` / `118.26 Hz` / `89.69 Hz` | `T0 = 8.456 ms`, `Tw = 11.765 ms`, `Tm = 11.150 ms` (`+4.69 Hz` / `+5.52%`) |

### Exact Operating States Across the 14.0 s Cycle

| Parameter | Pos 1 (`0.0–3.2 s`, `[1] = 1.8 s`) | Pos 2 (`4.6–7.8 s`, `[2] = 6.2 s`) | Pos 3 (`9.2–12.6 s`, `[3] = 10.9 s`) |
| --- | --- | --- | --- |
| **Fluid / Density `ρ`** | H₂O / `997.0 kg/m³` | H₂O / `997.0 kg/m³` | CH₃OH / `787.0 kg/m³` |
| **True Mass Flow `ṁ`** | `16.0 kg/s` (`57.6 t/h`) | `32.0 kg/s` (`115.2 t/h`) | `32.0 kg/s` (`115.2 t/h`) |
| **Volumetric Flow `Q`** | `57.8 m³/h` | `115.5 m³/h` | `146.4 m³/h` (`+26.7%`) |
| **Velocities `v₁` / `v_t` / `v_c`** | `1.95` / `5.68` / `2.66 m/s` | `3.91` / `11.35` / `5.32 m/s` | `4.95` / `14.38` / `6.73 m/s` |
| **Reynolds Number `Re_D`** | `2.24×10⁵` | `4.48×10⁵` | `7.34×10⁵` |
| **Coriolis `Δt` / Ratio / `Δφ`** | `16.0 µs` / `1.00×` / `0.49°` | `32.0 µs` / `2.00×` / `0.98°` | `32.0 µs` / `2.00×` / `1.03°` |
| **Coriolis Frequency `f₀`** | `85.00 Hz` | `85.00 Hz` | `89.69 Hz` (`+5.52%`) |
| **Venturi `ΔP` / Ratio** | `14.30 kPa` / `1.00×` | `57.20 kPa` / `4.00×` | `72.46 kPa` / `5.07×` (`+26.7%` vs Pos 2) |
| **Throat Pressure `P_t`** | `385.7 kPa abs` | `342.8 kPa abs` | `327.5 kPa abs` (`>> 16.9 kPa` `P_v`) |
| **Permanent Loss `Δω` (12%)** | `1.72 kPa` | `6.86 kPa` | `8.69 kPa` |
| **Fixed-ρ DP Reading `ṁ_DP`** | `16.00 kg/s` (`0.0%`) | `32.00 kg/s` (`0.0%`) | `36.02 kg/s` (`+12.6%` / `+14.5 t/h`) |

### Engineering Trade-off (Balanced Field Selection)

A Venturi meter is not inherently limited to volumetric reading: **paired with an inline densitometer or live pressure–temperature (P–T) density compensation**, an ISO 5167-4:2022 Venturi accurately computes true mass flow, generally requires **lower capital expenditure** (especially in larger pipe diameters), handles harsh high-temperature/high-pressure service, and achieves **low permanent pressure loss (~5–20% of ΔP)** compared to an orifice plate. Conversely, a Coriolis meter eliminates upstream straight-run requirements (**0D** vs. **~5D** typical), reports direct mass flow and density simultaneously without external compensation, and offers tighter typical accuracy (**±0.05–0.5%**) — at higher upfront cost, greater weight/envelope, and sizing-dependent pressure drop.

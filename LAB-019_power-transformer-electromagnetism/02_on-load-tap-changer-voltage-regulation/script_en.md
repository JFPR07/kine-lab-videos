# LAB-019-02 — Social Media Copy & Metadata
- **Episode ID:** LAB-019-02
- **Topic:** 50 MVA 3-Phase Oil Transformer — Resistor-Type On-Load Tap Changer (OLTC) & Make-Before-Break Regulation
- **Format:** 1080×1920 (9:16), 60 fps, 12 Mbps, 14.0 s cycle (120× slower time scale)
- **Cover / Thumbnail Frame:** 0:06 – 0:07 (Pos 2: Diverter switch bridging via twin 3.2 Ω resistors highlighted in red, $I_{\text{circ}} = 130\text{ A}$, 0 ms break at star neutral)

---

## YouTube Shorts (Vertical 9:16, ≤ 60 s)

**Title:**
```text
How a 50 MVA Transformer Changes Voltage Under Full Load Without a Blackout
```

**Description:**
```text
When a 115 kV transmission grid sags by −7.5% (from 115.0 kV down to 106.4 kV), secondary output drops from 13.80 kV to 12.77 kV. A resistor-type On-Load Tap Changer (OLTC) restores 13.80 kV output in 45 ms per step with 0 ms current interruption — no blackout, no load break.

Built to IEC 60214 / IEEE C57.131 calibrated engineering parameters:
• Tap Selector preselects the next turn ratio at zero current (1,000 turns at Tap 9 → 925 turns at Tap 3, ΔVφ = 830 V per step).
• Spring-driven Diverter Switch bridges adjacent taps through twin 3.2 Ω transition resistors (Rₜ₁, Rₜ₂), keeping continuous load current flowing to the star neutral while limiting inter-tap circulating current to Iᴄᵢᵣᴄ = 830 V / (2 × 3.2 Ω) = 130 A.
• Make-Before-Break sequence completes in 45 ms — shown 120× slower in calibrated real-world engineering telemetry.

#Shorts #Engineering #KINElab #ElectricalEngineering #PowerTransformer #HighVoltage #Substation #OLTC #PowerGrid #VoltageRegulation
```
**Tags:**
```text
on-load tap changer, OLTC, power transformer, 50 MVA transformer, 115 kV substation, voltage regulation, diverter switch, transition resistor, make before break, electrical engineering, IEC 60214, KINE lab
```

**Pinned comment:**
```text
Why do high-power resistor-type OLTCs split tap selection (off-load) from load switching (diverter switch) instead of moving a single contact directly along the winding?
```
---

## Instagram Reels (Vertical 9:16)

**Caption:**
```text
Changing voltage taps on a live 50 MVA, 115 kV transformer without causing a blackout requires a Make-Before-Break sequence completed in just 45 milliseconds.

When primary grid voltage sags by −7.5% (from 115.0 kV down to 106.4 kV), secondary output drops from 13.80 kV to 12.77 kV. To restore nominal voltage without breaking the 271 A load circuit:
→ The Tap Selector moves first at zero current, preselecting the next turn ratio (from 1,000 turns at Tap 9 down to 925 turns at Tap 3, ΔVφ = 830 V per step).
→ The spring-driven Diverter Switch then bridges adjacent taps through twin 3.2 Ω transition resistors (Rₜ₁, Rₜ₂), keeping continuous load current flowing to the star neutral (0 ms break) while limiting the inter-tap circulating current to Iᴄᵢᵣᴄ = 830 V / (2 × 3.2 Ω) = 130 A.

Shown 120× slower in calibrated real-world engineering telemetry.

Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #ElectricalEngineering #PowerEngineering #HighVoltage #Substation #PowerTransformer #Transformer #GridStability #VoltageRegulation #Electromagnetism #MechanicalDesign #CADAnimation #EngineeringExplained #STEM #IndustrialDesign #PowerGrid #EnergyInfrastructure #Switchgear #PhysicsInAction
```

**Cover text:**
```text
How Live Transformers Change Voltage Without Blackouts
```

**Alt text:**
```text
Technical CAD animation of a 50 MVA 115 kV to 13.8 kV three-phase oil transformer with a circular cutaway lens showing the 3-phase ganged OLTC shaft, spring-cup accumulator, off-load selector arms, diverter switch contacts, twin 3.2 ohm transition resistors highlighted in red, and star neutral connection (0 ms break) restoring 13.80 kV output during a grid voltage sag.
```
---

## Technical Parameters (GitHub Documentation)

**Modeling Mode Declaration:** **Calibrated Real-World Design** (anchored to IEC 60214-1 and IEEE C57.131 standard ratings for a 50 MVA, 115 kV ±10% / 13.8 kV, 60 Hz three-phase oil-immersed power transformer with neutral-end resistor-type OLTC; generic KINE lab technical nomenclature only).

### Governing Equations

1. **Regulated Secondary Line-to-Line Voltage:**
   $$V_2(t) = V_1(t) \cdot \frac{N_2}{N_1(k)}, \qquad N_1(k) = N_{1,\text{nom}} + k \cdot \Delta N_1$$
   where $k \in \{-8, -7, \dots, 0, \dots, +8\}$ is the integer tap index ($k = 0$ corresponds to Tap 9; $k = -6$ corresponds to Tap 3).

2. **Phase Step Voltage Across Adjacent Taps:**
   $$\Delta V_\phi = \Delta u \cdot \frac{V_{1,\text{nom}}}{\sqrt{3}} = 0.0125 \times \frac{115,000\text{ V}}{\sqrt{3}} \approx 830\text{ V}$$

3. **Inter-Tap Circulating Current During Bridging Sub-Step:**
   $$I_{\text{circ}} = \frac{\Delta V_\phi}{R_{t1} + R_{t2}} = \frac{830\text{ V}}{2 \times 3.2\ \Omega} = 129.7\text{ A} \approx 130\text{ A}$$

4. **Three-Phase Primary Load Current at Rated Power:**
   $$I_{\text{load},1} = \frac{S_{\text{rated}}}{\sqrt{3}\,V_1} = \frac{50,000\text{ kVA}}{\sqrt{3} \times 106.375\text{ kV}} \approx 271\text{ A}$$

### Calibrated System Specifications

| Parameter | Symbol | Value | Unit / Standard |
| :--- | :---: | :---: | :--- |
| Rated Three-Phase Apparent Power | $S_{\text{rated}}$ | `50` | MVA (ONAN / ONAF, 60 Hz) |
| Primary Nominal Voltage (HV, Star) | $V_{1,\text{nom}}$ | `115.0` | kV ($\pm 10\%$ regulating range) |
| Primary Grid Sag Voltage ($-7.5\%$) | $V_{1,\text{sag}}$ | `106.4` | kV (`106.375 kV` exact) |
| Secondary Regulated Voltage (LV) | $V_{2,\text{nom}}$ | `13.80` | kV |
| Number of Tap Positions | $N_{\text{taps}}$ | `17` | Tap 1 ($+10\%$) to Tap 17 ($-10\%$) |
| Step Voltage Percentage | $\Delta u$ | `1.25` | % per tap step |
| Step Phase Voltage | $\Delta V_\phi$ | `830` | V per phase |
| Nominal Primary / Secondary Turns | $N_{1,\text{nom}} / N_2$ | `1,000 / 120` | turns (at Tap 9, $k = 0$) |
| Regulated Primary Turns ($k = -6$) | $N_1(-6)$ | `925` | turns (at Tap 3, $-7.5\%$) |
| Transition Resistance per Branch | $R_{t1}, R_{t2}$ | `3.2` | $\Omega$ (non-inductive) |
| Peak Bridging Circulating Current | $I_{\text{circ}}$ | `130` | A (`0 ms` load break) |
| Full-Load Primary Current (at Sag) | $I_{\text{load},1}$ | `271` | A (at `50 MVA`, `106.4 kV`) |
| Diverter Switch Transfer Time | $t_{\text{transfer}}$ | `45` | ms (IEC 60214 Flag Cycle) |
| Simulation Time Scale | — | `120× slower` | `14.0 s` continuous loop (`60 fps`) |

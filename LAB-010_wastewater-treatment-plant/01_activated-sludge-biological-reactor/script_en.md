# LAB-010-01 — Social Media Copy & Metadata

- **Episode ID:** `LAB-010-01`
- **Topic:** Activated-Sludge Wastewater Plant — 6-Stage Municipal Purification & Biomass Recycle
- **Format:** `1080×1920` (9:16), `60 fps`, `12 Mbps`, `14.0 s` cycle (`3,600×` slower time scale)
- **Cover / Thumbnail Frame:** `0:05 – 0:06` (`Pos 2`: `Aeration Bioreactor`, `2.2 mg/L DO`, `MLSS 3,000 mg/L`, `BOD₅ 163 → 12 mg/L`)

---

## YouTube Shorts

### Title
```text
Purifying 50,000 m³/Day of Sewage ⚙️ | Activated-Sludge Reactor & 65% RAS
```

### Description
```text
Purifying 50,000 m³/day of municipal sewage before river discharge: physical settling alone, or an aerated activated-sludge reactor with biomass recycle? ⚙️ Across a 14.0 s cycle (shown 3,600× slower), raw sewage at 250 mg/L BOD₅ and 280 mg/L TSS moves through six staged treatment zones before discharging to a river.

• Preliminary & Primary Clarification (Stages 1–2): A 15 mm bar screen and aerated grit chamber (3 min HRT) trim BOD₅ from 250 to 240 mg/L and TSS from 280 to 250 mg/L, while primary settling (2.0 h HRT) removes 32% of BOD₅ (to 163 mg/L) and 60% of TSS (to 100 mg/L) alongside primary sludge extraction.
• Fine-Bubble Aeration & 65% RAS Recycle (Stages 3–4): Blowers and bottom diffusers hold dissolved oxygen at 2.2 mg/L DO with MLSS at 3,000 mg/L and SRT at 10 days, driving BOD₅ down from 163 to 12 mg/L; the secondary clarifier (3.5 h HRT) polishes TSS to 10 mg/L while a 65% Q return activated sludge (RAS) loop feeds active biomass back to the reactor and WAS purges excess solids.
• UV-C Disinfection & River Outfall (Stages 5–6): A 254 nm UV-C channel (35 mJ/cm², 99.99% kill) precedes a clean river outfall at 8 mg/L BOD₅ (96.8% total BOD₅ removal), 8 mg/L TSS, and 6.5 mg/L DO—well below a < 30 mg/L discharge limit.

Activated-sludge wastewater plant model with calibrated engineering parameters; illustrative reference case only · 14.0 s simulation cycle · 3,600× slower time scale — subscribe to KINE lab | by KINETIA (@kinelab.kinetia) for more engineering & physics simulations.

#KINElab #KINETIA #WastewaterEngineering #EnvironmentalEngineering #CivilEngineering #ActivatedSludge #WaterTreatment #HydraulicEngineering #PhysicsSimulation
```
---

## Instagram Reels

### Caption
```text
Purifying 50,000 m³/day of municipal sewage before river discharge: physical settling alone, or an aerated activated-sludge reactor with biomass recycle? ⚙️ Across a 14.0 s cycle (shown 3,600× slower), raw sewage at 250 mg/L BOD₅ and 280 mg/L TSS moves through six staged treatment zones before discharging to a river.

• Preliminary & Primary Clarification (Stages 1–2): A 15 mm bar screen and aerated grit chamber (3 min HRT) trim BOD₅ from 250 to 240 mg/L and TSS from 280 to 250 mg/L, while primary settling (2.0 h HRT) removes 32% of BOD₅ (to 163 mg/L) and 60% of TSS (to 100 mg/L) alongside primary sludge extraction.
• Fine-Bubble Aeration & 65% RAS Recycle (Stages 3–4): Blowers and bottom diffusers hold dissolved oxygen at 2.2 mg/L DO with MLSS at 3,000 mg/L and SRT at 10 days, driving BOD₅ down from 163 to 12 mg/L; the secondary clarifier (3.5 h HRT) polishes TSS to 10 mg/L while a 65% Q return activated sludge (RAS) loop feeds active biomass back to the reactor and WAS purges excess solids.
• UV-C Disinfection & River Outfall (Stages 5–6): A 254 nm UV-C channel (35 mJ/cm², 99.99% kill) precedes a clean river outfall at 8 mg/L BOD₅ (96.8% total BOD₅ removal), 8 mg/L TSS, and 6.5 mg/L DO—well below a < 30 mg/L discharge limit.

Activated-sludge wastewater plant model with calibrated engineering parameters; illustrative reference case only · 14.0 s simulation cycle · 3,600× slower time scale — KINE lab | by KINETIA.
Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #WastewaterEngineering #EnvironmentalEngineering #CivilEngineering #ActivatedSludge #WaterTreatment #HydraulicEngineering #PhysicsSimulation
```

---

## Technical Parameters & Simulation Notes

### Stage-by-Stage Purification Profile

| Stage | Process / Zone | $\text{BOD}_5$ ($\text{mg/L}$) | $\text{TSS}$ ($\text{mg/L}$) | Key Operating Parameters |
| :---: | :--- | :---: | :---: | :--- |
| **Raw** | Municipal Influent | $250$ | $280$ | Flow $Q = 50{,}000\text{ m}^3/\text{d}$ |
| **1 · Grit** | Bar Screen & Grit Chamber | $240$ | $250$ | $15\text{ mm}$ screen, aerated grit chamber ($\text{HRT} = 3\text{ min}$) |
| **2 · Primary** | Primary Clarifier | $163$ | $100$ | $\text{HRT} = 2.0\text{ h}$, $-32\%$ $\text{BOD}_5$, primary sludge header |
| **3 · Aeration** | Aeration Bioreactor | $12$ | $45$ | $\text{DO} = 2.2\text{ mg/L}$, $\text{MLSS} = 3{,}000\text{ mg/L}$, $\text{SRT} = 10\text{ d}$ |
| **4 · Secondary** | Secondary Clarifier & RAS/WAS | $9$ | $10$ | $\text{HRT} = 3.5\text{ h}$, $65\%\ Q$ RAS return, WAS purge |
| **5–6 · Outfall** | UV-C Disinfection & River Outfall | $8$ | $8$ | $254\text{ nm}$ UV-C ($35\text{ mJ/cm}^2$, $99.99\%$ kill), outfall $\text{DO} = 6.5\text{ mg/L}$ |

### Total Removal Efficiency

$$\eta_{\text{BOD}_5} = \frac{250 - 8}{250} = 96.8\% \quad \text{total removal (limit } < 30\text{ mg/L)}$$

---

## README.md Catalog Row

```markdown
| **LAB-010-01** | Activated-Sludge Wastewater Plant | 6-Stage Purification & 65% RAS Biomass Recycle | [EN](https://jfpr07.github.io/kine-lab-videos/LAB-010_wastewater-treatment-plant/01_activated-sludge-biological-reactor/LAB-010-01_9x16_en.html) | `9:16` |
```

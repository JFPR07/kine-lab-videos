# LAB-019-03 — Buchholz Relay & Thermosiphon Oil Cooling (9:16, EN)

> **Modeling Mode:** Calibrated Real-World Design (IEC 60076-2 / IEC 60296 / EN 50216-2).  
> **Time-Compression Basis:** Hours of ONAN thermal inertia and slow fault-gas generation are time-compressed into a deterministic 14.0 s cycle (840 frames @ 60 fps). No proprietary manufacturer data is used.

---

## YouTube Shorts

**Title:**
```text
How a Buchholz Relay Catches Arcs at 0.95 m/s Oil Surge
```

**Description:**
```text
An oil-immersed ONAN power transformer uses no pump: buoyancy drives natural thermosiphon oil flow from 58 °C / 44 °C up to 76 °C / 54 °C (0.06 → 0.11 m/s). When an internal fault decomposes insulating oil, the Buchholz relay mounted on the rising conservator pipe provides two independent mechanical protections: an upper float detects 200 cm³+ gas build-up (ALARM at 245 cm³ in this cycle), while a lower hinged flap detects sudden oil surge ≥ 0.65 m/s (TRIP at 0.95 m/s). Calibrated to IEC 60076-2 / IEC 60296 / EN 50216-2; time-compressed 14.0 s cycle.
#Shorts #Engineering #KINElab #PowerTransformers #BuchholzRelay #Thermosiphon
```

**Tags:**
```text
Buchholz relay, thermosiphon oil cooling, ONAN transformer, power transformer protection, IEC 60076-2, EN 50216-2, mineral insulating oil, oil surge trip, gas accumulation alarm, electrical engineering, technical animation, telemetry
```

**Pinned comment:**
```text
Why must the pipe connecting the main tank to the conservator rise continuously between 2° and 5° instead of running flat or dipping slightly?
```
---

## Instagram Reels

**Caption:**
```text
No pumps. No fans. Just buoyancy—and two mechanical guards sitting inside a single pipe.

An oil-immersed ONAN power transformer cools itself through natural thermosiphon flow: warm mineral oil rises from the windings, sheds heat across vertical radiator fins, and returns cooler to the bottom of the tank. As top/bottom oil shifts from 58/44 °C (65% load) toward 76/54 °C, natural flow speed climbs from 0.06 m/s to 0.11 m/s.

Inside the rising DN50 pipe between the tank cover and the conservator (2.5° typical, 5° max EN 50216-2 rise), the Buchholz relay responds directly to physical fault signatures:
• Stage 1 — ALARM: Slow thermal or discharge faults release gas bubbles that displace oil at the top dome. Once Vgas reaches 200 cm³ (peaking at 245 cm³ here), the upper float tilts and closes its reed switch.
• Stage 2 — TRIP: A severe internal arc generates a sudden oil/gas surge toward the conservator. Above 0.65 m/s (peaking at 0.95 m/s here), the lower hinged flap deflects and snaps the breaker-trip contact.

Calibrated Real-World Design (IEC 60076-2 / IEC 60296 / EN 50216-2). Hours of thermal inertia and gas build-up are time-compressed into a 14.0 s cycle.

Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #Engineering #PowerTransformer #ElectricalEngineering #HighVoltage #BuchholzRelay #Thermosiphon #Substation #GridProtection #MechanicalEngineering #FluidDynamics #HeatTransfer #EnergyEngineering #PowerSystems #TransformerCooling #ONAN #IEC60076 #EN50216 #CADAnimation #TechnicalDrawing #EngineeringEducation #STEM #IndustrialDesign
```

**Cover text:**
```text
Two Floats Stop Transformer Arcs
```

**Alt text:**
```text
Clean technical blueprint cutaway of a Buchholz relay and ONAN oil-immersed transformer showing thermosiphon circulation from 58 °C to 76 °C, upper gas alarm float at 245 cm³, lower surge flap tripping at 0.95 m/s, live equations, and synchronized multi-trace chart.
```
---

## Technical Parameters

### 1. Modeling Mode & Time-Compression Declaration

* **Mode:** **Calibrated Real-World Design** — anchored strictly to public international/European standards:
  * **IEC 60076-2:** ONAN cooling limits (top-oil temperature rise ≤ 60 K, average winding rise ≤ 65 K, hot-spot rise ≤ 78 K; ambient references 20 °C 12-month avg, 30 °C 24-hour avg, 40 °C max).
  * **IEC 60296:** Mineral insulating oil baseline properties ($\rho_{20} \le 895\ \text{kg/m}^3$, kinematic viscosity at $40\ ^\circ\text{C} \le 12\ \text{mm}^2/\text{s}$).
  * **EN 50216-2:** Gas-actuated Buchholz relay specifications (nominal bore DN25 / DN50 / DN80; alarm gas volume $200\text{–}300\ \text{cm}^3$; standard surge operating velocities $0.65, 1.00, 1.50, 2.00\ \text{m/s} \pm 15\%$; rising pipe inclination $2^\circ\text{–}5^\circ$).
* **Time Compression:** Full ONAN thermal time constants span hours ($2\text{–}4\ \text{h}$ for $5\text{–}20\ \text{MVA}$ units) and incipient gas evolution occurs over hours to weeks. The animation compresses all three protection stages plus reset/purge into a deterministic $14.0\ \text{s}$ loop ($840\ \text{frames}$ at $60\ \text{fps}$).

### 2. Governing Equations

**Natural Thermosiphon Buoyancy Head:**
$$\Delta T_{\text{oil}} = T_{\text{top}} - T_{\text{bottom}}$$
$$\Delta \rho \approx \rho_{\text{ref}}\,\beta\,\Delta T_{\text{oil}}$$
$$\Delta P_{\text{drive}} = \Delta \rho\,g\,H = \rho_{\text{ref}}\,\beta\,\Delta T_{\text{oil}}\,g\,H$$

**Steady-State Radiator Heat Balance:**
$$P_{\text{diss}} = \rho_{\text{oil}}\,c_p\,Q_{\text{oil}}\,\Delta T_{\text{oil}}$$

**Protection Relay Boolean Logic (EN 50216-2 Lower Settings):**
$$\text{ALARM} \iff V_{\text{gas}} \ge 200\ \text{cm}^3, \qquad \text{TRIP} \iff v_s \ge 0.65\ \text{m/s}$$

### 3. Synchronized Parameters Table (`CFG` ↔ Copy)

| Parameter | Symbol | Value / Setting | Unit | Source / Basis |
| :--- | :---: | :---: | :---: | :--- |
| Episode duration | $T_{\text{cycle}}$ | `14.0` | s | `CFG.duration` (time-compressed) |
| Nominal relay flange bore | DN | `50` | mm | EN 50216-2 (`CFG.pipeNominalMm`) |
| Typical / cutaway pipe slope | $\theta$ | `2.5` (max `5.0` shown) | deg | EN 50216-2 (`2°–5°`) |
| Reference mineral oil density ($20\ ^\circ\text{C}$) | $\rho_{\text{ref}}$ | `880` | kg/m³ | IEC 60296 ($\le 895\ \text{kg/m}^3$) |
| Thermal expansion coefficient | $\beta$ | `0.00075` | K⁻¹ | Literature mineral oil value |
| Specific heat capacity | $c_p$ | `1902` | J/(kg·K) | Literature mineral oil value |
| Effective thermal head height | $H$ | `2.2` | m | Illustrative winding-to-radiator height |
| Normal operating point (`0.0–4.2 s`, hold `[1]` `2.0 s`) | $T_{\text{top}} / T_{\text{bottom}}$ | `58 / 44` ($\Delta T = 14$) | °C / K | `CFG.tTopNormalC` / `CFG.tBotNormalC` (`65%` load) |
| Normal thermosiphon oil velocity | $v_{\text{oil}}$ | `0.06` | m/s | `CFG.vOilNormalMs` (ONAN `0.05–0.15 m/s` band) |
| Normal buoyancy pressure head | $\Delta P$ | `199.4` | Pa | Calculated from $\rho_{\text{ref}}\beta(14)gH$ |
| Alarm operating point (`4.2–8.8 s`, hold `[2]` `6.5 s`) | $T_{\text{top}} / T_{\text{bottom}}$ | `70 / 50` ($\Delta T = 20$) | °C / K | `CFG.tTopAlarmC` / `CFG.tBotAlarmC` |
| Alarm thermosiphon oil velocity | $v_{\text{oil}}$ | `0.09` | m/s | `CFG.vOilAlarmMs` |
| Alarm gas threshold / Stage 2 peak | $V_{\text{gas}}$ | `200` / `245` | cm³ | EN 50216-2 (`200–300 cm³`) / `CFG.gasAlarmPeakCm3` |
| Alarm buoyancy pressure head | $\Delta P$ | `284.9` | Pa | Calculated from $\rho_{\text{ref}}\beta(20)gH$ |
| Trip operating point (`8.8–12.6 s`, hold `[3]` `10.6 s`) | $T_{\text{top}} / T_{\text{bottom}}$ | `76 / 54` ($\Delta T = 22$) | °C / K | `CFG.tTopTripC` / `CFG.tBotTripC` |
| Trip thermosiphon oil velocity | $v_{\text{oil}}$ | `0.11` | m/s | `CFG.vOilTripMs` |
| Trip gas pocket volume | $V_{\text{gas}}$ | `275` | cm³ | `CFG.gasTripPeakCm3` |
| Surge threshold / Stage 3 peak | $v_s$ | `0.65` / `0.95` | m/s | EN 50216-2 min setting / `CFG.surgePeakMs` |
| Trip buoyancy pressure head | $\Delta P$ | `313.4` | Pa | Calculated from $\rho_{\text{ref}}\beta(22)gH$ |
| Reset & purge phase | $t_{\text{reset}}$ | `12.6–14.0` | s | Smooth $C^1$ loop return to Pos 1 |

### 4. Offline Video Export (`R` Key)

Pressing **`R`** runs `exportMp4Offline()` (`WebCodecs` H.264 `avc1.64002A`, `12 Mbps`, `60 fps`, `840` frames, `AAC-LC 48 kHz` stereo `128 kbps` or `Opus` fallback, `moov` atom first) producing **`LAB-019-03_9x16_en.mp4`**. If a browser lacks WebCodecs H.264/audio encoding, it falls back automatically to `startRealtimeRecording()` (`MediaRecorder`). Export from **desktop Chrome or Edge** to avoid dropped leading frames, and verify with:

```bash
ffprobe -v error -select_streams v:0 -count_frames \
  -show_entries stream=codec_name,r_frame_rate,nb_read_frames,duration \
  LAB-019-03_9x16_en.mp4
ffmpeg -v error -i LAB-019-03_9x16_en.mp4 -f null -


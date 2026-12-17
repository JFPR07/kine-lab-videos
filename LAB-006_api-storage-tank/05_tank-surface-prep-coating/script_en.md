# LAB-006-05 — Tank Surface Prep & Coating (`script_en.md`)

**Episode Code:** `LAB-006-05`
**System:** Tank Surface Prep & Coating (`TK-106`, API 650 carbon steel)
**Modeling Mode:** Calibrated Real-World Design
**Format:** `1080×1920 px` (`9:16`), `60 fps`, `12 Mbps`, `28.0 s` cycle (`1,680` frames, shown `80,000× slower`)
**Export File:** `LAB-006-05_9x16_en.mp4`
**Standards Referenced:** API 650 / SSPC-SP 1 / SSPC-SP 5 / NACE No. 1 / SSPC-PA 2 / ISO 8501-1 / RAL

---

## YouTube Shorts (vertical 9:16, ≤ 60 s)

- **Title:** 
  ```text
  White-Metal Blast & 3-Coat DFT on a 2,500 m³ Tank (8.5 mils)
  ```
- **Description:**
  ```text
  Protecting TK-106 (Ø16.0 m × 12.5 m, 838.0 m² exterior steel across 5 stepped shell courses and a 16-sector cone roof) starts with environmental gates (RH < 85%, T(steel) − T(dew) ≥ +3.0 °C) and SSPC-SP 1 pre-cleaning before SSPC-SP 5 / NACE No. 1 (ISO 8501-1 Sa 3) white-metal blasting to a 1.5–2.0 mil (38.1–50.8 µm) angular profile.
  The 3-coat system builds 2.5 mils (63.5 µm) inorganic zinc-rich primer + 4.0 mils (101.6 µm) polyamide epoxy + 2.0 mils (50.8 µm) aliphatic PU finish (RAL 9003) to reach 8.5 mils (215.9 µm) target DFT vs. the SSPC-PA 2 80% single-spot minimum of 6.8 mils (172.7 µm); shown 80,000× slower (Calibrated Real-World Design). Exact % VS values depend on the coating manufacturer's Technical Data Sheet (TDS).
  #Shorts #Engineering #KINElab #IndustrialCoatings #API650 #CorrosionProtection
  ```
- **Tags:** 
  ```text
  industrial coatings, surface preparation, API 650, SSPC-SP 5, NACE No. 1, SSPC-PA 2, dry film thickness, storage tank, corrosion protection, abrasive blasting, coating inspection, engineering simulation
  ```
- **Pinned comment:** 
  ```text
  In coastal or industrial atmospheres, would you specify SSPC-SP 5 / NACE No. 1 white-metal blast across the entire 838.0 m² exterior of TK-106, or reserve it for specific corrosion zones?
  ```

## Instagram Reels (vertical 9:16)

- **Caption:**
  ```text
  Protecting a 2,500 m³ carbon-steel storage tank starts before a single drop of paint hits the wall.

  In this Calibrated Real-World Design simulation of TK-106 (Ø16.0 m × 12.5 m, 838.0 m² exterior steel across 5 stepped shell courses and a 16-sector cone roof), every stage follows quantitative coating criteria (shown 80,000× slower):

  • Environmental gate: RH < 85% and T(steel) − T(dew) ≥ +3.0 °C (live cycle: 54%–58% RH, +6.2 °C to +7.0 °C margin).
  • Surface prep: SSPC-SP 1 pre-cleaning → SSPC-SP 5 / NACE No. 1 (ISO 8501-1 Sa 3) white-metal abrasive blast, creating a 1.5–2.0 mil (38.1–50.8 µm) angular profile checked with replica tape.
  • Coat 1 — Inorganic Zinc-Rich Primer: 4.0 mils WFT × 62.5% VS = 2.5 mils (63.5 µm) DFT.
  • Coat 2 — High-Build Polyamide Epoxy: 5.0 mils WFT × 80.0% VS = 4.0 mils (101.6 µm) DFT (6.5 mils / 165.1 µm cumulative).
  • Coat 3 — Aliphatic PU Finish (RAL 9003): 4.0 mils WFT × 50.0% VS = 2.0 mils (50.8 µm) DFT, plus RAL 9005 TK-106 stencil.
  • Inspection (SSPC-PA 2): Target 8.5 mils (215.9 µm) DFT; single-spot 80% minimum = 6.8 mils (172.7 µm). Note: exact % VS values depend on the coating manufacturer's Technical Data Sheet (TDS).

  Would you specify SP 5 white metal for the entire exterior shell, or reserve it for severe exposure zones?

  Full engineering simulation library on YouTube: @kinelab.kinetia

  #KINElab #KINETIA #API650 #StorageTank #IndustrialCoatings #SurfacePreparation #SSPCSP5 #NACENo1 #SSPCPA2 #ISO8501 #CorrosionControl #DryFilmThickness #AbrasiveBlasting #ProtectiveCoatings #CoatingInspection #ZincRichPrimer #EpoxyCoating #PolyurethaneFinish #RAL9003 #TankMaintenance #MechanicalEngineering #EngineeringSimulation #SteelStructures #AssetIntegrity #IndustrialEngineering
  ```
- **Cover text:** 
  ```text
  Blast & Coat a 2,500 m³ Tank
  ```

- **Alt text:** 
  ```text
  Technical elevation and zoomed wall cross-section animation showing white-metal abrasive blasting (SSPC-SP 5), a 3-coat protective build totaling 8.5 mils (215.9 µm) DFT, and SSPC-PA 2 magnetic gauge verification on Ø16.0 m × 12.5 m tank TK-106.
  ```
---

## Technical Parameters (GitHub Documentation)

**Modeling Mode Declaration:** **Calibrated Real-World Design** — Tank geometry, stepped course thicknesses, and exterior area are anchored 1:1 to the `TK-106` API 650 baseline (`CFG` in `LAB-006-05_9x16_en.html`), and surface-prep / DFT inspection gates follow `SSPC-SP 1`, `SSPC-SP 5` / `NACE No. 1` / `ISO 8501-1 Sa 3`, and `SSPC-PA 2`. **Formulation Disclaimer:** Volume solids (`% VS`) values shown for Coats 1–3 are calibrated representative inputs used to satisfy the target DFT specification; **exact `% VS` and recommended WFT/DFT application windows depend on the coating manufacturer's Technical Data Sheet (TDS)**. No operator, contractor, or commercial coating/equipment brand is modeled or endorsed.

### Governing Equations

1. **Exterior Surface Area (Shell + Self-Supporting Cone Roof):**
   $$A_{\text{shell}} = \pi \, D \, H = \pi \times 16.0\ \text{m} \times 12.5\ \text{m} = 628.32\ \text{m}^2$$
   $$A_{\text{roof}} = \pi \, R \left(\frac{R}{\cos\theta}\right) = \pi \times 8.0\ \text{m} \times \frac{8.0\ \text{m}}{\cos 16.5^\circ} = 209.70\ \text{m}^2$$
   $$A_{\text{total}} = A_{\text{shell}} + A_{\text{roof}} = 628.32 + 209.70 = 838.02\ \text{m}^2 \quad (\text{displayed as } 838.0\ \text{m}^2\text{ in CFG})$$

2. **Environmental Application Gate:**
   $$\text{RH} < 85.0\%, \qquad T_{\text{steel}} - T_{\text{dew}} \ge +3.0\ ^\circ\text{C}$$

3. **Wet-to-Dry Film Thickness Conversion ($1\ \text{mil} = 25.4\ \mu\text{m}$):**
   $$\text{DFT}_i = \text{WFT}_i \times \frac{\text{VS}_i\%}{100}$$
   $$\text{DFT}_{\text{total}} = \sum_{i=1}^{3} \text{DFT}_i = 2.5 + 4.0 + 2.0 = 8.5\ \text{mils}\ (215.9\ \mu\text{m})$$

4. **SSPC-PA 2 Single-Spot Minimum Threshold:**
   $$\text{DFT}_{\text{spot,min}} = 0.80 \times \text{DFT}_{\text{target}} = 0.80 \times 8.5\ \text{mils} = 6.8\ \text{mils}\ (172.72\ \mu\text{m};\ \text{CFG: } 172.7\ \mu\text{m})$$
   Under `SSPC-PA 2`, a spot measurement is the average of at least 3 magnetic gage readings taken within a $1.5\ \text{in}$ ($4\ \text{cm}$) diameter circle, and no single spot measurement in any $10\ \text{m}^2$ ($100\ \text{ft}^2$) area may fall below $80\%$ of the specified minimum thickness.

### Parameter Table (Exact `CFG` Single Source of Truth)

| Parameter | Symbol / Key | Value | Unit / Standard |
| :--- | :--- | :--- | :--- |
| Tank Tag | `tankId` | `TK-106` | API 650 |
| Modeling Mode | `modelingMode` | Calibrated Real-World Design | — |
| Nominal Capacity | `nominalCapacityM3` | $2{,}500$ | $\text{m}^3$ (geometric cylinder $\pi R^2 H = 2{,}513.27\ \text{m}^3$) |
| Tank Diameter × Shell Height | `diameterM` × `heightM` | $16.0 \times 12.5$ | $\text{m}$ |
| Shell Courses | `numCourses` × `courseHeightM` | $5 \times 2.5$ | courses × $\text{m}$ |
| Course Plate Thicknesses (Bottom → Top) | `courseThicknessMm` | $10.0,\ 8.0,\ 6.0,\ 6.0,\ 6.0$ | $\text{mm}$ |
| Roof Geometry | `numRoofSectors` / `roofThicknessMm` / `roofSlopeDeg` | $16$ sectors / $12.0\ \text{mm}$ / $16.5^\circ$ | Self-supporting cone roof |
| Roof Perimeter Guardrail | `guardrailPosts` | $32$ | posts |
| Shell / Roof / Total Exterior Area | `shellAreaM2` / `roofAreaM2` / `totalAreaM2` | $628.32$ / $209.70$ / $838.0$ | $\text{m}^2$ (unrounded sum $838.02\ \text{m}^2$) |
| Relative Humidity Gate (Simulated Range) | `rhLimitPct` | $< 85.0\%$ ($54\%\text{–}58\%$ in cycle) | `%` |
| Dew-Point Margin Gate (Simulated Range) | `dewMarginMinC` | $\ge +3.0$ ($+6.2$ to $+7.0$ in cycle) | $^\circ\text{C}$ |
| Pre-Clean & Blast Standard | `standards` | `SSPC-SP 1` → `SSPC-SP 5` / `NACE No. 1` | `ISO 8501-1 Sa 3` |
| Anchor Profile Target (Replica Tape) | `profileMinMils`–`profileMaxMils` | $1.5\text{–}2.0$ ($38.1\text{–}50.8$) | mils ($\mu\text{m}$) |
| Coat 1: Inorganic Zinc-Rich Primer | WFT / `% VS`* / DFT | $4.0$ / $62.5\%$ / $2.5$ ($63.5$) | mils ($\mu\text{m}$), `#8E9B95` display hex |
| Coat 2: High-Build Polyamide Epoxy | WFT / `% VS`* / DFT | $5.0$ / $80.0\%$ / $4.0$ ($101.6$) | mils ($\mu\text{m}$), `#BFC5C9` display hex |
| Cumulative Build (C1 + C2) | — | $6.5$ ($165.1$) | mils ($\mu\text{m}$) |
| Coat 3: Aliphatic PU Finish (`RAL 9003`) | WFT / `% VS`* / DFT | $4.0$ / $50.0\%$ / $2.0$ ($50.8$) | mils ($\mu\text{m}$), `#F4F4F4` / `#ECECE7` display hex |
| Stencil Identification (`RAL 9005`) | `tankId` / `ral9005Black` | `TK-106` | Jet Black (`#0A0A0A` display hex) |
| Total Target DFT (3 Coats) | `targetDftMils` / `targetDftUm` | $8.5$ ($215.9$) | mils ($\mu\text{m}$) |
| SSPC-PA 2 Single-Spot Min ($80\%$) | `pa2MinMils` / `pa2MinUm` | $6.8$ ($172.7$) | mils ($\mu\text{m}$; exact $172.72\ \mu\text{m}$) |
| Cycle Duration / Frame Rate / Bitrate | `duration` / FPS / H.264 | $28.0\ \text{s}$ / $60\ \text{fps}$ ($1{,}680$ frames) / $12\ \text{Mbps}$ | `80,000× slower` display label |

*\*Representative `% VS` inputs; always verify exact volume solids and application parameters on the manufacturer's Technical Data Sheet (TDS).*

### Keyframe Hold States (`getStateAtTime(t)`)

| Key | Time `t` | Stage | Progress / Live Readouts |
| :--- | :--- | :--- | :--- |
| `1` | $6.5\ \text{s}$ | Stage 1 — `SSPC-SP 5` Blast | $81.6\%$ blasted ($683.5\ \text{m}^2$), $0.0\ \text{mils}$ DFT, $\text{RH} = 58\%$, $\Delta T = +7.0\ ^\circ\text{C}$ |
| `2` | $12.5\ \text{s}$ | Stage 2 — Coat 1 Zn Primer | $73.2\%$ Coat 1 ($613.7\ \text{m}^2$), $1.83\ \text{mils}$ ($46.5\ \mu\text{m}$) live DFT, $\text{RH} = 56\%$, $\Delta T = +6.9\ ^\circ\text{C}$ |
| `3` | $24.5\ \text{s}$ | Stage 4 — Complete + `SSPC-PA 2` Check | $100\%$ Coat 3 + `TK-106` stencil ($838.0\ \text{m}^2$), $8.5\ \text{mils}$ ($215.9\ \mu\text{m}$) DFT (`PASS`), $\text{RH} = 55\%$, $\Delta T = +6.2\ ^\circ\text{C}$ |

**Timeline Overview:** `0.0–2.0 s` Stage 0 environmental gate & pre-clean · `2.0–9.0 s` Stage 1 abrasive blast (`replica tape` at `7.5 s`) · `9.0–15.0 s` Stage 2 Coat 1 · `15.0–21.0 s` Stage 3 Coat 2 · `21.0–26.0 s` Stage 4 Coat 3, stencil (`22.6–23.9 s`) & DFT probe (`23.0–24.0 s`) · `26.0–28.0 s` loop stabilization.

**Controls & Export:** `[R]` offline frame-by-frame MP4 export (`WebCodecs`, fallback `MediaRecorder` — desktop Chrome/Edge recommended), `[1]`/`[2]`/`[3]` hold key states, `[0]` resume cycle, `[Space]` pause/play, `[M]` mute/unmute procedural foley audio.

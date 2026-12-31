# LAB-036-01 — Social Media Copy & Metadata

- **Episode ID:** `LAB-036-01`
- **Topic:** Horton Sphere Pressure Vessel — Ø18.0 m LPG Construction, PWHT & Hydrotest
- **Format:** `1080×1920` (9:16), `60 fps`, `12 Mbps`, `74.0 s` cycle (`~355k×` faster time scale)
- **Cover / Thumbnail Frame:** `0:59 – 1:00` (`Pos 3` at `59.5 s`: `UG-99(b) Hydrotest`, `2.210 / 2.387 MPag`, `3,594 t` total, `299.5 t/col`, `~212 kPa` soil, `σ bot = 173.2 MPa / 66.6% Sy`)

---

## YouTube Shorts (9:16)

**Title**
```text
Why Spherical LPG Tanks Beat Cylinders at 1.70 MPag (ASME VIII)
```

**Description**
```text
Storing 3,054 m³ of pressurized LPG at 1.70 MPag: why build a Ø18.0 m Horton sphere instead of a cylindrical drum? Watch 10 months of ASME VIII Div. 1 construction, PWHT, access stairway, hydrotest, RAL 9003 coating, and LPG service compressed into 74.0 s (~355k× faster).

- UG-27 wall (top, E = 1.00): 55.56 mm sphere vs 111.81 mm cylinder (2.01× thicker)
- Membrane stress (59 mm corroded): 129.7 MPa (94.0% S) vs 259.3 MPa hoop (2.00×, 99.7% Sy)
- Shell steel mass: 499 t sphere (62 mm SA-516 Gr. 70) vs 616.5 t barrel only (115 mm nom., no heads)
- UCS-56 PWHT & stair: 62 mm > 38 mm → 100% NDT, 610 °C soak (600–620 °C, 2.2–2.5 h), then access stairway
- UG-99(b) hydrotest: 2.210 MPag top / 2.387 MPag bottom (3,594 t total, 299.5 t/col, ~212 kPa soil)
- Commissioning (V-3601, RAL 9003): yellow safety rails, N₂ purge & 85% LPG (1,324 t, h = 13.6 m, σ = 128.3 MPa)

subscribe to KINE lab | by KINETIA (@kinelab.kinetia) for more engineering & physics simulations.

#Shorts #Engineering #KINElab #PressureVessel #ASME
```

**Tags**
```text
Horton sphere, pressure vessel engineering, ASME VIII Div 1, LPG storage tank, spherical tank construction, PWHT heat treatment, hydrostatic test UG-99, SA-516 Gr 70, membrane stress, KINE lab, KINETIA, structural engineering
```

**Pinned Comment**
```text
Which stage surprised you most — the 610 °C full-sphere PWHT (mandatory above 38 mm under UCS-56) or the 3,594 t hydrotest load (299.5 t/col, 1.93× operating weight)?
```

---

## Instagram Reels (9:16)

**Caption**
```text
Why build a Ø18.0 m steel sphere instead of a cylinder to store pressurized LPG at 1.70 MPag?

Because geometry cuts hoop stress in half. At R = 9.00 m and equal corroded thickness (59 mm), a sphere runs at 129.7 MPa (94.0% S) while a cylinder spikes to 259.3 MPa (99.7% Sy) — forcing 111.81 mm minimum wall vs 55.56 mm (2.01× thicker).

Inside this 74.0 s (~355k× faster) build of V-3601 (3,054 m³, 62 mm SA-516 Gr. 70):
- Months 0–2: Concrete ring footing (R = 9.06 m × B = 3.20 m, 182.2 m², 345 t) + 12 pedestals & anchor bolts
- Months 2–3: 12 tubular columns (Ø610 × 17.5 mm, H = 11.5 m, KL/r = 54.9) & X-bracing, back row first
- Months 3–7: Central falsework tower, 74 staggered plates welded bottom-to-top & top PRV (1.70 MPag)
- Months 7–8.5: 100% NDT (E = 1.00), mandatory UCS-56 PWHT at 610 °C (600–620 °C, 2.2–2.5 h; 62 mm > 38 mm) & helical access stairway
- Months 8.5–9.2: UG-99(b) X-ray hydrotest at 2.210 MPag top / 2.387 MPag bottom — 3,594 t total (299.5 t/col, ~212 kPa soil)
- Months 9.2–10: RAL 9003 matte finish + yellow safety rails, N₂ purge & 85% LPG service (1,324 t, h = 13.6 m, 1.768 MPag bot., 128.3 MPa)

Shell steel: 499 t sphere vs 616.5 t cylindrical barrel only (115 mm nom., no heads). Hydrotest water weighs 2.31× the propane charge (1.93× total operating mass).

Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #HortonSphere #PressureVessel #ASME #ASMEVIII #Engineering #MechanicalEngineering #StructuralEngineering #ProcessEngineering #OilAndGas #Petrochemical #LPGStorage #SteelConstruction #WeldingEngineering #NDT #PWHT #Hydrotest #CivilEngineering #PhysicsSimulation #TechnicalDrawing #CAD #IndustrialDesign #STEM #EngineeringEducation
```

**Pinned Comment**
```text
499 t sphere (74 curved plates) vs. 616.5 t+ cylinder (no heads, simpler rolls) — which one wins on total installed cost at 1.70 MPag? 🔥
```

**Cover Text**
```text
Why LPG Tanks Are Spheres (1.70 MPag)
```

**Alt Text**
```text
Clean technical elevation and cutaway simulation showing the 10-month construction, 610 °C PWHT, helical access stairway, UG-99(b) hydrotest, RAL 9003 coating with yellow safety rails, and 85% LPG commissioning of an 18.0 m diameter Horton sphere pressure vessel with synchronized stress comparison and dual-axis telemetry.
```

---

## Technical Parameters (GitHub)

**Modeling Mode:** **Calibrated ASME VIII Div. 1 Real-World Design** (10.0 mo schedule mapped deterministically to a `74.0 s` HTML5 Canvas cycle, `~355k×` faster; zero commercial trademarks).

### Governing Equations

1. **Minimum Required Wall Thickness — Sphere vs. Cylinder (ASME VIII Div. 1, $E = 1.00$ per UW-11(a), $R_{\text{corr}} = 9{,}003.0\ \text{mm}$):**
   - **UG-27(d) — Spherical Shell:**
     $$t_{\text{req,sp}} = \frac{P\,R_{\text{corr}}}{2 S E - 0.2 P}$$
     - Top ($P = 1.70\ \text{MPag}$): $t_{\text{req,top}} = 55.56\ \text{mm}$
     - Bottom operating ($P_{\text{bot,op}} = 1.768\ \text{MPag}$): $t_{\text{req,bot}} = 57.79\ \text{mm}$
     - Adopted nominal thickness: $t_{\text{nom}} = 62.0\ \text{mm}$ ($57.79 + 3.0\ \text{mm CA} + 1.21\ \text{mm}$ forming margin) $\rightarrow$ corroded $t_{\text{corr}} = 59.0\ \text{mm}$.
   - **UG-27(c)(1) — Equivalent-Radius Cylindrical Shell ($R_{\text{corr}} = 9{,}003.0\ \text{mm}$, $P = 1.70\ \text{MPag}$):**
     $$t_{\text{req,cyl}} = \frac{P\,R_{\text{corr}}}{S E - 0.6 P} = 111.81\ \text{mm} \quad (2.01\times\ t_{\text{req,top}};\ t_{\text{nom,cyl}} = 115.0\ \text{mm})$$

2. **Thin-Wall Membrane Stress Comparison ($P = 1.70\ \text{MPag}$, $R = 9.00\ \text{m}$, equal $t_{\text{corr}} = 59.0\ \text{mm}$):**
   $$\sigma_1 = \sigma_2 = \frac{P R}{2 t} = 129.7\ \text{MPa}\ (94.0\%\ S) \qquad \text{vs.} \qquad \sigma_\theta = \frac{P R}{t} = 259.3\ \text{MPa}\ (99.7\%\ S_y,\ 2.00\times)$$
   As-built bottom stress ($t_{\text{nom}} = 62.0\ \text{mm}$, uncorroded):
   $$\sigma_{\text{bot,op}} = \frac{1.768 \times 9{,}000}{2 \times 62.0} = 128.3\ \text{MPa}, \qquad \sigma_{\text{test,bot}} = \frac{2.3865 \times 9{,}000}{2 \times 62.0} = 173.2\ \text{MPa}\ (66.6\%\ S_y)$$

3. **Spherical Cap Volume & Commercial Propane Liquid Column (85% Fill):**
   $$V_{\text{cap}}(h) = \frac{\pi h^2}{3}(3R - h) = f\,V_{\text{geom}}, \qquad V_{\text{geom}} = \frac{4}{3}\pi R^3 = 3{,}053.6\ \text{m}^3$$
   Setting $u = h/R$ and $f = 0.85$ gives $u^2(3 - u) = 4f = 3.40$, solved via 16-step bisection in `sphereLiquidHeightM()` $\rightarrow$ $h_{\text{LPG}} = 13.6\ \text{m}$ ($V_{\text{op}} = 2{,}596\ \text{m}^3$, $m_{\text{LPG}} = 1{,}324\ \text{t}$):
   $$\Delta P_{\text{LPG}} = \rho_{\text{LPG}}\,g\,h_{\text{LPG}} = 510 \times 9.80665 \times 13.60 = 0.068\ \text{MPag} \implies P_{\text{bot,op}} = 1.70 + 0.068 = 1.768\ \text{MPag}$$

4. **Hydrostatic Test Pressure (ASME VIII Div. 1, UG-99(b)):**
   $$P_{\text{test,top}} = 1.3\,P = 2.210\ \text{MPag}$$
   $$P_{\text{test,bot}} = 1.3\,P + \rho_w\,g\,D = 2.210 + \frac{1{,}000 \times 9.80665 \times 18.0}{10^6} = 2.210 + 0.1765 = 2.387\ \text{MPag}$$

5. **Support Column Slenderness Ratio ($K = 1.0$, $L = 11.5\ \text{m}$):**
   $$r_g = \sqrt{\frac{I}{A}} = \frac{\sqrt{D_o^2 + D_i^2}}{4} = 209.6\ \text{mm} \implies \frac{K L}{r_g} = \frac{1.0 \times 11{,}500}{209.6} = 54.9$$

6. **Ring Footing Soil Bearing Pressure (Hydrotest + Ring Self-Weight):**
   $$q_{\text{soil}} = \frac{(m_{\text{empty}} + m_{\text{H}_2\text{O}} + m_{\text{ring}})\,g}{2\pi R_{\text{ring}} B_{\text{ring}}} = \frac{(540 + 3{,}054 + 345)\times 10^3 \times 9.80665}{182.2} \approx 212\ \text{kPa}$$

### Physical Parameters Table (`const CFG.phys`)

| Parameter | Symbol / Key | Value | Notes / Code Basis |
| :--- | :--- | :--- | :--- |
| Vessel Tag | `vesselTag` | `V-3601` | Stenciled after RAL 9003 matte coating |
| Inside Diameter / Radius | `D`, `R`, `R_corr` | `18.0 m` / `9.0 m` / `9,003.0 mm` | Inside radius + `3.0 mm` corrosion allowance |
| Geometric / Operating Volume (85%) | `V_geom` / `V_op` | `3,053.6 m³` (`3,054 m³`) / `2,596 m³` | NFPA 58 / API 2510 max fill `85%` |
| LPG Liquid Column Height (85%) | `h_LPG` | `13.6 m` | Commercial propane ($\rho = 510\ \text{kg/m}^3$) |
| Densities (LPG / Water / Steel) | `ρ_LPG`, `ρ_H2O`, `ρ_steel` | `510` / `1,000` / `7,850 kg/m³` | `g = 9.80665 m/s²` |
| Material Grade | SA-516 Gr. 70 | `S = 137.9 MPa`, `Sy = 260.0 MPa` | `20.0 ksi` allowable; `E = 1.00` (100% RT, UW-11(a)) |
| Corrosion Allowance | `CA` | `3.0 mm` | `t_corr = 62.0 - 3.0 = 59.0 mm` |
| Design Pressure (Top / Bottom Op.) | `P_top` / `P_bot,op` | `1.70 MPag` / `1.768 MPag` | Includes `ΔP_LPG = 0.068 MPag` |
| Required Wall (UG-27) | Sphere / Cylinder | `55.56` (top), `57.79` (bot) / `111.81 mm` | Cylinder is `2.01×` sphere top required wall |
| Adopted Nominal Wall | Sphere / Cylinder | `62.0 mm` / `115.0 mm` | Sphere exceeds `38 mm` → mandatory PWHT |
| **Shell Steel Mass Comparison** | `m_shell,sp` / `m_barrel,cyl` | **`499 t` sphere vs `616.5 t` cyl. barrel** | Mean-radius steel mass; cyl. `L = 12.0 m`, `115 mm` nom., **no heads** (`-117.5 t`, `-19.1%` before heads) |
| Empty Vessel Mass | `m_empty` | `540 t` | Shell + columns + nozzles + platforms |
| Max LPG / Hydrotest Water Mass | `m_LPG` / `m_H2O` | `1,324 t` / `3,054 t` | Water = **`2.31×` propane** charge |
| Total Mass (Operating / Hydrotest) | `m_tot,op` / `m_tot,hydro` | `1,864 t` / `3,594 t` | Hydrotest total = **`1.93×` total operating** |
| Column Load (Empty / Op. / Hydro.) | `F_col` | `45.0` / `155.3` / `299.5 t/col` | Divided across `12` columns |
| Hydrotest Pressure (UG-99(b)) | `P_test,top` / `P_test,bot` | `2.210 MPag` / `2.387 MPag` | `1.3×` + `ΔP_H2O = 0.1765 MPag` (`18.0 m` water) |
| Membrane Stress (Design, `59 mm`) | `σ_sp` / `σ_cyl,θ` | `129.7 MPa` (`94.0% S`) / `259.3 MPa` (`99.7% Sy`) | Cylinder hoop stress = `2.00×` sphere |
| As-Built Bottom Stress (`62 mm`) | `σ_bot,op` / `σ_test,bot` | `128.3 MPa` / `173.2 MPa` (`66.6% Sy`) | Within elastic code hydrotest envelope |
| **Mandatory PWHT (`UCS-56`)** | `T_PWHT` / `t_soak` | **`600–620 °C` (`610 °C` target), `2.2–2.5 h`** | Mandatory because nominal wall **`62 mm > 38 mm`**; `T_amb = 20 °C` |
| Elevations | Bottom / Eq. / Top | `EL +2.5 m` / `+11.5 m` / `+20.5 m` | Relative to `EL 0.0 m` grade |
| Support Columns (6 back + 6 front) | `12 × Ø610 × 17.5 mm` | `H = 11.5 m`, `A = 32,574 mm²`, `r_g = 209.6 mm`, **`KL/r = 54.9`** | Erected back row first, X-braced with turnbuckles |
| Ring Footing & Soil Bearing | `R × B` / `A` / `m_ring` / `q` | `9.06 m × 3.20 m` / `182.2 m²` / `345 t` / **`212 kPa`** | Includes `345 t` concrete ring self-weight (`193.5 kPa` vessel+water only) |
| Plate Breakdown | `totalPlates` | `74 plates` | `24` equator + `18` lower tropic + `18` upper tropic + `6` lower petal + `6` upper petal + `2` polar caps |
| Exterior Finish | Coating | `RAL 9003` matte signal white | Applied post-hydrotest (`63.65–65.15 s`), visible plate seams |
| Timeline Compression | `duration` / `holdTimes` | `10.0 mo → 74.0 s` (`~355k× faster`) | Keyframes: `[1] 21.5 s`, `[2] 48.2 s`, `[3] 59.5 s` |

### Stage Timing Breakdown (`const CFG.timing`, `74.0 s` Cycle)

| Stage | Simulation Window | Project Schedule | Visual Content |
| :--- | :--- | :--- | :--- |
| 1 — Concrete Ring & Bolts | `0.00 – 6.50 s` | `0.0 – 2.0 mo` | Excavation, rebar, pump boom pour, ring footing & pedestals |
| 2 — 12 Columns & Bracing | `6.50 – 14.50 s` | `2.0 – 3.0 mo` | 6 rear columns + bracing, then 6 front columns + bracing |
| 3 — Equator & Lower Hemi | `14.50 – 32.00 s` | `3.0 – 5.0 mo` | Falsework tower, scaffold, back-then-front plates (`[1] 21.5 s`) |
| 4 — Upper Hemi & PRV | `32.00 – 44.00 s` | `5.0 – 7.0 mo` | Upper plates, top platform, PRV (`1.70 MPag`), strike tower |
| 5 — NDT, PWHT & Access Stair | `44.00 – 54.00 s` | `7.0 – 8.5 mo` | 100% NDT (`44.00–46.20 s`, `E = 1.00`), `610 °C` PWHT (`46.20–50.00 s`, `[2] 48.2 s`) & helical access stairway (`50.00–53.85 s`) |
| 6a — Hydrotest (UG-99) | `54.00 – 63.20 s` | `8.5 – 9.2 mo` | X-ray view, water fill/pressurize (`2.387 MPag` bot., `[3] 59.5 s`), drain |
| 6b — RAL 9003 Coating | `63.65 – 66.95 s` | `9.2 – 9.5 mo` | Opaque matte white sweep (`63.65–65.15 s`), visible seams, yellow safety rails, tag `V-3601` |
| 6c — N₂ Purge | `66.95 – 68.65 s` | `9.5 – 9.6 mo` | Second X-ray window, inert dewatering & nitrogen sweep |
| 6d — LPG Service 85% | `68.65 – 74.00 s` | `9.6 – 10.0 mo` | Fill to `85%` (`h = 13.6 m`), pressurize to `1.70 MPag` (`72.05 s`), steady hold |

### Procedural Audio Note

Audio is synthesized deterministically via Web Audio API using the `ZONE 1` hooks (`initAudioEngine`, `initEpisodeAudio`, `updateEpisodeAudio`) and exported offline with `OfflineAudioContext` (stereo, `48 kHz`, `128 kbps` AAC/Opus muxed in `MiniMp4Muxer`). `CFG.audio` defines a `2.0 s` noise buffer (`noiseSeconds: 2.0`), a `58 Hz` LPG operating hum (`lpgHumHz: 58`), and `48` timed discrete `detentEvents` synchronized to construction milestones (`17` `thud` events for pours, 12 column landings, and stairway assembly, `17` `weld` events, `8` `click` transitions, `3` `ndtOk` chimes, `2` `key` markers at `21.5 s` and `48.2 s`, and `1` `keyHydro` marker at `59.5 s`). *(Note: the uploaded HTML snippet ends inside `getActiveLiftTarget()`, so the internal oscillator/gain graph inside `initEpisodeAudio` / `updateEpisodeAudio` is not included in the inspected excerpt.)*

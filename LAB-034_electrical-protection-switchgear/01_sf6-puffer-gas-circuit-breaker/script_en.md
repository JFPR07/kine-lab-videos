# LAB-034-01 — Timed Script, Social Copy & Technical Documentation

- **Episode Code:** `LAB-034-01`
- **Title / Hook:** Breaking a 40 kA fault arc in 40 ms: open air, or an SF₆ puffer blast?
- **Slug:** `01_sf6-puffer-gas-circuit-breaker`
- **Repository Path:** `LAB-034_electrical-protection-switchgear/01_sf6-puffer-gas-circuit-breaker/`
- **Export File:** `LAB-034-01_9x16_en.mp4` (`1080×1920`, `9x16`, `60 fps`, `840 frames`, `14.0 s`)
- **Key Ratings (IEC 62271-100 T100s):** `145 kV` / `50 Hz` / `3,150 A` rated / `Isc = 40.0 kA RMS` symmetric (`i(t) = ±56.6 kA` peak) / `198 mm` total stroke (`48 mm` pre-travel + `150 mm` arcing gap) / `0.60 → 1.60 MPa abs` SF₆ / `250× slower`
- **Cover / Hold Frame:** `0:08.75` (`Pos 2`, `35.0 ms`, `−56.6 kA`, `104 mm` gap, `Ppuf = 1.60 MPa abs`, peak thermal clogging)
- **Audio Note:** Production HTML uses procedural Web Audio foley (no built-in voice track). The 14.0 s script below is paced at ~141 wpm for optional external voice-over or burnt-in captions.

---

## 14.0 s Timed Voice-Over & Caption Script (Synced to Video States)

| Video Time | Real Time | State | Hold Key | Optional VO Line (EN) | Visual / Telemetry Cue |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `0.0–5.5 s` | `0.0 → 22.0 ms` | Closed Fault & Pre-compression | `[1]` @ `1.25 s` (`5.0 ms`) | "Forty kiloamps hit. Main contacts open clean at eighteen milliseconds as gas compresses." | `i(t)` peaks `+56.6 kA` (`Isc = 40.0 kA RMS`, `T100s`); Ag main contacts open arc-free at `18 ms`; continuous sliding contact fingers route fault current to CuW tips; `Ppuf` rises `0.60 → 0.85 MPa abs`. |
| `5.5–10.0 s` | `22.0 → 40.0 ms` | Peak Arc & Thermal Clogging | `[2]` @ `8.75 s` (`35.0 ms`) | "Arc clogs the nozzle—one point six megapascals—then extinguishes at forty." | CuW arcing contacts part at `22 ms` inside double-walled PTFE nozzle; survives `30 ms` zero (`64 mm` gap); thermal clogging (`28–37 ms`) chokes throat (`vjet ≈ 45 m/s` @ `35 ms`, `−56.6 kA`) spiking `Ppuf = 1.60 MPa abs`; clears at `40.0 ms` zero (`144 mm` gap). |
| `10.0–12.5 s` | `40.0 → 50.0 ms` | Sonic Blast & TRV Withstand | `[3]` @ `11.25 s` (`45.0 ms`) | "Mach one blast holds two-fifteen kilovolts." | `i(t) = 0.0 kA`; cold SF₆ sweeps through PTFE nozzle and hollow fixed CuW tulip at Mach 1.0 (`~138 m/s`) toward exhaust louvers; gap reaches `150 mm` (`198 mm` total stroke), holding 4-parameter TRV (`u₁ = 115 kV @ 58 µs`, `uc = 215 kV @ 173 µs`, `2.0 kV/µs`) while open-air curve restrikes. |
| `12.5–14.0 s` | `50.0 → 0.0 ms` | Smooth Loop Reset | `[0]` resume | "Clean reset." | Poppet check valves open to refill puffer chamber back to `0.60 MPa abs`; contacts return smoothly to `t = 0 ms`. |

---

## YouTube Shorts (Vertical 9:16, ≤ 60 s)

### Title
```text
Breaking a 40 kA Fault Arc in 40 ms: Air vs. SF₆ Puffer Blast
```

### Description
```text
Breaking a 40 kA fault arc in 40 ms: pulling contacts apart in open air, or blasting inert SF₆ gas across the arc? Across a 14.0 s cycle (1080×1920, 60 fps, 840 frames, 250× slower), this live-tank cutaway links the porcelain/composite substation pole and spring-mechanism cabinet to a circular puffer-chamber lens above synchronized fault-current, open-air restrike, and chamber-pressure waveforms.

• Ratings & Trip Reference (IEC 62271-100 T100s): 145 kV, 50 Hz (20.0 ms period), 3,150 A rated continuous current, and Isc = 40.0 kA RMS symmetric breaking duty (no DC offset; instantaneous peak i(t) = ±56.6 kA, zero-crossing slope di/dt = 17.77 A/µs). Note that t = 0.0 ms marks trip-coil energization—upstream relays detect the fault ~15–25 ms earlier, and asymmetric T100a duties with DC offset reach ~100 kA peak. Total stroke is 198 mm (48 mm pre-travel + 150 mm arcing gap) at 8.0 m/s average contact speed.
• 0.0–22.0 ms — Closed Fault & Pre-Compression (0.0–5.5 s, Hold [1] @ 1.25 s / 5.0 ms): At 5.0 ms, i(t) peaks at +56.6 kA with 0 mm gap and resting SF₆ at 0.60 MPa abs. As the spring-driven moving cylinder slides over the stationary piston, puffer pressure climbs to 0.85 MPa abs. At 18.0 ms, silver-plated main contacts part completely arc-free as continuous sliding contact fingers transfer the fault current cleanly to rugged CuW arcing contacts.
• 22.0–40.0 ms — Peak Arc & Thermal Clogging (5.5–10.0 s, Hold [2] @ 8.75 s / 35.0 ms): CuW contacts part at 22.0 ms inside a double-walled annular PTFE converging-diverging nozzle. The ~20,000 K plasma column survives the 30.0 ms zero crossing (64 mm gap, 1.21 MPa abs) while dissipating ~0.96 MJ of arc energy. Between 28 and 37 ms, expanding plasma partially chokes the nozzle throat (vjet drops to ~45 m/s at 35.0 ms, −56.6 kA, 104 mm gap), driving puffer pressure to 1.60 MPa abs (a 2.67× ratio over 0.60 MPa rest, adiabatic peak ~46 °C). When current drops to zero at 40.0 ms (144 mm gap, 1.34 MPa abs), arc power collapses and the throat unblocks.
• 40.0–50.0 ms — Sonic Blast & 4-Parameter TRV (10.0–12.5 s, Hold [3] @ 11.25 s / 45.0 ms): Past the critical choking threshold (Pchoke = 1.03 MPa abs for SF₆, γ = 1.094), cold gas blasts through the PTFE nozzle and hollow fixed CuW tulip at Mach 1.0 (~138 m/s in heavy 146 g/mol SF₆, vs. 343 m/s in air; blowdown τ = 10.5 ms) toward the cooling exhaust louvers. Across the full 150 mm open gap, the breaker withstands the effectively earthed T100s 4-parameter TRV (u₁ = 115 kV @ 58 µs, uc = 215 kV @ 173 µs, td = 2.0 µs, 2.0 kV/µs; non-effectively earthed grids reach ~249 kV, and L90 short-line faults jump to 7.20 kV/µs)—while the open-air reference curve reignites at 40–50 ms.
• Reset, Chemistry & SF₆-Free Shift (12.5–14.0 s): Poppet check valves open to refill the puffer chamber back to 0.60 MPa abs for a seamless loop reset. Electronegative SF₆ traps free electrons (SF₆ + e⁻ → SF₆⁻). Momentary dissociation creates lower fluorides like SF₄ that largely recombine post-arc, while zeolite/alumina molecular sieves adsorb residuals. Because SF₆ carries GWP₁₀₀ ≈ 23,500–25,200 (> 1,000 yr lifetime), new 145 kV designs increasingly move to dry/synthetic air with vacuum interrupters, CO₂/O₂, or fluoronitrile blends.

Calibrated real-world design (IEC 62271-100 T100s, single-flow axial exhaust cutaway—modern 40 kA units often use dual hollow tubes for bilateral flow; zero commercial brands) · 14.0 s cycle · 250× slower · procedural Web Audio foley (no voice track) — subscribe to KINE lab | by KINETIA (@kinelab.kinetia) for more engineering & physics simulations.

#Shorts #Engineering #KINElab #ElectricalEngineering #HighVoltage #Switchgear #CircuitBreaker #SF6Free
```

### Tags
```text
SF6 circuit breaker, puffer circuit breaker, IEC 62271-100, high voltage switchgear, 40 kA fault arc, thermal clogging, transient recovery voltage, electrical protection, substation engineering, T100s test duty, KINE lab
```

### Pinned Comment
```text
Engineering Deep-Dive:
1) Why not open air? High-current arcs ionize air into conductive plasma; without intense convective cooling and electron capture near current zero, post-arc conductivity triggers thermal reignition as recovery voltage rises at 2.0 kV/µs.
2) What is thermal clogging? Between 28–37 ms (peak i(t) = −56.6 kA at 35 ms), ~20,000 K plasma expands and partially blocks the PTFE nozzle throat, cutting flow down to ~45 m/s while compressing puffer SF₆ to 1.60 MPa abs—storing the exact pressure head released at the 40.0 ms zero crossing.
3) Chemistry & climate: SF₆ captures free electrons strongly. High-energy arcing briefly dissociates SF₆ into lower fluorides (such as SF₄), most of which recombine after extinction while zeolite/alumina molecular sieves adsorb residuals. Because GWP₁₀₀ ≈ 23,500–25,200 (> 1,000 yr), new 145 kV designs adopt SF₆-free solutions (dry/synthetic air + vacuum interrupters, CO₂/O₂, or fluoronitrile gas blends).

Question: Why do live-tank breakers keep silver main contacts separate from CuW arcing contacts instead of using one contact set for both load current and fault interruption?
```

---

## Instagram Reels (Vertical 9:16)

### Caption
```text
Breaking a 40 kA fault arc in 40 ms: open air, or an SF₆ puffer blast?

At 145 kV and 50 Hz (IEC 62271-100 symmetric T100s), separating contacts in open air fails—a 20,000 K plasma column reignites across current zeros. A live-tank SF₆ puffer breaker compresses dielectric gas from 0.60 to 1.60 MPa abs across a 198 mm stroke (48 mm pre-travel + 150 mm arcing gap):

• 0–22 ms | Closed Fault & Pre-compression: i(t) peaks at +56.6 kA (Isc = 40.0 kA RMS). At 18 ms, silver main contacts part cleanly with zero arc as continuous sliding contact fingers transfer current to CuW arcing contacts.
• 22–40 ms | Peak Arc & Thermal Clogging: CuW contacts separate at 22 ms inside a converging-diverging PTFE nozzle. Between 28–37 ms, plasma expands and chokes the throat (vjet ≈ 45 m/s at 35 ms, −56.6 kA), spiking Ppuf to 1.60 MPa abs before clearing dead at the 40.0 ms zero crossing (144 mm gap).
• 40–50 ms | Sonic Blast & TRV Withstand: Cold SF₆ sweeps the PTFE nozzle and hollow fixed CuW tulip at Mach 1.0 (~138 m/s), holding the 4-parameter TRV envelope (u₁ = 115 kV @ 58 µs, uc = 215 kV @ 173 µs, 2.0 kV/µs) across the 150 mm open gap.

Arc dissociation briefly forms fluorides like SF₄ that largely recombine after extinction, while zeolite/alumina molecular sieves trap residuals. Because SF₆ carries GWP₁₀₀ ≈ 23,500–25,200 (> 1,000 yr lifetime), new 145 kV gear increasingly shifts to SF₆-free options (dry/synthetic air with vacuum interrupters, CO₂/O₂, or fluoronitrile blends).

Calibrated real-world design · 14.0 s cycle (250× slower) · cutaway shows single-flow axial exhaust through a hollow fixed tulip (modern 40 kA designs often use dual hollow tubes for bilateral flow).

Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #ElectricalEngineering #HighVoltage #Switchgear #CircuitBreaker #SF6 #PowerSystems #SubstationEngineering #IEC62271 #FaultCurrent #ArcInterruption #PlasmaPhysics #GridProtection #EnergyEngineering #PowerGrid #HighVoltageEngineering #MechanicalEngineering #EngineeringAnimation #PhysicsSimulation #CAD #STEM #ElectricalSafety #IndustrialEngineering #SF6Free
```
### Pinned Comment
```text
Be honest: for a critical 145 kV substation today, would you still specify SF₆ for its decades-proven reliability, or jump straight to SF₆-free gear?
```

### Short Caption Option (Minimalist Feed / Cross-Post)
```text
Breaking a 40 kA fault arc in 40 ms takes more than pulling contacts apart. Inside a 145 kV SF₆ puffer breaker (IEC 62271-100 T100s), thermal clogging drives pressure from 0.60 to 1.60 MPa abs across a 198 mm stroke before a Mach 1.0 blast clears the 40.0 ms zero crossing and holds the 215 kV TRV envelope.

#KINElab #KINETIA #HighVoltage #Switchgear #IEC62271 #ElectricalEngineering #PowerSystems #SF6Free
```

### Cover Text
```text
40 kA Arc: Air vs. SF₆ Blast
```

### Alt Text
```text
Technical CAD cutaway animation of a 145 kV live-tank SF₆ puffer circuit breaker clearing a 40 kA symmetric fault in 40 ms, highlighting sliding contact fingers, thermal clogging inside a PTFE nozzle at 1.60 MPa abs, axial exhaust through a hollow fixed CuW tulip, and synchronized fault-current and puffer-pressure curves.
```

---

## Technical Notes, Engineering Deep-Dive & Parameters (GitHub)

**Modeling Mode Declaration:** **Calibrated Real-World Design** anchored to **IEC 62271-100** generic high-voltage switchgear ratings (`145 kV`, `50 Hz`, `3,150 A`, `40.0 kA RMS` symmetric **`T100s`** duty). Zero manufacturer names, commercial brands, or proprietary series are referenced; `PTFE` and generic alloy/elastomer terms are used throughout. Note that `t = 0.0 ms` denotes **trip-coil energization** (upstream protective relays detect the fault ~15–25 ms earlier; asymmetric `T100a` duties with DC offset reach ~100 kA peak).

### Engineering Deep-Dive

1. **Why Separating Contacts in Open Air Fails:**
   At `40.0 kA RMS` (`±56.6 kA` peak, `di/dt = 17.77 A/µs` at zero crossing), an electric arc creates a `~20,000 K` conductive plasma column. In unconfined atmospheric air, natural buoyancy and slow cooling cannot strip residual free electrons and ions fast enough during the microsecond window surrounding current zero. As the grid imposes a steep recovery voltage (`2.0 kV/µs`), the still-ionized gap breaks down (thermal reignition) and the fault persists.
2. **Thermal Clogging (`28–37 ms`) and Pressure Self-Enhancement:**
   While the stationary piston compresses SF₆ inside the moving puffer cylinder, high-current plasma between `28 ms` and `37 ms` (peaking at `i(t) = −56.6 kA` at `35.0 ms`) heats and expands gas inside the converging-diverging PTFE nozzle throat—partially blocking cold-gas discharge (`vjet` drops to `~45 m/s`) and driving internal chamber pressure up to **`1.60 MPa abs`** (typical industrial designs peak around `1.60–1.80 MPa abs`). When `i(t)` falls toward zero at `40.0 ms`, arc power collapses, the throat unblocks, and the stored `1.60 / 0.60 = 2.67` pressure ratio launches a choked **Mach 1.0** blast (`~138 m/s`, heavy gas `M ≈ 146 g/mol`, not air's `343 m/s`).
3. **Electronegativity, Momentary Dissociation & Adsorbent Scrubbing:**
   Sulfur hexafluoride (SF₆) strongly captures free electrons (`SF₆ + e⁻ → SF₆⁻`), forming sluggish negative ions that sharply inhibit avalanche breakdown across the post-arc gap. At `~20,000 K`, the arc momentarily dissociates SF₆ into lower fluorides (notably `SF₄`, plus trace oxyfluorides such as `SOF₂` and `HF` if residual moisture is present). Once cooled below dissociation temperatures after zero-crossing, the vast majority recombines back into SF₆; an internal perforated **molecular sieve cartridge** (zeolite / activated alumina) continuously adsorbs residual moisture and acidic decomposition byproducts.
4. **Climate Impact & SF₆-Free Transition:**
   SF₆ is an exceptionally potent greenhouse gas with **`GWP₁₀₀ ≈ 23,500–25,200`** (commonly cited up to `~25,200` depending on IPCC assessment basis) and an atmospheric lifetime **`> 1,000 yr`**. Hermetic vessel design, density monitoring, and closed-loop gas handling minimize leakage, while modern `145 kV` switchgear increasingly transitions toward SF₆-free technologies—including **dry/synthetic air paired with vacuum interrupters**, **`CO₂/O₂` mixtures**, and **fluoronitrile-based gas blends**.
5. **Cutaway Exhaust Architecture Note:**
   The CAD cutaway renders a **double-walled annular PTFE Laval nozzle** guiding puffer gas smoothly into a **single-flow axial exhaust** through the **hollow fixed CuW tulip** and out to the left de-ionizing cooling louvers. Modern `40 kA` industrial chambers frequently add a second hollow tube on the moving side to achieve full **bilateral double-flow exhaust**.
6. **4-Parameter TRV Reconciliation (`kpp = 1.3` vs. `kpp = 1.5`) & Short-Line Fault Note:**
   For `145 kV` effectively earthed systems under IEC 62271-100 `T100s` (`kpp = 1.3`, `kaf = 1.4`), the 4-parameter envelope matches the HTML simulation exactly: `u₁ = 115 kV` at `t₁ = 58 µs` and `uc = 215 kV` at `t₂ = 173 µs` (`td = 2.0 µs`, `RRRV = 2.0 kV/µs`). In non-effectively earthed grids (`kpp = 1.5`, `kaf = 1.4`), the same formula yields `u₁ = 133 kV` at `t₁ = 67 µs` and `uc = 249 kV` at `t₂ = 200 µs` (note that `t₃` denotes the peak time of the **2-parameter** envelope, whereas the 4-parameter envelope uses `t₁` and `t₂`). Under an `L90` short-line fault (`Z = 450 Ω`), the initial TRV slope jumps from `2.0 kV/µs` to `7.2 kV/µs`.

### Governing Equations

1. **Symmetric Instantaneous Fault Current (`T100s`, no DC offset):**
   $$i(t) = \hat{I}\sin(2\pi f t), \qquad \hat{I} = \sqrt{2}\,I_{\mathrm{sc}} = \sqrt{2}\times 40.0\text{ kA} = 56.57\text{ kA}$$
   $$\left.\frac{di}{dt}\right|_{i=0} = 2\pi f \hat{I} = 17.77\text{ A/µs}$$

2. **IEC 62271-100 4-Parameter TRV Envelope (`145 kV`, `T100s`, `kpp = 1.3`, `kaf = 1.4`):**
   $$V_{\phi,\mathrm{pk}} = \sqrt{\frac{2}{3}}\,U_r = \sqrt{\frac{2}{3}}\times 145\text{ kV} = 118.39\text{ kV}$$
   $$u_1 = 0.75\,k_{\mathrm{pp}}\,V_{\phi,\mathrm{pk}} = 115.4\text{ kV} \approx 115\text{ kV}, \qquad t_1 = \frac{u_1}{2.0\text{ kV/µs}} = 57.7\text{ µs} \approx 58\text{ µs}$$
   $$u_c = k_{\mathrm{af}}\,k_{\mathrm{pp}}\,V_{\phi,\mathrm{pk}} = 215.5\text{ kV} \approx 215\text{ kV}, \qquad t_2 = 3\,t_1 = 173.2\text{ µs} \approx 173\text{ µs}$$
   *(For comparison, non-effectively earthed $k_{\mathrm{pp}} = 1.5$ gives $u_c = 248.6\text{ kV} \approx 249\text{ kV}$ at $t_2 = 200\text{ µs}$.)*

3. **SF₆ Critical Pressure Ratio & Choked Sonic Jet Velocity ($\gamma = 1.094$, $M = 146.055\text{ g/mol}$):**
   $$\left(\frac{P_{\mathrm{puf}}}{P_0}\right)_{\mathrm{crit}} = \left(\frac{\gamma + 1}{2}\right)^{\frac{\gamma}{\gamma - 1}} = 1.707 \implies P_{\mathrm{choke}} = 1.707 \times 0.60\text{ MPa} = 1.024\text{ MPa} \approx 1.03\text{ MPa abs}$$
   $$T_{\mathrm{pk}} = T_0 \left(\frac{1.60}{0.60}\right)^{\frac{\gamma - 1}{\gamma}} = 318.9\text{ K}\;(45.8\,^{\circ}\mathrm{C}), \qquad c_{\mathrm{throat}} = \sqrt{\gamma R_{\mathrm{SF}_6}\,T_{\mathrm{throat}}} \approx 137.7\text{ m/s}$$

4. **L90 Short-Line Fault Initial TRV Slope (`Z = 450 Ω`):**
   $$\left.\frac{du}{dt}\right|_{\mathrm{L90}} = 0.9\,Z \left.\frac{di}{dt}\right|_{i=0} = 0.9 \times 450\;\Omega \times 17.77\text{ A/µs} = 7.20\text{ kV/µs}$$

### Calibrated Parameters (1:1 Match with `CFG` in `LAB-034-01_9x16_en.html`)

| Parameter | Symbol | Value | Notes |
| :--- | :--- | :--- | :--- |
| Rated voltage / frequency | `Ur` / `f` | `145 kV` / `50 Hz` | `T = 20.0 ms` (`10.0 ms` half-cycle) |
| Rated continuous current | `Ir` | `3,150 A` | Silver-plated main contacts + sliding fingers |
| Symmetric breaking current | `Isc` (`T100s`) | `40.0 kA RMS` | No DC offset (`T100a` reaches `~100 kA` peak) |
| Instantaneous peak current | `i(t)` | `±56.6 kA` | `56.57 kA` exact; `17.77 A/µs` zero-crossing slope |
| Total stroke / arcing gap | `s` / `g` | `198 mm` / `150 mm` | `48 mm` pre-travel + `150 mm` open gap (`144 mm` @ `40 ms`) |
| Contact timing | `tMain` / `tArc` / `tClear` | `18.0 / 22.0 / 40.0 ms` | Arc-free Ag transfer; `18.0 ms` arcing time; `8.0 m/s` avg |
| SF₆ rest / pre-comp / peak / clear | `P₀` / `Ppuf` | `0.60 / 0.85 / 1.60 / 1.34 MPa abs` | `1.21 MPa` @ `30 ms`; blowdown `τ = 10.5 ms` |
| Choking threshold / sonic speed | `Pchoke` / `c` | `1.03 MPa abs` / `135–138 m/s` | `vjet ≈ 45 m/s` choked by thermal clogging @ `35 ms` |
| Arc plasma / energy | `Tarc` / `Earc` | `20,000 K` / `0.96 MJ` | PTFE nozzle throat + hollow fixed CuW tulip |
| 4-param TRV (`kpp = 1.3`, `kaf = 1.4`) | `u₁, t₁` / `uc, t₂` | `115 kV @ 58 µs` / `215 kV @ 173 µs` | `td = 2.0 µs`, `du/dt = 2.0 kV/µs` |
| Environmental metric | `GWP₁₀₀` / lifetime | `≈ 23,500–25,200` / `> 1,000 yr` | SF₄ recombination + zeolite/alumina molecular sieve |
| Simulation timing & export | `dur` / `scale` | `14.0 s` (`60 fps`) / `250× slower` | `0–50 ms` mapped to `0.0–12.5 s`; reset `12.5–14.0 s` |

### Export Verification Note
- Press `[R]` in `LAB-034-01_9x16_en.html` to trigger offline frame-by-frame WebCodecs MP4 export (`MiniMp4Muxer` + `OfflineAudioContext`, `1080×1920`, `60 fps`, `14.0 s`, filename `LAB-034-01_9x16_en.mp4`). Browser/WebCodecs and `ffprobe` validation were not executed during this documentation pass.

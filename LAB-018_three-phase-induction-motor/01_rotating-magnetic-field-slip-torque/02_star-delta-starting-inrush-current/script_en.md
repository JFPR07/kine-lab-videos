<!-- Repo path: LAB-018_three-phase-induction-motor/02_star-delta-starting-inrush-current/script_en.md -->

## (A) YouTube Shorts (Vertical 9:16, 14 s loop)

**Title:** Star-Delta Starter: 162 A vs. 486 A Motor Inrush (45 kW)

**Description:**
Direct-on-line starting hits a 45 kW, 400 V, 50 Hz 2-pole induction motor with 486 A (6.0× rated current) and 265 N·m (1.8× rated torque). A Star-Delta (Y-Δ) starter connects the windings in Star first—dropping coil voltage to 230.9 V (57.7%), cutting starting line current to 162 A (2.0× Iₙ) and starting torque to 88 N·m (1/3 of DOL)—before a 50 ms open transition swaps to Delta (400.0 V, 81 A, 147 N·m, 2,928 rpm). Calibrated Real-World Design; the 50 ms dead gap is visually expanded 12× to 0.60 s and the ~275 A changeover spike is illustrative.
#Shorts #Engineering #KINElab #StarDelta #ElectricalEngineering #InductionMotor

**Tags:**
star delta starter, wye delta starter, induction motor starting, inrush current, 45 kW electric motor, three phase motor, KM1 KM2 KM3 interlock, electrical control panel, engineering simulation, KINE lab

**Pinned comment:**
If this 45 kW motor drove a loaded jaw crusher instead of a centrifugal pump, would Star's 88 N·m starting torque still be enough to reach 2,490 rpm before switching to Delta?

---

## (B) YouTube Long-form Reference (Optional 16:9 Companion)

**Title:** Star-Delta (Y-Δ) Starter Explained: Cutting 45 kW Motor Inrush by 67%

**Description:**
When starting a 45 kW, 400 V, 50 Hz 2-pole squirrel-cage induction motor, direct-on-line (DOL) connection pulls 486 A (6.0× Iₙ). Using a six-lead terminal box and three interlocked contactors (KM1 main ≥ 47 A, KM2 star ≥ 27 A, KM3 delta ≥ 47 A) with an 81 A main-line thermal overload relay, Star-Delta starting reduces coil voltage to V_L / √3 = 230.9 V during run-up, cutting both line current and electromagnetic torque to one third of DOL until changeover at 85% speed (2,490 rpm). Calibrated Real-World Design (dead gap expanded 12×; changeover transient peak ~275 A illustrative).

**Chapters:**
- 00:00 — Star (Y) start: KM1 + KM2 closed, 230.9 V per coil, 162 A peak, 88 N·m, run-up to 2,490 rpm
- 00:04 — Open transition (50 ms dead gap expanded): KM2 opens (0 A, interlock active), KM3 closes with ~275 A illustrative transient
- 00:09 — Delta (Δ) steady run: KM1 + KM3 closed, 400.0 V per coil, 81 A line (46.8 A phase), 147 N·m, 2,928 rpm

**Thumbnail brief:** Split cutaway of the Y-Δ power schematic showing the glowing U2–V2–W2 star bridge beside the KM2/KM3 mechanical interlock and the bold callout "162 A vs. 486 A (-67%)".

**End-screen CTA:** Watch LAB-018-01 to see how the rotating stator magnetic field inside this exact 45 kW motor creates torque and slip.

---

## (C) Instagram Reels (Vertical 9:16)

**Caption:**
How do you start a 45 kW motor without pulling 486 A off the plant bus?

A direct-on-line (DOL) start puts full 400.0 V across each winding immediately—drawing 486 A (6.0× rated current) with 265 N·m starting torque.

A Star-Delta (Y-Δ) starter splits the sequence across six motor leads (U1–U2, V1–V2, W1–W2) and three mechanically interlocked contactors:

• Star (Y) start — KM1 + KM2 closed: U2–V2–W2 are bridged to a common neutral. Each coil sees 400.0 / √3 = 230.9 V (57.7%). Line current drops to 162 A (2.0× Iₙ, 1/3 of DOL) and torque drops to 88 N·m (1/3 of DOL) as the centrifugal pump accelerates to 2,490 rpm (~85% of rated speed).
• Open transition — 50 ms dead time (visually expanded 12×): KM2 opens first while the mechanical interlock blocks simultaneous closure, dropping current to 0 A and silencing the magnetic hum. KM3 then closes, producing a brief illustrative changeover transient (~275 A) as the residual motor EMF meets the supply.
• Delta (Δ) run — KM1 + KM3 closed: windings rewire as U1–W2, V1–U2, and W1–V2 under full 400.0 V line voltage, settling at 2,928 rpm, 81 A line current (46.8 A per winding), and 147 N·m rated torque.

Key sizing (Calibrated Real-World Design):
• Main contactor KM1 ≥ 47 A AC-3
• Star contactor KM2 ≥ 27 A AC-3
• Delta contactor KM3 ≥ 47 A AC-3
• Main-line overload relay OLR = 81 A (upstream of Δ tap)

Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #ElectricalEngineering #InductionMotor #StarDelta #MotorControl #IndustrialAutomation #Switchgear #ThreePhase #PowerEngineering #Electromechanics #ControlPanel #EngineeringSimulation #STEM #Physics #MechanicalEngineering #CentrifugalPump #PlantEngineering #LowVoltage #MotorStarter #InrushCurrent #ACMotors #EngineeringEducation #TechnicalDrawing

**Cover text:** 162 A vs. 486 A Motor Start

**Alt text:** Technical animation comparing a 486 A direct-on-line inrush curve against a 162 A Star-Delta starting curve for a 45 kW 400 V three-phase induction motor driving a centrifugal pump, with a live cutaway schematic of QF, OLR, KM1, KM2, KM3, and their mechanical interlock.

---

## (D) Technical Parameters (GitHub Documentation)

**Modeling Mode:** **Calibrated Real-World Design** (matched 1:1 to the motor nameplate parameters of `LAB-018-01`; the 50 ms open-transition dead time is visually expanded $12\times$ to $0.60\text{ s}$ for clarity, and the changeover current spike of $275\text{ A}$ is explicitly illustrative).

### Governing Equations

1. **Synchronous & Rated Speed (2-pole, 50 Hz, 2.4% slip):**
   $$n_s = \frac{120 f}{p} = \frac{120 \times 50}{2} = 3000\text{ rpm}, \qquad n_r = n_s (1 - s) = 3000 (1 - 0.024) = 2928\text{ rpm}$$

2. **Rated Electromagnetic Torque & Delta Winding Current:**
   $$\tau_N = \frac{P_N}{\omega_N} = \frac{45\,000}{2\pi \times 2928 / 60} \approx 146.76 \rightarrow 147\text{ N}\cdot\text{m}$$
   $$I_{\phi,\Delta} = \frac{I_N}{\sqrt{3}} = \frac{81}{\sqrt{3}} \approx 46.77 \rightarrow 46.8\text{ A}$$
   $$S_N = \sqrt{3}\,V_L\,I_N = \sqrt{3} \times 400 \times 81 \approx 56.12\text{ kVA} \quad (\eta \cos\varphi \approx 0.802)$$

3. **Star (Y) Reduction Factors Relative to Direct-on-Line (DOL):**
   $$V_{\phi,Y} = \frac{V_L}{\sqrt{3}} = \frac{400.0}{\sqrt{3}} \approx 230.94\text{ V} \;\;(57.7\%)$$
   $$I_{\text{start},Y} = \frac{I_{\text{start},\text{DOL}}}{3} = \frac{6.0 \times 81}{3} = \frac{486}{3} = 162\text{ A} \;\;(2.0\times I_N,\; 33.3\%\text{ of DOL})$$
   $$\tau_{\text{start},Y} = \frac{\tau_{\text{start},\text{DOL}}}{3} = \frac{1.8 \times 147}{3} \approx \frac{265}{3} \approx 88.3 \rightarrow 88\text{ N}\cdot\text{m} \;\;(0.60\times \tau_N,\; 33.3\%\text{ of DOL})$$

4. **AC-3 Contactor & Overload Sizing (Supply-Side Delta Tap, Generic Standard Practice):**
   - With the Delta feeder tapped upstream of `KM1` (after `QF` and `OLR`), `KM1` and `KM3` carry phase current:
     $$I_{\text{KM1,min}} = I_{\text{KM3,min}} = \frac{I_N}{\sqrt{3}} \approx 46.8\text{ A} \implies \ge 47\text{ A (AC-3)}$$
   - Star contactor `KM2` sizing rule (short-duration start duty):
     $$I_{\text{KM2,min}} = \frac{I_N}{3} = \frac{81}{3} = 27.0\text{ A} \implies \ge 27\text{ A (AC-3)}$$
   - Thermal overload relay `OLR` mounted in the main supply line (upstream of the `KM1`/`KM3` split) senses full line current and is set to $1.00\,I_N = 81\text{ A}$. *(Note: if an overload relay is relocated inside the Delta loop downstream of `KM1`, its equivalent setting is $0.577\,I_N = 46.8\text{ A}$.)*

5. **Exact Delta Terminal Rotation (KM3 Closed):**
   - Winding U (`U1–U2`): `U1 ← L1`, `U2 ← L2` → $V_{U1\text{-}U2} = 400.0\text{ V}$
   - Winding V (`V1–V2`): `V1 ← L2`, `V2 ← L3` → $V_{V1\text{-}V2} = 400.0\text{ V}$
   - Winding W (`W1–W2`): `W1 ← L3`, `W2 ← L1` → $V_{W1\text{-}W2} = 400.0\text{ V}$

### Calibrated Parameter Table (`CFG` Single Source of Truth)

| Parameter | Symbol | Value | Unit / Note |
| --- | --- | --- | --- |
| Rated shaft power | $P_N$ | 45.0 | kW |
| Line-to-line voltage / Frequency | $V_L / f$ | 400.0 / 50 | V / Hz (3-phase) |
| Magnetic poles / Sync speed | $p / n_s$ | 2 / 3,000 | poles / rpm |
| Rated slip / Speed | $s / n_r$ | 2.4 / 2,928 | % / rpm |
| Rated line current (Δ) | $I_N$ | 81 | A |
| Rated phase current (Δ) | $I_{\phi,\Delta}$ | 46.8 | A ($81/\sqrt{3}$) |
| Rated shaft torque | $\tau_N$ | 147 | N·m |
| DOL reference inrush / torque | $I_{\text{DOL}} / \tau_{\text{DOL}}$ | 486 / 265 | A ($6.0\times I_N$) / N·m ($1.8\times \tau_N$) |
| Star phase voltage | $V_{\phi,Y}$ | 230.9 | V ($57.7\%$ of $V_L$) |
| Star start current / torque | $I_{\text{start},Y} / \tau_{\text{start},Y}$ | 162 / 88 | A ($2.0\times I_N$) / N·m ($0.60\times \tau_N$) |
| Star end-of-ramp current | $I_{\text{end},Y}$ | 64 | A (just prior to Y→Δ open gap) |
| Changeover speed | $n_{\text{sw}}$ | 2,490 | rpm ($\approx 85\%$ of $n_r$) |
| Open-transition dead time | $t_{\text{dead}}$ | 50 | ms (displayed $12\times$ slower: $0.60\text{ s}$) |
| Changeover transient spike | $I_{\text{trans}}$ | 275 | A (illustrative, $3.4\times I_N$) |
| Contactor sizing (AC-3) | `KM1` / `KM2` / `KM3` | ≥ 47 / ≥ 27 / ≥ 47 | A (Main / Star / Delta) |
| Thermal overload relay setting | `OLR` | 81 | A (main line, upstream of Δ tap) |
| Cycle duration / Frame rate | $T / \text{fps}$ | 14.0 / 60 | s / fps ($840$ frames) |
| Keyframe holds (`1` / `2` / `3`) | $t_1 / t_2 / t_3$ | 3.20 / 7.10 / 10.50 | s (Star / Y→Δ / Delta) |

### Timeline Summary (14.0 s Deterministic Loop)

| Interval | State | Closed Contactors | Coil Voltage $V_\phi$ | Line Current $I_{\text{line}}$ |
| --- | --- | --- | --- | --- |
| `0.00 – 1.50 s` | Standby | `QF` only | `0.0 V` | `0 A` |
| `1.50 – 6.50 s` | Star (Y) run-up | `QF`, `KM1`, `KM2` | `230.9 V` | `162 A → 64 A` |
| `6.50 – 7.10 s` | Open transition (50 ms × 12) | `QF`, `KM1` (`KM2`/`KM3` open) | `0.0 V` | `0 A` (interlock active) |
| `7.10 – 8.00 s` | Delta (Δ) close + transient | `QF`, `KM1`, `KM3` | `400.0 V` | `~275 A* → 81 A` |
| `8.00 – 12.80 s` | Delta (Δ) steady run | `QF`, `KM1`, `KM3` | `400.0 V` | `81 A` (`46.8 A` phase) |
| `12.80 – 14.00 s` | Stop & coast-down | `QF` only | `0.0 V` | `0 A` (`2,928 → 0 rpm`) |

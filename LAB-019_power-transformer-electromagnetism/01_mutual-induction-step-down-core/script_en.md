# LAB-019-01 — Power Transformer Electromagnetism: Mutual Induction & Step-Down Core (9:16 Vertical)

## YouTube Shorts

**Title:**
```text
Stepping 13.8 kV Down to 240 V at 99.1% Efficiency Without Moving Parts
```

**Description:**
```text
How does a 167 kVA pole-mounted distribution transformer step 13,800 V down to 240 V with zero mechanical contact? Inside the sealed steel tank, a 690-turn primary winding sets up an alternating ±75.0 mWb magnetic flux (1.60 T peak) inside a 0.27 mm laminated CRGO silicon-steel core, inducing 240 V and 696 A across a 12-turn heavy-copper secondary winding at 99.1% efficiency. Calibrated real-world design shown 180× slower.

#Shorts #Engineering #KINElab #PowerTransformer #Electromagnetism #ElectricalEngineering #DistributionGrid #HighVoltage #Physics #Transformers
```

**Tags:**
```text
pole mounted transformer, distribution transformer, mutual induction, electromagnetic induction, 13.8 kV to 240 V, step down transformer, laminated silicon steel core, CRGO core, turns ratio, electrical engineering, KINE lab, KINETIA
```

**Pinned comment:**
```text
Why does the 240 V secondary winding require 12 turns of heavy rectangular copper bars while the 13.8 kV primary uses 690 turns of thin insulated wire?
```

---


## Instagram Reels

**Caption:**
```text
Stepping 13.8 kV down to 240 V with 99.1% efficiency: resistive dividers, or mutual induction in a laminated core?

A resistive voltage divider would waste over 98% of your electrical energy as heat before reaching a single building. Instead, a 167 kVA pole-mounted distribution transformer transfers power across complete galvanic isolation using alternating magnetism:

- Laminated CRGO Silicon-Steel Core (0.27 mm sheets, 469 cm²): Insulated grain-oriented silicon-steel laminations suppress eddy currents while channeling ±75.0 mWb of alternating magnetic flux (1.60 T peak) clockwise and counter-clockwise 120 times per second.
- Turns Ratio (N₁ : N₂ = 690 : 12 = 57.5 : 1): Energizing the 690-turn fine-wire primary at 13.8 kV induces an in-phase 240 V across the 12-turn heavy copper bar secondary—multiplying current from 12.1 A up to 696 A at rated 167 kVA load (and 870 A at 125% peak demand, 209 kVA) with only 1.5 kW of losses (99.1% efficiency).

Calibrated real-world design · 60 Hz cycle shown 180× slower.

Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #ElectricalEngineering #PowerTransformer #DistributionTransformer #Electromagnetism #PowerGrid #MutualInduction #EngineeringDesign #PhysicsSimulation #TechnicalDrawing #CAD #STEM #EnergyInfrastructure #FaradaysLaw #MagneticFlux #Transformers #GridEngineering #HighVoltage #ElectricGrid
```

**Cover text:**
```text
13.8 kV to 240 V at 99.1% Efficiency
```

**Alt text:**
```text
Technical CAD animation of a 167 kVA overhead pole-mounted distribution transformer with a rectangular cutaway box (A) revealing alternating magnetic flux inside a laminated silicon-steel core coupling a blue 690-turn primary winding to a red 12-turn secondary winding, paired with a semicircular core-flux gauge and live kilowatt power-balance bars.
```
---

## Technical Parameters

### Modeling Mode Declaration
- **Mode:** **Calibrated Real-World Design** (anchored to standard ANSI/IEEE overhead single-phase oil-immersed distribution transformer specifications at $60\ \text{Hz}$, $167\ \text{kVA}$, $13.8\ \text{kV} / 240\ \text{V}$, using generic KINE lab technical nomenclature with zero commercial manufacturer or electric utility identifiers).

### Governing Equations

1. **Ideal & Practical Voltage / Turns Transformation Ratio ($a$):**
   $$\frac{V_1}{V_2} = \frac{N_1}{N_2} = \frac{690}{12} = 57.5$$

2. **Faraday's Law of Electromagnetic Induction & Peak Core Flux ($\Phi_{\max}$):**
   $$V_{1,\text{rms}} = \sqrt{2}\,\pi\,f\,N_1\,\Phi_{\max} \implies \Phi_{\max} = \frac{13,800\ \text{V}}{4.4429 \times 60\ \text{Hz} \times 690} = 75.0\ \text{mWb}$$
   $$B_{\max} = \frac{\Phi_{\max}}{A_{\text{core}}} = \frac{75.0 \times 10^{-3}\ \text{Wb}}{4.69 \times 10^{-2}\ \text{m}^2} = 1.60\ \text{T}$$

3. **Apparent Power & Current Scaling ($I_1, I_2$):**
   $$S_{\text{rated}} = V_{1,\text{rms}}\,I_{1,\text{rated}} = V_{2,\text{rms}}\,I_{2,\text{rated}} = 167\ \text{kVA}$$
   $$I_{1,\text{rated}} = \frac{167,000\ \text{VA}}{13,800\ \text{V}} = 12.1\ \text{A}, \qquad I_{2,\text{rated}} = \frac{167,000\ \text{VA}}{240\ \text{V}} = 696\ \text{A}$$

4. **Efficiency & Total Losses at Rated Load ($\eta$):**
   $$\eta = \frac{P_{\text{out}}}{P_{\text{out}} + P_{\text{core}} + P_{\text{Cu}}} = \frac{167\ \text{kW}}{167\ \text{kW} + 1.5\ \text{kW}} = 99.1\%$$

### System Specifications

| Parameter | Symbol | Value | Unit | Notes |
| :--- | :---: | :---: | :---: | :--- |
| Rated Apparent Power | $S_{\text{rated}}$ | $167$ | $\text{kVA}$ | Single-phase pole-mounted distribution transformer |
| Primary Nominal Voltage | $V_{1,\text{rms}}$ | $13.8$ | $\text{kV}$ | Peak sinusoidal voltage $\pm 19.52\ \text{kV}$ (Blue `#246BCE`) |
| Secondary Nominal Voltage | $V_{2,\text{rms}}$ | $240$ | $\text{V}$ | Peak sinusoidal voltage $\pm 339.4\ \text{V}$ (Red `#C83228`) |
| Line Frequency | $f$ | $60$ | $\text{Hz}$ | $3$ full sinusoidal cycles rendered over $14.0\ \text{s}$ |
| Winding Turns Ratio | $N_1 : N_2$ | $690 : 12$ | — | Step-down ratio $a = 57.5 : 1$ ($20.0\ \text{V/turn}$) |
| Core Net Cross-Sectional Area | $A_{\text{core}}$ | $469$ | $\text{cm}^2$ | Cold-rolled grain-oriented (CRGO) silicon steel |
| Core Lamination Thickness | $t_{\text{lam}}$ | $0.27$ | $\text{mm}$ | Oxide-insulated sheets suppressing eddy currents |
| Peak Magnetic Flux Density | $B_{\max}$ | $1.60$ | $\text{T}$ | Operating below CRGO saturation knee |
| Peak Alternating Core Flux | $\Phi_{\max}$ | $\pm 75.0$ | $\text{mWb}$ | Reverses direction ($\circlearrowright / \circlearrowleft$) every half-cycle |
| No-Load Excitation Current | $I_{1,0}$ | $0.35$ | $\text{A}$ | $0\%$ secondary load ($I_2 = 0\ \text{A}$) |
| Rated Load Currents ($100\%$) | $I_1 / I_2$ | $12.1 / 696$ | $\text{A}$ | $167\ \text{kVA}$ load at $99.1\%$ efficiency ($1.5\ \text{kW}$ loss) |
| Peak Demand Currents ($125\%$) | $I_1 / I_2$ | $15.1 / 870$ | $\text{A}$ | $209\ \text{kVA}$ short-term residential/commercial peak |
| Visual Time Scale | — | $180\times\text{ slower}$ | — | Deterministic $14.0\ \text{s}$ loop at $60\ \text{fps}$ |

### Cycle Timeline (`14.0 s` Deterministic Loop)

- **`0.0 – 3.8 s` (`Pos 1` — Key `[1]` @ `1.9 s`):** No-load excitation ($0\%$ load); primary energized at $13.8\ \text{kV}$ with $I_1 = 0.35\ \text{A}$ magnetizing current, alternating core flux $\Phi(t) = \pm 75.0\ \text{mWb}$ ($1.60\ \text{T}$), and $V_2 = 240\ \text{V}$ induced across open secondary ($I_2 = 0\ \text{A}$).
- **`3.8 – 9.2 s` (`Pos 2` — Key `[2]` @ `6.5 s`):** Rated load ($100\%$, $167\ \text{kVA}$); secondary supplies $I_2 = 696\ \text{A}$ at $240\ \text{V}$ and reflects $I_1 = 12.1\ \text{A}$ on the $13.8\ \text{kV}$ primary at $99.1\%$ efficiency ($1.5\ \text{kW}$ losses).
- **`9.2 – 12.6 s` (`Pos 3` — Key `[3]` @ `10.9 s`):** Residential/commercial demand peak ($125\%$, $209\ \text{kVA}$); higher coupled flux density raises currents to $I_2 = 870\ \text{A}$ and $I_1 = 15.1\ \text{A}$ while maintaining regulated $240\ \text{V}$ secondary output.
- **`12.6 – 14.0 s`:** Smooth unloading back to no-load excitation ($I_1 = 0.35\ \text{A}$, $I_2 = 0\ \text{A}$) for a seamless continuous loop.

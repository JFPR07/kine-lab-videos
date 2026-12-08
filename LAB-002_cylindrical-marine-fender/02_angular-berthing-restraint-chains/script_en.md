# LAB-002-02 — Social Media Copy & Metadata

- **Episode ID:** `LAB-002-02`
- **Topic:** Marine Cell Fender — Angular Berthing & Restraint Chains
- **Format:** `1080×1920` (9:16), `60 fps`, `14 Mbps`, `14 s` cycle (4× slower time scale)
- **Cover / Thumbnail Frame:** `0:05 – 0:06` (Pos 2: `+12.0°` chain arrest, `540 kN` tension chain load, `790 mm` shear)

---

## YouTube Shorts

### Title
```text
Berthing a 54,500-Ton Ship at 12° ⚙️ | Tension & Weight Restraint Chains
```

### Description
```text
Berthing a 54,500-ton ship at a 12° approach angle: unrestrained rubber cell, or tension & weight restraint chains?

- Geometry & Setup (Pos 1 — 12.0° Approach): A hollow cylindrical rubber cell fender (H₀ = 1,600 mm, Ø1,650 mm outer body, Ø920 mm inner bore) supports a 3.0 × 3.0 m square steel frontal panel faced with a 40 mm low-friction UHMW-PE pad. Before hull contact at v_b = 0.16 m/s, the panel sits vertical at 0.0° while 28 mm weight chains carry its 37 kN dead weight and twin 36 mm tension chains hang in slack catenary (12 kN).

- Asymmetric Angular Impact (Pos 2 — +12.0° Chain Arrest): When the inclined hull strikes the upper edge first, the shield pivots to +12.0° and compresses the upper rubber lobe to δ_top = 690 mm (vs. δ_bot = 110 mm below). Without restraint, shear and bending would overload the elastomer base; instead, the upper 36 mm open-link tension chain pulls straight into tension at F_chain = 540 kN (well within its 1,165 kN / 118.8 tf minimum breaking load) while the lower chain goes slack (4 kN).

- Flush Alignment & Recovery (Pos 3 — 0.0° Full Compression): As the hull rotates flush against the UHMW-PE face (α → 0.0°), the fender compresses symmetrically to δ = 840 mm (52.5% deflection), absorbing the berthing energy at a rated reaction of R = 1,453 kN while both 36 mm tension chains equalize at 65 kN before viscoelastic unloading resets the 14 s cycle (shown 4× slower).

Marine cell fender model with assumed physical parameters; illustrative reference case only · 14 s simulation cycle · 4× slower time scale — subscribe to KINE lab | by KINETIA (@kinelab.kinetia) for more engineering & physics simulations.

#KINElab #KINETIA #MarineEngineering #PortEngineering #CivilEngineering #StructuralEngineering #FenderSystems #MechanicalEngineering #PhysicsSimulation
```

---

## Instagram Reels

### Caption
```text
Berthing a 54,500-ton ship at a 12° approach angle: unrestrained rubber cell, or tension & weight restraint chains?

- Geometry & Setup (Pos 1 — 12.0° Approach): A hollow cylindrical rubber cell fender (H₀ = 1,600 mm, Ø1,650 mm outer body, Ø920 mm inner bore) supports a 3.0 × 3.0 m square steel frontal panel faced with a 40 mm low-friction UHMW-PE pad. Before hull contact at v_b = 0.16 m/s, the panel sits vertical at 0.0° while 28 mm weight chains carry its 37 kN dead weight and twin 36 mm tension chains hang in slack catenary (12 kN).

- Asymmetric Angular Impact (Pos 2 — +12.0° Chain Arrest): When the inclined hull strikes the upper edge first, the shield pivots to +12.0° and compresses the upper rubber lobe to δ_top = 690 mm (vs. δ_bot = 110 mm below). Without restraint, shear and bending would overload the elastomer base; instead, the upper 36 mm open-link tension chain pulls straight into tension at F_chain = 540 kN (well within its 1,165 kN / 118.8 tf minimum breaking load) while the lower chain goes slack (4 kN).

- Flush Alignment & Recovery (Pos 3 — 0.0° Full Compression): As the hull rotates flush against the UHMW-PE face (α → 0.0°), the fender compresses symmetrically to δ = 840 mm (52.5% deflection), absorbing the berthing energy at a rated reaction of R = 1,453 kN while both 36 mm tension chains equalize at 65 kN before viscoelastic unloading resets the 14 s cycle (shown 4× slower).

Marine cell fender model with assumed physical parameters; illustrative reference case only · 14 s simulation cycle · 4× slower time scale — KINE lab | by KINETIA.
Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #MarineEngineering #PortEngineering #CivilEngineering #StructuralEngineering #FenderSystems #MechanicalEngineering #PhysicsSimulation
```

---

## Technical Parameters & Simulation Notes

- **Mean & Asymmetric Cell Deflection:**
  $$\delta_{\text{mean}}(t) = \frac{\delta_{\text{top}}(t) + \delta_{\text{bot}}(t)}{2}, \qquad \varepsilon(t) = \frac{\delta_{\text{mean}}(t)}{H_0}$$
- **Nonlinear Buckling-Plateau Reaction Characteristic:**
  $$R(\varepsilon) = R_{\max} \left( 1.32\,\varepsilon_{\text{norm}} - 0.32\,\varepsilon_{\text{norm}}^2 \right), \qquad \varepsilon_{\text{norm}} = \frac{\delta_{\text{mean}}}{\delta_{\max}}$$
- **Tension Chain Safety Factor at Peak Angular Arrest ($\alpha = 12.0^\circ$):**
  $$\text{SF}_{\text{chain}} = \frac{\text{MBL}_{36\,\text{mm}}}{F_{\text{chain, peak}}} = \frac{1{,}165\text{ kN}}{540\text{ kN}} \approx 2.16$$
- **Operating States (14 s cycle, 4× slower time scale):**
  - **Pos 1 (12.0° Approach):** Panel tilt $0.0^\circ$, deflection $\delta = 0\text{ mm}$, $28\text{ mm}$ weight chains supporting $37\text{ kN}$ panel dead weight, twin $36\text{ mm}$ tension chains at $12\text{ kN}$ slack catenary.
  - **Pos 2 (+12.0° Chain Arrest):** Upper lobe $\delta_{\text{top}} = 690\text{ mm}$ vs. lower lobe $\delta_{\text{bot}} = 110\text{ mm}$ ($\delta_{\text{mean}} = 400\text{ mm}$, shear $790\text{ mm}$), upper $36\text{ mm}$ chain at $F_{\text{chain}} = 540\text{ kN}$ ($1{,}165\text{ kN}$ / $118.8\text{ tf}$ MBL), lower chain slack at $4\text{ kN}$.
  - **Pos 3 (0.0° Full Compression):** Symmetric compression $\delta = 840\text{ mm}$ ($52.5\%$), rated reaction $R = 1{,}453\text{ kN}$, both $36\text{ mm}$ tension chains equalized at $65\text{ kN}$ before viscoelastic unloading resets the $14\text{ s}$ cycle.

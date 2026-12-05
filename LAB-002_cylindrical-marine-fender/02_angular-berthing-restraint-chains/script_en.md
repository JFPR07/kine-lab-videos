# LAB-002-02 — Marine Cell Fender: Angular Berthing & Restraint Chains

## Social Media Copy

Berthing a 54,500-ton ship at a 12° approach angle: unrestrained rubber cell, or tension & weight restraint chains?

• **Geometry & Setup (Pos 1 — 12.0° Approach):** A hollow cylindrical rubber cell fender (H₀ = 1,600 mm, Ø1,650 mm outer body, Ø920 mm inner bore) supports a 3.0 × 3.0 m square steel frontal panel faced with a 40 mm low-friction UHMW-PE pad. Before hull contact at v_b = 0.16 m/s, the panel sits vertical at 0.0° while 28 mm weight chains carry its 37 kN dead weight and twin 36 mm tension chains hang in slack catenary (12 kN).

• **Asymmetric Angular Impact (Pos 2 — +12.0° Chain Arrest):** When the inclined hull strikes the upper edge first, the shield pivots to +12.0° and compresses the upper rubber lobe to δ_top = 690 mm (vs. δ_bot = 110 mm below). Without restraint, shear and bending would overload the elastomer base; instead, the upper 36 mm open-link tension chain pulls straight into tension at F_chain = 540 kN (well within its 1,165 kN / 118.8 tf minimum breaking load) while the lower chain goes slack (4 kN).

• **Flush Alignment & Recovery (Pos 3 — 0.0° Full Compression):** As the hull rotates flush against the UHMW-PE face (α → 0.0°), the fender compresses symmetrically to δ = 840 mm (52.5% deflection), absorbing the berthing energy at a rated reaction of R = 1,453 kN while both 36 mm tension chains equalize at 65 kN before viscoelastic unloading resets the 14 s cycle (shown 4× slower).

#KINElab #KINETIA #MarineEngineering #PortEngineering #CivilEngineering #StructuralEngineering #FenderSystems #MechanicalEngineering #PhysicsSimulation

---

## Technical Parameters

### Governing Kinematics & Structural Relations

1. **Mean & Asymmetric Cell Deflection:**
   $$\delta_{\text{mean}}(t) = \frac{\delta_{\text{top}}(t) + \delta_{\text{bot}}(t)}{2}, \qquad \varepsilon(t) = \frac{\delta_{\text{mean}}(t)}{H_0}$$

2. **Nonlinear Buckling-Plateau Reaction Characteristic:**
   $$R(\varepsilon) = R_{\max} \left( 1.32\,\varepsilon_{\text{norm}} - 0.32\,\varepsilon_{\text{norm}}^2 \right), \qquad \varepsilon_{\text{norm}} = \frac{\delta_{\text{mean}}}{\delta_{\max}}$$

3. **Tension Chain Safety Factor at Peak Angular Arrest ($\alpha = 12.0^\circ$):**
   $$\text{SF}_{\text{chain}} = \frac{\text{MBL}_{36\,\text{mm}}}{F_{\text{chain, peak}}} = \frac{1{,}165\text{ kN}}{540\text{ kN}} \approx 2.16$$

### Physical & Simulation Parameter Table

| Parameter | Symbol | Value | Unit / Notes |
| :--- | :---: | :---: | :--- |
| Cell fender nominal height | $H_0$ | $1{,}600$ | $\text{mm}$ (hollow cylindrical elastomer) |
| Cell outer body / bore / flange diameter | $D_{\text{out}} / D_{\text{bore}} / D_{\text{fl}}$ | $1{,}650 / 920 / 2{,}000$ | $\text{mm}$ |
| Square steel frontal panel dimensions | $W \times H \times d$ | $3{,}000 \times 3{,}000 \times 320$ | $\text{mm}$ (box-girder frame) |
| Low-friction facing pad thickness | $t_{\text{pad}}$ | $40$ | $\text{mm}$ (blue UHMW-PE) |
| Vessel displacement & approach velocity | $\Delta \,/\, v_b$ | $54{,}500\text{ t} \,/\, 0.16\text{ m/s}$ | Bulk carrier berthing condition |
| Maximum angular berthing angle | $\alpha_{\max}$ | $12.0^\circ$ | Angular limit before flush alignment |
| Asymmetric lobe deflection ($\alpha = 12.0^\circ$) | $\delta_{\text{top}} \,/\, \delta_{\text{bot}}$ | $690 \,/\, 110$ | $\text{mm}$ (at $+12.0^\circ$ panel tilt) |
| Rated flush deflection & reaction ($\alpha = 0.0^\circ$) | $\delta_{\max} \,/\, R_{\max}$ | $840\text{ mm} \,/\, 1{,}453\text{ kN}$ | $52.5\%$ nominal cell deflection |
| Tension/shear restraint chains (2 assemblies) | $d_t \,/\, \text{MBL}_t$ | $36\text{ mm} \,/\, 118.8\text{ tf } (1{,}165\text{ kN})$ | Grade 3 open-link ($7$ links each) |
| Tension chain load (idle / peak $12^\circ$ / flush $0^\circ$) | $F_{\text{chain}}$ | $12 \,/\, 540 \,/\, 65$ | $\text{kN}$ |
| Weight suspension chain assembly | $d_w \,/\, \text{MBL}_w$ | $28\text{ mm} \,/\, 73.0\text{ tf } (716\text{ kN})$ | Grade 3 ($6 + 7$ links + turnbuckle) |
| Frontal panel dead-weight suspension load | $W_{\text{panel}}$ | $37$ | $\text{kN}$ |
| Animation loop & time dilation factor | $T_{\text{loop}}$ | $14.0\text{ s}$ | Shown $4\times$ slower than real time |

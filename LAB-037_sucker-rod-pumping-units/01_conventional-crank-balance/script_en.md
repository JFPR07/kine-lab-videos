## YouTube Shorts (9:16, ≤ 60 s)

**Title**
```text
Lifting 18,000 lb Every 7.5 s: Why Pump Jacks Balance Torque
```

**Description**
```text
A conventional Class I API 11E beam pumping unit lifts an 18,000 lb peak polished rod load over a 120 in stroke every 7.5 s (8.0 SPM), averaging 143.2 k in·lb (18.2 hp) across a 320D speed reducer.
Crank-arm counterweights store energy during the 10,500 lb downstroke and assist the 18,000 lb upstroke across a 182.51° up / 177.49° down cycle (shown 1.87× slower, CCW with well on left).
Part 1 of 4 comparing Conventional, Class III Offset, Air-Balanced, and Beam-Balanced geometries under Calibrated API 11E Idealized-Load Design.

#Shorts #Engineering #KINElab #OilAndGas #MechanicalEngineering #PetroleumEngineering
```

**Tags**
```text
sucker rod pump, pump jack, API 11E, conventional pumping unit, crank counterweight, torque factor, four-bar linkage, petroleum engineering, mechanical engineering, artificial lift, engineering simulation
```

**Pinned comment**
```text
Next in this 4-part series we flip the Class I linkage into a Class III Offset geometry (195.10° upstroke vs. 164.90° downstroke). Before it drops: why do you think extending the upstroke by 12.6° helps reduce peak gearbox torque on the heavy 18,000 lb lift?
```

---

## Instagram Reels (9:16)

**Caption**
```text
Lifting 18,000 lb every 7.5 seconds would hammer a 320D gearbox without crank counterweights.

This is Part 1 of 4 in our API 11E sucker-rod pumping unit series: the Conventional Class I geometry (S = 120 in, 8.0 SPM, 1.87× slower). Watch the full four-bar linkage drive the polished rod upward for 182.51° of crank rotation and back down for 177.49° (CCW view with well on left, dynamically mirrored to CW with well on right).

During the upstroke, the traveling valve closes and lifts both the 10,500 lb buoyed rod string and the 7,500 lb fluid load (18,000 lb total PRL). During the downstroke, the traveling valve opens and rod weight drops back to 10,500 lb while gravity charges the forged crank counterweights.

Across one 120 in stroke, net shaft torque averages 143.2 k in·lb (18.2 hp average polished-rod power) regardless of unit type — changing the linkage geometry and counterbalance method only reshapes the peaks against the 320 k in·lb speed-reducer rating.

Model basis: Calibrated API 11E Idealized-Load Design (6.0° smooth cosine load ramp around BDC/TDC; zero friction, rod stretch, or rod-string inertia; beam tail inertia included only in Unit B).

Up next in Part 2/4: Class III Offset geometry (195.10° upstroke vs. 164.90° downstroke).

Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #OilAndGas #PetroleumEngineering #MechanicalEngineering #SuckerRodPump #PumpJack #ArtificialLift #API11E #FourBarLinkage #Kinematics #EngineeringSimulation #OilfieldEngineering #DrillingAndProduction #ProductionEngineering #Gearbox #TorqueAnalysis #Counterweight #CAD #TechnicalDiagram #EngineeringExplained #STEM #Machinery #IndustrialEngineering #UpstreamOilAndGas #MechanicalDesign
```
**Pinned comment**
```text
18,000 lb up, 10,500 lb down—do you tune crank weights by peak gearbox torque, or just balance motor amps in the field? ⚖️⚙️

Drop your take below 👇🔥
```

**Cover text**
```text
Why Pump Jacks Need Crank Counterweights
```

**Alt text**
```text
Technical cutaway animation of a Conventional Class I API 11E sucker-rod pumping unit lifting an 18,000 lb peak load on a 120 in stroke every 7.5 seconds, paired with live crank torque, torque factor, and four-unit comparison plots.
```

---

## Technical Parameters (GitHub)

### 1. Shared Episode Constants (`const CFG.shared`)

| Parameter | Symbol | Value | Unit |
| :--- | :---: | :---: | :--- |
| Target polished-rod stroke | $S_{\text{target}}$ | `120.0` | in (`3.048 m`) |
| Pumping speed | $N$ | `8.0` | SPM |
| Real cycle period | $T_{\text{real}}$ | `7.5` | s |
| Animation duration (playback factor) | $T_{\text{anim}}$ | `14.0` (`1.87× slower`) | s |
| Crank angular speed | $\omega$ | `0.837758` | rad/s |
| Buoyed rod-string weight | $W_{rf}$ | `10,500` | lb |
| Fluid load on plunger | $F_0$ | `7,500` | lb |
| Idealized upstroke load | $PRL_{\text{up}}$ | `18,000` | lb |
| Idealized downstroke load | $PRL_{\text{down}}$ | `10,500` | lb |
| Mean polished-rod load | $W_{\text{mean}}$ | `14,250` | lb |
| Cosine ramp width (around BDC & TDC) | $\Delta\theta_{\text{ramp}}$ | `6.0` | deg |
| Speed reducer rating (`320D`) | $T_{\text{rated}}$ | `320.0` | k in·lb |
| Gravitational acceleration | $g$ | `386.09` | in/s² |
| Angular mesh / FD step | $N_{\text{grid}} / \Delta\theta_{\text{FD}}$ | `360` / `0.05` | pts / deg |
| Hold timestamps (`[1] / [2] / [3]`) | $t_{\text{hold}}$ | `3.5 / 7.1 / 10.6` | s |

### 2. Governing Equations (API Spec 11E)

**Four-bar linkage closure (origin at crankshaft $O_2$, well on left, $+x$ right, $+y$ up):**

$$K(\theta_K) = \begin{pmatrix} R\cos\theta_K \\ R\sin\theta_K \end{pmatrix}, \qquad S = \begin{pmatrix} s_I\, I \\ H \end{pmatrix}, \qquad s_I = \begin{cases} -1 & \text{Class I (C, B)} \\ +1 & \text{Class III (M, A)} \end{cases}$$

$$d = \|S - K\|, \qquad a = \frac{P^2 - C^2 + d^2}{2d}, \qquad h = \sqrt{P^2 - a^2}$$

$$E = K + a\,\hat{e} + s_E\, h\,\hat{p}, \qquad \hat{e} = \frac{S - K}{d}, \quad \hat{p} = (-\hat{e}_y, \hat{e}_x), \quad s_E = \begin{cases} -1 & \text{Class I} \\ +1 & \text{Class III} \end{cases}$$

$$\beta(\theta) = \begin{cases} \operatorname{atan2}(S_y - E_y,\; E_x - S_x) & \text{Class I} \\ \gamma_0 - \operatorname{atan2}(S_y - E_y,\; S_x - E_x) & \text{Class III} \end{cases}$$

For Class III units (M and A), $P$ and $R$ are solved exactly from collinearity at $\gamma = \gamma_0 \pm \frac{S_{\text{target}}}{2A}$ so that $S = 120.00\text{ in}$.

**Polished-rod position and torque factor ($TF$):**

$$s(\theta) = A\bigl(\beta(\theta) - \beta_{\min}\bigr), \qquad TF(\theta) = \frac{ds}{d\theta} = A\frac{d\beta}{d\theta} \approx A\,\frac{\beta(\theta + \Delta\theta_{\text{FD}}) - \beta(\theta - \Delta\theta_{\text{FD}})}{2\,\Delta\theta_{\text{FD}}}$$

**Gearbox net torque and counterbalance modes:**

$$T_{\text{net}}(\theta) = TF(\theta)\cdot PRL(\theta) - T_{\text{cb}}(\theta) + T_{\text{inert}}(\theta)$$

- Crank-balanced units (C, M; $T_{\text{cb}}$ in $\text{in}\cdot\text{lb}$ or $\text{k in}\cdot\text{lb}$):
  $$T_{\text{cb}}(\theta) = -d_{\text{rot}}\,M_{\text{cb}}\cos\bigl(\theta_K(\theta) + \tau_{\text{raw}}\bigr), \qquad d_{\text{rot}} = \begin{cases} +1 & \text{CCW} \\ -1 & \text{CW} \end{cases}$$
- Air-balanced unit (A, polytropic reference law with $n = 1.35$, $D_{\text{cyl}} = 14.0\text{ in}$, $A_p = 153.94\text{ in}^2$, $r_{\text{cyl}} = a_{\text{cyl}}/A = 144.0/180.0 = 0.800$, $S_{\text{cyl,max}} = 96.0\text{ in}$, $P_{\text{atm}} = 14.7\text{ psi}$):
  $$P_{\text{abs}}(s) = P_0 \left(\frac{V_0}{V_0 + A_p\, r_{\text{cyl}}\, s(\theta)}\right)^n, \qquad F_{\text{air}}(s) = \bigl(P_{\text{abs}}(s) - P_{\text{atm}}\bigr) A_p, \qquad T_{\text{cb}}(\theta) = TF(\theta)\, F_{\text{air}}(s)\, r_{\text{cyl}}$$
- Beam-balanced unit (B, $W_{\text{cb,tail}} = 12,214\text{ lb}$, $c_{\text{cb}} = 180.9\text{ in}$, $r_{\text{tail}} = c_{\text{cb}}/A = 1.167$):
  $$T_{\text{cb}}(\theta) = TF(\theta)\, W_{\text{cb,tail}}\, \frac{c_{\text{cb}}}{A}$$

**Oscillating tail-inertia torque (Unit B only):**

$$J_{\text{beam}} = \frac{W_{\text{cb,tail}}}{g}\, c_{\text{cb}}^2, \qquad \alpha_{\text{beam}}(\theta) = \frac{d^2\beta}{d\theta^2}\,\omega^2, \qquad T_{\text{inert}}(\theta) = J_{\text{beam}}\,\alpha_{\text{beam}}(\theta)\,\frac{d\beta}{d\theta}$$

**Net cycle work, mean torque, instantaneous power, and cyclic load factor:**

$$W_{\text{net}} = \int_0^{2\pi} T_{\text{net}}(\theta)\,d\theta = F_0\, S = 900,000\text{ in}\cdot\text{lb}, \qquad T_{\text{avg}} = \frac{F_0\, S}{2\pi} = 143.24\text{ k in}\cdot\text{lb}$$

$$P(\theta) = \frac{T_{\text{net}}(\theta)\cdot N}{63025}\;[\text{hp}], \qquad P_{\text{avg}} = \frac{143,239.45 \times 8.0}{63025} = 18.18\text{ hp}$$

$$CLF = \frac{T_{\text{rms}}}{T_{\text{avg}}}, \qquad T_{\text{rms}} = \sqrt{\frac{1}{360}\sum_{i=0}^{359} T_{\text{net}}(\theta_i)^2}$$

### 3. Four-Unit Comparison Table (`SOLVED` vs. Exact Closed-Form Kinematics)

> Values shown without brackets are verified verbatim from `const CFG` and closed-form four-bar geometry. Bracketed entries reference the exact runtime keys printed by `console.info("[LAB-037 SOLVED]", ...)` when `LAB-037-01_9x16_en.html` executes in a browser.

| Metric | C · Conventional (Class I) | M · Class III Offset | A · Air-Balanced (Class III) | B · Beam-Balanced (Class I) |
| :--- | :---: | :---: | :---: | :---: |
| Geometry $A, C, I, H$ [in] | `155.0, 111.0, 111.0, 132.0` | `180.0, 112.0, 120.0, 132.0` | `180.0, 114.0, 114.0, 140.0` | `155.0, 111.0, 111.0, 132.0` |
| $P, R$ [in] / offset $\gamma_0$ [°] | `132.28, 41.82` / `0.0°` | `111.23, 33.90` / `12.5°` | `140.15, 37.26` / `0.0°` | `132.28, 41.82` / `0.0°` |
| Rotation (well left) | CCW | CCW | CCW | CCW |
| Stroke $S$ [in] | `120.02` | `120.00` | `120.00` | `120.02` |
| Upstroke $\text{Up}$ [°] | `182.51` | `195.10` | `181.47` | `182.51` |
| Downstroke $\text{Down}$ [°] | `177.49` | `164.90` | `178.53` | `177.49` |
| $TF_{\text{up,max}}$ [in/rad] | `[SOLVED.C.TF_up]` | `[SOLVED.M.TF_up]` | `[SOLVED.A.TF_up]` | `[= SOLVED.C.TF_up]` |
| $TF_{\text{down,min}}$ [in/rad] | `[SOLVED.C.TF_dn]` | `[SOLVED.M.TF_dn]` | `[SOLVED.A.TF_dn]` | `[= SOLVED.C.TF_dn]` |
| $T_{\text{peak}}$ [k in·lb] | `[SOLVED.C.T_pk]` | `[SOLVED.M.T_pk]` | `[SOLVED.A.T_pk]` | `[SOLVED.B.T_pk]` |
| $T_{\text{rms}}$ [k in·lb] | `[SOLVED.C.T_rms]` | `[SOLVED.M.T_rms]` | `[SOLVED.A.T_rms]` | `[SOLVED.B.T_rms]` |
| $T_{\text{avg}}$ [k in·lb] (theo. / mesh) | `143.24` (`[SOLVED.C.T_avg]`) | `143.24` (`[SOLVED.M.T_avg]`) | `143.24` (`[SOLVED.A.T_avg]`) | `143.24` (`[SOLVED.B.T_avg]`) |
| $CLF = T_{\text{rms}} / T_{\text{avg}}$ | `[SOLVED.C.CLF]` | `[SOLVED.M.CLF]` | `[SOLVED.A.CLF]` | `[SOLVED.B.CLF]` |
| Counterbalance parameter(s) | $M_{\text{cb}} =$ `[SOLVED.C.M_cb]` k in·lb, $\tau = 0.00^\circ$ | $M_{\text{cb}} =$ `[SOLVED.M.M_cb]` k in·lb, $\tau =$ `[SOLVED.M.tau]`° (raw `[SOLVED.M.tauRaw]`°) | $P_{\text{air}} =$ `[SOLVED.A.P_air_min]`–`[SOLVED.A.P_air_max]` psig ($n=1.35$, $D=14.0\text{ in}$, $S_{\text{cyl}}=96.0\text{ in}$) | $W_{\text{cb,tail}} = 12,214\text{ lb}$ (`5.54 t`), $c_{\text{cb}} = 180.9\text{ in}$ |

### 4. Modeling Mode & Sonification Note

- **Modeling Mode:** **Calibrated API 11E Idealized-Load Design.** The solver uses a generic API Spec 11E four-bar geometry with a square idealized fluid-load card smoothed across `6.0°` cosine ramps at BDC and TDC. **Excluded:** wellbore/stuffing-box friction, rod-string elastic stretch, plunger leakage, and rod-string dynamic inertia. **Included:** oscillating beam-counterweight inertia is modeled exclusively in Unit B (`W_cb_tail = 12,214 lb`, `c_cb = 180.9 in`).
- **Mirror Orientation:** All four units are rendered with the well on the **left** and **CCW** crank rotation for C, M, and A (and B). Placing the well on the **right** is the exact horizontal mirror image and corresponds to **CW** rotation with identical kinematics, torque factors, and net shaft torque curves.
- **Sonification Note (Illustrative):** Procedural Web Audio synthesizes a low electric-motor and speed-reducer hum (`54–69 Hz` fundamental + `108–138 Hz` harmonic + bandpass gearbox rumble) modulated continuously by `|T_net(t)| / 320.0`, plus two muted hydraulic check-valve thuds at BDC (`t = 0.03 s`, traveling valve closing) and TDC (`t = (Up°/360) × 14.0 s`, traveling valve opening). Audio is purely illustrative, not an acoustic field recording.

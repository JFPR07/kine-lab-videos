## Social Media Copy

⚙️ Locking an active rear wing under aerodynamic load: does it require continuous pump power, or a pilot-locked hydraulic circuit? Instead of running an electric motor constantly against airflow, the McLaren P1 seals incompressible fluid behind a pilot-operated check valve and a closed-center 4/3 directional spool valve.

• **Accumulator Charge & Deployment (Pos 1 → Pos 2):** Starting flush at 0°, a 12V micro-pump (420 W) pressurizes a 0.35 L nitrogen bladder accumulator from 120 bar to 200 bar before Solenoid S1 drives a Ø20 mm piston (3.14 cm² area) across a 12 mm stroke, pitching the wing to +2° at 240 km/h and building 200 bar × 3.14 cm² = 6,280 N of hydraulic holding capacity.
• **Zero-Power Hydraulic Lock vs. Active Pumping:** Once at +2° active cruise, Solenoid S1 de-energizes, the 4/3 spool snaps to closed-center, and pump power drops to 0 W—trapping oil inside the cap chamber via the sealed pilot-operated check valve to hold downforce through the 2.35× Watt II linkage with zero electrical draw.
• **240-Bar Relief & DRS Retraction (Pos 3 → Pos 1):** Under full +20° deployment (108 mm stroke), braking surge drives chamber pressure to 240 bar (7,536 N cap limit), cracking a spring-loaded relief valve back to tank; energizing Solenoid S2 then routes fluid to the rod side to pilot-unlock the check valve and flatten the wing back to 0° (1080×1920 vertical cutaway · 2× slower inspection cycle).

---

## Technical Parameters

### Governing Physical Equations

1. **Hydraulic Chamber Locking Force:**
   $$F_{\text{hyd}} = P_{\text{cyl}} \cdot A_p \cdot 10^{-1} \quad [\text{N}]$$
   where $P_{\text{cyl}}$ is expressed in $\text{bar}$ ($1\text{ bar} = 10\text{ N/cm}^2$) and $A_p = \frac{\pi}{4} D_p^2 = 3.14\text{ cm}^2$.

2. **Aerodynamic Downforce & Rod Load via Watt II Linkage ($i_m$):**
   $$F_{\text{aero}} = \frac{1}{2} \rho v^2 S C_L, \qquad F_{\text{rod}} = i_m \cdot F_{\text{aero}}$$
   With air density $\rho = 1.225\text{ kg/m}^3$, reference wing area $S = 0.39\text{ m}^2$, and Watt II mechanical advantage $i_m = 2.35$, nominal locked holding at $200\text{ bar}$ ($6,280\text{ N}$) provides a wide static safety margin over aerodynamic rod loads across $110\text{–}240\text{ km/h}$.

3. **Swept Actuator Volume:**
   $$V_{\text{stroke}} = A_p \cdot s_{\max} = 3.14\text{ cm}^2 \times 10.8\text{ cm} = 33.9\text{ cm}^3 \quad (0.0339\text{ L})$$

### System Parameter Table

| Parameter | Symbol | Value | Unit | Notes / Assumptions |
| :--- | :---: | :---: | :---: | :--- |
| Piston Bore Diameter | $D_p$ | 20 | mm | Full cap-end area $A_p = 3.14\text{ cm}^2$ |
| Piston Rod Diameter | $D_r$ | 10 | mm | Annular rod-end area $A_{\text{ann}} = 2.36\text{ cm}^2$ |
| Key Wing Positions | $\Delta\alpha$ | $0^\circ / +2^\circ / +20^\circ$ | deg | Strokes: $0\text{ mm}$ (Pos 1), $12\text{ mm}$ (Pos 2), $108\text{ mm}$ (Pos 3) |
| Accumulator Pre-Charge | $P_0$ | 120 | bar | $0.35\text{ L}$ nitrogen bladder vessel |
| Nominal Lock Pressure | $P_{\text{nom}}$ | 200 | bar | Delivers $6,280\text{ N}$ hydraulic holding force at $0\text{ W}$ |
| Pressure Relief Threshold | $P_{\text{relief}}$ | 240 | bar | $+20\%$ overpressure bleed limit ($7,536\text{ N}$) |
| Reference Speed Profile | $v$ | $110\text{–}240$ | km/h | Synchronized with `LAB-001-01` reference cycle |
| Micro-Pump Power | $P_{\text{elec}}$ | 420 | W | Drops to $0\text{ W}$ throughout locked holding phases |
| Simulation Time Scale | $\tau$ | $2\times$ slower | — | $14.0\text{ s}$ deterministic cycle ($60\text{ fps}$) |

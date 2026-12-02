# LAB-001-01 | McLaren P1 Active Rear Wing — Watt II 6-Bar Linkage (EN)

## Social Media Copy (YouTube Shorts / Instagram Reels / LinkedIn)

Deploying an active rear wing: three separate motors, or one hydraulic cylinder? 🏎️💨 Inside the McLaren P1, a single electro-hydraulic actuator drives a Watt II six-bar linkage to lift and pitch the rear wing across three aerodynamic positions.

• Kinematics & actuator stroke: Using an assumed physical scale of 1 u = 60 mm, a linear hydraulic cylinder drives a ternary rocker link inside a constrained Watt II six-bar mechanism—extending 12 mm (0.20 u) for +2° active cruise and reaching its full 108 mm (1.80 u) stroke to pitch the wing +20° into airbrake mode.
• Before vs. after deployment: In Pos 1 (0°, flush), the wing sits recessed in the rear deck with 0 N of downforce to minimize drag; deploying to Pos 2 (+2°) at 240 km/h generates 425 N of isolated rear-wing downforce (Fz = ½ · ρ · v² · S · CL, evaluated at ρ = 1.225 kg/m³ and S = 0.39 m²).
• Airbrake command & cycle scale: Extending to Pos 3 (+20°) under braking from 240 km/h down to 125 km/h peaks at 785 N of vertical load (at 195 km/h) while adding aerodynamic drag, before retracting cleanly back to 0°.

Kinematic synthesis exercise with an assumed scale (1 u = 60 mm); illustrative reference case only · 14 s simulation cycle · 2× slower time scale — KINE lab | by KINETIA.

#KINElab #KINETIA #MechanicalEngineering #Kinematics #Aerodynamics #EngineeringDesign #McLarenP1

---

## Technical Parameters & Simulation Notes

* **Mechanism:** Constrained Watt II 6-bar planar linkage (scale assumption: $1\text{ u} = 60\text{ mm}$).
* **Aerodynamic Downforce Model:**
  $$F_z = \frac{1}{2}\rho v^2 S C_L \quad (\rho = 1.225\text{ kg/m}^3,\; S = 0.39\text{ m}^2)$$
* **Operating States (14 s cycle, 2× slower time scale):**
  * **Pos 1 (Flush):** Stroke $d = 0\text{ mm}$ ($0.00\text{ u}$), pitch $\Delta\alpha = 0^\circ$, $F_z = 0\text{ N}$ ($110 \rightarrow 180\text{ km/h}$).
  * **Pos 2 (Active Cruise):** Stroke $d = 12\text{ mm}$ ($0.20\text{ u}$), pitch $\Delta\alpha = +2^\circ$, $C_L = 0.40 \Rightarrow F_z = 425\text{ N}$ at $240\text{ km/h}$.
  * **Pos 3 (Airbrake):** Stroke $d = 108\text{ mm}$ ($1.80\text{ u}$), pitch $\Delta\alpha = +20^\circ$, $C_L = 1.12 \Rightarrow F_z = 785\text{ N}$ peak at $195\text{ km/h}$ under deceleration to $125\text{ km/h}$.

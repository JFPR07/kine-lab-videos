# LAB-001-01 | McLaren P1 Active Rear Wing — Watt II 6-Bar Linkage (EN)

## Social Media Copy (YouTube Shorts / Instagram Reels)

At 257 km/h, does a hypercar’s wing stay fixed—or reshape its own geometry mid-run? 🏎️💨 Inside the McLaren P1, an electro-hydraulic actuator drives a Watt II six-bar linkage to translate and pitch the rear wing across three distinct aerodynamic states.

• Kinematics & geometry: A linear hydraulic cylinder drives a ternary rocker link inside a constrained Watt II six-bar mechanism, simultaneously extending the dual-element wing up to 300 mm and adjusting its angle of attack. At 257 km/h (160 mph) in Race mode, total vehicle aerodynamic downforce follows FL = ½ · ρ · v² · S · CL, peaking at 600 kg (5.89 kN) of vertical load.
• Before vs. after deployment: In stowed road trim (0 mm extension), the airfoil sits flush with the rear deck to minimize cruising drag; deploying into high-downforce mode (blue phase) expands effective camber and incidence, multiplying rear-axle vertical grip up to the 600 kg peak (calculated at standard sea-level air density ρ = 1.225 kg/m³, with an assumed 15% underbody-diffuser coupling margin).
• Command reversal & cycle scale: Reversing the hydraulic valve pressure (red phase) pitches the wing either flat for low-drag DRS straights or steeply upward as an airbrake to dump speed under heavy braking.

14 s simulation cycle · 2x slower time scale · CAD cutaway section — KINE lab | by KINETIA.

#KINElab #KINETIA #MechanicalEngineering #Kinematics #Aerodynamics #EngineeringDesign #McLarenP1

---

## Technical Parameters & Simulation Notes

* **Mechanism:** Watt II 6-bar planar linkage (1 linear hydraulic actuator + 1 binary link + 1 ternary rocker + airfoil coupler).
* **Reference Aerodynamic Equation:** $$F_L = \frac{1}{2}\rho v^2 S C_L \quad (\rho = 1.225\text{ kg/m}^3)$$
* **Simulation Telemetry Calibration:**
  * Actuator stroke: `0 mm` (Pos 1) → `12 mm` (Pos 2, `+2°`) → `108 mm` (Pos 3, `+20°` airbrake) at `1 u = 60 mm`.
  * Simulated speed envelope: `110 km/h` to `240 km/h` (isolated wing load `Fz` plotted in N; full-car Race mode peak reaches `600 kg` / `5.89 kN` at `257 km/h`).

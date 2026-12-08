# LAB-004-01 — Social Media Copy & Metadata

- **Episode ID:** `LAB-004-01`
- **Topic:** Pumped Hydro Storage — Reversible Francis Unit & Round-Trip Balance
- **Format:** `1080×1920` (9:16), `60 fps`, `14 Mbps`, `14.0 s` cycle (`3,600×` faster time scale)
- **Cover / Thumbnail Frame:** `0:05 – 0:06` (`Pos 2`: `02:30 AM · Off-Peak ($0.03/kWh)`, `+320 MW` pumping, `+91.0 m³/s`, `Ep = 0.89 GWh`)

---

## YouTube Shorts

### Title
```text
Storing Gigawatt-Hours Without Lithium Batteries ⚙️ | 320 m Pumped Hydro & 80% Cycle
```

### Description

```text
Storing gigawatt-hours without lithium batteries: chemical cells, or pumping water uphill? ⚙️ Across a 320 m hydraulic head (Δh), an elevated concrete gravity dam (+290 m to +322 m) on a forested mountain summit holds 1.15 Mt of water above a submerged underground powerhouse cavern (−45 m), connected through a single steel-lined penstock across a 14.0 s cycle shown 3,600× faster.

• Night Pumping — Cheap Off-Peak Grid (Pos 2 — 02:30 AM, $0.03/kWh, +320 MW): During low-demand night hours, the synchronous machine runs counterclockwise as a 320 MW motor, driving the Francis runner to pump +91.0 m³/s uphill and store 0.89 GWh of gravitational potential energy (Ep) from 1.00 GWh consumed from the grid.
• Day Generation — Expensive Peak Grid (Pos 3 — 19:00 PM, $0.18/kWh, −300 MW): During evening peak demand, wicket gates open in turbine mode as 106.0 m³/s flows downhill, spinning the rotor clockwise as a 300 MW generator to return 0.80 GWh—an 80% net round-trip efficiency made profitable by the 6× diurnal tariff spread.

Pumped hydro storage model with calibrated engineering parameters; illustrative reference case only · 14.0 s simulation cycle · 3,600× faster time scale — subscribe to KINE lab | by KINETIA (@kinelab.kinetia) for more engineering & physics simulations.

#KINElab #KINETIA #EnergyStorage #PumpedHydro #HydroPower #MechanicalEngineering #CivilEngineering #ElectricalEngineering #GridStorage #PhysicsSimulation
```

---

## Instagram Reels

### Caption
```text
Storing gigawatt-hours without lithium batteries: chemical cells, or pumping water uphill? ⚙️ Across a 320 m hydraulic head (Δh), an elevated concrete gravity dam (+290 m to +322 m) on a forested mountain summit holds 1.15 Mt of water above a submerged underground powerhouse cavern (−45 m), connected through a single steel-lined penstock across a 14.0 s cycle shown 3,600× faster.

• Night Pumping — Cheap Off-Peak Grid (Pos 2 — 02:30 AM, $0.03/kWh, +320 MW): During low-demand night hours, the synchronous machine runs counterclockwise as a 320 MW motor, driving the Francis runner to pump +91.0 m³/s uphill and store 0.89 GWh of gravitational potential energy (Ep) from 1.00 GWh consumed from the grid.
• Day Generation — Expensive Peak Grid (Pos 3 — 19:00 PM, $0.18/kWh, −300 MW): During evening peak demand, wicket gates open in turbine mode as 106.0 m³/s flows downhill, spinning the rotor clockwise as a 300 MW generator to return 0.80 GWh—an 80% net round-trip efficiency made profitable by the 6× diurnal tariff spread.

Pumped hydro storage model with calibrated engineering parameters; illustrative reference case only · 14.0 s simulation cycle · 3,600× faster time scale — KINE lab | by KINETIA.
Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #EnergyStorage #PumpedHydro #HydroPower #MechanicalEngineering #CivilEngineering #ElectricalEngineering #GridStorage #PhysicsSimulation
```

---

## Technical Parameters & Simulation Notes

### Governing Equations

1. **Gravitational Potential Energy Stored ($E_p$):**
   $$E_p = \eta_{\text{pump}} \, E_{\text{in}} = \frac{m \, g \, \Delta h}{3.6 \times 10^{12}\ \text{J/GWh}}$$

2. **Hydraulic Power & Volumetric Flow Rate ($Q$):**
   $$P_{\text{pump}} = +\frac{\rho \, g \, Q_{\text{pump}} \, \Delta h}{\eta_{\text{pump}}}, \qquad P_{\text{gen}} = -\eta_{\text{gen}} \, \rho \, g \, |Q_{\text{gen}}| \, \Delta h$$

3. **Round-Trip Cycle Efficiency ($\eta_{\text{rt}}$):**
   $$\eta_{\text{rt}} = \frac{E_{\text{out}}}{E_{\text{in}}} = \eta_{\text{pump}} \cdot \eta_{\text{gen}} = \frac{0.80\ \text{GWh}}{1.00\ \text{GWh}} = 80\%$$

### System Specifications

| Parameter | Symbol | Value | Unit | Notes / Assumptions |
| :--- | :---: | :---: | :---: | :--- |
| Gross Hydraulic Head | $\Delta h$ | $320$ | $\text{m}$ | Upper reservoir $+320\text{ m}$ to lower reservoir $0\text{ m}$ |
| Upper Reservoir Dam Architecture | — | Elevated Concrete Gravity | — | Summit concrete structure ($+290\text{ m}$ to $+322\text{ m}$) |
| Powerhouse Cavern Submergence | $z_{\text{cav}}$ | $-45$ | $\text{m}$ | Submerged below $0\text{ m}$ to maintain positive suction head |
| Active Water Mass | $m$ | $1.15$ | $\text{Mt}$ | $1.15 \times 10^9\ \text{kg}$ ($1.15 \times 10^6\ \text{m}^3$ at $\rho = 1,000\ \text{kg/m}^3$) |
| Night Grid Energy Input | $E_{\text{in}}$ | $1.00$ | $\text{GWh}$ | Imported during off-peak tariff ($\$0.03/\text{kWh}$) |
| Peak Stored Potential Energy | $E_p$ | $0.89$ | $\text{GWh}$ | Charging efficiency $\eta_{\text{pump}} \approx 89\%$ |
| Day Grid Energy Output | $E_{\text{out}}$ | $0.80$ | $\text{GWh}$ | Exported during peak tariff ($\$0.18/\text{kWh}$) |
| Round-Trip Efficiency | $\eta_{\text{rt}}$ | $80$ | $\%$ | Net $20\%$ cycle loss across hydraulic and electrical stages |
| Pumping Power / Flow | $P_{\text{pump}} / Q_{\text{pump}}$ | $+320\ \text{MW} / +91.0\ \text{m}^3/\text{s}$ | — | Counterclockwise motor operation (Blue `#246BCE`) |
| Generating Power / Flow | $P_{\text{gen}} / Q_{\text{gen}}$ | $-300\ \text{MW} / -106.0\ \text{m}^3/\text{s}$ | — | Clockwise generator operation (Red `#C83228`) |
| Simulation Time Compression | — | $3,600\times$ | — | $1\text{ s}$ animation $= 1\text{ h}$ real operation ($14.0\text{ s}$ cycle) |

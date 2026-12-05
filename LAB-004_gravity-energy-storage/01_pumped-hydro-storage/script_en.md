# LAB-004-01 — Pumped Hydro Storage (9:16 Vertical)

## Social Media Copy

Storing gigawatt-hours without lithium batteries: chemical cells, or pumping water uphill?

- **Topographic Elevation & Summit RCC Dam:** An elevated roller-compacted concrete (RCC) gravity dam (+290 m to +322 m) on a forested mountain summit holds 1.15 Mt of water across a 320 m hydraulic head (Δh), feeding a submerged underground powerhouse cavern (−45 m) through a concrete intake bellmouth and steel-lined penstock.
- **Reversible Francis Unit (Night Pumping — Blue):** During off-peak night hours ($0.03/kWh), the synchronous machine runs counterclockwise as a 320 MW motor, driving the sculpted Francis runner to pump +91.0 m³/s uphill through the single penstock and convert 1.00 GWh of grid electricity into 0.89 GWh of stored gravitational potential energy.
- **Peak Arbitrage & Round-Trip Balance (Day Generation — Red):** During evening peak demand ($0.18/kWh), the wicket gates reverse and 106.0 m³/s flows downhill, spinning the rotor clockwise as a 300 MW generator to return 0.80 GWh—an 80% round-trip energy cycle made profitable by the 6× diurnal electricity tariff spread.

---

## Technical Parameters

### Governing Equations

1. **Gravitational Potential Energy Stored ($E_p$):**
   $$E_p = \eta_{\text{pump}} \, E_{\text{in}} = \frac{m \, g \, \Delta h}{3.6 \times 10^{12}\ \text{J/GWh}}$$

2. **Hydraulic Power & Volumetric Flow Rate ($Q$):**
   $$P_{\text{pump}} = +\frac{\rho \, g \, Q_{\text{pump}} \, \Delta h}{\eta_{\text{pump}}}, \qquad P_{\text{gen}} = -\eta_{\text{gen}} \, \rho \, g \, |Q_{\text{gen}}| \, \Delta h$$

3. **Round-Trip Cycle Efficiency ($\eta_{\text{rt}}$):**
   $$\eta_{\text{rt}} = \frac{E_{\text{out}}}{E_{\text{in}}} = \eta_{\text{pump}} \cdot \eta_{\text{gen}} = \frac{0.80\ \text{GWh}}{1.00\ \text{GWh}} = 80\%$$

### System Specifications

| Parameter | Symbol | Value | Unit | Notes |
| :--- | :---: | :---: | :---: | :--- |
| Gross Hydraulic Head | $\Delta h$ | $320$ | $\text{m}$ | Upper reservoir $+320\text{ m}$ to lower reservoir $0\text{ m}$ |
| Upper Reservoir Dam Architecture | — | RCC Gravity | — | Elevated summit concrete structure ($+290\text{ m}$ to $+322\text{ m}$) with internal drainage gallery |
| Powerhouse Cavern Submergence | $z_{\text{cav}}$ | $-45$ | $\text{m}$ | Positive suction head below $0\text{ m}$ prevents runner cavitation |
| Active Water Mass | $m$ | $1.15$ | $\text{Mt}$ | $1.15 \times 10^9\ \text{kg}$ ($1.15 \times 10^6\ \text{m}^3$ at $\rho = 1,000\ \text{kg/m}^3$) |
| Night Grid Energy Input | $E_{\text{in}}$ | $1.00$ | $\text{GWh}$ | Imported during off-peak tariff ($\$0.03/\text{kWh}$) |
| Peak Stored Potential Energy | $E_p$ | $0.89$ | $\text{GWh}$ | Charging efficiency $\eta_{\text{pump}} \approx 89\%$ |
| Day Grid Energy Output | $E_{\text{out}}$ | $0.80$ | $\text{GWh}$ | Exported during peak tariff ($\$0.18/\text{kWh}$) |
| Round-Trip Efficiency | $\eta_{\text{rt}}$ | $80$ | $\%$ | Net $20\%$ cycle loss across hydraulic, mechanical, and electrical stages |
| Pumping Power / Flow | $P_{\text{pump}} / Q_{\text{pump}}$ | $+320\ \text{MW} / +91.0\ \text{m}^3/\text{s}$ | — | Counterclockwise motor operation (Blue `#246BCE`) |
| Generating Power / Flow | $P_{\text{gen}} / Q_{\text{gen}}$ | $-300\ \text{MW} / -106.0\ \text{m}^3/\text{s}$ | — | Clockwise generator operation (Red `#C83228`) |
| Simulation Time Compression | — | $3,600\times$ | — | $1\text{ s}$ animation $= 1\text{ h}$ real plant operation ($14.0\text{ s}$ cycle) |

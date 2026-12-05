# LAB-003-02 — Hydraulic Slewing Drive (`9:16` · English)

## 1. Social Media Copy (YouTube Shorts · Instagram Reels · LinkedIn)

**Hook:**
Deploying a 6.9 m gangway across a 4.175 m fender gap: leaving it fixed over water, or a 105° hydraulic slewing tower?

* **Kinematics & Geometry:** Mounted on a fixed pier pedestal (MSL +5.0 m), an axial-piston hydraulic motor drives a 60:1 self-locking worm and slewing ring gear (0° → 90° → 75° → 105° → 0°), projecting the 800 mm-wide aluminum gangway across the 4.175 m fender standoff onto the bulk carrier's weather deck.
* **Before / After Physical Effect:** Once landed on deck, the vessel drifts longitudinally along the square-proportioned marine cell fender between ψ = +75.0° (aft drift) and the ψ = +105.0° mechanical limit (forward drift), while the telescopic boom continuously adjusts its active span L(ψ) = 4.175 / sin(ψ) + deck overlap (5.88 m to 6.90 m).
* **Reversal & Self-Locking:** Whenever the directional valve centers (Q = 0 LPM), the 60:1 worm lead angle prevents back-driving under 42.5 km/h wind loads with zero continuous pump flow—until red reverse flow (105° → 0°) retracts and stows the gangway parallel to the quay wall.

#Engineering #MechanicalEngineering #Hydraulics #MarineEngineering #NavalArchitecture #Kinematics #ControlSystems #PortEngineering #KINE #KINETIA

---

## 2. Technical Parameters & Physical Model (GitHub Documentation)

### Governing Equations

1. **Worm-to-Slewing-Ring Angular Transmission (`60:1` Reduction):**
   $$\omega_{\text{ring}} = \frac{\omega_{\text{worm}}}{i_{\text{worm}}}, \qquad T_{\text{slewing}} = \eta_{\text{worm}} \cdot i_{\text{worm}} \cdot \frac{\Delta P \cdot V_m}{2\pi}$$

2. **Required Telescopic Span vs. Slewing Angle $\psi$:**
   $$L(\psi) = \frac{d_{\text{gap}}}{\sin(\psi)} + L_{\text{overlap}}, \qquad \psi \in [75.0^\circ,\, 105.0^\circ]$$

3. **Hydraulic Motor Flow Rate:**
   $$Q(t) = V_m \cdot i_{\text{worm}} \cdot \dot{\psi}(t)$$

### System Specifications & Simulation Assumptions

| Parameter | Symbol | Value | Unit | Notes |
| :--- | :---: | :---: | :---: | :--- |
| Pier Elevation | $z_{\text{pier}}$ | $+5.0$ | $\text{m}$ | Above Mean Sea Level (MSL) |
| Quay-to-Hull Fender Clearance | $d_{\text{gap}}$ | $4.175$ | $\text{m}$ | Maintained by square-proportioned cell fender |
| Gangway Telescopic Span | $L$ | $5.15 - 6.90$ | $\text{m}$ | $1,750\text{ mm}$ hydraulic chain-drive stroke |
| Walkway Clear Width | $w$ | $800$ | $\text{mm}$ | Aluminum truss frame with swiveling deck caster |
| Slewing Envelope | $\psi$ | $0^\circ - 105.0^\circ$ | $\text{deg}$ | $0^\circ$ stowed, $90^\circ$ normal, $75^\circ\text{--}105^\circ$ drift |
| Worm Gear Reduction Ratio | $i_{\text{worm}}$ | $60:1$ | — | Irreversible / self-locking lead angle at $Q = 0$ |
| HPU Working Pressure | $P_{\text{nom}}$ | $137$ ($140$) | $\text{bar}$ ($\text{kg/cm}^2$) | Axial-piston hydraulic motor drive |
| Control Flow Rate | $Q$ | $15 - 20$ ($\pm 18$) | $\text{LPM}$ | $0\text{ LPM}$ during self-locked holding phases |
| Design Wind Rating | $v_{\text{wind}}$ | $42.5$ | $\text{km/h}$ | Held passively by worm self-locking friction |
| Animation Time Scale | — | $4\times\text{ slower}$ | — | Deterministic $14.0\text{ s}$ loop ($60\text{ fps}$) |

### Cycle Timeline (`14.0 s` Deterministic Loop)

* **`0.0 – 1.8 s` (`Key 1` @ `0.9 s`):** Stowed parallel to the concrete quay wall at $\psi = 0.0^\circ$, clear of the berthing line ($Q = 0\text{ LPM}$).
* **`1.8 – 4.8 s`:** Positive blue hydraulic slewing ($0^\circ \rightarrow 90.0^\circ$) across the $4.175\text{ m}$ fender gap onto the bulk carrier weather deck.
* **`4.8 – 7.2 s` (`Key 2` @ `6.4 s`):** Vessel drifts aft; tower tracks to $\psi = +75.0^\circ$ and locks ($L = 5.88\text{ m}$, $Q = 0\text{ LPM}$).
* **`7.2 – 10.4 s` (`Key 3` @ `9.4 s`):** Vessel drifts forward; tower slews to the $\psi = +105.0^\circ$ mechanical limit switch ($+15^\circ$ past perpendicular) and self-locks.
* **`10.4 – 14.0 s`:** Red reverse flow ($-18\text{ LPM}$) returns the gangway from $105.0^\circ \rightarrow 0.0^\circ$ to stowed position.

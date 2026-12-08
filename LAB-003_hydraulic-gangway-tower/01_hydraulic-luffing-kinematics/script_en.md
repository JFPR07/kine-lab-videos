# LAB-003-01 — Hydraulic Gangway Tower (`9:16` · English)

- **Episode ID:** `LAB-003-01`
- **Topic:** Hydraulic Gangway Tower — Hydraulic Luffing & Telescopic Kinematics
- **Format:** `1080×1920` (9:16), `60 fps`, `14 Mbps`, `14.0 s` cycle (4× slower time scale)

---

## YouTube Shorts

### Title
```text
Bridging a Floating Ship to a Fixed Pier ⚙️ | 6.9 m Hydraulic Gangway & 2:1 Chain
```

### Description
```text
Bridging a floating ship to a fixed pier: a rigid bridge, or an active hydraulic gangway? ⚙️ Bolting a rigid truss between a stationary quay and a vessel moving with tides and wave heave would generate destructive bending loads—so marine access towers decouple elevation and reach through two synchronized hydraulic degrees of freedom.

• Full-scale tower & luffing kinematics: Anchored on a pier working platform at MSL +5.0 m via an M36-bolted base flange and slewing turntable, a hydraulic luffing cylinder connected 2.45 m forward of the main boom pivot pitches the gangway smoothly from −18.0° at low tide to +22.0° at high tide.
• 2:1 chain-driven telescopic boom: Inside the 3.75 m outer box-truss boom, an internal hydraulic actuator drives a 2:1 roller-chain multiplier (up to 875 mm cylinder stroke) that extends the sliding inner section by ΔL = 1.75 m—varying total gangway span L from 5.15 m (5,150 mm) to 6.90 m (6,900 mm) as vertical deck elevation changes.
• Self-leveling bulwark ladder & deck contact: At the seaward hinge, an articulated 1.63 m bulwark ladder mounted on a caster wheel rolls freely along the bulk carrier's weather deck, keeping access steps level across a vertical deck heave range of Δh = −0.16 m to +4.55 m.

Hydraulic gangway model with assumed physical parameters; illustrative reference case only · 14.0 s simulation cycle · 4× slower time scale — subscribe to KINE lab | by KINETIA (@kinelab.kinetia) for more engineering & physics simulations.

#KINElab #KINETIA #MarineEngineering #PortEngineering #MechanicalEngineering #Hydraulics #Kinematics #StructuralEngineering #PhysicsSimulation
```

---

## Instagram Reels

### Caption
```text
Bridging a floating ship to a fixed pier: a rigid bridge, or an active hydraulic gangway? ⚙️ Bolting a rigid truss between a stationary quay and a vessel moving with tides and wave heave would generate destructive bending loads—so marine access towers decouple elevation and reach through two synchronized hydraulic degrees of freedom.

• Full-scale tower & luffing kinematics: Anchored on a pier working platform at MSL +5.0 m via an M36-bolted base flange and slewing turntable, a hydraulic luffing cylinder connected 2.45 m forward of the main boom pivot pitches the gangway smoothly from −18.0° at low tide to +22.0° at high tide.
• 2:1 chain-driven telescopic boom: Inside the 3.75 m outer box-truss boom, an internal hydraulic actuator drives a 2:1 roller-chain multiplier (up to 875 mm cylinder stroke) that extends the sliding inner section by ΔL = 1.75 m—varying total gangway span L from 5.15 m (5,150 mm) to 6.90 m (6,900 mm) as vertical deck elevation changes.
• Self-leveling bulwark ladder & deck contact: At the seaward hinge, an articulated 1.63 m bulwark ladder mounted on a caster wheel rolls freely along the bulk carrier's weather deck, keeping access steps level across a vertical deck heave range of Δh = −0.16 m to +4.55 m.

Hydraulic gangway model with assumed physical parameters; illustrative reference case only · 14.0 s simulation cycle · 4× slower time scale — KINE lab | by KINETIA.
Full engineering simulation library on YouTube: @kinelab.kinetia

#KINElab #KINETIA #MarineEngineering #PortEngineering #MechanicalEngineering #Hydraulics #Kinematics #StructuralEngineering #PhysicsSimulation
```

---

## Technical Parameters

### Governing Physical Equations

1. **Luffing Cylinder Pin-to-Pin Length & Stroke:**
   $$L_{\text{luff}}(\theta) = \sqrt{(x_B(\theta) - x_A)^2 + (y_B(\theta) - y_A)^2}, \qquad s_{\text{luff}}(\theta) = L_{\text{luff}}(\theta) - L_{\text{luff}}(-18^\circ)$$
   where $A = (0.48\text{ m}, -1.62\text{ m})$ is the lower turntable clevis and $B_{\text{local}} = (2.45\text{ m}, -0.42\text{ m})$ is the underside boom lug measured from the main pivot hinge $O$.

2. **Telescopic Gangway Span & 2:1 Roller-Chain Extension:**
   $$L(\theta) = L_{\min} + \Delta L = L_{\min} + 2\,s_{\text{chain}}$$
   with retracted span $L_{\min} = 5.15\text{ m}$, maximum span $L_{\max} = 6.90\text{ m}$ ($\Delta L_{\max} = 1.75\text{ m}$), and internal telescoping cylinder stroke $s_{\text{chain}} \in [0, 875]\text{ mm}$.

3. **Seaward Deck Elevation Tracking:**
   $$\Delta h_{\text{deck}}(\theta) = H_{\text{hinge}} + L(\theta)\sin\theta - H_{\text{bulwark}}$$
   where $H_{\text{hinge}} = 3.60\text{ m}$ above the pier working platform ($\text{MSL} +5.0\text{ m}$) and $H_{\text{bulwark}} = 1.63\text{ m}$ is the vertical height of the caster-mounted bulwark ladder.

### System Parameter Table

| Parameter | Symbol | Value | Unit | Notes / Assumptions |
| :--- | :---: | :---: | :---: | :--- |
| Pier Working Platform Elevation | $Z_{\text{pier}}$ | $+5.00$ | $\text{m}$ | Referenced to Mean Sea Level ($\text{MSL}$) |
| Main Hinge Height Above Pier | $H_{\text{hinge}}$ | $3.60$ | $\text{m}$ | Structural steel pedestal + slewing turntable |
| Fixed Outer Boom Length | $L_{\text{outer}}$ | $3.75$ | $\text{m}$ | Box-truss outer section with guide rollers |
| Retracted Gangway Span | $L_{\min}$ | $5.15$ | $\text{m}$ | $5,150\text{ mm}$ minimum structural span |
| Maximum Extended Span | $L_{\max}$ | $6.90$ | $\text{m}$ | $6,900\text{ mm}$ maximum structural span |
| Telescopic Extension Stroke | $\Delta L_{\max}$ | $1.75$ | $\text{m}$ | $1,750\text{ mm}$ via $2{:}1$ roller-chain drive ($875\text{ mm}$ cylinder) |
| Luffing Elevation Range | $\theta$ | $-18^\circ \text{ to } +22^\circ$ | $\text{deg}$ | Hydraulic luffing cylinder actuator |
| Luffing Lug Lever Arm | $x_B$ | $2.45$ | $\text{m}$ | Underside boom clevis forward of main hinge $O$ |
| Bulwark Ladder Height | $H_{\text{bulwark}}$ | $1.63$ | $\text{m}$ | Self-leveling 5-step frame with deck caster wheel |
| Ship Deck Heave Envelope | $\Delta h_{\text{deck}}$ | $-0.16 \text{ to } +4.55$ | $\text{m}$ | Relative to pier working platform ($\text{MSL} +5.0\text{ m}$) |
| Hydraulic Working Pressure | $P_{\text{hyd}}$ | $74\text{–}164$ | $\text{bar}$ | Varies with boom elevation angle and extension reach |
| Simulation Time Scale | $\tau$ | $4\times\text{ slower}$ | — | $14.0\text{ s}$ deterministic cycle ($60\text{ fps}$) |

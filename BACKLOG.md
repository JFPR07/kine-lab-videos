# KINE lab — Master Production Backlog

Tabla maestra de planificación, asignación de códigos (`LAB-XXX-YY`) y control de estados para `kine-lab-videos`.

## Guía Oficial de Estados (No crear estados fuera de esta lista)

| Estado | Visible en | Criterio de transición |
| :--- | :--- | :--- |
| `IDEA` | `BACKLOG.md` | Propuesta inicial registrada en la bolsa; sin fecha ni código generado. |
| `APROBADO` | `BACKLOG.md` | Premisa física y gancho validados; listo para abrir chat de producción. |
| `EN CURSO` | `BACKLOG.md` | HTML5 Canvas o guion en proceso de generación o ajuste QA. |
| `LISTO EN GITHUB` | `BACKLOG.md` y `README.md` | Archivos `.html` y `script.md` subidos y operativos en GitHub Pages. |
| `PUBLICADO` | `BACKLOG.md` y `README.md` | Video `.webm`/`.mp4` publicado en redes sociales (YouTube, Instagram, LinkedIn). |

---

#### Registro de Episodios
| Código | Sistema Raíz (LAB-XXX) | Enfoque / Episodio (YY) | Pregunta Gancho / Premisa Física | Formatos | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **LAB-001-01** | LAB-001_mclaren-p1-active-wing | 01_watt2-kinematics | Deploying an active rear wing: three separate motors, or one hydraulic cylinder? (Cinemática Watt II de 6 barras, carrera 108 mm, +20°) | 9x16 EN | LISTO EN GITHUB |
| **LAB-001-02** | LAB-001_mclaren-p1-active-wing | 02_electrohydraulic-circuit | How does a 200-bar hydraulic manifold lock a rear wing under 800 N of downforce without continuous pump power? (Circuito electrohidráulico, válvulas proporcionales y acumulador) | 9x16 EN/ES | APROBADO |
| **LAB-002-01** | LAB-002_cylindrical-marine-fender | 01_berthing-energy-absorption | Stopping a 50,000-ton ship at the dock: rigid concrete wall, or progressive hollow-cylinder buckling? (Absorción de energía cinética de atraque por compresión radial elastomérica y control de fuerza de reacción) | 9x16 · 16x9 | APROBADO |
| **LAB-002-02** | LAB-002_cylindrical-marine-fender | 02_hull-pressure-frontal-panel | Protecting a steel ship hull during berthing: bare rubber contact, or a low-friction UHMW-PE frontal shield? (Reducción de presión de contacto < 200 kPa y deslizamiento longitudinal sin cizallamiento) | 9x16 · 16x9 | IDEA |
| **LAB-002-03** | LAB-002_cylindrical-marine-fender | 03_elastomer-hysteresis-damping | Preventing a berthed ship from bouncing off the pier: an elastic spring, or viscoelastic rubber hysteresis? (Disipación del 40 % de energía cinética en ciclo de carga/descarga elastomérica) | 9x16 · 16x9 | IDEA |
| **LAB-003-01** | LAB-003_hydraulic-gangway-tower | 01_hydraulic-luffing-kinematics | Bridging a floating ship to a fixed pier: a rigid structure, or a hydraulic gangway that moves with the tide? (Cinemática de elevación y extensión telescópica hidráulica bajo variación de marea y oleaje) | 9x16 · 16x9 | APROBADO |
| **LAB-003-02** | LAB-003_hydraulic-gangway-tower | 02_free-float-accumulator-circuit | Keeping a gangway rested on a heaving ship deck: locked hydraulic cylinders, or a nitrogen-accumulator free-float circuit? (Compensación pasiva de oleaje a 0 W mediante acumulador oleoneumático) | 9x16 · 16x9 | IDEA |
| **LAB-003-03** | LAB-003_hydraulic-gangway-tower | 03_slewing-ring-moment-limiter | Rotating a 24-meter cantilevered gangway over water: a central pivot shaft, or a geared slewing ring with moment limiting? (Corona dentada, piñón hidráulico y corte por momento de vuelco) | 9x16 · 16x9 | IDEA |
| **LAB-004-01** | LAB-004_gravity-energy-storage | 01_pumped-hydro-storage | Storing gigawatt-hours without lithium batteries: chemical cells, or pumping water uphill? (Central hidroeléctrica reversible por bombeo, salto hidráulico Δh, turbina-bomba Francis y eficiencia de ciclo) | 9x16 · 16x9 | IDEA |
| **LAB-004-02** | LAB-004_gravity-energy-storage | 02_gravity-block-tower | Gravity energy storage without a mountain: giant water reservoirs, or cranes stacking 35-ton blocks? (Torre gravitatoria modular con bloques de alta densidad, polipastos regenerativos y conversión Ep = m · g · h) | 9x16 · 16x9 | IDEA |
| **LAB-004-03** | LAB-004_gravity-energy-storage | 03_deep-shaft-gravity-storage | Turning abandoned mine shafts into grid batteries: building tall towers, or dropping 500-ton weights underground? (Almacenamiento gravitatorio en pozos profundos con cabrestantes regenerativos, frenado magnético y respuesta sub-segundo) | 9x16 · 16x9 | IDEA |
| **LAB-005-01** | LAB-005_formula-drs-rear-wing | 01_3d-drs-flap-kinematics | Cutting straight-line drag on a Formula car: tilting the whole rear wing, or pivoting just the upper flap by 85 mm? (Modelo 3D proyectado del alerón trasero con endplates, pilones cuello de cisne, actuador hidráulico central, apertura reglamentaria de 85 mm y caída de resistencia aerodinámica) | 9x16 · 16x9 | IDEA |

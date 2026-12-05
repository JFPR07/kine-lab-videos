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

### KINE lab — Master Production Backlog
Tabla maestra de planificación, asignación de códigos (LAB-XXX-YY) y control de estados para kine-lab-videos.

#### Guía Oficial de Estados (No crear estados fuera de esta lista)
| Estado | Visible en | Criterio de transición |
| :--- | :--- | :--- |
| IDEA | BACKLOG.md | Propuesta inicial registrada en la bolsa; sin fecha ni código generado. |
| APROBADO | BACKLOG.md | Premisa física y gancho validados; listo para abrir chat de producción. |
| EN CURSO | BACKLOG.md | HTML5 Canvas o guion en proceso de generación o ajuste QA. |
| LISTO EN GITHUB | BACKLOG.md y README.md | Archivos .html y script.md subidos y operativos en GitHub Pages. |
| PUBLICADO | BACKLOG.md y README.md | Video .webm/.mp4 publicado en redes sociales (YouTube, Instagram, LinkedIn). |

---

#### Registro de Episodios
| Código | Sistema Raíz (LAB-XXX) | Enfoque / Episodio (YY) | Pregunta Gancho / Premisa Física | Formatos | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **LAB-001-01** | LAB-001_mclaren-p1-active-wing | 01_watt2-kinematics | Deploying an active rear wing: three separate motors, or one hydraulic cylinder? (Cinemática Watt II de 6 barras, carrera 108 mm, +20°) | 9x16 EN | LISTO EN GITHUB |
| **LAB-001-02** | LAB-001_mclaren-p1-active-wing | 02_electrohydraulic-circuit | How does a 200-bar hydraulic manifold lock a rear wing under 800 N of downforce without continuous pump power? (Circuito electrohidráulico, válvulas proporcionales y acumulador) | 9x16 EN/ES | LISTO EN GITHUB |
| **LAB-002-01** | LAB-002_cylindrical-marine-fender | 01_berthing-energy-absorption | Stopping a 50,000-ton ship at the dock: rigid concrete wall, or progressive hollow-cylinder buckling? (Absorción de energía cinética de atraque por compresión radial elastomérica y control de fuerza de reacción) | 9x16 · 16x9 | LISTO EN GITHUB |
| **LAB-002-02** | LAB-002_cylindrical-marine-fender | 02_angular-berthing-restraint-chains | Berthing a 54,500-ton ship at a 12° approach angle: unrestrained rubber cell, or tension & weight restraint chains? (Atraque angular a 12°, deformación asimétrica del caucho, cadenas de tensión de 36 mm y cadenas de peso de 28 mm con eslabones articulados) | 9x16 · 16x9 | LISTO EN GITHUB |
| **LAB-002-03** | LAB-002_cylindrical-marine-fender | 03_elastomer-hysteresis-damping | Preventing a berthed ship from bouncing off the pier: an elastic spring, or viscoelastic rubber hysteresis? (Disipación del 40 % de energía cinética en ciclo de carga/descarga elastomérica) | 9x16 · 16x9 | IDEA |
| **LAB-003-01** | LAB-003_hydraulic-gangway-tower | 01_hydraulic-luffing-kinematics | Bridging a floating ship to a fixed pier: a rigid structure, or a hydraulic gangway that moves with the tide? (Cinemática de elevación y extensión telescópica hidráulica bajo variación de marea y oleaje) | 9x16 · 16x9 | LISTO EN GITHUB |
| **LAB-003-02** | LAB-003_hydraulic-gangway-tower | 02_hydraulic-slewing-drive | Deploying a 6.9 m gangway across a 4.175 m fender gap: leaving it fixed over water, or a 105° hydraulic slewing tower? (Giro hidráulico 0°→90°→75°→105°→0° con motor de pistones axiales, reductor corona-sinfín 60:1 autobloqueado y deriva del buque apoyado sobre defensas) | 9x16 · 16x9 | LISTO EN GITHUB |
| **LAB-003-03** | LAB-003_hydraulic-gangway-tower | 03_slewing-ring-moment-limiter | Rotating a 24-meter cantilevered gangway over water: a central pivot shaft, or a geared slewing ring with moment limiting? (Corona dentada, piñón hidráulico y corte por momento de vuelco) | 9x16 · 16x9 | IDEA |
| **LAB-004-01** | LAB-004_gravity-energy-storage | 01_pumped-hydro-storage | Storing gigawatt-hours without lithium batteries: chemical cells, or pumping water uphill? (Central hidroeléctrica reversible por bombeo con presa de concreto elevada en cima, salto hidráulico Δh = 320 m, grupo Francis 320 MW, ciclo día/noche y eficiencia round-trip del 80 %) | 9x16 · 16x9 | LISTO EN GITHUB |
| **LAB-004-02** | LAB-004_gravity-energy-storage | 02_gravity-block-tower | Gravity energy storage without a mountain: giant water reservoirs, or cranes stacking 35-ton blocks? (Torre gravitatoria modular con bloques de alta densidad, polipastos regenerativos y conversión Ep = m · g · h) | 9x16 · 16x9 | IDEA |
| **LAB-004-03** | LAB-004_gravity-energy-storage | 03_deep-shaft-gravity-storage | Turning abandoned mine shafts into grid batteries: building tall towers, or dropping 500-ton weights underground? (Almacenamiento gravitatorio en pozos profundos con cabrestantes regenerativos, frenado magnético y respuesta sub-segundo) | 9x16 · 16x9 | IDEA |
| **LAB-004-04** | LAB-004_gravity-energy-storage | 04_time-of-use-arbitrage | Losing 20% of stored energy in every cycle: an engineering failure, or profitable $/kWh time-of-use arbitrage? (Arbitraje tarifario horario 24 h: compra de energía nocturna barata vs. venta en pico diurno demostrando rentabilidad pese al 20 % de pérdidas) | 9x16 · 16x9 | IDEA |
| **LAB-005-01** | LAB-005_formula-drs-rear-wing | 01_3d-drs-flap-kinematics | Cutting straight-line drag on a Formula car: tilting the whole rear wing, or pivoting just the upper flap by 85 mm? (Modelo 3D isométrico proyectado del alerón trasero con endplates, pilones cuello de cisne, actuador hidráulico central, apertura reglamentaria de 85 mm y caída de resistencia aerodinámica) | 9x16 · 16x9 | APROBADO |
| **LAB-006-01** | LAB-006_api-storage-tank | 01_external-floating-roof-tank | Storing 50,000 m³ of crude oil without explosive vapor headspace: a fixed cone roof, or a buoyant pontoon deck that rides the liquid level? (Tanque API 650 Anexo C sobre anillo de concreto con escalera helicoidal, manhole con plancha de refuerzo, techo flotante de pontones, rolling ladder, sumidero central, drenaje articulado, tubería de descarga y patas de soporte) | 9x16 · 16x9 | APROBADO |
| **LAB-006-02** | LAB-006_api-storage-tank | 02_internal-floating-roof-tank | Preventing fuel evaporation and rainwater contamination in a 30,000 m³ tank: an open pontoon deck, or a fixed dome shielding a full-contact honeycomb cover? (Tanque API 650 Anexo H con domo geodésico fijo, respiraderos perimetrales de alero, cubierta flotante interna de contacto total con núcleo honeycomb de aluminio, tubo guía y bleeder vent automática) | 9x16 · 16x9 | APROBADO |
| **LAB-006-03** | LAB-006_api-storage-tank | 03_floating-roof-rim-seal | Sealing a 200 mm gap between a moving floating roof and an out-of-round tank wall: a rigid gasket, or a pantograph-loaded mechanical shoe seal? (Sello primario de zapata metálica con pantógrafo y barrera de vapor + sello secundario limpiador compensando ovalidad de la envolvente) | 9x16 · 16x9 | IDEA |
| **LAB-006-04** | LAB-006_api-storage-tank | 04_api650-tank-construction-sequence | Building a 20-meter-tall steel storage tank under API 650: uniform wall thickness from top to bottom, or stepped shell courses erected over a welded annular floor? (Secuencia constructiva API 650: cimentación y fondo con anillo anular, montaje de virolas de espesor escalonado por presión hidrostática P = ρ·g·h y cierre de techo) | 9x16 · 16x9 | IDEA |
| **LAB-007-01** | LAB-007_pipeline-pigging-system | 01_differential-pressure-cleaning-pig | Cleaning 100 km of crude oil pipeline without shutting down flow: cutting pipe sections open, or launching a differential-pressure scraper pig? (Limpieza interna de ducto API 5L mediante pig raspador con copas de poliuretano, discos de corte, chorro bypass frontal y trampas lanzadora/recibidora con indicador mecánico de paso) | 9x16 · 16x9 | IDEA |

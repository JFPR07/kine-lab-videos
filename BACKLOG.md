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

## Registro de Episodios

| Código | Sistema Raíz (`LAB-XXX`) | Enfoque / Episodio (`YY`) | Pregunta Gancho / Premisa Física | Formatos | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **LAB-001-01** | `LAB-001_mclaren-p1-active-wing` | `01_watt2-kinematics` | Deploying an active rear wing: three separate motors, or one hydraulic cylinder? (Cinemática Watt II de 6 barras, carrera 108 mm, +20°) | `9x16` EN | `LISTO EN GITHUB` |
| **LAB-001-02** | `LAB-001_mclaren-p1-active-wing` | `02_electrohydraulic-circuit` | How does a 200-bar hydraulic manifold lock a rear wing under 800 N of downforce without continuous pump power? (Circuito electrohidráulico, válvulas proporcionales y acumulador) | `9x16` EN/ES | `IDEA` |

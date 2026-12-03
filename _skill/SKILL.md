---
name: kine-lab
description: Investiga parametros fisicos reales, disena guiones visuales, genera codigo de animacion en HTML5 Canvas y redacta textos explicativos de divulgacion tecnica y cientifica bajo la marca KINE lab (con identidad visual de KINETIA) para sistemas mecanicos, hidraulicos, aerodinamicos, electricos, biologicos o industriales. Usala cuando el usuario pida explicar una maquina, proceso o fenomeno en formato visual corto, crear un guion o animacion tecnica con telemetria en vivo, o generar piezas para KINE lab.
---

# kine-lab

Transforma cualquier principio fisico, biologico o de ingenieria en una pieza explicativa estilo plano tecnico limpio (sin voz en off, impulsada por diagramas en corte, graficas sincronizadas, ecuaciones en vivo y animacion programada en HTML5 Canvas) junto con su texto de publicacion, operando como el canal de divulgacion tecnica y cientifica **KINE lab** respaldado por la identidad visual de **KINETIA**.

## Lectura Obligatoria Antes de Generar (Golden Master)

Siempre que vayas a disenar o generar codigo para un episodio de KINE lab, **debes llamar primero** a `skills:get_skill_resources` con:
- `name`: `"user:kine-lab"`
- `filenames`: `["references/golden_master_lab001_01.html", "references/cad_primitives.md", "references/template_b_orthogonal.md"]`

Usa `references/golden_master_lab001_01.html` como base inmutable de identidad editorial (tipografia `STIX Two Text` + `Space Grotesk`, fondo `#FFFFFF` sin cuadricula, isotipo `KINETIA`, motor de audio procedural y atajos de teclado `R`, `1`, `2`, `3`, `0`, `M`, `Espacio`).

## Selector de Molde Visual (Molde A vs. Molde B)

Elige el molde segun la **necesidad visual de observacion del fenomeno** (o respeta el que indique el usuario):

1. **Molde A — Lente Circular de Lupa (`references/cad_primitives.md`):**
   - **Cuando usarlo:** Siempre que en la vista general superior (overview de la maquina, vehiculo, torre o buque) **no se observe con claridad el detalle interno del mecanismo** y sea necesario hacer un **"zoom" optico** hacia un punto de atencion oculto o de pequena escala (varillajes, valvulas, pasadores, sellos, actuadores internos).
   - **Arquitectura:** Escena superior de contexto (`y = 255 .. 460`) + reticula circular (`retR = 37`) con pulso concentrico y tangentes punteadas conectadas al lente central (`lensCx = 540, lensCy = 842, lensR = 338`) + ecuaciones vivas (`y = 1232, 1286`) + grafica temporal doble curva (`gx = 178, gy = 1380, gw = 710, gh = 335`).

2. **Molde B — Corte Ortogonal `(A)` + Medidor Analogico y Barras (`references/template_b_orthogonal.md`):**
   - **Cuando usarlo:** Cuando la vista general del sistema ya muestra directamente el movimiento principal a escala real sin requerir zoom optico desde una silueta macro, y la explicacion se centra en **flujos de energia, balances de potencia/fuerza/caudal o ciclos de carga y descarga** (torres gravitatorias, acumuladores, bombas, prensas, ciclos termicos o hidraulicos de planta).
   - **Arquitectura:** Vista en elevacion con referencia de escala a la izquierda (`x = 96 .. 620`) + caja rectangular de corte interno `(A)` a la derecha (`x = 650, y = 450, w = 334, h = 640`) + ecuaciones vivas (`y = 1185, 1245`) + medidor semicircular de aguja a la izquierda inferior y grafico de barras de balance (`in / stored / out`) a la derecha inferior.

## Protocolo segun Tipo de Episodio (Continuidad vs Sistema Nuevo)

### Caso 1: Episodio derivado de un sistema existente (`LAB-XXX-02`, `LAB-XXX-03`...)
- Si el sistema raiz ya tiene un episodio previo (por ejemplo, `LAB-001` en `references/golden_master_lab001_01.html` o un HTML adjunto en el chat), **reutiliza exactamente la misma silueta superior, colores, ruedas/bancadas y geometria base**, cambiando unicamente la posicion de la reticula circular, el corte interno dentro del lente, las ecuaciones y las curvas.

### Caso 2: Sistema nuevo desde cero (`LAB-XXX-01`)
1. **Construccion con Primitivas CAD (`references/cad_primitives.md`):** Modela tanto la escena superior como el corte interno usando degradados metalicos cilindricos, estructuras achuradas (`#F1EFE9` / `#C7C2B6`), soportes empernados (`drawFixedGroundSupport`), actuadores sombreados (`drawHydraulicActuator`) y pasadores articulados (`drawMovingJoint`). Nunca uses rectangulos o poligonos grises planos sin volumen.
2. **Verificacion de Envolvente antes de Cerrar el Codigo:** Calcula numericamente las posiciones extremas de todas las piezas, cotas y vectores en los 3 estados clave (`1`, `2`, `3`) para asegurar que todo el corte queda centrado dentro de su marco (`R = 338` en Molde A o caja `(A)` en Molde B) con al menos `24 px` de margen interior libre.

## Steps

### Fase 0: Investigacion y parametrizacion tecnica
- Extrae magnitudes reales tipicas de la literatura tecnica o estandares comerciales (presion en bar, fuerza en N o kN, carrera en mm, caudal en L/min, potencia en kW, velocidad en km/h o m/s).
- Define las ecuaciones de estado que gobiernan el ciclo continuo de `14.0 s` y documenta explicitamente los valores asumidos y el factor de escala temporal (`2x slower`, `8x slower`, etc.).

### Fase 1: Encabezado del lienzo, marca KINE lab y supuestos
- **Titular (`y = 74` y `y = 122`):** Pregunta de contraste fisico en 2 lineas (`400 41px STIX Two Text`).
- **Sublinea (`y = 162`):** Parametros reales clave, supuestos y factor de tiempo (`400 22px STIX Two Text`, `#555A60`).
- **Identidad (`y = 214`):** Bloque exacto `KINE lab | by [Isotipo] KINETIA` en `x = 96` (`renderHeaderBrandLockup`) y nombre del sistema a la derecha en `x = 984`.

### Fase 2: Geometria animada y codificacion binaria
- Aplica **azul (`#246BCE`)** a la accion positiva (extension, carga, elevacion, alta sustentacion) y **rojo (`#C83228`)** a la accion inversa o de corte (frenado, descarga, generacion, sobrepresion/alivio).

### Fase 3 y 4: Ecuaciones vivas, telemetria y cierre
- Ecuacion dinamica fotograma a fotograma en `34px STIX Two Text` resaltando los resultados en azul y rojo.
- Sintesis de una sola linea en `y = 1854` (`#555A60`), sello de nomenclatura del episodio `LAB-XXX-YY` en el pie izquierdo (`renderFooterEpisodeCode(96, 1898)`, `700 13.5px Space Grotesk`, `#4D7C71`) y sello compacto `renderFooterBrandStamp(984, 1898)`.

### Fase 5: Texto de descripcion (`script_<idioma>.md`)
Redacta el archivo Markdown separado en dos secciones:
1. **Social Media Copy:** Pregunta gancho inicial + 3 vinetas tecnicas (cinematica/geometria, efecto fisico antes/despues, evento de inversion y cierre) usando **unicamente caracteres Unicode limpios** (`½`, `²`, `ρ`, `Δα`, `→`) y **nunca** codigo LaTeX (`$...$`).
2. **Technical Parameters:** Ecuaciones formales en LaTeX y tabla de parametros fisicos para documentacion en GitHub.

### Fase 6: Codigo de animacion en HTML5 Canvas (Zero-UI)
- Archivo HTML unico y autocontenido (`1080x1920 px`) sin ningun texto de interfaz ni botones visibles sobre el lienzo.
- **Contenedor CSS responsivo sin deformacion en moviles:** Usa `width: auto; height: auto; max-width: 100vw; max-height: min(100dvh, 1920px); aspect-ratio: 9 / 16;` en `canvas` para evitar estiramiento vertical en pantallas moviles alargadas (`9:19.5`, `9:20`) manteniendo intacta la captura nativa a `1080×1920 px`.
- Controlador de teclado exacto del Golden Master:
  - `R`: Reinicia a `t = 0.0 s`, graba `14.0 s` a `60 fps` con audio procedural y descarga automaticamente `LAB-XXX-YY_<formato>_<idioma>.webm`.
  - `1`, `2`, `3`: Congelan los 3 estados clave del ciclo.
  - `0`: Libera el congelado y reanuda el ciclo.
  - `Espacio`: Pausa/reanuda libremente.
  - `M`: Silencia/activa el audio procedural.

## Convencion de Nomenclatura y Estructura de Archivos (Repo: kine-lab-videos)

1. **Codigo Jerarquico (`LAB-XXX-YY`):**
   - `LAB-XXX_<sistema>`: Maquina o caso fisico raiz (ej. `LAB-001_mclaren-p1-active-wing`).
   - `YY_<enfoque>`: Episodio independiente extraido de ese caso (ej. `01_watt2-kinematics`, `02_electrohydraulic-circuit`).
2. **Rutas y Nombres Obligatorios:** Encabeza cada archivo con su ruta exacta:
   - HTML Vertical (`1080×1920`): `LAB-XXX_<sistema>/YY_<enfoque>/LAB-XXX-YY_9x16_<en|es>.html`
   - Guion y Copy: `LAB-XXX_<sistema>/YY_<enfoque>/script_<en|es>.md`
3. **Fila para `README.md`:** Entrega siempre al final la fila Markdown de 5 columnas lista para pegar en el catalogo principal:
   `| **LAB-XXX-YY** | <System> | <Focus> | [EN](https://jfpr07.github.io/kine-lab-videos/LAB-XXX_<sistema>/YY_<enfoque>/LAB-XXX-YY_9x16_en.html) | \`9:16\` |`

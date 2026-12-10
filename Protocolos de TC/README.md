# Protocolos de TC

Tests por clase de los apuntes *Tomografía computarizada. Principios físicos e instrumentación* («Protocolo de TC», 5 clases), para preparar la OPE de Técnico Especialista en Radiodiagnóstico de Osasunbidea (tema 19 del temario: principios de TC, bases físicas, equipos y técnicas).

**Diciembre de 2026.** Colección nueva hecha desde cero. Se ha comprobado automáticamente, comparando enunciado y respuesta (y los números de los cálculos), que ninguna pregunta repite una de las demás carpetas del repositorio (unas 55.800 preguntas, incluidas «Manual de TC para TSID», «TC para TER», «Tomografía dirigida a técnicos superiores en imagen diagnóstica», «Técnicas de imagen por TC y ECO» y las dos de Arán). Cuando un dato de los apuntes ya estaba preguntado en otra carpeta, aquí se pregunta desde otro ángulo: caso práctico, cálculo con otros valores, pregunta inversa o «señale la INCORRECTA».

- 5 clases × 8 tests × 25 preguntas = **1.000 preguntas nuevas**.
- Estilo y dificultad de los exámenes TER de Navarra (2006, 2019, 2023 y 2025), Osakidetza (2012) y Cantabria (2024): enunciados cortos con cuatro opciones, preguntas de «señale la INCORRECTA», casos prácticos y cálculos sencillos (píxeles de una matriz, tamaño de archivo, tamaño del píxel y del vóxel, números TC, volumen parcial, resolución temporal, ruido y mAs, penumbra, pitch, SAR, volumen explorado y tiempo de adquisición, solapamiento, rangos de ventana, CTDIvol, DLP, dosis efectiva, porcentaje de estenosis y dosis restantes en el año o en el quinquenio).
- Cada clase tiene 5 apartados de 40 preguntas, y cada test lleva 5 preguntas de cada apartado. Modo estudio (explicación inmediata) o modo examen, con orden aleatorio opcional.
- La respuesta correcta se reparte al 25 % entre A, B, C y D (50 de cada letra por clase). La opción correcta solo es la más larga en un 8-15 % de las preguntas y la más corta en un 6-20 %, para que la longitud no delate la respuesta.
- Mismo motor y formato que el resto del repositorio (plantilla con `EXAM_BANK`, selector de tests, informe por apartados y repaso de falladas). La clave de `localStorage` es propia (`protocolos-tc-cNN-…`), así que el progreso no se mezcla con el de otras carpetas.

| Clase | Archivo | Apartados |
|---|---|---|
| 1 | Clase01_Principios_fisicos_e_instrumentacion.html | Fundamentos e historia de la TC · generaciones: helicoidal y multicorte · gantry, tubo de rayos X y generador · detectores, DAS y colimadores · mesa, ordenador, consola y archivo |
| 2 | Clase02_Imagen_digital_en_TC_helicoidal.html | Matriz, píxel y profundidad de bit · atenuación y unidades Hounsfield · campo de visión (FOV) y tamaño del píxel · vóxel e isotropía · volumen parcial y TC helicoidal multicorte |
| 3 | Clase03_Calidad_de_imagen.html | Resolución de bajo contraste, espacial y temporal · ruido y fidelidad de la imagen · artefactos · parámetros del operador: mA, kV, grosor y colimación · dosis y protección radiológica en TC (RD 1029/2022 y RD 601/2019) |
| 4 | Clase04_Adquisicion_de_la_imagen.html | Formas de adquisición: topograma, secuencial y helicoidal · pitch, SAR y volumen explorado · raw data, incremento de reconstrucción e interpolación · algoritmos de reconstrucción y kernel · ventanas, ROI, histograma y planos |
| 5 | Clase05_Posproceso.html | Estaciones de trabajo y segmentación · reconstrucción multiplanar (MPR) y MPR curva · MIP y MinIP · renderizado de volumen (VR) y superficie sombreada · aplicaciones clínicas (angio-TC, coronarias, código ictus y perfusión, colonografía, dentascan, doble energía) |

## Normativa aplicada (vigente a diciembre de 2026)

| Concepto | Valor |
|---|---|
| Reglamento de protección radiológica | RD 1029/2022, que traspone la Directiva 2013/59/Euratom. El RD 783/2001 está derogado desde el 22-12-2022 |
| Trabajador expuesto, dosis efectiva | 20 mSv por año oficial (art. 11). Ya no se permite promediar 100 mSv en cinco años |
| Cristalino, trabajador | 100 mSv en 5 años oficiales consecutivos, con un máximo de 50 mSv en un año (exigible desde el 22-06-2024) |
| Piel (promediada en 1 cm²) y extremidades, trabajador | 500 mSv por año oficial |
| Embarazo | Tras comunicarlo, dosis al feto tan baja como sea razonablemente posible e improbable que supere 1 mSv hasta el final del embarazo |
| Lactancia | No se asignan puestos con riesgo de incorporación de radionucleidos (no afecta al trabajo en TC) |
| Personas en formación de 16-18 años | 6 mSv efectiva · 15 mSv cristalino · 150 mSv piel/extremidades (mayores de 18: límites de trabajador) |
| Público (acompañantes, otros pacientes) | 1 mSv efectiva · 15 mSv cristalino · 50 mSv piel |
| Categoría A | Puede superar 6 mSv/año efectiva, 15 mSv cristalino o 150 mSv piel/extremidades |
| Zonas | Controlada: posibilidad de superar 6 mSv/año; vigilada: más de 1 mSv/año sin llegar a controlada. Trébol gris azulado (vigilada), verde (controlada), amarillo (permanencia limitada), naranja (permanencia reglamentada) y rojo (acceso prohibido) |
| Historial dosimétrico | Hasta que el trabajador cumpla 75 años y nunca menos de 30 años tras el cese |
| Exposiciones médicas | RD 601/2019: justificación y optimización, niveles de referencia para diagnóstico en TC (CTDIvol y DLP), preguntar por un posible embarazo, información de la exposición en el informe. El paciente no tiene límites de dosis |

## Diferencias de los apuntes tratadas en las preguntas

- **Clase 1, generaciones de TC**: los apuntes llaman «tercera generación» a la TC helicoidal y «cuarta» a la multicorte, y describen la segunda como rotación de 360°. Los exámenes (por ejemplo, Osakidetza 2012) usan la clasificación clásica: 1.ª traslación-rotación con un detector; 2.ª traslación-rotación con haz en abanico; 3.ª rotación-rotación; 4.ª tubo que gira dentro de un anillo fijo de detectores; 5.ª haz de electrones. Las preguntas usan la clásica, y los datos propios de los apuntes (tiempos de reconstrucción de 5 min, 30 s, < 1 s y < 0,5 s) se preguntan con «según el texto».
- **Clase 1, fechas**: los apuntes dicen que los primeros escáneres clínicos «datan de 1974», pero también que el primer TC craneal se hizo el 1-10-1971, se comercializó en 1972 y llegó a EE. UU. y Europa en 1973. Las preguntas usan 1971, 1972 y 1973.
- **Clase 2, escala de grises**: los apuntes dicen que los números TC se representan en 256 niveles (8 bits) entre −1.000 y +1.000. Los números TC se guardan habitualmente con 12 bits (−1.024 a +3.071) y el monitor los muestra en unos 256 grises; las preguntas distinguen ambas cosas.
- **Clase 2, valores de UH**: se usan los de los apuntes (grasa −100 a −50, músculo +10 a +40, hueso +800 a +900); la explicación indica que otras fuentes dan al músculo hasta +50-60 y que el hueso cortical denso supera +1.000.
- **Clase 2, fórmula del vóxel**: los apuntes escriben «vóxel = tamaño del píxel × grosor de corte». Las preguntas dan las dimensiones del vóxel (píxel × píxel × grosor) y calculan su volumen con las tres dimensiones.
- **Clase 4, pitch 1,5:1**: los apuntes dicen que con pitch 1,5 la mesa recorre «el doble» del grosor de corte; en realidad recorre 1,5 veces la colimación. Las preguntas usan el pitch 2:1 para «el doble».
- **Clase 3, artefacto metálico**: la frase de los apuntes está incompleta; solo se pregunta que el metal supera el límite superior de la escala (unos 4.000 UH según el texto) y produce rayas en estrella.
- **Clase 5, MinIP y endoscopia virtual**: los apuntes presentan la MinIP como base de la broncoscopia y la colonoscopia virtuales. Se pregunta así («según el texto»), y además que la vista endoluminal se genera con renderizado de volumen o de superficie desde dentro de la estructura con aire.
- **Protección radiológica**: los apuntes no traen límites de dosis. Las preguntas los añaden según el RD 1029/2022, y los valores del RD 783/2001 derogado (100 mSv en 5 años de dosis efectiva, 150 mSv/año en cristalino) solo aparecen como opciones incorrectas.

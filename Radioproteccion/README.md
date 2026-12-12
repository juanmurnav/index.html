# Radioproteccion

Tests por capítulo del libro *Protección radiológica* (Arán Ediciones, ciclo de Técnico Superior en Radioterapia y Dosimetría), para preparar la OPE de Técnico Especialista en Radiodiagnóstico de Osasunbidea.

**Diciembre de 2026.** Colección nueva hecha desde cero, sin partir de ningún banco anterior. Se ha comprobado automáticamente que ningún enunciado coincide con los del resto del repositorio (salvo fórmulas genéricas como «Señale la afirmación correcta»).

- 7 capítulos × 8 tests × 25 preguntas = **1.400 preguntas nuevas**.
- Estilo y dificultad de los exámenes TER de Navarra (2006, 2019, 2023 y 2025), Osakidetza (2012) y Cantabria (2024): enunciados completos con cuatro opciones, preguntas de «señale la INCORRECTA», cifras legales (límites, plazos, categorías, zonas), señalización, detectores, factores de ponderación, cálculos sencillos (dosis restante en el año, ley del inverso del cuadrado, capas hemirreductoras, decaimiento) y normativa.
- Cada test tiene modo estudio (explicación inmediata) o modo examen, y orden aleatorio opcional. La respuesta correcta se reparte al 25 % entre A, B, C y D (50 de cada letra por capítulo). La opción correcta solo es la más larga en un 20-25 % de las preguntas, para que la longitud no delate la respuesta.
- Mismo motor y formato que el resto del repositorio (plantilla con `EXAM_BANK`, selector de tests, informe por apartados y repaso de falladas). La clave de `localStorage` es propia (`radioprot-aran-cNN-…`).

| Cap. | Archivo | Apartados |
|---|---|---|
| 1 | Cap01_Aplicacion_de_procedimientos_de_deteccion_de_la_radiacion.html | Magnitudes dosimétricas (exposición, kerma, dosis absorbida) · dosimetría del paciente en radiodiagnóstico (KASE, DSE, NRD) · EBR, dosis equivalente y efectiva · fundamentos de la detección · detectores de ionización gaseosa · semiconductores, centelleo y termoluminiscencia · dosimetría personal y de área, historial dosimétrico |
| 2 | Cap02_Interaccion_de_las_radiaciones_ionizantes_con_el_medio_biologico.html | Radiobiología y etapa física · etapa química y radicales libres · lesiones del ADN, reparación y aberraciones · muerte celular y radiosensibilidad · efectos estocásticos y deterministas · respuesta tisular, orgánica y sistémica · irradiación embriofetal y síndromes de irradiación corporal total |
| 3 | Cap03_Aplicacion_de_los_protocolos_de_proteccion_radiologica_operacional.html | Protección radiológica general y tipos de exposición · justificación, optimización y limitación · límites de dosis vigentes · distancia, tiempo y blindaje (cálculos) · barreras, fuentes y tipos de riesgo · clasificación y señalización de zonas · clasificación de trabajadores y vigilancia sanitaria |
| 4 | Cap04_Caracterizacion_de_las_instalaciones_radiactivas.html | Marco legal y organismos · clasificación de instalaciones, personal y documentación · fuentes no encapsuladas y diseño de medicina nuclear · teleterapia, braquiterapia y búnkeres · instalaciones de radiodiagnóstico · cálculo de blindajes · normativa sanitaria (RD 1085/2009 y criterios de calidad) |
| 5 | Cap05_Gestion_del_material_radiactivo.html | Exención, desclasificación y vías de gestión · segregación, caracterización y almacenamiento · registros y controles · transporte: bultos y etiquetado · radiofármacos y residuos sólidos en MN · residuos líquidos y pacientes tratados · fuentes y residuos en radioterapia |
| 6 | Cap06_Aplicacion_del_plan_de_garantia_de_calidad.html | Conceptos de calidad y SGC · garantía de calidad en MN · detectores: mantenimiento, calibración y prueba de constancia · garantía de calidad en RT · pilares e indicadores en radiodiagnóstico · programa de garantía de calidad (RD 1976/1999) · normativa de calidad y protección del paciente |
| 7 | Cap07_Aplicacion_de_planes_de_emergencia_en_instalaciones_radiactivas.html | Plan de emergencia y responsabilidades · contaminación y descontaminación · otros accidentes en MN · accidentes en radioterapia · emergencias en teleterapia · emergencias en braquiterapia · notificación de sucesos y exposición de emergencia |

## Normativa aplicada (vigente a diciembre de 2026)

El libro cita normas que ya están derogadas. Las preguntas usan siempre la norma vigente; cuando preguntan por lo que dice el libro, lo indican («según el libro…») y la explicación da el dato actual.

| Concepto | Valor vigente |
|---|---|
| Reglamento de protección radiológica | RD 1029/2022, que traspone la Directiva 2013/59/Euratom. Derogó el RD 783/2001 con efectos desde el 22-12-2022 |
| Trabajador expuesto, dosis efectiva | 20 mSv por año oficial. Ya no se puede promediar 100 mSv en cinco años |
| Cristalino, trabajador | 100 mSv en 5 años oficiales consecutivos, con un máximo de 50 mSv en un año (exigible desde el 22-06-2024). El antiguo límite de 150 mSv/año solo aparece como opción incorrecta |
| Piel (1 cm²) y extremidades, trabajador | 500 mSv por año oficial |
| Público | 1 mSv efectiva · 15 mSv cristalino · 50 mSv piel |
| Personas en formación de 16 a 18 años | 6 mSv efectiva · 15 mSv cristalino · 150 mSv piel y extremidades |
| Embarazo y lactancia | Feto: improbable que supere 1 mSv desde la comunicación del embarazo. Lactancia: sin trabajos con riesgo significativo de contaminación |
| Definición de trabajador expuesto | El libro dice «más de un décimo de los límites»; el RD 1029/2022 lo define como quien puede superar alguno de los límites de dosis del público |
| Categoría A | Puede superar 6 mSv/año efectiva, 15 mSv cristalino o 150 mSv piel y extremidades. Examen de salud cada 12 meses |
| Zonas | Controlada: posibilidad de superar 6 mSv/año; vigilada: más de 1 mSv/año. Trébol gris azulado, verde, amarillo, naranja y rojo; puntas radiales = irradiación, campo punteado = contaminación |
| Radón | Nivel de referencia de 300 Bq/m³; trabajadores expuestos al radón a partir de 6 mSv/año |
| Historial dosimétrico | Hasta que el trabajador cumpla 75 años y nunca menos de 30 años tras el cese |
| Exposición de emergencia | Niveles de referencia que fija el CSN: trabajadores por debajo de 100 mSv; en situaciones excepcionales (salvar vidas) más de 100 mSv sin superar 500 mSv, siempre voluntario. Público: 20-100 mSv. El «nivel de intervención» del libro corresponde hoy a los niveles de referencia |
| Instalaciones nucleares y radiactivas | RD 1217/2024 (nuevo reglamento). Derogó el RD 1836/1999 (RINR) con efectos desde el 5-12-2024 |
| Notificación de sucesos | IS-18 del CSN: sucesos notificables en 1 hora (requieren intervención exterior) o en 24 horas, a la SALEM y a la autoridad autonómica; informe completo en 30 días |
| Exposiciones médicas | RD 601/2019 (sustituyó al RD 815/2001): justificación, optimización y niveles de referencia diagnósticos; el paciente no tiene límites de dosis |
| Calidad en medicina nuclear | RD 673/2023 (sustituyó al RD 1841/1997) |
| Calidad en radioterapia | RD 391/2025, en vigor desde el 15-05-2025 (sustituyó al RD 1566/1998) |
| Calidad en radiodiagnóstico | RD 1976/1999, todavía en vigor; el nuevo real decreto seguía en tramitación |
| Rayos X de diagnóstico | RD 1085/2009, vigente (instalaciones de tipo 1, 2 y 3) |
| Factores de ponderación | ICRP 103 (w_R y w_T) |

## Erratas y discrepancias del libro

- **Cap. 1, historial dosimétrico**: el libro solo dice «no menos de 30 años»; el RD 1029/2022 añade «hasta que el trabajador cumpla 75 años».
- **Cap. 1, semiconductores**: la energía por par electrón-hueco que da el libro no coincide con los valores habituales (unos 3,6 eV en silicio y 2,9 eV en germanio). No se pregunta la cifra.
- **Cap. 2, pie de figura sobre Becquerel**: mezcla fechas. Röntgen descubrió los rayos X el 8 de noviembre de 1895 y Becquerel, la radiactividad en 1896.
- **Cap. 2, muerte embrionaria**: el libro da un umbral de 0,1-0,2 Gy y su redacción sugiere que cualquier procedimiento lo alcanza. En realidad, la mayoría de las exploraciones diagnósticas imparten al útero dosis muy inferiores. Las preguntas usan el umbral sin esa afirmación.
- **Cap. 2, síndrome de médula ósea**: el libro lo sitúa en torno a 10 Gy, mientras que otras fuentes lo sitúan a partir de 1-2 Gy. No se pregunta el umbral.
- **Cap. 6 y cap. 4**: los artículos de los reales decretos de calidad en MN y RT que comenta el libro corresponden a normas ya sustituidas; se preguntan como «según el libro» y la explicación indica la norma actual.
- **Cap. 7**: el RINR y el RD 35/2008 que cita el libro están derogados; la notificación de sucesos sigue los criterios de la IS-18.

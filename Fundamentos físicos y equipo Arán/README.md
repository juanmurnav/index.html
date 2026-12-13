# Fundamentos físicos y equipo Arán

Tests por capítulo del libro *Fundamentos físicos y equipos* (Arán Ediciones, 2014; coord. E. Fernández-Velilla y M. Algara), para preparar la OPE de Técnico Especialista en Radiodiagnóstico de Osasunbidea.

**Diciembre de 2026.** Colección hecha desde cero a partir del texto del libro.

- 3 capítulos × 8 tests × 25 preguntas = **600 preguntas nuevas**.
- **Capítulos 4 a 7 pendientes** (TC, RM, ultrasonidos y gestión de la imagen): el PDF del libro disponible solo contiene el texto de los capítulos 1 a 3.
- Estilo y dificultad de los exámenes TER de Navarra (2006, 2019, 2023 y 2025), Osakidetza (2012) y Cantabria (2024): enunciados cortos con cuatro opciones, preguntas de «señale la INCORRECTA», cálculos sencillos (actividad y periodo de semidesintegración, inverso del cuadrado, decibelios, CHR y semiespesor, factor de rejilla, unidades de calor, DLP, niveles de gris y tamaño de imagen, magnificación, regla del 15 %) y datos de las tablas del libro.
- Cada test tiene modo estudio (explicación inmediata) o modo examen, y orden aleatorio opcional. La respuesta correcta se reparte al 25 % entre A, B, C y D (50 de cada letra por capítulo, 6 o 7 por test). La opción correcta solo es la más larga en un 16-20 % de las preguntas y la más corta en un 16-24 %, para que la longitud no delate la respuesta.
- Mismo motor y formato que el resto del repositorio (plantilla del Bushong cap. 1 con `EXAM_BANK`, selector de tests, informe por apartados y repaso de falladas). La clave de `localStorage` es propia (`fundfis-aran-cNN-…`).

| Cap. | Archivo | Apartados |
|---|---|---|
| 1 | Cap01_Caracterizacion_de_las_radiaciones_y_las_ondas.html | Estructura atómica, radiactividad e ionización · ondas y radiación electromagnética · partículas, ondas materiales y magnetismo · aplicaciones en radioterapia y diagnóstico · magnitudes, unidades y límites de dosis |
| 2 | Cap02_Caracterizacion_de_los_equipos_de_radiologia_convencional.html | Producción de rayos X, espectro e interacciones · generador y tubo de rayos X · focos, efecto talón, filtración y curvas de carga · radiación dispersa, rejillas y restrictores del haz · mesas, receptores, consola y exposimetría |
| 3 | Cap03_Procesado_y_tratamiento_de_la_imagen_en_radiologia_convencional.html | Película radiográfica, almacenamiento y procesado · pantallas de refuerzo y chasis · identificación e imagen digital (CR y DR) · radioscopia · calidad de imagen y causas de repetición |

## Normativa aplicada (vigente a diciembre de 2026)

| Concepto | Valor |
|---|---|
| Reglamento de protección radiológica | RD 1029/2022, que traspone la Directiva 2013/59/Euratom. El RD 783/2001 está derogado desde el 22-12-2022 |
| Trabajador expuesto, dosis efectiva | 20 mSv por año oficial (art. 11). Ya no se permite promediar 100 mSv en cinco años; solo el CSN puede autorizar exposiciones especiales (art. 14) |
| Cristalino, trabajador | 100 mSv en 5 años oficiales consecutivos, con un máximo de 50 mSv en un año (exigible desde el 22-06-2024) |
| Piel (promediada en 1 cm²) y extremidades, trabajador | 500 mSv por año oficial |
| Embarazo | Tras comunicarlo, dosis al feto tan baja como sea razonablemente posible e improbable que supere 1 mSv hasta el final del embarazo |
| Personas en formación de 16-18 años | 6 mSv efectiva · 15 mSv cristalino · 150 mSv piel/extremidades |
| Público | 1 mSv efectiva · 15 mSv cristalino · 50 mSv piel |
| Categoría A | Puede superar 6 mSv/año efectiva, 15 mSv cristalino o 150 mSv piel/extremidades |
| Factores de ponderación | ICRP 103: wR fotones y electrones 1, protones 2, alfa 20; wT mama, pulmón, estómago, colon, médula y resto 0,12, gónadas 0,08, tiroides, vejiga, hígado y esófago 0,04 |
| Exposiciones médicas | RD 601/2019: justificación y optimización; el paciente no tiene límites de dosis |

## Datos desactualizados o erratas del libro tratados en las preguntas

- **Cap. 1, factores de calidad**: la tabla del libro da Q = 10 a los protones; la ICRP 103 (recogida en el RD 1029/2022) les asigna wR = 2. La pregunta lo dice expresamente.
- **Cap. 1, factores de ponderación tisular**: la tabla del libro es la antigua de la ICRP 60 (gónadas 0,20, mama 0,05). Las preguntas usan la ICRP 103 (mama 0,12, gónadas 0,08).
- **Cap. 1, curio**: el libro presenta el curio como unidad «del SI»; es una unidad antigua (1 Ci = 3,7 × 10¹⁰ Bq).
- **Cap. 1, límites de dosis**: el libro solo dice que son «de algunos mSv». Se añaden preguntas con los límites del RD 1029/2022, y los valores del RD 783/2001 derogado (150 mSv/año en cristalino, 100 mSv en 5 años de dosis efectiva) solo aparecen como opciones incorrectas.
- **Cap. 2, generador de alta frecuencia**: el libro cita 5.000-6.000 Hz; los generadores actuales trabajan a decenas de kHz. La pregunta dice «según el libro».
- **Cap. 2, mamografía**: el libro solo cita blancos de molibdeno y rodio; la explicación añade que muchos mamógrafos digitales usan ánodo de wolframio con filtros de rodio o plata.
- **Cap. 2, foco de mamografía**: el libro da ≤0,4 mm; los protocolos de control de calidad actuales piden 0,3 mm (0,1 mm en magnificación).
- **Cap. 2, radiación de fuga**: el texto del libro es confuso; se usa el criterio de 1 mGy en una hora a 1 m del foco (pregunta del examen de Osasunbidea de 2023).
- **Cap. 3, placa IP**: el libro dice que solo es sensible a la radiación; la explicación aclara que la luz intensa la borra, por eso va dentro del chasis.
- No se han preguntado otras erratas del libro: la fecha de 1869 atribuida a Edison (fue en 1896), el «sulfato» sódico del revelador (es sulfito), la emisión «ultravioleta» de la IP (es azul-violeta) y la frase que intercambia voltímetro y amperímetro.

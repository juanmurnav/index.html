# Fundamentos físicos y equipo

Tests por capítulo del libro *Fundamentos físicos y equipos* (Editorial Síntesis, ciclo de Técnico Superior en Imagen para el Diagnóstico y Medicina Nuclear), para preparar la OPE de Técnico Especialista en Radiodiagnóstico de Osasunbidea.

**Diciembre de 2026.** Colección nueva hecha desde cero, sin partir de ningún banco anterior. Se ha comprobado automáticamente que ningún enunciado coincide con los de las más de 60.000 preguntas del resto del repositorio (incluida la carpeta «Fundamentos físicos y equipo Arán»), y que no hay enunciados repetidos dentro de la colección.

- 13 capítulos × 8 tests × 25 preguntas = **2.600 preguntas nuevas**.
- Estilo y dificultad de los exámenes TER de Navarra (2006, 2019, 2023 y 2025), Osakidetza (2012) y Cantabria (2024): enunciados completos con cuatro opciones, cifras y tablas del libro (UH, ventanas, T1/T2, impedancias, frecuencias de sonda, radionúclidos), cálculos sencillos (pitch, frecuencia de Larmor, decaimiento radiactivo, conversión mCi-MBq, tamaño de imagen, decibelios, tiempo de adquisición en RM) y normativa.
- Cada test tiene modo estudio (explicación inmediata) o modo examen, y orden aleatorio opcional. La respuesta correcta se reparte al 25 % entre A, B, C y D (50 de cada letra por capítulo). La opción correcta solo es la más larga en un 12-31 % de las preguntas según el capítulo (media del 22 %), para que la longitud no delate la respuesta.
- Mismo motor y formato que el resto del repositorio (plantilla con `EXAM_BANK`, selector de tests, informe por apartados y repaso de falladas). La clave de `localStorage` es propia (`ffe-cNN-ultimo-test`).

| Cap. | Archivo | Apartados |
|---|---|---|
| 1 | Cap01_Caracterizacion_de_las_radiaciones_y_las_ondas.html | Estructura del átomo y modelos atómicos · Energía en el átomo y unidades de energía · Radiación electromagnética, dualidad y espectro · Radiación ionizante y radiación de partículas · Ondas materiales: características de las ondas periódicas · Comportamiento de las ondas: atenuación, impedancia y Doppler |
| 2 | Cap02_Fundamentos_del_electromagnetismo.html | Magnetismo e imanes · Materiales magnéticos y susceptibilidad · Campos y fuerzas magnéticas · Electricidad: carga, potencial, corriente y resistencia · Corriente continua y alterna · Inducción electromagnética · Generadores, motores, transformadores y rectificadores |
| 3 | Cap03_Aplicaciones_del_electromagnetismo_en_la_obtencion_de_imagenes_diagnosticas.html | Radiaciones ionizantes en radioterapia · Radiología convencional y TC · Medicina nuclear: gammacámara, SPECT y PET · Radiaciones no ionizantes: IGRT, RM y ecografía · Unidades fundamentales, derivadas y prefijos · Magnitudes radiológicas: exposición, kerma, dosis absorbida y LET · Dosis equivalente y dosis efectiva |
| 4 | Cap04_Caracterizacion_de_los_equipos_de_radiologia_convencional.html | Descubrimiento de los rayos X y electrones proyectil · Producción de rayos X: frenado y radiación característica · Espectro de emisión y factores que lo modifican · Atenuación y absorción de los rayos X en los tejidos · Efecto Compton, fotoeléctrico y otras interacciones · Formación de la imagen: cantidad y calidad del haz |
| 5 | Cap05_Componentes_y_funcionamiento_de_los_equipos_de_radiologia_convencional.html | Estructura externa del tubo: soporte, carcasa y envoltura · Ánodo: diseño, focos y principio del foco lineal · Cátodo, filamento y emisión termoiónica · Carga térmica, efecto talón, generador y fallos del tubo · Radiación dispersa, restrictores del haz y rejillas · Mesas, estativos, exposímetros (CAE) y consola · Receptores CR y DR y uso eficiente de los recursos |
| 6 | Cap06_Procesado_y_tratamiento_de_la_imagen_en_radiologia_convencional.html | Imagen analógica y película radiográfica · Pantallas de refuerzo, chasis y luminiscencia · Intensificador de imagen y radioscopia · Identificación de la imagen e imagen digital · Radiografía computarizada (CR) · Radiografía digital directa: CCD, paneles TFT y recuento de fotones · Factores que condicionan la calidad de la imagen |
| 7 | Cap07_Caracterizacion_y_funcionamiento_de_los_equipos_de_TC.html | Historia y fundamentos de la imagen tomográfica · Generaciones de TC, TC secuencial, helicoidal y multicorte · Pitch o factor de desplazamiento · Componentes: gantry, tubo, colimadores, detectores, mesa y consola · Usos de la TC: radioterapia y PET-TC · Dosis y seguridad en TC · Representación de la imagen: UH, ventanas, matriz, FOV y filtros · Calidad de imagen y artefactos en TC |
| 8 | Cap08_Caracterizacion_de_los_equipos_de_resonancia_magnetica.html | Historia, estructura del átomo y espín · Campo magnético, magnetización neta y frecuencia de Larmor · Excitación, relajación y potenciación (DP, T1, T2, T2*) · Sala de exploración e instalación de RM · Equipos abiertos y cerrados; clasificación de los imanes · Antenas o bobinas de radiofrecuencia · Bobinas de gradiente, consola y planificación |
| 9 | Cap09_Protocolos_de_actuacion_en_resonancia_magnetica.html | Usos diagnósticos y terapéuticos; uso eficiente de los recursos · Seguridad: campo estático, gradientes y radiofrecuencia (SAR) · Ruido, líquidos criogénicos (quench) y dispositivos incompatibles · Codificación espacial, transformada de Fourier, espacio K y cortes 2D/3D · TR, TE, TI, tiempo de adquisición y secuencias SE, EG e IR · Artefactos en RM · Técnicas emergentes: RMF, RM intervencionista, MRIgRT, ERM y PET-RM |
| 10 | Cap10_Caracterizacion_de_los_equipos_de_ultrasonido.html | Ondas mecánicas: velocidad, longitud de onda, frecuencia e intensidad · Interacciones con el medio: impedancia, reflexión, refracción y atenuación · Efecto piezoeléctrico, transductores y tipos de sonda · Modos A, B y M; consola, controles y dispositivos de salida · Imagen 2D/3D/4D, ecogenicidad, resolución y usos de la ecografía · Ecografía Doppler · Artefactos en ecografía y uso eficiente de los recursos |
| 11 | Cap11_Gestion_de_la_imagen_diagnostica.html | Sistemas de información sanitaria, redes y bases de datos · Telemedicina y telerradiología · Estándares: HL7, IHE y DICOM · HIS y RIS: gestión del hospital y del servicio de radiología · PACS: adquisición, almacenamiento y visualización · Integración HIS-RIS-PACS, software de gestión y protección de datos |
| 12 | Cap12_Fundamentos_fisicos_y_equipos_de_radioterapia.html | Historia de la radioterapia y radiactividad · Clasificación de la radioterapia · Braquiterapia: técnicas, aplicadores y radionucleidos · Braquiterapia automática y tasa de dosis · Teleterapia: cobalto-60, ortovoltaje y factores de irradiación · Aceleradores lineales: componentes, haces, colimación e IGRT · Radiocirugía, protonterapia, instalación y límites de dosis |
| 13 | Cap13_Fundamentos_fisicos_y_equipos_de_medicina_nuclear.html | Medicina nuclear, isótopos y estabilidad nuclear · Desintegración radiactiva, periodo de semidesintegración y actividad · Producción de radionúclidos y radiofármacos · Activímetro y gammacámara · SPECT y PET · Terapia metabólica y vías de administración |

## Normativa aplicada (vigente a diciembre de 2026)

El libro (2.ª edición) cita los límites del RD 783/2001, ya derogado. Las preguntas usan siempre la norma vigente.

| Concepto | Valor vigente |
|---|---|
| Reglamento de protección radiológica | RD 1029/2022, que traspone la Directiva 2013/59/Euratom. Derogó el RD 783/2001 con efectos desde el 22-12-2022 |
| Trabajador expuesto, dosis efectiva | 20 mSv por año oficial. Ya no se puede promediar 100 mSv en cinco años |
| Cristalino, trabajador | 100 mSv en 5 años oficiales consecutivos, con un máximo de 50 mSv en un año (exigible desde el 22-06-2024). El antiguo límite de 150 mSv/año solo aparece como opción incorrecta |
| Piel (1 cm²) y extremidades, trabajador | 500 mSv por año oficial |
| Público | 1 mSv efectiva · 15 mSv cristalino · 50 mSv piel |
| Personas en formación de 16 a 18 años | 6 mSv efectiva · 15 mSv cristalino · 150 mSv piel y extremidades |
| Embarazo | Feto: 1 mSv desde la comunicación del embarazo hasta el final |
| Categoría A | Trabajadores que pueden superar 6 mSv/año de dosis efectiva |
| Exposiciones médicas | RD 601/2019: justificación y optimización; el paciente no tiene límites de dosis |
| Calidad en radiodiagnóstico | RD 1976/1999, todavía en vigor (el nuevo real decreto seguía en tramitación) |
| Radiofármacos | RD 479/1993, de medicamentos radiofármacos de uso humano |
| Protección de datos | Reglamento (UE) 2016/679 (RGPD) y LO 3/2018 (LOPDGDD); historia clínica: Ley 41/2002 |
| Factores de ponderación | ICRP 103 (w_R y w_T) |

## Erratas y discrepancias del libro

Las preguntas afectadas usan el dato correcto; cuando se pregunta por la cifra del libro, se indica («según el libro…») y la explicación da el valor correcto.

- **Cap. 1**: la unidad de la constante de Planck aparece como «j/s»; es J·s.
- **Cap. 4**: la energía de enlace K del wolframio aparece como «69 kVp»; son 69,5 keV (una energía, no una tensión). El rango del efecto Compton («40 keV-5 MeV») es solo orientativo. El libro da una filtración total de 1,5-2 mm Al; el control de calidad exige al menos 2,5 mm Al equivalentes por encima de 70 kVp.
- **Cap. 5**: el libro dice que se convierte en calor el 95 % de la energía (en otro punto, el 95-99 %); lo habitual es más del 99 %. Las dosis de TC del cuadro 5.2 (TC de tórax o abdomen 10-20 mSv, TC de cráneo 15-60 mSv) son muy superiores a las del cuadro 7.4 del propio libro (TC craneal 3 mSv, TC de tórax 8 mSv).
- **Cap. 6**: el factor de magnificación aparece como Fm = SOD/SID; el habitual es SID/SOD (DFI/DFO). El tamaño real se obtiene multiplicando el de la imagen por SOD/SID, como en el ejemplo del libro.
- **Cap. 7**: la ventana de pulmón aparece con WL 600; el nivel de pulmón es negativo (en torno a −600 UH). La radiación natural de 3,7 mSv/año que da el libro es superior a la media mundial (unos 2,4 mSv/año).
- **Cap. 9**: el libro limita los equipos clínicos a 3 T; desde 2017 hay equipos de 7 T aprobados para uso clínico. El ejemplo de tiempo de adquisición da 256 s = «4 min 26 s»; son 4 min 16 s. En la RM funcional el libro invierte el papel de la oxihemoglobina y la desoxihemoglobina: la desoxihemoglobina es paramagnética y reduce la señal T2*; en las zonas activas su concentración relativa baja y la señal BOLD aumenta. En la secuencia IR, la diferencia que se aprovecha es la de los T1 (no de los TR). El cuadro de límites de SAR atribuido a la «Iniciativa Ciudadana Europea» corresponde a la norma IEC 60601-2-33.
- **Cap. 10**: el mapa conceptual da 1.450 m/s; la velocidad de calibración de los ecógrafos es 1.540 m/s.
- **Cap. 11**: «512 × 512 píxeles por pulgada» es en realidad una matriz de 512 × 512 píxeles; los tamaños del cuadro 11.2 están en megabytes (MB), no en megabits.
- **Cap. 12**: en el cuadro 12.2, el iridio-192 tiene un periodo de 74 días (no años) y el cesio-137 de unos 30 años (el libro dice 27). El colimador multilámina de 40 × 40 cm abarca 1.600 cm² (el libro dice 160 cm²). Einstein publicó E = mc² en 1905 (el libro dice 1906). Los imanes de deflexión de 270° son acromáticos.
- **Cap. 13**: el libro intercambia neutrino y antineutrino: la emisión β− se acompaña de un antineutrino y la β+ de un neutrino. Además de los radionúclidos terapéuticos que cita el libro, hoy son habituales el ¹⁷⁷Lu (terapia con radioligandos) y el ²²³Ra (emisor alfa en metástasis óseas de cáncer de próstata).

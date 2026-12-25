# Escritura aureliana

**Obra:** Las Crónicas de Rheem — El Ciclo de Romanance
**Categoría:** Lore · cultura aureliana, escritura y arte
**Estado:** CANON CERRADO para monumental e imprenta y los recursos expresamente aprobados; **cursiva EN DESARROLLO**, por aclaración posterior del autor.
**Versión del canon:** 1.0 · **Versión documental:** 2.0 · **Consolidación:** 2026-12-21.
**Fuente tipográfica:** revisión técnica 0.130; funcionamiento en Windows confirmado por el autor. La revisión local comprobó tablas internas, sin instalar la familia.

[Manifiesto](<../INDICE_CANON.md>) · [Aurelianos](<aurelianos.md>) · [Recursos de arte](<../arte/README.md>).

## 1. Sistema y alcance

Alfabeto de sustitución: equivalencias gráficas con el castellano, sin desarrollar una lengua hablada, fonética ni gramática nuevas. La base de equivalencias contiene 30 caracteres; monumental e imprenta están disponibles para mesa y la cursiva continúa en desarrollo:

- Vocales (5): A E I O U.
- Consonantes simples (12): B C D F G H J K L M N Ñ.
- Consonantes dobles (10): P Q R S T V W X Y Z.
- Caracteres únicos (3): CH LL RR, cada dígrafo equivale a un único glifo (también de dos trazos en monumental).

La identidad visual deriva de los círculos y sellos concéntricos de la Cordillera y la Cámara de los Juramentos. Los signos deben seguir siendo reconocibles y fáciles de reproducir a mano.

## 2. Escrituras y estado actual

| Escritura | Uso y estado |
|---|---|
| **Monumental / glífica** | Pictogramas, sellos, tablillas, murales e inscripciones. Círculos y trazos geométricos originales, con ornamentación opcional. |
| **Imprenta** | Escritura cotidiana y textos extensos. Glifos delicados, estilizados y caligráficos, sin copiar letras castellanas. CH/LL/RR tienen formas propias inspiradas en la fusión de sus equivalentes aurelianos. |
| **Cursiva — EN DESARROLLO** | Escritura manual fluida derivada de la imprenta. El diseño, las reducciones y las uniones siguen sin cerrar; las pruebas anteriores no constituyen una tabla final. No confundir con el estilo Italic de la TTF. |

La entrega menciona un atlas con las tablas y equivalencias, todavía no incorporado localmente. La aclaración posterior del autor deja la cursiva en desarrollo y prevalece sobre su presentación anterior como terminada. Se conservan como antecedentes las pruebas descartadas con letras latinas y cursivas repetitivas semejantes a eses; no se exige completar la cursiva para usar el material actual en mesa.

### Geometría monumental: SVG normativo

La referencia vectorial y su preview se conservan [en el archivo de fuentes](<../../2 Desarrollo/archivo-historico/fuentes-historicas/escritura-2026-12-21/recursos/Alfabeto_Aureliano.svg>), recuperados sin cambios desde Git tras su ausencia en la carpeta activa. [Preview geométrico](<../../2 Desarrollo/archivo-historico/fuentes-historicas/escritura-2026-12-21/recursos/Alfabeto_Aureliano_preview.png>). La lámina nueva `Alfabeto_Aureliano.png` representa **imprenta ornamental**, no sustituye ese SVG monumental.

Ángulos desde arriba, en sentido horario. Radio original: 60 unidades; marca corta: 34,8 unidades (0,58 del radio). No cambiar número, posición, longitud ni orientación de trazos.

| Familia | Ángulos comprobados en Alfabeto_Aureliano.svg |
|---|---|
| Vocales, diámetro completo | A 0° · E 36° · I 72° · O 108° · U 144° |
| Simples, una marca corta | B 0° · C 30° · D 60° · F 90° · G 120° · H 150° · J 180° · K 210° · L 240° · M 270° · N 300° · Ñ 330° |
| Dobles y únicos, dos marcas cortas | P (0°,150°) · Q (30°,180°) · R (60°,210°) · RR (90°,240°) · S (120°,270°) · T (150°,300°) · V (180°,330°) · W (210°,0°) · X (240°,30°) · Y (270°,60°) · Z (300°,90°) · CH (330°,120°) · LL (0°,60°) |

**Discrepancia histórica:** el MD original daba pares distintos a V, W, X, Y, Z, CH y LL (respectivamente: (0°,60°), (180°,330°), (210°,0°), (240°,30°), (270°,60°), (300°,90°), (330°,120°)). La lámina ornamental también presenta diferencias en Ñ y V. Conforme a la precedencia ya aprobada, reproducir el SVG; conservar la discrepancia, no corregir el material histórico sin decisión del Director.

## 3. Estética y disposiciones

Antigüedad ritual, luz azul (lunargenta), dorado/bronce, tinta oscura, pergamino y piedra. Filigranas, remates, rombos, estrellas, muescas, incisiones y grosores variables distinguen familias sin alterar su geometría. En imprenta ornamental: adornos celestes finos en vocales, filigranas ligeras en simples y mayor riqueza en dobles y caracteres únicos. No es una cuarta escritura.

| Composición admitida en v1.0 | Regla |
|---|---|
| Vertical | Leer de arriba hacia abajo, por columnas de izquierda a derecha, no por filas. Columna lineal uniforme, agrupación compacta irregular o silueta escalonada/diagonal; admite alternar columnas monumentales y de imprenta. |
| Espiral | Texto importante alrededor de un núcleo con uno o varios glifos (incluso anidados), especialmente en muros o grandes tablillas. Puede combinar núcleo monumental e imprenta alrededor. |
| Híbrida | Espiral central delante de escritura vertical de fondo: dos capas en una piedra o tablilla. |

Acabados refinables. No están fijados el inicio/sentido/cierre de la espiral, el orden interno de agrupamientos ambiguos, la relación entre las capas o núcleo y texto, ni significados por tamaño/color. Definirlos con el Director para cada pieza; no inventar reglas generales.

## 4. Numerales y puntuación

- **10 numerales (0–9)** finos y estilizados; mismos signos libres en imprenta y contenidos en monumental. Marcos **cristalino** (inspirado en la proporción áurea) y **circular**, ambos aprobados e intercambiables según la ocasión. Ornamentos azules/dorados y relieve áureo son cosméticos. Usar la fila superior de la última lámina de numerales aprobada, no las propuestas anteriores.
- **16 signos:** punto (.), coma (,), dos puntos (:), punto y coma (;), puntos suspensivos (…), interrogación (¿ ?), exclamación (¡ !), guion (-), raya (—), barra (/), paréntesis ( ) y comillas angulares (« »). Diseño definitivo en Signos_Aurelianos_Refinamiento.svg, con filetes caligráficos y remates; guion, raya, pregunta y exclamación se conservaron de la propuesta previa.
- Implementados en imprenta. No inventar otros signos, reglas matemáticas ni equivalentes gráficos cursivos/monumentales de puntuación sin referencia aprobada.

## 5. Fuente instalable

**Aureliano Imprenta Prueba Windows**, revisión técnica **0.130**. Validación del Director: «FUNCIONA AL PELO!». Paquete local con Regular, Bold, Italic y Bold Italic (.ttf), instrucciones y licencia de auxiliares DejaVu Serif. La muestra final completa mencionada por la fuente sigue sin incorporarse; hay una comparación tipográfica local de letras.

- 30 caracteres, 10 cifras, 16 signos; Ñ/ñ propio, caja alta/baja equivalente, vocales acentuadas y diéresis mostradas mediante la vocal base. Ligaduras CH/LL/RR en todas las combinaciones de caja, y acceso U+E000 (CH), U+E001 (LL), U+E002 (RR).
- Comillas curvas equivalen a angulares; tres puntos forman … cuando se admiten ligaduras OpenType. Auxiliares sin diseño aprobado mantienen su representación previa.
- Numerales vectorizados de la lámina aprobada, con avance uniforme; pueden existir diferencias mínimas de borde. Negrita y itálica son estilos técnicos (engrosamiento e inclinación de 8°), no otras escrituras.
- Unicode/Windows-1252 e incrustación editable conservados. El texto subyacente sigue siendo castellano. Para documentos autosuficientes, incrustar la fuente o convertir una copia a contornos.
- Sustituye 0.100 (primera prueba), 0.110 (compatibilidad Windows) y 0.120 (sin números). Conservar paquetes anteriores como respaldo. Para actualizar: retirar las versiones anteriores de la familia e instalar los cuatro TTF 0.130; mantener el mismo nombre de familia. El número técnico 0.130 no es el del canon.

## 6. Coherencia del lore y uso en mesa

- Enigmas, puertas, ruinas, objetos, mensajes y tablillas descifrables; los jugadores pueden aprender las equivalencias progresivamente. Usar TTF en textos cotidianos y láminas fieles para escenas de impacto.
- Aldren estudia sellos, tablillas y mecanismos rituales, sin conocer toda la historia aureliana. Temay reconoce la escritura, pero no domina el aureliano.
- El Anexo Aureliano mantiene su vocabulario previo: Lumen (luz), Aurel (custodio), Sael (memoria), Vael (verdad), Thir (juramento), Elen (libertad interior), Rheem (crónica/memoria preservada), Sil (silencio profundo). «Vael thir lumen» = «Que la verdad permanezca en la luz». Sus rasgos lingüísticos previos (pocas palabras de posesión, muchas de luz/memoria/resonancia, nombres breves y sonoros) no se eliminan. No inventar gramática ni traducciones. Conservar Nhal'Sereth según la Biblia y el latín oscuro del medallón de Morvath como caso aparte.
- **Ethen, aparte:** escribe con signos orgánicos tipo hojas/brotes sobre un trazo continuo, según referencia aprobada. No es aureliana; la extensión a toda su rama élfica y su alfabeto completo quedan sin definir. Reservar identidad visual propia a otras civilizaciones, incluida la enana.

## 7. Recursos locales y procedencia

| Recurso | Función y estado |
|---|---|
| [SVG monumental](<../../2 Desarrollo/archivo-historico/fuentes-historicas/escritura-2026-12-21/recursos/Alfabeto_Aureliano.svg>) y [preview](<../../2 Desarrollo/archivo-historico/fuentes-historicas/escritura-2026-12-21/recursos/Alfabeto_Aureliano_preview.png>) | Referencia normativa histórica recuperada de Git sin alteraciones; prevalece sobre la tabla antigua y las ilustraciones ornamentales. |
| [Alfabeto de imprenta ornamental](<../arte/escritura-aureliana/Alfabeto_Aureliano.png>) | Lámina canónica de los 30 caracteres de imprenta. |
| [Comparación tipográfica](<../arte/escritura-aureliana/Aureliano_Imprenta_Prueba_Comparacion.png>) | Referencia visual de las letras de origen frente al render TTF; no sustituye una muestra completa de números y signos. |
| [Numerales](<../arte/escritura-aureliana/Numerales aurealianos_ cristal y círculo.png>) | Fila superior 0–9 y ejemplos monumentales con marco cristalino y circular. |
| [Puntuación](<../arte/escritura-aureliana/Signos_Aurelianos_Refinamiento.svg>) | Los 16 signos aprobados; la leyenda interna «propuesta» pertenece a la etapa previa a su aprobación. |
| [Regular](<../arte/escritura-aureliana/Aureliano_Imprenta_Windows_Completa/Aureliano_Imprenta_Windows_Regular.ttf>), [Bold](<../arte/escritura-aureliana/Aureliano_Imprenta_Windows_Completa/Aureliano_Imprenta_Windows_Bold.ttf>), [Italic](<../arte/escritura-aureliana/Aureliano_Imprenta_Windows_Completa/Aureliano_Imprenta_Windows_Italic.ttf>) y [Bold Italic](<../arte/escritura-aureliana/Aureliano_Imprenta_Windows_Completa/Aureliano_Imprenta_Windows_BoldItalic.ttf>) | Familia de imprenta 0.130, conservada sin modificar los binarios. |
| [Instrucciones de instalación y uso](<../arte/escritura-aureliana/Aureliano_Imprenta_Windows_Completa/LEEME_Aureliano_Imprenta_Completa.md>) y [licencia de auxiliares](<../arte/escritura-aureliana/Aureliano_Imprenta_Windows_Completa/LICENCIA_AUXILIARES_DejaVu.txt>) | Acompañan al paquete; la mención antigua de validación Windows pendiente queda superada por la confirmación del autor registrada en la entrega. |
| [Lámina ornamental monumental anterior](<../arte/escritura-aureliana/Alfabeto Aurelià en pergamí místico.png>) | Antecedente estético, con diferencias conocidas en Ñ y V; no es referencia geométrica. |
| [Entrega original v1.0](<../../2 Desarrollo/archivo-historico/fuentes-historicas/escritura-2026-12-21/originales/Escritura_Aureliana_Canon_v1.0.md>) | Preservada íntegra con sus enlaces Library y su estado previo de la cursiva. La aclaración posterior del autor rige en este documento. |
| [Alfabeto anterior](<../../2 Desarrollo/archivo-historico/fuentes-historicas/escritura-2026-12-21/previos/1 Canon oficial/lore/alfabeto-aureliano.md>) y [dirección visual anterior](<../../2 Desarrollo/archivo-historico/fuentes-historicas/escritura-2026-12-21/previos/1 Canon oficial/arte/escritura-aureliana.md>) | Historial de decisiones y propuestas, sustituido como documentación activa por esta versión única. |

## 8. Uso y límites

Tratar CH/LL/RR como unidades únicas al componer textos; el acceso alternativo es U+E000–U+E002. La aplicación debe admitir ligaduras OpenType para sustituir automáticamente los dígrafos y los tres puntos. Las ilustraciones generativas requieren cotejar cada inscripción destinada a descifrarse.

No rediseñar glifos ni completar la cursiva, la lengua hablada o reglas de lectura espiral por inferencia. Se conservan el léxico, el latín oscuro del medallón y los límites de conocimiento de cada PNJ. No se amplían revelaciones efectivamente jugadas por incorporar una fuente.

## 9. Pendientes vigentes

- **Cursiva:** diseño y tabla de equivalencias por finalizar; no es la itálica de la TTF.
- **Recursos complementarios:** incorporar el atlas, la muestra final completa de la fuente y la nota compositiva si el autor los facilita. Sus enlaces Library quedan preservados en la entrega original, sin certificar acceso o contenido desde el repositorio.
- **Composición:** inicio, sentido y cierre de espirales, agrupamientos ambiguos y relación entre núcleo y capas por decidir para cada pieza.
- **Desarrollo lingüístico:** fonética, gramática y lengua completa diferidas; no bloquean el alfabeto de sustitución actual.
- **Herramientas:** mejora del transliterador y validación de su correspondencia con las formas actuales pendientes de encargo. La fuente instalable ya está disponible; no sigue como tarea de creación pendiente.

Monumental, imprenta, diez numerales, dieciséis signos y la fuente 0.130 aportan material utilizable para el canon actual y la mesa. No se exige terminar los refinamientos para usarlos.

## 10. Dirección conservada para la futura lengua

Estas son referencias e ideas de trabajo, **no reglas lingüísticas aprobadas ni una segunda escritura ya implementada**:

- Posible registro ritual aureliano para tablillas, magia y artes arcanas, junto a una lengua base del pueblo. La distinción entre ambos no queda fijada todavía.
- Sonoridad estructurada, con el inglés británico como referencia aproximada y un tono algo cantado, sin llegar a la musicalidad que el autor asocia con lo élfico. Al alzar la voz, debe transmitir autoridad.
- La intención cultural del autor es un pueblo generalmente bueno o neutral, no maligno, que persigue con determinación sus visiones u objetivos; compara esa determinación con los gnomos. Es contexto para el futuro diseño, sin imponer alineamiento ni conducta a cada individuo.
- La visión inicial contemplaba signos de ideas o conceptos, evocando escrituras como la egipcia y referencias japonesas mencionadas informalmente por el autor. No se equiparan técnicamente esos sistemas ni se adopta ahora uno de ellos.
- La necesidad de escribir textos y puzzles de forma consistente llevó al sistema de símbolos actual. Se conserva esa utilidad práctica.
- Asignar sonidos a signos o grupos de signos es una posibilidad futura; no se define aún una correspondencia fonética.

### Referencias adicionales del autor — 2026-10-10

Para la base de nombres y palabras, el autor autoriza usar a los **vedalken como referencia**, junto con los nombres y términos ya definidos para Romanance. No se adopta automáticamente su lore, una gramática ajena ni una equivalencia entre pueblos; tampoco se reemplaza el vocabulario existente.

El autor imagina un idioma de expresión breve, más orientado a decir lo necesario que a largas conversaciones: **usan las palabras cuando hace falta**. Se registra como intención de estilo y uso cultural para el desarrollo posterior, sin imponer límites de longitud, incapacidad para conversar extensamente ni reglas lingüísticas nuevas.

La futura lengua deberá cotejarse con el vocabulario ya existente y con la geometría aprobada. No se crea ahora fonética, gramática, diccionario nuevo ni transliterador mejorado.


## 11. Consolidación y verificación

[Cobertura, precedencia y comprobaciones](<../../2 Desarrollo/gestion-documental/fase-1/CONSOLIDACION_ESCRITURA_V1_0_2026-12-21.md>). Canon gráfico 1.0 y revisión tipográfica 0.130 son numeraciones distintas. Esta edición reúne la documentación activa y reemplaza los pendientes previos de imprenta y fuente; mantiene la cursiva en desarrollo por decisión directa del autor.

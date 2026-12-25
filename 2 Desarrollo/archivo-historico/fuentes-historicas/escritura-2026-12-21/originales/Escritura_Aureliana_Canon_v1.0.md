# Escritura Aureliana — Canon v1.0

**Obra:** Las Crónicas de Rheem — El Ciclo de Romanance  
**Categoría:** Lore · cultura aureliana, escritura y arte  
**Estado:** Canon oficialmente aprobado por el Director, 21/12/2026.  
**Versión del canon:** 1.0 · **Fuente tipográfica:** revisión técnica 0.130, validada en Windows.

## 1. Sistema y alcance

Alfabeto de sustitución: equivalencias gráficas con el castellano, sin desarrollar una lengua hablada, fonética ni gramática nuevas. Las tres escrituras comparten 30 caracteres:

- Vocales (5): A E I O U.
- Consonantes simples (12): B C D F G H J K L M N Ñ.
- Consonantes dobles (10): P Q R S T V W X Y Z.
- Caracteres únicos (3): CH LL RR, cada dígrafo equivale a un único glifo (también de dos trazos en monumental).

La identidad visual deriva de los círculos y sellos concéntricos de la Cordillera y la Cámara de los Juramentos. Los signos deben seguir siendo reconocibles y fáciles de reproducir a mano.

## 2. Tres escrituras oficiales

| Escritura | Uso y diseño aprobado |
|---|---|
| **Monumental / glífica** | Pictogramas, sellos, tablillas, murales e inscripciones. Círculos y trazos geométricos originales, con ornamentación opcional. |
| **Imprenta** | Escritura cotidiana y textos extensos. Glifos delicados, estilizados y caligráficos, sin copiar letras castellanas. CH/LL/RR tienen formas propias inspiradas en la fusión de sus equivalentes aurelianos. |
| **Cursiva** | Escritura manual fluida derivada de la imprenta; reducciones razonables de los caracteres complejos y continuidad del trazo cuando sea posible. Q, X, Y, LL y RR conservan sus últimas abstracciones aprobadas. No confundir con el estilo Italic de la TTF. |

El Atlas del canon contiene las tres tablas finales y sus equivalencias. Se descartaron las pruebas con letras latinas y las cursivas repetitivas semejantes a eses. El orden de trazos y las uniones de la cursiva pueden perfeccionarse sin alterar los glifos aprobados.

### Geometría monumental: SVG normativo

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

**Aureliano Imprenta Prueba Windows**, revisión técnica **0.130**. Validación del Director: «FUNCIONA AL PELO!». ZIP con Regular, Bold, Italic y Bold Italic (.ttf), muestra, instrucciones y licencia de auxiliares DejaVu Serif.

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

## 7. Referencias y dependencias

| Archivo | Función |
|---|---|
| Alfabeto_Aureliano.svg + Alfabeto_Aureliano_preview.png | Geometría normativa monumental. |
| [Escritura_Aureliana_Atlas_Canon.pdf](https://chatgpt.com/library?file_id=libfile_8aa99c6e6ea88191a033c435545eea4c&account_id=personal) | Tres alfabetos y tabla maestra (págs. 1–2 monumental; 3 imprenta; 4 cursiva; 5–6 equivalencias). |
| [89d77c46-083b-41db-9ebc-5ffedf9d4814.webp](https://chatgpt.com/library?file_id=libfile_e718530aeb4881919dfc4ce6ebad9465&account_id=personal) | Última lámina de numerales, cristal y círculo. |
| [Signos_Aurelianos_Refinamiento.svg](https://chatgpt.com/library?file_id=libfile_34288e1a749c8191ad3cac6f85205db8&account_id=personal) | Puntuación definitiva vectorial. |
| [Aureliano_Imprenta_Windows_Completa.zip](https://chatgpt.com/library?file_id=libfile_9733bdaf92788191a3e09272f83597f3&account_id=personal) | Fuente 0.130 aprobada y licencia. |
| [Aureliano_Imprenta_Windows_Completa_Muestra.png](https://chatgpt.com/library?file_id=libfile_704fbb3d64cc8191a963966a4998e130&account_id=personal) | Render real de números, signos y estilos. |
| [Escritura_Aureliana_Opciones_Compositivas.md](https://chatgpt.com/library?file_id=libfile_d554078746ac8191bcbad56c0c5cefc3&account_id=personal) | Bocetos y referencias verticales, espirales, ornamentación y Ethen. |
| Alfabeto_Aureliano.md + Escritura_Aureliana_Consolidacion_Chat.md | Antecedentes históricos; este MD reemplaza su estado de trabajo, no sus fuentes geométricas. |
| Anexo_Aureliano_Romanance.md, Biblia_de_Romanance_Canon_Base.md, Aldren_el_Precavido_-_Canon_Fundacional_Romanance.md, Plots_y_Arcos_Arco_I_Aurelianos.md | Lore y continuidad. |

## 8. Instrucciones para Codex

1. Registrar este MD como fuente única de verdad textual de la **escritura aureliana v1.0**, en la categoría Lore existente. Conservar el historial y actualizar referencias/pendientes de escritura ya resueltos; no cambiar versiones de otros documentos sin autorización.
2. Incorporar las dependencias gráficas y el ZIP TTF al directorio de recursos existente del proyecto. Los enlaces de Library identifican recursos; no son rutas locales ni garantizan acceso desde Codex. Si falta algún archivo, pedirlo al Director.
3. No rediseñar glifos: monumental desde SVG; imprenta desde TTF/atlas; cursiva desde atlas; numerales y puntuación desde sus láminas aprobadas. Aplicar adornos encima del esqueleto original, no sustituirlo.
4. En transliteradores, documentos y herramientas, tratar CH/LL/RR como unidades únicas y verificar las equivalencias, diez cifras, signos y estilos. Las ilustraciones generativas no son traducciones fiables: validar cualquier inscripción que deba descifrarse.
5. No deducir reglas ni rellenar contradicciones. No iniciar desarrollo de lengua hablada, módulos/publicaciones, fuentes adicionales ni cambios de lore sin encargo. Toda revisión de canon requiere aprobación expresa.

**Cierre:** v1.0 aprobada. Refinamientos de ornamentación, lectura espiral/irregular, uniones cursivas y fuentes adicionales son posibilidades futuras, no bloqueantes ni tareas autorizadas automáticamente.

**Alcance de revisión:** historial visible, consolidación anterior, MD/SVG originales, atlas, nota compositiva, láminas y paquete 0.130; consulta focalizada de Anexo, Biblia, Aldren y Arco I. No se auditaron los demás documentos del mundo, otros chats no disponibles ni el transliterador externo citado en el MD original.

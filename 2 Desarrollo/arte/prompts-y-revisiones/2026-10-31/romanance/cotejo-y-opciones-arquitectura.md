# Romanance — arquitectura: cotejo y opciones iniciales

**Fecha:** 31/10/2026 · **Estado:** base del autor cotejada; alternativas de diseño para revisión.

## Carpeta recibida

Se localiza [Romanance](../../../referencias/03-arquitectura/Romanance/), dentro de arquitectura. El nombre efectivo tiene una sola R inicial. Se revisan sus **17 imágenes**, sin moverlas, renombrarlas ni alterar su contenido.

La [captura del mapa aportada por el autor](./romanance-captura-mapa-autor.png) se conserva como apoyo del encargo, sin modificar el mapa vigente.

## Base confirmada y cotejo

| Elemento | Fuente y estado | Consecuencia visual |
|---|---|---|
| Llanura a unos **4 m sobre el nivel del mar** | Precisión directa del autor en este encargo. | Ciudad asentada sobre terreno esencialmente llano; no trasladar las pendientes, riscos o largas escalinatas de algunas referencias. |
| Cordillera a unos **36 km** | Distancia aproximada indicada por el autor, no recalculada aquí. | Puede formar un horizonte distante según encuadre y visibilidad. No colocar un paredón montañoso inmediatamente detrás de las casas. |
| **Bosque templado caducifolio** | Autor y celda 5697 del export vigente: bioma 6, `Temperate deciduous forest`. | Estudiar arbolado de hoja ancha y su relación con calles, patios y periferia; sin fijar aún especies ni estación de cada imagen. |
| Río Romanance | Canon urbano y export: celda 5697 con río 497, denominado Romanance. El autor precisa después que tiene **1 km de ancho a la altura de la ciudad**. | La anchura queda confirmada por el autor; navegabilidad y muelle siguen por definir. |
| Plaza, fuente y Gran Farol | [Canon de Romanance](../../../../../1%20Canon%20oficial/lore/romanance.md). El Gran Farol está imbuido de magia por Kharag. | Mantenerlos como referencias centrales. La forma final del Gran Farol todavía no queda resuelta por las imágenes existentes. |
| Faroles distribuidos por la ciudad | Indicación directa del autor. | Desarrollar una familia de luminarias. No atribuir automáticamente a todos el poder, autoría o mecanismo del Gran Farol. |
| Raíz colonial sudamericana, renovada y mezclada con otras estructuras | Rumbo anterior bien recibido y precisión actual del autor. | Síntesis propia, con variedad de épocas y soluciones; evitar copiar íntegramente una ciudad histórica. |
| Matices mágicos y detalles de ciencia ficción | Dirección solicitada por el autor. | Explorar piezas puntuales de iluminación, cerramientos y uniones; tecnologías y funcionamiento no definidos. |

El canon anterior describe un valle fértil, montañas al oeste, bosque al norte y cercanía relativa a la costa este. La nueva precisión manda sobre el relieve de los futuros encuadres: una llanura baja, no una ciudad escalonada de montaña. La expresión «valle» puede describir un ámbito regional amplio sin exigir pendientes urbanas. No se inventan procesos geológicos para explicarlo.

La altitud de 4 m **no** indica profundidad del río, altura de sus orillas ni que toda la ciudad esté inundada. Tampoco basta por sí sola para diseñar defensas contra crecidas. Los 36 km no son una distancia al mar ni el trazado de una ruta.

### Comprobación técnica acotada

Export consultado: [mapa vigente](../../../../../1%20Canon%20oficial/mundo/README.md), JSON del 29/10/2026. Burg Romanance: i=3; celda=5697. La celda tiene `h=20`, un valor interno del generador que aquí no se interpreta como metros. Los 4 m se documentan por indicación del autor. No se infiere la distancia a la cordillera de la captura ni se recalcula.

El campo técnico del burg `port=0` no invalida por sí solo la posibilidad de un muelle fluvial; no demuestra navegabilidad ni aprueba un puerto. La referencia de ribera se mantiene como propuesta espacial.

## Lectura de las 17 referencias

| Archivo | Qué se estudia | Qué no queda fijado |
|---|---|---|
| Romanance-calle principal.jpg | Comercio abierto, toldos, balcones, color, faroles y vida de calle. | Banderines permanentes, pavimento exacto, ropas modernas o locales concretos. |
| Romanance-calles internas.jpg | Superposición de toldos, rincones, pasajes y densidad comercial. | Conjunto de cúpulas o una identidad urbana íntegramente importada de la referencia. |
| romanance-detalle fachadas.jpg | Volúmenes desiguales, zócalo pétreo, madera y tejas. | Emplazamiento en un promontorio, torre o acceso por gran escalinata. |
| detalle esquina plaza central.jpg | Esquina reconocible, curva de balcón, vidrieras, cornisas y cambio de altura. | Edificio exacto, rótulos, mansardas obligatorias o institución de la plaza. |
| detalle arboles.jpg | Porte de árbol, corteza, ramificación y sombra como recurso compositivo. | Especie botánica, escala extraordinaria o poderes. |
| idea y detalle puerto en el rio romanance en la ciudad.jpg | Relación de muelles, frentes de agua, depósitos y calles. | Puerto confirmado, anchos, posiciones, embarcaciones, palmeras o parcelario. |
| ideas coloniales de edificios.jpg | Comercio en planta baja, vivienda/taller arriba, galerías, accesos y toldos. | Nombres franceses de negocios, repetición de edificios o funciones concretas. |
| ideas coloniales de edificios 2.jpg | Arcadas superpuestas, balcones, celosías y articulación de volúmenes. | Piscina, autos, resort contemporáneo o altura general de la ciudad. |
| ideas coloniales de edificios 3.jpg | Patio, galerías, recorridos y vegetación junto a revoque y ladrillo. | Torre religiosa o institución nueva. |
| ideas de edificios.jpg | Variación de piezas pequeñas y siluetas de cubierta. | Reemplazar la raíz sudamericana por una aldea medieval europea. |
| detalle edificio vertical.jpg | Alternancia de cuerpos, ladrillo, balcones y vegetación. | Estética voxel literal, terreno abrupto o edificios de cuatro plantas en toda calle. |
| detalle composicion.jpg | Balcón, puerta, faroles y árbol como encuadre de vida cotidiana. | Escalinata urbana generalizada, fecha, personaje o negocio. |
| detalle barrios centricos.jpg | Variación de cubiertas, paños pétreos, escala cercana y luminaria. | Ciudad en pendiente, mansardas en todos los edificios o clima permanente. |
| detalle cada alcaldia o casa barrios altos.jpg | Galerías y volumen de un edificio de mayor presencia. | Identificarlo ya como Alcaldía ni convertir «barrios altos» en relieve o clase social canónica. |
| detalle casas en la periferia.jpg | Galería habitable, relación casa-jardín, teja y piedra. | Costa lacustre, montañas junto al patio o flora exacta. |
| detalle negocios en calles principales.jpg | Esquina comercial bajo árboles, escaparate, toldo y objetos del oficio. | Cableado eléctrico, cartelería contemporánea, productos industriales o identidad japonesa importada. |
| detalles edificios centricos y segundo anillo.jpg | Patio, arcadas, vivienda de mayor desarrollo y composición por cuerpos. | Anillos concéntricos aprobados, piscinas, escalones urbanos o copia íntegra de villa italiana. |

Los nombres elegidos por el autor orientan el uso de cada referencia; no establecen por sí solos barrios, anillos, edificios o funciones definitivos.

## Tres opciones de dirección para comparar

### A. Predominio de la raíz colonial

Revoques cálidos y coloreados, teja cerámica, zócalos de piedra/ladrillo, carpinterías, patios y galerías. Metal trabajado en faroles y barandas. La variedad aparece en el color, las ampliaciones y los frentes comerciales.

Los detalles mágicos se concentran en pequeñas piezas de iluminación y en algunos objetos. Es la opción más inmediata para reconocer la raíz sudamericana.

### B. Ciudad de oficios, colonial y renovada

Conservar la base de A y sumar **escaparates más amplios, galerías ligeras, estructuras de metal y vidrio y algunas esquinas curvas o de mayor elaboración**. Edificios de épocas y necesidades diferentes conviven dentro de una familia material común.

Como hipótesis visual, predominarían piezas de una o dos plantas, con otras de tres y excepciones puntuales; esto es escala propuesta, no una ordenanza. El Orco Sabio conserva sus **cuatro pisos canónicos**, a dos manzanas de la plaza. La Alcaldía y el Gremio de Aventureros siguen en la misma manzana. No se asignan fachadas definitivas todavía.

El matiz sci-fi aparece en la precisión de algunos herrajes, ensamblajes y formas de luminarias, integrado a la fabricación artesanal. **Es la opción recomendada como base**, porque admite crecimiento y diversidad sin perder raíz.

### C. Mayor presencia de diseño mágico

La misma ciudad, con más contraste entre estructuras tradicionales y algunas piezas contemporáneas al mundo: marquesinas de geometría propia, vidrios trabajados, cuerpos de farol poco convencionales y puntos de luz contenidos.

La silueta general sigue siendo la de una ciudad vivida y construida, no una ciudad futurista homogénea. Fuentes de energía, autonomía de luces, fabricación y redes son preguntas abiertas: el diseño no confirma esas mecánicas.

### Combinación recomendada para una primera prueba

**A como sustrato, B como desarrollo principal y C en detalles puntuales.** No son tres distritos nuevos ni tres épocas históricas ya fijadas. Una primera comparación útil sería representar una misma esquina y tipo de farol bajo las tres opciones, con encuadre e iluminación comparables, antes de diseñar toda la ciudad.

## Acuerdos editoriales de esta conversación

- PNJs: imagen vertical con recuadro/marco y fondo neutro provisional hasta definir los entornos. La ambientación de la prueba de Jarsag es exploración.
- Ciudades y paisajes: composición horizontal.
- Escenas con movimiento: bordes de acuarela, con foco legible y sin punteado disperso.
- La ciudad debe ofrecer diversidad de fachadas, tejidos urbanos y usos, no un único edificio repetido.
- Se conservan intactas todas las referencias, mapas y láminas anteriores.

Este cotejo registra las decisiones directas del autor y prepara la comparación visual, sin incorporar las opciones A/B/C como arquitectura aprobada. **Actualización posterior del mismo día:** el autor solicita y se producen [dos láminas conceptuales](./laminas-01-y-prompts.md), pendientes de devolución.


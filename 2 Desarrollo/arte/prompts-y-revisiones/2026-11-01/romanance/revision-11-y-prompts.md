# Romanance — revisión 11: proporciones y perspectiva

Fecha: 01/11/2026. Estado: imagen para devolución; anteriores preservadas.

## Pedido del autor

Comparar la síntesis 10 con la [arquitectura de referencia](<referencias-revision-11/arquitectura-base-autor.png>): la esquina central había quedado estirada en vertical y comprimida en horizontal. Recuperar proporciones del edificio y alineación recta de las tejas según perspectiva. Corregir proporción y perspectiva del sector de la fuente indicado con verde; compactar, alinear y elevar el farol flotante. Mostrar el árbol en la zona izquierda marcada con azul.

## Edición

Se pidió corregir localmente el edificio, mostrar el tejado completo, ampliar la esquina sin deformar figuras, recomponer las elipses y cuerpo de la fuente y mostrar un tronco más continuo junto al vecino del mate. La primera salida omitió farol y estandarte; una segunda pasada los repuso usando sus referencias locales. El resultado conserva galería de Lunargenta y piedra, ropa y personajes, y queda sujeto a revisión visual del autor, sin declarar exactitud geométrica por inferencia.

La imagen anotada se usó desde el adjunto de conversación; sus líneas de colores son instrucciones y no arte a conservar. El recorte sin anotaciones se preserva en la carpeta de referencias.

[Resultado 11](<../../../exploraciones/2026-11-01/romanance/romanance-entorno-revision-11.png>).

## Prompts — ImageGen integrada

### Corrección de proporciones

```text
Precise architectural correction using the TWO latest user images. Image1 is the ORIGINAL architectural reference sheet, especially its main upper view. Image2 is the CURRENT full landscape with COLORED ANNOTATIONS; edit image2 into a clean corrected version, removing ALL colored lines, rectangles and guides. Preserve single landscape 16:9, NO title or insets.

CRITICAL GEOMETRY correction: current central-right ROUNDED CREAM CORNER BUILDING has become VERTICALLY STRETCHED and HORIZONTALLY COMPRESSED relative to reference1. Restore reference1's broad balanced low-rise proportions and camera perspective, wide enough corner bay and arched window, normal storey heights, broad curving balcony, adjoining facade bays correctly spaced. Lower/reframe its roofline so its terracotta tiled eave is visible fully like reference1, not cropped off top. Tiled roof rows and eaves must form STRAIGHT coherent receding perspective lines as in reference1; curved corner canopy only where reference has curved masonry, no elongated tall tower or warped roof. Do not globally squash whole illustration or distort people. Correct the building structure locally and make adjacent awning/glass gallery junctions consistent.

FOUNTAIN AND LANTERN: colored red center line and green guides identify the faulty fountain region and axis in current image. Reconstruct fountain with correct BROAD horizontal ellipses, squat balanced bowls and base, vertical shaft and water, matching reference1 natural perspective and proportions. No vertically stretched narrow fountain. At a distance down the plaza. Floating lantern above: current lantern is elongated and a little sideways off fountain center. Make it COMPACT, reduce height relative to width, keep small ornamental turquoise-glass metal lantern form, raise slightly to leave more visible air gap above fountain. It must be perfectly CENTERED above fountain's central shaft (their centers have exactly the SAME X coordinate, shared vertical axis). Same distant softness and low contrast as fountain, small warm core. NO wires, no support and no giant halo. The green/red guide marks must not appear in output.

TREE: blue/purple-marked area at far LEFT around seated mate drinker needs the TREE TRUNK visibly continuous from street/raised planter level up through canopy. Show an actual clear stout tree trunk beside/behind seated man so it is unmistakably tree shade, NOT only a huge diagonal branch disappearing outside the image. Roots plausible in existing planter, man seated beneath it holding natural gourd mate with bombilla. Keep tree framing left, avoid covering shop window entirely. Cyan large box is only a guide not border.

PRESERVE remaining approved content: warm Argentine/Peruvian colonial fantasy shops, cream/dusty coral/wood/stone materials, metal-and-glass pedestrian gallery of worked Lunargenta with pale stone supports, approved skyblue/white/burgundy/pale gold woven lantern standard, green orc and elf in conversation, halfling and varied ordinary gaucho-inspired clothes. Existing general life and color balance. Preserve wider spatial composition and long open cobbled street. Avoid introducing new architectural ornaments, flags or characters.
Clean refined painted fantasy style, foreground details crisp, only far objects atmospherically softened. Not anime, no pointillism, grain, glitter or blurry smears. Local corrections not overall restyling. No annotation marks in finished artwork.
```

### Reposición localizada

```text
Make ONLY TWO small additions to image1, leave all building geometry, rooflines, tree, people, fountain and composition absolutely unchanged.
(1) Restore approved hanging woven STANDARD A from image2 onto right glass-and-Lunargenta bridge at the same natural front location. White center, sky-blue sides, burgundy geometric woven borders, pale gold LANTERN emblem, wood rod, modest fringe. Modest cloth size, do not cover entire gallery.
(2) Add ONE SMALL COMPACT FLOATING GRAN FAROL in air above central shaft of the distant fountain. The fountain center is approximately x=33% of image width. Place lantern center on EXACT SAME x coordinate as fountain shaft. Lantern sits a little above fountain, clear empty gap: center around y=44% image height, total lantern height about 4% of image height (~38 px in 940 px image). Warm inner core, turquoise glass, dark ornamental metal cap and finials. Compact broad hexagonal lantern body, not vertically stretched; width about half height. Image3 is design reference only, details must be softened to same distant plane as fountain, lower contrast, diffuse edges. No support/chain/wire, no large halo. Do not delete/repaint fountain or change perspective. No annotations, no labels, single landscape 16:9. All other pixels and painting character as close as possible to image1.
```


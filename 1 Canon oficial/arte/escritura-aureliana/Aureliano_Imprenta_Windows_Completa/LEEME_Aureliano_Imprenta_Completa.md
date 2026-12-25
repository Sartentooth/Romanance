# Aureliano Imprenta — fuente para Windows con signos y numerales

Proyecto: Las Crónicas de Rheem — El Ciclo de Romanance.
Revisión técnica: **0.130**, basada en 0.120 (signos) y 0.110 (compatibilidad validada por el usuario en Windows).
La numeración corresponde al archivo tipográfico, no a una nueva versión del canon.

## Instalación

1. Cerrá los documentos y aplicaciones que utilicen esta fuente.
2. Conservá el ZIP anterior como copia de respaldo.
3. Extraé el ZIP y desinstalá las variantes anteriores de la familia **Aureliano Imprenta Prueba Windows** para evitar conflictos de caché.
4. Instalá los cuatro archivos TTF (Regular, Bold, Italic y BoldItalic).
5. Abrí nuevamente el programa y elegí **Aureliano Imprenta Prueba Windows**: la familia y los estilos mantienen los nombres anteriores.
6. Probá distintos tamaños y los cuatro estilos en un documento nuevo. Un archivo TXT no guarda la selección de tipografía; depende del editor.

## Contenido y alcance

- 30 caracteres de imprenta aprobados, con correspondencia de mayúsculas y minúsculas.
- Vocales acentuadas, diéresis y Ñ/ñ con la representación de la versión anterior.
- Ligaduras CH, LL y RR, con sustitución OpenType en todas las combinaciones de caja. Acceso por U+E000–U+E002.
- Los 16 signos de puntuación del atlas Signos_Aurelianos_Refinamiento.svg: punto, coma, dos puntos, punto y coma, puntos suspensivos, interrogación y exclamación (apertura y cierre), guion, raya, barra, paréntesis y comillas angulares.
- Las comillas curvas “ ” muestran los mismos glifos que « ». Las comillas rectas y otros auxiliares sin diseño aprobado conservan la representación previa. Tres puntos consecutivos se muestran como el signo … cuando la aplicación admite la ligadura OpenType.
- Los **10 numerales 0–9** se derivan de la fila superior de la lámina aprobada «Numerales Aurelianos — Imprenta», ratificada mediante la imagen adjunta. Los contornos se vectorizaron desde el PNG original de esa misma ilustración y se ajustaron a la escala de la fuente. Por tratarse de un trazado desde un archivo rasterizado, pueden existir diferencias mínimas en los bordes.
- Los números mantienen un avance horizontal uniforme para facilitar columnas, fechas y cantidades. Se conserva la altura relativa de sus formas.
- Los marcos ornamentales de cristal y círculo son variantes monumentales aprobadas; no se incorporan a esta fuente de imprenta.
- Regular conserva el trazado; Bold e Italic aplican engrosamiento e inclinación de 8° como estilos técnicos. Italic no es la escritura cursiva aureliana independiente.
- Se conserva la cobertura Unicode y Windows-1252 de la familia previa y la licencia de los contornos auxiliares de DejaVu Serif.

## Texto para probar (pegar en un editor)

```text
AEIOU BCDFGHJKLMNÑ PQRST VWXYZ CH LL RR
aeiou bcdfghjklmnñ pqrst vwxyz ch ll rr
ÁÉÍÓÚÜ áéíóúü
0123456789
Año 435 — ¡La luz de Romanance!
¿Quién guarda la luz? «Lunargenta»...
Chacra, llave y carro; la luna: (Ethen).
12,5 / 100; 25-30; 3:45.
```

## Verificación

Se abrieron los cuatro TTF con FontTools y se renderizaron mediante FreeType/Raqm. Se verificó que únicamente cambien los diez numerales y los metadatos de revisión: todos los contornos y métricas restantes son idénticos a la versión 0.120. El mapa Unicode, la tabla GSUB, los nombres de familia y estilo y sus banderas de compatibilidad se conservan. Se probaron los diez números distintos, las ligaduras CH/LL/RR, los signos anteriores y la representación de texto a 18, 36 y 64 píxeles en los cuatro estilos. El ZIP se verificó íntegro. La muestra PNG es un render de los archivos TTF entregados, no una nueva ilustración.
No se efectuó una prueba de instalación directamente en Windows: queda pendiente la confirmación del usuario en su equipo.

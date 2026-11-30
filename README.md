# cantaribeños15

Sitio web de papercraft neo-mirai: planos para volver a armar las marionetas que Marta hizo hace 15 años.

## Descripción

Hace 15 años, cuando coincidimos los cantaribeños, me hiciste estas marionetas. Se perdieron. ¿ Y si hacemos unos planos para volver a armarlas.

## Características

- **Diseño neo-mirai**: fondo cálido sutil con patrones geométricos
- **Marionetas Jeffry e Marta**: vistas juntas en misma fila (lado a lado, tamaño reducido)
- **Sección "Materiales y pasos"**: botón expansible con 13 items especificados
- **Visor de plantillas SVG**: tabs chico/chica con conmutación switchTab()
- **Impresión A4 1:1**: funcionalidad de impresión a escala real
- **Checklist con localStorage**: progreso guardado en el navegador
- **SVG masters sin tocar**: solo index.html fue modificado

## Estructura

- `index.html`: archivo principal con todo CSS/JS inline
- `marioneta_chico_hoja1.svg`, `marioneta_chico_hoja2.svg`: plantillas del cantaribeño
- `marioneta_chica_hoja1.svg`, `marioneta_chica_hoja2.svg`: plantillas de la cantaribeña
- `fotos/`: fotos de las marionetas originales
- `imagenes titeres/`: fotos de los títeres físicos

## Verificar

- Abrir `index.html` y revisar las tres tabs, zoom, controles de impresión y checklist
- Vista previa de impresión debe ser A4 al 100% sin márgenes
- La regla de 5 cm en la hoja debe medir exactamente 5.0 cm
- Solo las páginas seleccionadas (1, 2 o 4) deben imprimirse, sin página en blanco al final
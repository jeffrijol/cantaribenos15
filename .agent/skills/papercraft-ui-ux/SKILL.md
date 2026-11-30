---
name: papercraft-ui-ux
description: >-
  Estándares obligatorios de diseño editorial, integración SVG, previsualización 3D armada
  e impresión exacta 1:1 en A4 para el regalo web de marionetas papercraft.
---

# Skill: Papercraft UI/UX Taller Editorial

Este skill define las reglas obligatorias de diseño visual, arquitectura SVG, experiencia de impresión y previsualización interactiva para este proyecto de marionetas papercraft. La narrativa visible es un regalo personal de Jeffry para Marta («Cantaribeños»), no un taller de aprendizaje.

---

## 1. Estética y Sistema Visual (Taller Maker Editorial)

- **Paleta base:**
  - Fondo de página cálido tipo papel crema: `#FAF8F5`
  - Superficies de tarjetas y láminas: `#FFFFFF` con sombras suaves (`0 4px 20px rgba(45, 35, 25, 0.06)`) y borde sutil (`#E8E2D8`)
  - Texto principal tinta oscura: `#231F1D`, texto secundario `#5C554F`
  - Acentos temáticos del taller:
    - Turquesa Maker (acciones primarias e impresión): `#2AA198` (hover `#22877F`)
    - Marrón Taller (Marioneta Chico): `#4A2F14`
    - Rosa Coral / Marino (Marioneta Chica): `#C95B76` / `#1C1C2E`
- **Geometría UI:**
  - Bordes redondeados consistentes (`14px` en tarjetas, `8px–10px` en botones y controles, `999px` en badges/pills).
  - Tipografía sans-serif moderna de alta legibilidad (`'Inter', 'Segoe UI', system-ui, sans-serif`) y monoespaciada para cotas o medidas técnicas.
  - **Badges de estado visibles:** Mostrar etiquetas claras en cabecera y tarjetas (`15 años`, `Caribe + Cantabria`, `Dos cantaribeños`, `Para volver a armarlos`). Las especificaciones técnicas (`A4`, escala 1:1, número de hojas) se mantienen junto a los planos de impresión.

---

## 2. Arquitectura de Navegación y UX de Impresión

- **Selector de pestañas claro:**
  La interfaz debe ofrecer pestañas principales accesibles e inmediatas para alternar entre:
  1. **Los dos** (previsualización 3D destacada de ambas marionetas; clave interna `3d`)
  2. **Cantaribeño** (hojas 1 y 2 recortables con zoom e impresión; clave interna `chico`)
  3. **Cantaribeña** (hojas 1 y 2 recortables con zoom e impresión; clave interna `chica`)
- **Controles de inspección y zoom:**
  - Cada visor de hoja SVG debe permitir inspeccionar detalles finos (solapas `T1..T99`, regla de 5 cm, líneas de doblez) mediante controles de zoom (`-`, `+`, `100%`, `135%`, `175%`) dentro de un contenedor con desplazamiento suave.
- **Impresión exacta 1:1 (`@media print`):**
  - Toda la interfaz web (cabecera, pestañas, tarjetas de vista 3D, botones, controles de zoom, checklist de montaje, carta secreta, galería de fotos y pies de página) **debe ocultarse por completo** con `display: none !important` al imprimir.
  - Utilizar `@page { size: A4 portrait; margin: 0; }`.
  - Soportar impresión granular tanto **por hoja individual** (Hoja 1 o Hoja 2) como **por marioneta completa** (2 hojas seguidas), aislando únicamente las láminas seleccionadas en un contenedor dedicado de impresión donde cada SVG ocupe exactamente `width: 210mm; height: 297mm; page-break-after: always;` (sin `page-break-after` en la última hoja para evitar páginas en blanco).

---

## 3. Reglas de Integración SVG

- **Renderizado fiable en local (`file://` y `http://`):**
  - **PROHIBIDO** usar `<object data="*.svg">` o `<iframe>` para las láminas recortables, ya que provocan errores de `"SVG no soportado"` o fallos de escalado al imprimir en navegadores locales.
  - Usar siempre **`<img src="...">`** para cargar archivos SVG externos en el visor y en la cola de impresión.
  - Usar **SVG inline** (`<svg>...</svg>`) para las ilustraciones vectoriales 3D/isométricas de vista armada e iconos de leyenda.
- **Integridad de las plantillas A4 (`viewBox="0 0 210 297"`):**
  - Las clases de trazo (`.cut`) **nunca** deben declarar `fill: none` en CSS si los polígonos usan atributos `fill="..."`, ya que el CSS anula el color de relleno.
  - Todos los textos de etiquetas, números de solapa, leyenda y regla de 5 cm deben declarar atributos inline `fill="#111111"`, `font-family="Arial, sans-serif"`, `font-size="3.2"` (`2.5` para las solapas `T1`, `T2`...), `dominant-baseline="middle"` y `text-anchor="middle"` dentro del sistema de coordenadas en milímetros, garantizando cero solapamientos entre piezas, solapas y márgenes A4.

---

## 4. Previsualización del Resultado Final (Vista 3D Armada)

- Incluir una **galería superior destacada** (y accesible desde la pestaña `"Los dos"`) con **ilustraciones vectoriales SVG isométricas/3D estilizadas** de ambas marionetas completamente armadas, pintadas y suspendidas por hilos desde su cruceta de control:
  - **Cantaribeño (Jeffry):** Cruceta superior inclinada en perspectiva con hilos hacia cabeza/hombros/manos/rodillas; cabeza low-poly `#5C3A1E` con casquete de pelo `#3E2210` y gafas redondas blancas; camiseta `#4A2F14` con parche vertical verde-amarillo-rojo en el lado derecho; pantalón corto de cuadros azul claro/blanco; extremidades articuladas y zapatos geométricos `#2AA198`.
  - **Cantaribeña (Marta):** Cruceta superior con hilos; cabeza `#F4A0A0` con ojos expresivos, nariz y sonrisa dibujada, mechones naranja y pañuelo turquesa `#20B2AA` con detalles oscuros; vestido `#1C1C2E` con lunares blancos `#FFFFFF` y dos botones en el pecho; extremidades rosadas articuladas y zapatos `#2AA198`.

---

## 5. Checklist para volver a armarlos

- Incluir un panel interactivo de preparación y ensamblaje, enmarcado como un recuerdo y no como un taller, con:
  - **Lista de materiales** (cartulina 200–250 g/m², tijeras/cúter, regla metálica, punzón/aguja, cola blanca, hilo nylon).
  - **Pasos de armado numerados** con progreso visual, casillas interactivas guardadas en `localStorage` y botón de reinicio.

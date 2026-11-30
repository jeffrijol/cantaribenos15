# PRODUCT.md - Cantaribeños

## Product Name
Cantaribeños

## Mission / Goal
Contar nuestra historia, con poco texto solo con los datos que ya tenemos y también priorizar que he hecho estos SVG para poder recuperar las marionetas que perdimos.

## Target Audience
Amigos y familia de Jeffry y Marta

## Key Features
- Que se vean las marionetas como van a quedar (no hace falta tabs, pueden ser ambas marionetas juntas, me gusta mucho como se ven ya finalizadas)
- Debe permitir ver las plantillas SVG (plantillas marioneta_chico/chica_hoja{1,2})
- Debe permitir imprimir las plantillas (funcionalidad print-stage y @media print)
- Layout fluido sin necesidad de tabs complejos - mostrar ambas marionetas juntas

## Mood and Feel
Nostálgico y cálido

The design should evoke nostalgia through the story of lost puppets found again, warmth through the color palette (inspired by neo-mirai style: amber/gold tones), and a human connection through the handmade nature of the puppets.

## Content
Somos Cantaribeños desde que nos conocimos el 11/11/11 en Costa Rica, osea una fecha muy particular y fue en una manifestación, nos liamos pronto y fuimos al caribe ahí nos hicimos cantaribeños. Marta me hizo las marionetas al poco tiempo, ella volvio a Europa y pasamos mucho tiempo ella viniendo a costa rica y yo yendo a europa, en esas vueltas perdimos las marionetas y solo contamos con las fotos. Creo que podemos contar parte de esta historia pero de forma poetica y pocas palabras y de forma de viaje.

## Design Direction
- Inspired by neo-mirai style: optimism with warmth, illustrated elements, amber/gold color palette
- Nostalgic feel: evoking memories, the passage of time, precious moments
- Handmade/craft focus: highlighting the papercraft nature of the puppets
- Minimal text, maximum visual impact - let the artifacts (puppets) lead
- Warm typography, earthy/amber accents
- Story told through journey imagery rather than dense text

## Technical Constraints
- A4 format at 1:1 for SVG sheets (210mm × 297mm)
- All geometry must stay within 210×297 mm
- Legend and 5 cm control ruler on every print sheet
- Stroke semantics: .cut black outline, .mountain red dashed fold, .valley blue dash-dot fold, .tab gray 5 mm glue flap, .thread magenta thread hole
- Keep every <text> self-contained: inline fill="#111111", font-family="Arial, sans-serif", font-size="3.2" (2.5 for T# tab numbers), dominant-baseline="middle", text-anchor="middle"
- No fill:none on .cut - it overrides the shape's fill attribute
- Printing goes through #print-stage with .print-page exactly 210×297 mm
- @media print hides everything except #print-stage
- Last page removes page-break-after to avoid blank trailing page
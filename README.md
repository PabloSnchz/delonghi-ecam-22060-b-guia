# Web interactiva — De'Longhi ECAM 220.60.B (Magnifica Start)

Guía interactiva en español para la cafetera superautomática. Se abre directo desde el navegador (`index.html`), sin instalar nada.

## Contenido
- Manual rápido: encendido, tanque, granos, posos.
- Programar una sola dosis (una taza / dos tazas) sin reset de fábrica.
- Reset de valores de fábrica (toda la cafetera).
- Limpieza diaria y descalcificación.
- Recetas sugeridas.
- Tips y consejos (granos, agua, leche).
- Videos útiles (YouTube y soporte oficial De'Longhi).
- Mis notas personales (se guardan solo en el navegador).

Buscador sin acentos (encuentra «descalcificacion» o «descalcificación»), tema oscuro y claro, y enlaces directos a cada sección (`index.html#limpieza`).

## Diseño: Gato Design System, variante «Café»
- `gds/tokens.css` — tokens del GDS v1.1.0 (fuente: PabloSnchz/gw2-factory-dashboard `gds/`). **Solo cambian los primitivos**, para no copiar la identidad de Gato Negro: espresso en vez de obsidiana, crema en vez de niebla, caramelo en vez de arcano. Agrega el tema claro.
- `gds/components.css` — componentes del GDS usados acá (tarjeta, aviso, botón, estado, pestañas, campo), sin cambios de reglas.
- `index.html` — la disposición usa solo tokens semánticos (sin colores sueltos).

### Contraste (WCAG 2.1 AA)
| Par | Oscuro | Claro |
|---|---|---|
| Texto principal / secundario / atenuado sobre fondo y tarjetas | ≥ 4.5:1 | ≥ 4.5:1 |
| Texto de acento y enlaces sobre fondo y tarjetas | ≥ 4.5:1 | ≥ 4.5:1 |
| Blanco sobre botón principal (#8E5A27) | 5.77:1 | 5.77:1 |
| Borde de controles sobre tarjetas | ≥ 3:1 | ≥ 3:1 |
| Estados (aviso, info, peligro) sobre fondo y tarjetas | ≥ 4.5:1 | ≥ 4.5:1 |

Excepción heredada del GDS: el texto atenuado no se usa sobre `surface-3` (en claro da 4.47:1).

## Fuente
Información general del modelo. Para valores exactos, consultá siempre el manual oficial: https://www.delonghi.com/es/s/ECAM220.60.B

## Autoría
Shiruvana (local) — contenido, 2026-12-29 · Shiruvana — rediseño con el Gato Design System, 2026-12-29

# PROJECT_INSPECTOR

Inspección contextual de los proyectos del portfolio. Estado: **prototipo sobre Dealshop** (fase 3). El resto de los proyectos se suma solo con datos (fase 4).

## 1. Auditoría (fase 1)

| Área | Qué hay | Qué se reutiliza |
| --- | --- | --- |
| Componente | `Projects.astro`: grilla 2 col, tarjeta = status strip / body / footer con stack + `ACCESS` | Tarjeta intacta; el inspector se agrega como hijo opcional |
| Datos | `content.json` → `id`, `url`, `stack`, `isActive`. Idioma → `name`, `description` | Stack (con íconos de `skills`), URL → dominio, nombre |
| Estilos | Tokens de `Layout.astro`, patrón header/body de About/Skills, key/value de About | Todo: no hay tokens nuevos |
| i18n | `<T>`, `tAttr`, binder que cambia texto sin tocar el DOM, `validate.ts` | Todo el texto del panel pasa por `<T>`; la paridad ES/EN la valida el build |
| Recursos visuales | **No hay capturas de ningún proyecto** en el repo | Fallback honesto `NO_CAPTURE` hasta que existan |
| Interacción | Hover en tarjetas, `withGlitch`, palette, `(scripting: enabled)` ya usado en ScrollRuler | Patrón de mejora progresiva con `scripting` |

Faltante: el contenido técnico real (arquitectura, infra, integraciones, decisiones) no existe en los datos. Los hechos del prototipo salen **solo** de la descripción y el stack actuales.

## 2. Diseño (fase 2)

### Anatomía del panel

```
┌ ▮ PROJECT_INSPECTOR ─────────────────── ● READY ┐  head: identificador + estado (texto + punto)
│ > TARGET_ACQUIRED: DEALSHOP                      │  A. identificación
│ E-COMMERCE · B2C / B2B                           │     categoría (mono, púrpura)
│ Un mismo e-commerce atiende a…                   │  D. narración: una particularidad real
│ ┌──────────────────────────────────────────────┐ │
│ │            captura 16:9 / NO_CAPTURE         │ │  B. preview (dimensiones reservadas)
│ └──────────────────────────────────────────────┘ │
│ TIPO      E-commerce B2C y B2B                   │  C. 3–5 hechos (patrón key/value de About)
│ STACK     React · NestJS · PostgreSQL            │
│ ALCANCE   Desarrollo integral…                   │
│ DOMINIO   dealshop.com.ar                        │
│ [ INSPECCIONAR PROYECTO ]                        │  E. acción → url del proyecto
└──────────────────────────────────────────────────┘
```

La descripción de la tarjeta no se repite: la tarjeta sigue visible al lado (escritorio) o arriba (mobile).

### Agente y estados

- Línea de presencia sobre la grilla (una sola, sin animación en reposo): `▮ PROJECT_INSPECTOR · IDLE — Pasá el cursor…`.
- `IDLE` → `TARGET_ACQUIRED: <PROYECTO>` al abrir → `INSPECTING` **solo mientras la captura carga de verdad** (cursor parpadea) → `READY`. Sin captura o en caché: directo a `READY`. No hay esperas ni tipeo artificial.
- Estado siempre en texto; el verde aparece solo en `READY` (disponible), acompañado del label.

### Comportamiento

| Contexto | Apertura | Ubicación | Cierre |
| --- | --- | --- | --- |
| Escritorio, puntero fino, > 768px | hover o foco dentro de la tarjeta; clic en `+ VISTA PREVIA` lo fija | capa sobre la columna opuesta, alineada al borde superior de la grilla; puente invisible en el hueco de 16px | salir de tarjeta+panel (120ms de gracia), perder foco, `Esc`, clic afuera si está fijado |
| Táctil o ≤ 768px | tocar la tarjeta (fuera de enlaces) o `+ VISTA PREVIA` | en flujo, al pie de la tarjeta | mismo control, `Esc` |
| Sin JS | escritorio: `:hover` / `:focus-within` en CSS | flotante | — |

Animación: 150ms de opacity + translateY(4px), sin animación con `prefers-reduced-motion`. Un único panel abierto a la vez.

### Rendimiento y accesibilidad

- Panel en el HTML estático; sin dependencias nuevas; ~2 KB de JS propio.
- Captura con `astro:assets` (WebP, `widths` 480/840, `loading="lazy"`): dentro de un panel `display:none` el navegador no la descarga hasta abrirlo.
- Escritorio = capa absoluta, mobile = expansión iniciada por el usuario: CLS medido 0 recorriendo todas las tarjetas.
- `button` con `aria-expanded` / `aria-controls`; panel `aside` con `aria-label`; foco visible; `Esc` devuelve el foco al control.
- Listeners sobre la grilla y las tarjetas; el único listener en `document` existe solo mientras hay un panel fijado.

## 3. Contrato de datos

`content.json` (opt-in por proyecto: sin `inspector`, la tarjeta queda como siempre):

```json
{ "id": "dealshop", "inspector": { "facts": ["type", "stack", "scope", "domain"] } }
```

- `stack` y `domain` son hechos derivados (de `stack` y `url`); no se traducen.
- Cualquier otra clave se lee de `projects.items.<id>.inspector.facts.<clave>` en cada idioma, con su etiqueta en `projects.inspector.labels.<clave>` (`type`, `scope`, `architecture`, `infrastructure`, `integrations`, `modules`).

Idioma (`projects.items.<id>.inspector`): `category`, `narration`, `facts`.

Captura: soltar `src/assets/projects/<id>.png|webp|jpg|avif` (recomendado 1440×810 o mayor en 16:9, viewport de escritorio). Se optimiza en build.

### Segunda capa (`VIEW ARCHITECTURE`) — preparada, no implementada

Cuando un proyecto tenga material real (diagrama, flujo, pipeline, decisiones), se agrega `"architecture": true` en su `inspector` y un bloque `projects.items.<id>.inspector.architecture` en los idiomas; el panel suma una acción secundaria que expande esa capa. No se muestra para proyectos sin información suficiente.

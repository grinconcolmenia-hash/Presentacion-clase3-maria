# Sesión 3 · Construye tu agente

Presentación de la **Sesión 3** del programa 1:1 de Claude — COLMEN IA.
19 slides, HTML interactivo, viewport nativo 1920×1080.

## Cómo verla

Abre `index.html` (redirige a la presentación) o directamente
`clases/bid/clase3.html`. Funciona con doble clic desde el disco, sin servidor
ni instalación.

Navegación: **flechas ←/→** o clic. **F** para pantalla completa.

## Qué contiene

| # | Bloque | Slides |
|---|---|---|
| — | Apertura y plan de estudios | 01–02 |
| Teoría | Qué es un agente · workflow ≠ agente · anatomía · cuándo se carga cada pieza · monolítico | 03–07 |
| Paso a paso | Tipo de agente → definición → Skills → skill oficial `pptx` → superpowers → conectores MCP → blueprint | 08–16 |
| Cierre | Pruebas en vivo y recap | 17–19 |

## Estructura

```
.
├── index.html              redirección a la presentación
├── _plantilla/             design system compartido
│   ├── colors_and_type.css tokens de color y tipografía + @font-face
│   ├── class-system.css    componentes
│   ├── deck-stage.js       web component <deck-stage> (navegación y escala)
│   ├── fonts/              Anta · Tilt Neon · Poppins
│   └── assets/             logos
└── clases/bid/
    ├── clase3.html         la presentación
    └── assets/             fondos e imágenes de la clase
```

La presentación **enlaza** el design system con rutas relativas
(`../../_plantilla/`), no lo copia. Por eso hay que conservar la estructura de
carpetas al mover los archivos.

---

**Gabriel Rincón Hoyos** · COLMEN IA
g.rincon@colmenia.co

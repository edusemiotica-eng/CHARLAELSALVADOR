# El cerebro no piensa solo

Experiencia narrativa 3D para conferencia presencial:

**Neurociencia, colaboracion y liderazgo para una educacion superior conectada con El Salvador.**

No es una landing page ni un slideshow. La aplicacion funciona como una pelicula interactiva controlada por teclado, con escenas procedurales de neuronas, sinapsis, plasticidad, sincronia, liderazgo distribuido y red territorial.

## Iniciar

```bash
npm install
npm run dev
```

Rutas:

- `#/`: experiencia principal.
- `#/speaker`: vista privada del ponente, sincronizada por `BroadcastChannel`.
- `#/references`: biblioteca academica y datos contextuales editables.

## Controles

- `ArrowRight`: avanzar escena.
- `ArrowLeft`: retroceder escena.
- `Space`: activar el siguiente beat.
- `F`: pantalla completa.
- `M`: sonido.
- `N`: notas del ponente.
- `R`: reiniciar escena.
- `Esc`: mapa de escenas.
- `0-9`: acceso rapido a escenas.

## Editar contenido

- Guion y beats: `src/content/conference.ts`.
- Etiquetas epistemologicas: `src/content/epistemicLabels.ts`.
- Referencias: `src/content/references.ts`.
- Datos de contexto salvadoreno: `src/content/contextData.ts`.
- Notas del ponente: `src/content/speakerNotes.ts`.

Los datos coyunturales marcados como `DATO POR VERIFICAR` deben actualizarse antes de una presentacion publica.

## Editar visuales

- Escenas: `src/scenes/`.
- Objetos procedurales: `src/objects/`.
- Materiales shader: `src/shaders/`.
- Camara y canvas: `src/experience/`.
- Paleta y UI: `src/styles/`.

La biblia visual esta en `docs/VISUAL_BIBLE.md` y el desglose de escenas en `docs/SCENE_BREAKDOWN.md`.

## Verificacion

```bash
npm run lint
npm run typecheck
npm run build
npm run visual:check
```

`visual:check` usa Playwright, toma capturas en escritorio y movil, y lee pixeles del framebuffer WebGL para confirmar que el canvas renderiza contenido no blanco. Las capturas quedan en `docs/screenshots/`.

## Despliegue

```bash
npm run build
```

Publicar `dist/` en hosting estatico. La aplicacion usa hash routes, por lo que no requiere reglas especiales de reescritura.

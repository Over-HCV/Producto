# 07 — Arquitectura técnica

> Principio: **cada fase solo construye lo que la anterior validó.** No se hace una app nativa antes de saber si a alguien le importa.

## Fases

```
Fase 0 (hoy)            Fase 1 (sesión 3, ~15 días)     Fase 2 (si se valida)         Fase 3 (escala)
Bosquejo HTML    ──▶    Prototipo Astro PWA      ──▶    App con Capacitor     ──▶    Nativa + backend
1 archivo, sin build    probable con usuarios reales    notificaciones, widgets      interceptar redes, social
```

## Fase 1: prototipo funcional (sesión 3)

| Capa | Elección | Por qué |
|------|----------|---------|
| Framework | **Astro** + islas (Preact o Svelte) para las partes interactivas | Lo propusiste. Es rápido, por defecto envía poco JS y las islas bastan para flujos cortos. |
| Instalación | **PWA** (manifest + service worker) | Se instala en el celular desde un link, sin pasar por tiendas. Ideal para probarla con 10–20 personas. |
| Estado | `localStorage` o IndexedDB | Sin cuentas ni backend todavía: menos fricción y más privacidad. |
| Animación | CSS (como el bosquejo) → **Rive** | Rive tiene máquinas de estado interactivas; es lo que usa Duolingo para sus personajes. Su runtime web funciona en Astro. |
| Reglas | Módulo TS puro `engine/rules.ts` (portado del bosquejo) | Se puede probar sin UI y luego reutilizar en la app nativa. |
| Medición | Eventos locales: `inicio`, `cierre`, `dia_tuyo`, `retorno` | Medimos lo que importa. **Nunca** "tiempo en la app". |

### Estructura propuesta de `app/`

```
app/
├── astro.config.mjs
├── public/ (manifest.webmanifest, icons/, ascua.riv)
└── src/
    ├── engine/        ← lógica pura, sin UI (testeable)
    │   ├── rules.ts       reglas → ánimo + intención
    │   ├── dialogue.ts    textos por voz (v0) / cliente LLM (v1)
    │   ├── progress.ts    brillo, zonas, fragmentos
    │   └── store.ts       persistencia local
    ├── components/    ← islas interactivas
    │   ├── Ascua.tsx      (CSS → Rive)
    │   ├── StartFlow.tsx  Empezar (4 pasos)
    │   ├── CloseFlow.tsx  Cerrar el día (4 pasos)
    │   └── Timer.tsx
    ├── content/       ← colecciones de Astro
    │   ├── fragmentos/    historia del universo (markdown)
    │   └── dialogos/      textos por voz y regla
    ├── styles/tokens.css  ← presets de tema (de identidad-visual.md)
    └── pages/ (index, empezar, cerrar, mundo, ajustes)
```

**Separar `engine/` de la UI** es la decisión clave para escalar: la misma lógica sirve en la PWA, en Capacitor y en el servidor del LLM.

## Fase 2: app instalable (si las entrevistas y el prototipo validan)

- **Capacitor** envuelve la PWA y da acceso a notificaciones locales confiables (las de PWA en iOS son limitadas), widgets y haptics.
- Las notificaciones son máximo 2 al día y van ligadas a los momentos de empezar y cerrar.

## Fase 3: escala

| Necesidad | Implica |
|-----------|---------|
| **Detectar la apertura de redes** e interceptarla ("¿qué estás evitando?") | APIs nativas: **Screen Time / Family Controls** en iOS y **UsageStatsManager / Accessibility** en Android. Requiere código nativo y permisos especiales. Es la funcionalidad más poderosa y la más compleja. |
| Sincronizar entre dispositivos | Backend + autenticación (por ejemplo Supabase o Postgres gestionado) |
| LLM (v1 del sistema) | Un endpoint propio en el servidor que llame al modelo; **nunca** la API key en el cliente. Filtros de entrada y salida y detección de crisis (ver `sistema-mascota.md`). |
| Social (estudiar en vivo) | Tiempo real (WebSockets) |

## Notas sobre las herramientas que mencionaste

- **HyperFrames** (de HeyGen) es un framework open source que **convierte HTML/CSS/JS en video MP4**. Sirve para piezas de marketing, el video de la presentación o demos animadas de Ascua. **No** es una librería de animación interactiva dentro de la app; para eso está Rive. [Documentación](https://www.heygen.com/docs/hyperframes-overview) · [GitHub](https://github.com/heygen-com/hyperframes)
- **Rive**: animación interactiva con máquinas de estado. Así anima Duolingo a sus personajes ([blog de Duolingo](https://blog.duolingo.com/world-character-visemes)).
- **OASys**: falta confirmar qué es antes de incluirlo en la arquitectura.

## Privacidad (desde el día 1)

- Los datos viven en el dispositivo hasta que haya un motivo para sincronizarlos.
- Los pendientes y las emociones son **datos sensibles**: no se usa analítica de terceros sobre ellos.
- Un botón para exportar o borrar todo.
- Considerar la Ley 1581 de 2012 de Colombia (protección de datos personales) cuando exista backend.

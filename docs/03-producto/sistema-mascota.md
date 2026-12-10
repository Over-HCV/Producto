# Sistema de la entidad: del motor de reglas al LLM

> Implementación de referencia de la v0: el bloque `REGLAS` en [`../../prototipo/index.html`](../../prototipo/index.html).

## Idea

**Las reglas deciden QUÉ siente Ascua; el lenguaje decide CÓMO lo dice.**
- **v0:** reglas y textos escritos a mano. Es predecible y fácil de probar.
- **v1:** reglas y un LLM. El LLM solo redacta, dentro de un ánimo y unos límites que fijan las reglas.
- Nunca al revés: el LLM no decide el estado. Así el comportamiento es auditable y seguro.

## Entradas (contexto)

| Variable | Tipo | Ejemplo |
|----------|------|---------|
| `hora` | 0–23 | 22 |
| `horaCierre` | ajuste del usuario | 21 |
| `iniciosHoy` | número | 1 |
| `inicios`, `cierres` | acumulados | 11, 4 |
| `cerroHoy` | booleano | false |
| `ausente` | días sin abrir | 0 |
| `sentir` | emoción declarada | "No sé por dónde empezar" |
| `diaTuyo` | Sí / Un poco / No mucho (último cierre) | "No mucho" |

## Salidas

- `animo` ∈ {tranquila, alegre, trabajando, somnolienta, dormida}: estado visual (y, en el futuro, estado de Rive).
- `dialogo`: texto en la voz elegida (Directa o Suave).
- `brillo`: `min(1, 0.3 + (inicios + cierres) × 0.035)`.
- `desbloqueos`: zonas y fragmentos de historia.

## Reglas v0 (gana la primera que se cumple)

| # | id | Condición | Ánimo | Intención del diálogo |
|---|----|-----------|-------|------------------------|
| 1 | `regreso` | `ausente >= 3` | tranquila | Bienvenida sin culpa; nada que recuperar |
| 2 | `ya-cerro` | `cerroHoy` | dormida | Lo de mañana está anotado; soltar |
| 3 | `hora-cierre` | `hora >= horaCierre` | somnolienta | Invitar a cerrar el día |
| 4 | `empezo-hoy` | `iniciosHoy > 0` | alegre | Reconocer lo hecho; ofrecer otro inicio |
| 5 | `base` | siempre | tranquila | "¿Qué es lo que no quieres empezar?" |

### Reglas para la v0.2 (sugeridas)

- `dia-ajeno`: si el último cierre fue "No mucho", al día siguiente Ascua sugiere reservar un bloque de 20 min **propio** (no una tarea).
- `madrugada`: si son entre las 0 y las 5, mensaje breve: "Es tarde. Lo que sea, puede esperar a mañana." Ofrece solo *Cerrar*.
- `primer-uso`: un onboarding de 3 pantallas que presenta el mundo, no las funciones.

## v1: el LLM como redactor

```
contexto + regla activa → prompt del sistema (voz, límites, ánimo) → LLM → filtro de salida → Ascua habla
```

- **Prompt del sistema:** personalidad de Ascua, principios de la [identidad verbal](../04-marca/identidad-verbal.md), el ánimo fijado por la regla y un máximo de 2 frases.
- **Usos:**
  1. Partir tareas en primeros pasos personalizados.
  2. Variar los diálogos para que no se repitan.
  3. Responder a lo que la persona escribe en "¿Qué estás evitando?".
- **Filtro de salida:** longitud máxima, prohibición de palabras de culpa y ningún consejo médico.
- **Privacidad:** se envía lo mínimo (la tarea y la emoción, nunca la lista completa de pendientes) y con consentimiento explícito.

> **Comportamiento "no lineal" / tipo persona:** lo pediste en la reunión. La v1 consigue variedad con el LLM. Mencionaste usar **"OASys"**: no identifico con certeza qué sistema es. Hay que confirmar a qué se refiere (¿un framework de agentes? ¿un sistema de simulación de personalidad?) antes de diseñarlo aquí.

## Seguridad (obligatorio desde la v1)

La app toca la ansiedad. Si el texto libre contiene lenguaje de crisis (autolesión, ideas suicidas, desesperanza intensa):
1. Ascua **sale del personaje** y habla con claridad, sin juego.
2. Muestra líneas de ayuda en Colombia:
   - **Línea 106**: orientación psicológica gratuita, confidencial, 24/7 (Minsalud y Bogotá). [Minsalud](https://minsalud.gov.co/salud/publica/salud-mental/Paginas/linea-106.aspx) · [Bogotá](https://bogota.gov.co/mi-ciudad/salud/linea-106-en-bogota-apoyo-psicologico-y-escucha-las-24-horas)
   - **Línea 123**: emergencias.
   - ⚠️ La "Línea 192, opción 4" aparece en directorios de terceros, pero **no está confirmada** por una fuente oficial. Verificarla antes de incluirla.
3. No se gamifica nada de ese flujo y no se guarda el texto.

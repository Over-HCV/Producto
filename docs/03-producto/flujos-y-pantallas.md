# Flujos y pantallas — Bosquejo v0

> Nombre provisional de la entidad: **Ascua**, un espíritu de brasa (ver [`../05-universo/lore.md`](../05-universo/lore.md)).
> Prototipo clicable: [`../../prototipo/index.html`](../../prototipo/index.html).

## Principios no negociables

1. **Sin estados de fracaso.** Ascua nunca muere, ni se enferma, ni se pone triste *por tu culpa*.
2. **Premia avanzar, no aguantar.** Se mide cuántas veces empezaste y cerraste el día, no cuánto tiempo pasaste en pantalla.
3. **Dos momentos**: empezar (de día) y cerrar (de noche). Nada más en la v0.
4. **La voz es directa, no complaciente.** Honesta, pero sin regañar (ver [`../04-marca/identidad-verbal.md`](../04-marca/identidad-verbal.md)).
5. **La app se abre poco y se cierra rápido.** Si la app engancha más que TikTok, fallamos.

## Mapa de navegación

```
                ┌──────────┐
                │  INICIO  │
                └────┬─────┘
       ┌─────────────┼─────────────┬───────────┐
       ▼             ▼             ▼           ▼
  ┌─────────┐  ┌──────────┐  ┌─────────┐  ┌─────────┐
  │ EMPEZAR │  │ CERRAR EL│  │  MUNDO  │  │ AJUSTES │
  │ (día)   │  │ DÍA(noche)│ │         │  │ (temas) │
  └────┬────┘  └────┬─────┘  └─────────┘  └─────────┘
       ▼            ▼
  qué evitas    pendientes
       ▼            ▼
  1er paso      ¿fue tuyo?
       ▼            ▼
  2 min juntos  momento propio
       ▼            ▼
  ¿seguir?      Ascua duerme
```

## 1. Inicio

```
┌──────────────────────────┐
│ 9:41               ▮▮▮   │
│                          │
│          ✦               │
│        ( ◕ ◕ )           │   ← Ascua "respira" (brillo pulsante)
│         ~~~~             │
│                          │
│  "Aquí estoy. ¿Qué es lo │
│   que no quieres empezar?"│   ← cambia según la hora y el estado
│                          │
│  brillo ▓▓▓▓▓░░░  3 inicios│
│                          │
│  ┌────────────────────┐  │
│  │   Empezar algo  →  │  │   ← destacado de día
│  └────────────────────┘  │
│  ┌────────────────────┐  │
│  │  Cerrar el día  ☾  │  │   ← destacado desde las 8 p. m.
│  └────────────────────┘  │
│                          │
│  ⌂ Inicio   ◎ Mundo   ⚙  │
└──────────────────────────┘
```

## 2. Empezar (flujo de día)

```
Paso A                      Paso B                      Paso C                      Paso D
┌────────────────────┐     ┌────────────────────┐     ┌────────────────────┐     ┌────────────────────┐
│ ¿Qué estás         │     │ Muy grande. Lo     │     │      1:47          │     │ Empezaste.         │
│ evitando?          │     │ partimos.          │     │   ◯◯◯◯◯◯◯◔         │     │ Eso era lo difícil.│
│                    │     │                    │     │                    │     │                    │
│ [ensayo de ética__]│ ──▶ │ Primer paso (2 min)│ ──▶ │  ( ◕ ◕ )  ✎        │ ──▶ │  ( ^ ^ ) ✦✦        │
│                    │     │ ○ Abrir el doc y   │     │ Ascua "trabaja"    │     │                    │
│ ¿Cómo te sientes?  │     │   escribir el título│    │ contigo            │     │ [Sigo 25 min]      │
│ 😰 😩 😶 🤷        │     │ ○ Escribir 1 frase  │    │                    │     │ [Hasta aquí, bien] │
│                    │     │   fea              │     │ [Ya terminé]       │     │                    │
│        [Siguiente] │     │ ○ Lo escribo yo:___│     │                    │     │                    │
└────────────────────┘     └────────────────────┘     └────────────────────┘     └────────────────────┘
```

- **A.** Nombrar la tarea y la emoción. Nombrar lo que sientes ayuda a regularlo (ver el fundamento psicológico).
- **B.** El primer paso tiene que ser **ridículamente pequeño**. En la v0 hay sugerencias fijas; en la v1 un LLM parte la tarea.
- **C.** Temporizador de 2 minutos. Ascua acompaña, al estilo *body doubling*.
- **D.** Las dos salidas cuentan como **éxito**. Parar después de 2 minutos no es fallar.

## 3. Cerrar el día (flujo de noche)

```
Paso A                      Paso B                      Paso C                      Paso D
┌────────────────────┐     ┌────────────────────┐     ┌────────────────────┐     ┌────────────────────┐
│ Saquemos lo de     │     │ ¿Hoy el día fue    │     │ Un momento tuyo.   │     │                    │
│ mañana de tu cabeza│     │ tuyo?              │     │ Elige uno:         │     │    ( - - ) zZ      │
│                    │     │                    │     │                    │     │                    │
│ • llamar a Juan    │ ──▶ │  [Sí] [Un poco]    │ ──▶ │ ○ 3 respiraciones  │ ──▶ │ "Lo de mañana ya   │
│ • leer cap. 4      │     │  [No mucho]        │     │ ○ 1 cosa buena hoy │     │  está anotado.     │
│ [+ agregar______]  │     │                    │     │ ○ Nada. Solo apago │     │  Puedes soltarlo." │
│                    │     │                    │     │                    │     │                    │
│        [Listo]     │     │                    │     │                    │     │  [Buenas noches]   │
└────────────────────┘     └────────────────────┘     └────────────────────┘     └────────────────────┘
```

- **A.** Anotar los pendientes de mañana (Scullin et al., 2018). Así la mente no tiene que seguir cargándolos.
- **B.** Si responde "No mucho", Ascua **no regaña**. Lo reconoce: *"Fue un día de otros. Mañana reservamos un rato para ti."* Ese dato alimenta las sugerencias del día siguiente.
- **C.** Un momento propio **dentro** del ritual, para que no haga falta buscarlo en el feed.
- **D.** Ascua se duerme. La app sugiere dejar el celular lejos de la cama, sin bloquear nada.

## 4. Mundo

```
┌──────────────────────────┐
│  El Hogar de Ascua       │
│                          │
│  🔥 Fogón        ✔       │   ← zona inicial
│  🌲 Bosque bajo  ✔ 12 inicios│
│  🌊 Orilla       🔒 7 cierres│
│  ⛰  Mirador      🔒 ...   │
│                          │
│  📜 Fragmento 3/12:      │
│  "Antes de apagarse, las │
│   brasas recuerdan..."   │
└──────────────────────────┘
```

- El progreso **desbloquea** zonas y fragmentos de historia. Nunca se pierde lo ganado.
- La historia es la "trama profunda" que buscamos: pequeñas lecciones dentro del entretenimiento.

## 5. Ajustes / Temas

```
┌──────────────────────────┐
│  Apariencia              │
│  ◉ Cálido (por defecto)  │
│  ○ Sobrio                │
│  ○ Nocturno              │
│  ○ Tierno (redondo, vivo)│
│                          │
│  Voz de Ascua            │
│  ◉ Directa  ○ Suave      │
│                          │
│  Horario de cierre: 22:00│
└──────────────────────────┘
```

- Hay presets visuales y de voz. La estética "tierna" existe para quien la quiera, pero **no** viene por defecto.

## Fuera de la v0 (para después)

- Bloquear o interceptar la apertura de redes (requiere APIs nativas: ver arquitectura técnica).
- Que un LLM parta las tareas y genere los diálogos.
- Social: estudiar juntos en vivo, ver las Ascuas de amigos.
- Notificaciones (solo dos al día, nunca culposas).

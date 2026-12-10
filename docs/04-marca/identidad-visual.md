# 04 — Identidad visual

## Idea central

**Una brasa en la noche.** Calidez que no grita. No es una hoguera de fiesta ni un neón de casino, sino la luz pequeña que queda cuando todo lo demás se apagó. Ese es el tono: tierno, pero con peso.

## Principios

1. **Calidez antes que brillo.** Los colores vienen del fuego, no de una pantalla.
2. **Profundidad sin infantilismo.** Formas simples y expresivas, como en las animaciones que dejan lecciones: personajes con pocos rasgos pero mucha emoción, y fondos con atmósfera.
3. **La estética es del usuario.** Hay presets, y lo "tierno" existe, pero no viene por defecto.
4. **El color significa algo.** Cada color está atado a una mecánica, como hace Duolingo.

## Paleta (tokens)

| Token | Cálido (por defecto) | Sobrio | Nocturno | Tierno | Significado |
|-------|----------------------|--------|----------|--------|-------------|
| `--bg` | `#fff1e2` durazno | `#f3f1ee` | `#1d1322` | `#fff6d1` | Fondo |
| `--ink` | `#2a1712` café profundo | `#1d1d1f` | `#f6e9df` | `#3a2340` | Texto |
| `--ember` | `#ff5a1f` | `#c2593a` | `#ff7a3d` | `#ff6f9f` | **Empezar**, Ascua |
| `--gold` | `#ffb020` | `#d9a441` | `#ffc861` | `#ffc23a` | **Brillo / progreso** |
| `--acc` | `#3b3f9e` índigo | `#44546a` | `#a99bff` | `#1fa98c` | **Cerrar el día / aprendizaje** |
| `--r` (radio) | 18px | 10px | 16px | 28px | Forma |

El índigo es el contrapunto frío del fuego: la noche, el descanso y la reflexión.

## Tipografía

- **UI y voz:** Rubik, redondeada pero adulta.
- **Preset Tierno:** Nunito, más infantil y suave.
- Tamaños: 24 / 17 / 15 / 13 px. Nada por debajo de 13.

## Ascua (dirección de arte)

- Una forma de llama con un núcleo dorado. Su **brillo** (`--glow`) crece con inicios y cierres.
- **Pocos rasgos:** dos ojos y una boca. La emoción se comunica con la postura y la luz, no con la cara.
- Estados: tranquila (respira), alegre (salta, chispas), trabajando (se balancea), somnolienta (ojos a media asta), dormida (ojos cerrados, luz baja).
- La meta es pasar a **Rive** con máquina de estados (ver arquitectura técnica).

## Movimiento

- **Una sola respiración constante** (Ascua respira). El resto del movimiento responde a lo que hace la persona.
- Se respeta `prefers-reduced-motion`.
- Nada de confeti infinito: una celebración corta y luego calma.

## Lo que evitamos

- Estética de bebé por defecto (globos, arcoíris, letras infladas).
- Rojo de alerta, contadores en rojo y signos de exclamación de urgencia.
- Neón y patrones de casino.

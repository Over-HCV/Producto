# 06 — Referentes de gamificación: Duolingo y Finch

> Objetivo: entender **por qué enganchan** y decidir qué tomar, qué adaptar y qué rechazar, según nuestro fundamento psicológico.

## Duolingo

| Mecánica | Por qué engancha | Decisión para Ascua |
|----------|------------------|---------------------|
| **Racha diaria** | Aversión a la pérdida: mientras más larga, más duele romperla. Duolingo reporta más de 6 millones de usuarios con rachas de 7 días o más. | **Adaptar.** Contamos días con al menos un inicio o un cierre, pero **la racha se puede pausar** y nunca "se pierde": se acumula como un historial, no como un contador que vuelve a cero. |
| **Ligas semanales** | Unas 30 personas por liga y 10 niveles; competencia social. | **Rechazar en la v0.** Compararse con otros alimenta justo la presión que causa la evasión ("superarse a uno mismo y a mil personas más"). Más adelante, como mucho, algo cooperativo. |
| **XP y recompensas** | Progreso visible e inmediato. | **Adaptar** como **brillo** de Ascua y zonas del mundo. Sin moneda que se gaste. |
| **Duo, el personaje** | Hace que la app se sienta como una relación personal; esa relación permite notificaciones con carga emocional. | **Tomar la relación, rechazar la culpa.** Las notificaciones pasivo-agresivas de Duo se volvieron meme. Nosotros nunca: Ascua no se pone triste por tu culpa. |
| **Colores por mecánica** | Naranja = racha, morado = ligas, amarillo = XP. Se aprende rápido qué significa cada cosa. | **Tomar.** Ember = empezar, índigo = cerrar, dorado = brillo/progreso. |
| **Animación con máquinas de estado (Rive)** | Duolingo usa el *State Machine* de Rive: un estado por pose y otros para la boca, disparados en tiempo real. Los personajes reaccionan, no repiten clips. | **Tomar.** Es el camino natural para Ascua (ver arquitectura técnica). El motor de reglas del prototipo ya piensa en estados: tranquila, alegre, trabajando, somnolienta, dormida. |
| **Celebraciones** | Animaciones al completar lecciones y en los hitos de la racha. | **Tomar, con moderación.** Celebramos el inicio, no el tiempo de uso. |

## Finch

| Mecánica | Por qué engancha | Decisión para Ascua |
|----------|------------------|---------------------|
| **Mascota que crece con el autocuidado** | Cuidarte = cuidarla; el vínculo motiva. | **Tomar.** Es el corazón de la idea. |
| **Sin castigo** | Las reseñas destacan que no regaña: si saltas un día, el pájaro no sufre y se siente como una pausa. | **Tomar**, porque es coherente con Wohl et al. 2010. |
| **Vuelve de aventuras y te cuenta historias** | Novedad y narrativa: hay una razón para volver que no es la culpa. | **Tomar y profundizar.** Nuestro universo (fragmentos, zonas) es la "trama profunda". |
| **Check-ins de ánimo, respiración, diario** | Muchas micro-actividades. | **Rechazar la amplitud.** Finch es autocuidado general; nosotros nos enfocamos en **dos momentos** (empezar y cerrar). Lo que nos diferencia es el foco. |
| **Tienda, gemas, eventos, rachas con amigos** | Retención por colección. | **Con cuidado.** Algunos usuarios de Finch con rachas largas sienten que todo esto **distrae de lo importante**. |

## Principios que salen de esta comparación

1. **Relación sí, culpa no.**
2. **Progreso acumulativo:** nada se pierde nunca.
3. **Foco extremo:** dos momentos al día. Si la app pide más de 3 minutos, algo está mal.
4. **Narrativa como recompensa**, no gemas.
5. **Personaje que reacciona** gracias a una máquina de estados, no clips en loop.
6. **Una métrica honesta:** inicios y cierres. Nunca "tiempo dentro de la app".

## Riesgo ético a vigilar

La gamificación puede reemplazar una adicción (el feed) por otra (la app). Las regla de diseño para evitarlo:
- No hay feed, ni scroll infinito, ni notificaciones variables tipo tragamonedas.
- Máximo 2 notificaciones al día, ligadas a los dos momentos.
- La pantalla final de cada flujo **invita a soltar el celular**.

## Fuentes

- [Duolingo blog: cómo la racha construye hábito](https://blog.duolingo.com/how-duolingo-streak-builds-habit)
- [Duolingo blog: visemas de personajes (Rive State Machine)](https://blog.duolingo.com/world-character-visemes) · [Caso Rive: Lily](https://rive.app/blog/duolingo-s-ai-powered-video-call-brings-lily-to-life)
- [Deconstructor of Fun: Duolingo y principios de juegos](https://www.deconstructoroffun.com/blog/2025/4/14/duolingo-how-the-15b-app-uses-gaming-principles-to-supercharge-dau-growth)
- [Devise: el placer y el dolor de las rachas](https://devise.substack.com/p/the-pleasure-and-pain-of-streaks)
- [UX Planet: UX y gamificación en Duolingo](https://uxplanet.org/ux-and-gamification-in-duolingo-40d55ee09359)
- [Finch en App Store](https://apps.apple.com/app/id1528595748) · [Engadget: reseña de Finch](https://www.engadget.com/apps/this-self-care-virtual-pet-is-helping-me-get-my-act-together-160027169.html) · [Headway: reseña de 30 días](https://makeheadway.com/blog/finch-app-review/) · [Mozilla Privacy Not Included](https://foundation.mozilla.org/fr/privacynotincluded/finch-self-care-pet/)

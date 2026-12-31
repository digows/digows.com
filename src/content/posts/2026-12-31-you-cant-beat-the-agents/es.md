---
title: "No hay forma de ganarles a los agentes"
seoTitle: "No hay forma de ganarles a los agentes"
description: "Le pedí a un agente que trajera a mi Mac un juego de DOS de 1992. Qué hizo mejor que yo y dónde todavía hice falta."
permalink: "2026/12/31/no-hay-forma-de-ganarles-a-los-agentes"
publishedAt: "2026-12-31T12:00:00.000Z"
reviewedAt: "2026-12-29"
language: "es"
categories: ["Agentes de IA", "Ingeniería de software"]
tags: ["agentes de código", "Claude", "MS-DOS", "juegos antiguos"]
draft: false
translationKey: "2026/12/31/you-cant-beat-the-agents"
translationOf: "2026/12/31/you-cant-beat-the-agents"
featuredImage: "/media/posts/cosmo/shared/sound-card-on-wooden-desk.webp"
legacy: false
editorial:
  quickSummary: "Un agente llevó a mi Mac el juego de DOS de mi infancia y corrigió errores que estaban ahí desde 1992. En leer código antiguo y encontrar la causa de un error, no hay forma de ganarle. Lo mío fue querer el juego de vuelta, jugarlo de verdad y decir qué no estaba bien todavía."
  keyTakeaways:
    - "El juego ya funcionaba en mi Mac dos horas después de pedirlo, sobre la reconstrucción del código hecha por Scott Smitelli."
    - "Las computadoras de hoy cierran el juego por errores que DOS dejaba pasar."
    - "El agente decía que estaba listo; jugar mostraba lo que faltaba."
    - "Un nivel nuevo funcionó en 15 minutos, pero no era un episodio que valiera la pena jugar."
  strongestCounterargument: "El agente no lo hizo solo ni desde cero. Sin la reconstrucción del código, que ya existía y es muy fiel al original, el resultado podría haber sido muy distinto. Es un solo caso, con un juego pequeño."
  appliesWhen:
    - "Hay código, aunque sea antiguo, que el agente puede leer y probar."
    - "Se puede saber si funciona usando el programa."
  doesNotApplyWhen:
    - "Lo que falta es decidir qué es divertido, bonito o bueno."
    - "Nadie va a usar el resultado antes de decir que está listo."
  discussionPrompt:
    key: "cosmo.v1"
    text: "¿Qué programa antiguo le pedirías a un agente que trajera de vuelta?"
  glossary:
    - term: "Port"
      definition: "Adaptar un programa para que funcione en un sistema distinto de aquel para el que se hizo."
    - term: "Patch"
      definition: "Archivo que guarda un cambio en el código, separado del original."
  relatedTranslationKeys:
    - "2026/12/26/the-best-harness-for-ai-is-the-code-itself"
    - "2026/08/04/the-next-generation-of-software-engineering-wont-happen-inside-a-chat"
    - "2026/05/20/the-high-individual-contributor-in-the-age-of-ai-agents"
  copyReviewed: true
---

<img src="/media/posts/cosmo/shared/sound-card-on-wooden-desk.webp" alt="Una vieja tarjeta de sonido de PC, verde, sobre un escritorio de madera rayado, junto a un gabinete abierto y unos tornillos sueltos." width="1344" height="756" loading="eager" fetchpriority="high" />

Cuando tenía 5 años jugaba a *Cosmo's Cosmic Adventure*, un juego de MS-DOS de 1992.

Una madrugada de julio, en la víspera de mi cumpleaños, le pedí a Claude que lo hiciera funcionar en mi Mac. Eran las 2:19. A las 4:16 el juego ya corría. Todavía sin sonido y con el salto roto, pero era Cosmo, caminando por mi pantalla.

Me emocioné. Y me asusté un poco.

## Encontró errores de 1992

El agente no empezó de cero. Un programador llamado Scott Smitelli ya había reconstruido el código del juego, un trabajo enorme. Faltaba que eso funcionara en una computadora de hoy.

En el camino aparecieron errores que estaban ahí desde 1992. El juego intentaba tocar un sonido antes de cargar los sonidos. También escribía en una parte de la memoria que debería ser solo de lectura. DOS lo dejaba pasar. Una computadora moderna cierra el juego al instante.

El agente encontró la causa, la corrigió y guardó cada cambio en un archivo aparte, con la explicación de qué era y por qué cambió. Son nueve. Yo no habría tenido paciencia para hacerlo tan bien.

## La música que nunca había oído

Cuando llegó el sonido, algo me extrañó: yo no conocía esa música.

El agente me lo explicó. La banda sonora necesitaba una tarjeta de sonido, y la mayoría de las PC de casa no tenía una. La mía, por lo visto, tampoco. Escuché la música del juego de mi infancia por primera vez más de treinta años después.

## Dónde todavía hice falta

Probando.

El agente decía que estaba listo, y yo me ponía a jugar. El salto no funcionaba junto con las flechas. La primera versión para descargar no abrió ni en Mac ni en Windows. La segunda tampoco abrió en mi Mac. Él corrigió todo, pero alguien tuvo que intentar jugar para descubrirlo.

Después fui a buscar el límite: pedí un episodio nuevo, que nunca existió, con la misma idea y el mismo aspecto del juego.

En 15 minutos había un nivel funcionando, con suelo, escalera, plataformas y objetos para recoger. Funcionaba, pero no era un episodio. Era una demostración. El propio agente reconoció que faltaba lo principal: diseñar niveles que valga la pena jugar.

Esa parte sigue abierta en el proyecto.

## Entonces, ¿se les puede ganar?

En leer código antiguo, encontrar la causa de un error y corregirlo sin cansarse, no. Yo ya no lo intento.

Lo que quedó para mí fue querer el juego de vuelta, jugarlo de verdad y decir "esto todavía no está bien".

Ese límite es de julio. No sé si sigue en el mismo lugar.

El juego está en [github.com/digows/cosmo](https://github.com/digows/cosmo), con el primer episodio incluido, para Mac, Windows y Linux.

Ahora falta la versión web. Es la moda del momento: ya hay gente que corre CS y GTA directo en el navegador. El código de Cosmo está abierto. ¿Quién hace su versión web? :)

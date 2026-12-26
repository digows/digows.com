---
title: "El mejor harness para la IA es el propio código"
seoTitle: "El mejor harness para la IA es el propio código"
description: "El texto es una petición. Un test, no. Cómo uso código para hacer cumplir las reglas de ingeniería del proyecto."
permalink: "2026/12/26/el-mejor-harness-para-la-ia-es-el-propio-codigo"
publishedAt: "2026-12-26T22:00:00.000Z"
reviewedAt: "2026-12-26"
language: "es"
categories: ["Ingeniería de software", "Agentes de IA"]
tags: ["agentes de código", "harness", "tests de arquitectura", "arquitectura de software"]
draft: false
translationKey: "2026/12/26/the-best-harness-for-ai-is-the-code-itself"
translationOf: "2026/12/26/the-best-harness-for-ai-is-the-code-itself"
featuredImage: "/media/posts/executable-architecture/shared/bridle-on-stable-wall.webp"
legacy: false
editorial:
  quickSummary: "Una regla escrita en un archivo es solo una petición: la IA puede leerla y olvidarla. Un test que falla no depende de eso. Ahora que escribir código y tests es barato, vale la pena tener un programa solo para hacer cumplir las reglas del proyecto."
  keyTakeaways:
    - "El texto es una petición; un test pasa o no pasa."
    - "Escribir código para vigilar las reglas del proyecto ahora es rápido y barato."
    - "En código que ya existe, pon los errores actuales en una lista y no dejes entrar otros nuevos."
    - "El harness no sabe si la idea es buena. Esa parte sigue siendo nuestra."
  strongestCounterargument: "No todas las reglas se pueden convertir en un test, y los tests también necesitan cuidado. En un proyecto pequeño, con una persona que revisa con atención, puede bastar un documento corto."
  appliesWhen:
    - "La IA o varias personas cambian el mismo código todos los días."
    - "Ya corregiste lo mismo más de una vez."
    - "Basta con mirar el código para saber si la regla se rompió."
  doesNotApplyWhen:
    - "La regla depende del contexto o del gusto."
    - "El proyecto es una prueba rápida y todavía cambia mucho."
  discussionPrompt:
    key: "executable-architecture.v1"
    text: "¿Qué \"nunca\" de tu AGENTS.md ya podría ser un test?"
  glossary:
    - term: "Harness"
      definition: "Todo lo que pones alrededor de la IA para que no se salga del camino."
    - term: "Harness arquitectónico"
      definition: "Código que existe solo para hacer cumplir las reglas de ingeniería del proyecto."
    - term: "AGENTS.md"
      definition: "Archivo con instrucciones del proyecto para agentes de IA."
  relatedTranslationKeys:
    - "2026/08/04/the-next-generation-of-software-engineering-wont-happen-inside-a-chat"
    - "2026/07/15/i-spent-hours-specifying-a-feature-with-agents-and-changed-the-requirement"
    - "2025/09/02/the-ifless-principle-designing-apis-without-hidden-decisions"
  copyReviewed: true
---

<img src="/media/posts/executable-architecture/shared/bridle-on-stable-wall.webp" alt="Una brida de cuero gastada, con sus riendas, colgada de un clavo oxidado en la pared de tablas de un establo." width="1344" height="756" loading="eager" fetchpriority="high" />

"No estás leyendo el AGENTS.md."

Se lo escribí a un agente en agosto, en portugués y ya sin paciencia. La regla estaba ahí, por escrito. Aun así, lo hizo a su manera.

Dan ganas de escribir otra regla en el archivo. Pero el problema es otro: el texto es una petición. La IA puede leerlo, olvidarlo o entenderlo mal.

El código no pide. Pasa o no pasa.

Por eso, para mí, no hay mejor harness que el propio código para domar lo que una IA puede hacer en una base de código.

## Un harness son las riendas

El harness es todo lo que pones alrededor de la IA para que no se salga del camino. Mucha gente intenta hacerlo solo con prompts y archivos de instrucciones. Ayuda, pero depende de la buena voluntad del modelo.

Un test que falla no depende de eso. La IA recibe el error, ve dónde se equivocó, lo corrige y vuelve a intentarlo. Y tú no tuviste que repetir nada.

## Hacerlo ahora es barato

Antes, escribir un programa solo para vigilar las reglas del proyecto era un lujo. Daba trabajo y casi siempre quedaba para después.

Ahora la propia IA escribe código y tests, rápido y barato. Entonces, ¿por qué no usarlo a nuestro favor?

Es lo que llamo **harness arquitectónico**: código que existe solo para hacer cumplir las reglas de ingeniería del proyecto. No le entrega nada al usuario. Mira el resto del código y dice: "esto aquí no se puede".

## Un caso real

Keuron, un producto que estoy construyendo, nació en el sector de la salud, pero su base tiene que servir para otros sectores. La regla es simple: *la base no puede saber nada de salud*.

En un documento, todo el mundo está de acuerdo con ella. Cuando se convirtió en test, aparecieron **835 puntos** que no la cumplían. Uno era un archivo de búsqueda de exámenes clínicos, justo en medio del código que debía servir para cualquier negocio.

No podíamos parar todo para corregirlos. Así que pusimos esos 835 en una lista e hicimos un trato con el test: no entra ningún error nuevo, y el error corregido sale de la lista.

En menos de tres días, la lista quedó vacía. Una parte salió porque la propia regla era exagerada, y la ajustamos. El resto fue código corregido, con el test vigilando cada paso. No tuve que estar recordándoselo a nadie.

## Lo que no hace

El harness no sabe si la idea es buena. La IA puede cumplir todas las reglas y aun así crear algo que nadie necesitaba. Esa parte sigue siendo nuestra.

Y también se equivoca. Conviene romper la regla a propósito de vez en cuando, para ver si el test se queja de verdad.

## Empieza por una regla

Abre tu `AGENTS.md` y busca una frase con "nunca" o "siempre". Pídele a la IA que escriba un test que falle cuando alguien no la respete.

Listo. La regla dejó de ser una petición :)

---
order: 4
tabLabel: "ia"
title: Estudiar con IA, sin dejar el texto
cardTitle: "Visor de estudio con IA"
cardSub: "Herramientas de IA para que el alumno estudie cada tema."
kicker: Producto de IA
tag: Producto de IA · Prodi
summary: Un visor donde el alumno estudia cada tema y la IA le ayuda cuando la pide.
lead: Diseñé el visor de estudio de Prodi, la herramienta de IA de UNIR. El alumno lee cada tema y, a partir de él, la IA genera resumen, podcast, mapa conceptual, práctica y un asistente. El reto era que todo eso ayudara sin quitarle protagonismo al contenido.
meta:
  - { label: "Producto", value: "Visor de estudio para alumnos" }
  - { label: "Marca", value: "Prodi" }
  - { label: "Plataformas", value: "Desktop y mobile" }
  - { label: "Estado", value: "En piloto" }
company: "Prodi"
year: "2025"
cover: "/work/ai/reading.webp"
hero: "El visor de estudio con un tema abierto"
---

## El punto de partida

El alumno estudia cada tema en un visor que, además, genera herramientas de estudio a partir del contenido: resumen, podcast, mapa conceptual, práctica (flashcards, verdadero o falso, test, mini casos) y un asistente.

La pregunta era dónde viven esas herramientas respecto al contenido: al lado, en lugar de él o encima.

## Exploración

- **Idea 1, junto al contenido.** Un menú "¿Qué quieres hacer?" abre cada herramienta en un panel lateral, al lado del tema.
- **Idea 2, en lugar del contenido.** Una navegación lateral agrupa el tema y las herramientas. Al elegir una, sustituye al contenido.

Las dos incluían ya preguntar a la IA sobre texto seleccionado: el alumno subraya un fragmento y pregunta sobre él.

<figure>
  <div class="placeholder">[Ideas iniciales junto al diseño final]</div>
  <figcaption>Fig. 02 · De paneles fijos a IA a demanda</figcaption>
</figure>

## La decisión

Yo defendía las primeras ideas, sobre todo el panel lateral: permitía leer y usar una herramienta a la vez.

El equipo eligió la opción más simple: más reconocible para el alumno, más cercana a la marca y más ligera de interfaz. Mi trabajo pasó a ser hacer que esa opción funcionara sin perder lo que valía de las primeras ideas. Usar la IA sin abandonar el texto se mantuvo, a través de acciones contextuales en lugar de paneles fijos.

## El diseño final

El contenido es el protagonista y la IA aparece cuando el alumno la pide.

<figure>
  <img src="/work/ai/home.webp" alt="Home de la asignatura con el progreso, las herramientas de estudio y el temario" loading="lazy" />
  <figcaption>Fig. 03 · La home de la asignatura: progreso, herramientas y temario</figcaption>
</figure>

- **Una home de asignatura** con el temario, el progreso y las herramientas de estudio disponibles.
- **Una columna de lectura centrada.** El tema ocupa la pantalla, sin paneles fijos alrededor. Un índice discreto a la derecha marca dónde está el alumno.


- **Herramientas en la cabecera del tema.** Podcast, resumen y mapa conceptual se abren como capas sobre el contenido.

<figure>
  <img src="/work/ai/podcast.webp" alt="Podcast del tema abierto como capa sobre el contenido" loading="lazy" />
  <figcaption>Fig. 04 · El podcast, una capa sobre el tema</figcaption>
</figure>

- **Acciones sobre el texto seleccionado.** Al subrayar un fragmento, el alumno puede pedir un ejemplo, tomar apuntes o preguntar a la IA. Las notas quedan marcadas en el texto; las preguntas abren el asistente con el fragmento ya citado.

<figure>
  <img src="/work/ai/text-action.webp" alt="Fragmento seleccionado con la acción Ver ejemplo" loading="lazy" />
  <figcaption>Fig. 05 · Acciones sobre el texto seleccionado</figcaption>
</figure>
<figure>
  <img src="/work/ai/assistant.webp" alt="Asistente Prodi abierto a la derecha con el fragmento citado en el mensaje" loading="lazy" />
  <figcaption>Fig. 06 · El asistente, con el fragmento ya citado</figcaption>
</figure>
<figure>
  <img src="/work/ai/notes.webp" alt="Anotación sobre un fragmento del tema" loading="lazy" />
  <figcaption>Fig. 07 · Apuntes sobre el texto</figcaption>
</figure>

- **La práctica en un desplegable:** preguntas test, mini casos prácticos, verdadero o falso y flashcards.

<figure>
  <img src="/work/ai/practice.webp" alt="Menú Practica con preguntas test, mini casos, verdadero o falso y flashcards" loading="lazy" />
  <figcaption>Fig. 08 · La práctica, a un clic</figcaption>
</figure>

- **En móvil**, la misma lógica: la cabecera reúne las herramientas y el destacado se activa manteniendo pulsado el texto.

<figure>
  <img src="/work/ai/mobile.webp" alt="Tres pantallas del visor en móvil: tema, destacado y chat" loading="lazy" />
  <figcaption>Fig. 09 · El visor en móvil</figcaption>
</figure>

## Resultado

El visor está en fase piloto y ya lo usan alumnos reales. Se entregó a desarrollo por fases, en desktop y mobile, y todo está construido sobre el sistema de diseño multimarca, incluido el input de chat del asistente.

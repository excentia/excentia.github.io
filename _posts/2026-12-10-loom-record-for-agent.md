---
layout: post
title: 'Loom Record for Agent: cómo grabar para agentes de IA'
description: Descubre cómo usar Record for Agent de Loom para convertir una grabación de pantalla en un prompt para Rovo o Claude, o en tareas de Jira.
date: '2026-12-10T08:00:00Z'
author: Belén Casanovas
categories:

- atlassian
- sonar
- devops
- opinion

cover: /img/posts/2026-12-10-loom-record-for-agent.png

---

¿Cómo puedes convertir una grabación de pantalla en instrucciones para un agente de IA? Con el modo **Record for agent**, Loom combina lo que dices con lo que muestras en pantalla y genera un plan de acción que puedes revisar y compartir con Rovo o Claude.

Imagina que quieres cambiar el texto de un botón en el portal de soporte. Abre el formulario, señala el botón y explica qué texto debe aparecer y cómo comprobar el cambio. En esta guía te enseñamos cómo usar Record for Agent de Loom para grabar ese encargo y pasarlo a un agente o convertirlo en una tarea de Jira.

<h2>Qué necesitas para grabar</h2>

Record for Agent está en **beta abierta** para los planes **Business + AI** y **Enterprise** de Loom. Funciona en la extensión de Chrome y en la aplicación de escritorio a partir de la versión **2.0**. Cada grabación dura un máximo de **cinco minutos** y la cámara se desactiva al usar este modo. [Documentación oficial de Atlassian](https://support.atlassian.com/loom/docs/record-for-agent/)

<h2>Cómo usar Record for Agent de Loom desde Chrome</h2>

La extensión de Chrome permite mostrar un recorrido por una web mientras explicas qué debe hacer el agente en cada pantalla.

1. Abre la extensión de Loom y entra en la pestaña **Generate**.

<img width="80%" src="/img/atlassian-products/extension-record-for-agent-loom.png" alt="Extensión Record for Agent for Loom">
<br>

2. Elige **Record for agent** y pulsa **Start recording**.
3. Abre la pantalla que quieres mostrar y explica el encargo mientras señalas los botones o recorres los enlaces relevantes.
4. Pulsa **Stop**. En la página del vídeo, abre **Generate** y revisa el plan de acción que aparece como **Action Plan**.

<h2>Cómo grabar desde la aplicación de escritorio</h2>

En la aplicación de escritorio puedes seleccionar elementos o hacer anotaciones sobre la pantalla para indicar dónde debe actuar el agente.

1. Abre Loom, selecciona **Record for agent** en el menú del grabador y pulsa el botón del mismo nombre para empezar.
2. Explica la tarea mientras muestras la pantalla. Usa **Selection tool** para señalar un elemento concreto o **Magic pen tool** para dibujar sobre una zona.
3. Pulsa **Stop** y consulta el prompt en **Generate**.
4. Comprueba que el plan identifica la pantalla y recoge los cambios que has pedido. Cada tarea puede incluir capturas, fragmentos de la transcripción y marcas de tiempo.

<h2>Cómo enviar el prompt a un agente o crear una tarea en Jira</h2>

Abre **Send to agent** y elige el agente con el que quieres trabajar. Loom abre la herramienta con el prompt preparado o lo copia al portapapeles si el destino es una herramienta de terminal. También puedes usar **Copy as prompt** para copiar las instrucciones en Markdown y pegarlas en otra herramienta.

Para continuar en Jira, selecciona **Open in Jira** o usa **Create in Jira** si aparece en el plan de acción. Necesitas una cuenta gestionada por Atlassian y una suscripción activa a Jira. Una vez creado el Work Item, puedes asignárselo a un agente de Rovo. [Cómo asignar tareas de Jira a agentes de Rovo](https://www.excentia.es/asigna-tareas-agentes-rovo)

<h2>Qué datos captura Loom al grabar</h2>

Loom recoge la transcripción, capturas de la pantalla, clics y enlaces visitados. En la aplicación de escritorio, las capturas pueden incluir los elementos que selecciones y las anotaciones que dibujes. La extensión de Chrome también recoge mensajes de consola y metadatos de las peticiones y respuestas de red. Si has mostrado pantallas internas, revisa las referencias del prompt antes de compartirlo.

<h2>Ejemplo práctico: cambiar el texto de un botón</h2>

Abre el formulario de soporte y señala el botón mientras grabas. Puedes dar la instrucción así.

> En el formulario de soporte, cambia el texto del botón «Enviar» por «Enviar solicitud». Comprueba que, al pulsarlo con el formulario completo, sigue apareciendo el mensaje de confirmación.

Cuando Loom genere el plan, comprueba que recoge tanto el cambio de texto como la prueba del formulario. Si quieres ver cómo encaja este flujo con Jira y Rovo, puedes consultar nuestro repaso de las novedades de Teamwork Collection. [Novedades de Teamwork Collection para Loom y Jira](https://www.excentia.es/novedades-teamwork-collection-team-26-europe).

Con Record for Agent, Loom conecta una explicación en vídeo con el trabajo que el equipo puede seguir en Jira o delegar en un agente de IA. El **plan de acción conserva el contexto** de la grabación y permite revisar las instrucciones antes de compartirlas. Así, el equipo puede incorporar los agentes a su forma de trabajar y mantener la revisión del encargo y de sus resultados.
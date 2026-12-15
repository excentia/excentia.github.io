---
layout: post
title: 'Cómo añadir comentarios automáticos en SonarQube desde Jira'
description: Aprende a añadir comentarios automáticos en las issues de SonarQube desde Jira y mejora la trazabilidad del código con SonarQube for Jira.
date: '2026-12-12T08:00:00Z'
author: Belén Casanovas
categories:

  - atlassian
  - sonar
  - noticias

cover: /img/posts/2026-12-12-como-añadir-comentarios-issues-sonarqube-desde-jira.png

---

¿Sabías que puedes añadir comentarios automáticamente en las issues de SonarQube cuando creas tareas en Jira? Con [SonarQube Connector for Jira (ahora SonarQube for Jira)](https://marketplace.atlassian.com/apps/1217471/sonarqube-for-jira), la aplicación desarrollada por excentia para integrar SonarQube y Jira, puedes configurar esta opción para dejar constancia en SonarQube de la creación de tareas en Jira, sin tener que añadir los comentarios manualmente.

En este artículo te mostramos cómo hacerlo.
<h2>Cómo crear tareas en Jira a partir de las issues de SonarQube</h2>

Integrar SonarQube con Jira permite incorporar la gestión de la calidad y seguridad del código al flujo de trabajo de los equipos de desarrollo. Con **SonarQube Connector for Jira** puedes **consultar las issues detectadas durante los análisis de código** y crear tareas en Jira **con tan solo un clic** para gestionar su resolución.

<img width="100%" src="/img/atlassian-addons/crear-work-item-jira-cloud-sonarqube.webp" alt="Crear una tarea en Jira Cloud desde una issue de SonarQube">
<br>

Pero ¿cómo podemos dejar constancia en SonarQube de que hemos creado una tarea en Jira? Para ello, nuestra app dispone de una opción de configuración que permite generar comentarios automáticos en las issues de SonarQube.

Si todavía no has conectado ambas herramientas, puedes consultar nuestra [documentación técnica sobre la integración de SonarQube y Jira](https://www.excentia.es/docs/sonarqube-connector-for-jira), donde encontrarás información sobre la instalación, conexión y configuración de la aplicación.

<h2>Cómo configurar los comentarios automáticos de SonarQube desde Jira</h2>

Para activar esta opción, sigue estos pasos:

Para activar los comentarios automáticos en SonarQube desde Jira, sigue estos pasos:

1. Accede a **'Space Settings'** del proyecto de Jira donde tengas configurado el conector y dirígete a **'APP' > 'SonarQube'**.
2. En la pestaña **'Issue Creation'**, activa la opción **'Add Jira issue key as comment in SonarQube issues'**.
3. Crea una tarea en Jira a partir de una issue de SonarQube utilizando el conector.
4. Accede a la issue en SonarQube. En la pestaña **'Activity'** encontrarás un comentario generado automáticamente con un enlace directo a la tarea de Jira.

<img width="100%" src="/img/atlassian-addons/sonarqube-connector-jira-issue-comment.png" alt="Comentario automático en una issue de SonarQube con enlace a la tarea de Jira">
<br>

Una vez habilitada esta opción, cada vez que crees una tarea en Jira desde el conector, se añadirá un comentario en cada una de las issues de SonarQube correspondientes. De esta forma, los usuarios que trabajan directamente desde SonarQube también podrán consultar esta información.

<h2>¿Quién aparece como autor del comentario automático en SonarQube?</h2>

Los comentarios se generan **utilizando el token de SonarQube** configurado en SonarQube Connector for Jira. Por tanto, el **autor del comentario en SonarQube** será el propietario de dicho token.

<h2>¿Qué ventajas tiene automatizar los comentarios entre SonarQube y Jira?</h2>

Si tu equipo utiliza **SonarQube para analizar el código** y Jira para gestionar las tareas de desarrollo, esta opción te permitirá:

- Mejorar la trazabilidad de las issues entre SonarQube y Jira.
- Evitar la introducción manual de comentarios.
- Facilitar la colaboración entre los usuarios de ambas herramientas.
- Dejar constancia en SonarQube de las tareas creadas en Jira.
- Integrar la gestión de la calidad y seguridad del código en los procesos de desarrollo.

<h2>¿Cómo ampliar las posibilidades de integración nativa entre SonarQube y Jira?</h2>

La **integración entre SonarQube y Jira nativa** permite incorporar la calidad y seguridad del código al flujo de trabajo de los equipos de desarrollo. Con **SonarQube Connector for Jira, puedes ampliar** las posibilidades de esta integración y trabajar con los resultados de los análisis de código sin salir de Jira.

Además de **generar comentarios automáticos** en las issues de SonarQube, nuestra aplicación te permite:

- **Consultar las métricas de calidad** y seguridad del código sin salir de Jira.
- Visualizar el **estado y las condiciones del Quality Gate**.
- **Crear tareas en Jira** a partir de las issues detectadas en SonarQube con tan **solo un clic** y sin salir de Jira.
- Consultar vulnerabilidades, bugs y code smells.
- **Generar y descargar informes** de calidad y seguridad del código en PDF.
- Consolidar la información de varios proyectos de SonarQube en **una única vista**.

¿Quieres incorporar la gestión de la calidad y seguridad del código al flujo de trabajo de tu equipo de desarrollo?

- [Descarga y prueba SonarQube for Jira en Atlassian Marketplace](https://marketplace.atlassian.com/apps/1217471/sonarqube-for-jira).
- [Consulta la documentación técnica de SonarQube Connector for Jira](https://www.excentia.es/docs/sonarqube-connector-for-jira) y descubre todas sus funcionalidades.
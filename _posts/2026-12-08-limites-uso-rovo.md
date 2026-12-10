---
layout: post
title: 'Cómo limitar el consumo de créditos de Rovo'
description: Te cuento cómo definir los límites de uso de Rovo según el consumo real, gestionar solicitudes de más créditos y actuar cuando se alcanza un tope.  
date: '2026-12-08T08:00:00Z'
author: Belén Casanovas
categories:

  - atlassian
  - noticias

cover: /img/posts/2026-12-08-limites-uso-rovo.png

---

¿Cuántos créditos de Rovo debería poder consumir cada usuario o agente? Si me preguntas por dónde empezar, yo miraría primero qué trabajo depende de esos créditos. Una cuenta puede consumir mucho porque sostiene un proceso importante para el equipo. Si le pones un tope demasiado bajo, ese proceso puede quedar en pausa.

En este artículo te cuento qué revisaría antes de tocar la configuración y cómo probaría los primeros topes en Atlassian Cloud.

<h2>Primero, comprueba qué pasa cuando se alcanza un límite</h2>

Los administradores de organización pueden fijar un tope mensual de créditos para un usuario, un agente o una cuenta de servicio. Ese tope marca cuánto puede consumir la cuenta. Los créditos siguen siendo compartidos por toda la organización.

Si una cuenta alcanza su límite individual, se **pausan sus acciones** que consumen créditos. El resto puede seguir utilizándolos mientras la organización tenga capacidad disponible. Si se alcanza primero un tope de la organización, las acciones que consumen créditos se pausan para todos, incluso para quienes todavía tienen margen individual. La capacidad de la organización depende de su asignación, de los paquetes que haya contratado y de cómo tenga configurado el pago por uso. [Guía de excentia sobre el pago por uso en Atlassian](https://www.excentia.es/pago-por-uso-atlassian)

<h2>Mira el historial antes de decidir a quién poner un tope</h2>

Atlassian recomienda revisar entre **60 y 90 días de consumo**, si tienes ese historial disponible. Yo empezaría por las cuentas con más uso y me haría dos preguntas. ¿Ese consumo se repite cada mes? ¿Qué trabajo se detendría si esa cuenta llegara al límite? Las respuestas te ayudarán a decidir si conviene poner un tope y cuánto margen dejar.

Puedes consultar el consumo por cuenta desde **Atlassian Administration**, en **Usage → Meters → Rovo credits → Actors**. Si un agente actúa en nombre del usuario que le ha pedido la tarea, el consumo se atribuye a ese usuario. Si el agente usa su propia cuenta o el trabajo lo realiza una cuenta de servicio, se contabiliza en esa cuenta. [Buenas prácticas de Atlassian para configurar los límites](https://support.atlassian.com/organization-administration/docs/best-practices-for-setting-usage-limits/)

<h2>Cómo ajustaría los límites de uso de Rovo</h2>

Si varios usuarios tienen un **consumo parecido**, empezaría con un tope común. Para las cuentas que sostienen procesos con un uso más alto y recurrente, ajustaría el límite a lo que necesitan para completar ese trabajo. También puedes empezar con unas pocas cuentas y ampliar la configuración cuando tengas más datos.

Antes de aplicar los topes, haría una comprobación. Si las cuentas que **más consumen llegan a su límite individual**, ¿queda margen para el resto del equipo? Incluye en ese cálculo las cuentas que seguirán sin tope individual y las automatizaciones que ejecutan acciones de Rovo. Deja margen para los picos de actividad.

<h2>Prueba con un grupo pequeño y decide cómo pedir más créditos</h2>

Empieza con un grupo reducido y usa una **cuenta de prueba con un límite bajo**. Así puedes ver qué ocurre al alcanzarlo y comprobar cómo se solicita una ampliación antes de extender la configuración.

Los usuarios pueden **pedir más créditos cuando alcanzan su límite individual** y tienen un canal de solicitud habilitado. Por defecto, Atlassian agrupa las peticiones en un resumen diario por correo para los administradores de organización. También puedes sustituir ese canal por un enlace al portal de Jira Service Management. Decide quién revisará las peticiones y quién aplicará los cambios.

Los agentes que usan su propia cuenta requieren una **revisión aparte**. La configuración de sus límites está en beta y se realiza mediante CSV o la API REST. Cuando un agente alcanza su tope, no puede pedir una ampliación y su propietario no recibe un aviso. Por eso incluiría estas cuentas y las cuentas de servicio en las revisiones del administrador. [Control de agentes y métricas de uso de Rovo](https://www.excentia.es/novedades-rovo-seguridad-control-agentes)

<h2>Revisa qué límite se ha alcanzado antes de cambiarlo</h2>

Si una cuenta ha alcanzado **su límite individual** y la organización todavía tiene capacidad disponible, revisa qué trabajo ha quedado pendiente y decide si tiene sentido ajustar el tope de esa cuenta. Si se ha alcanzado un tope de toda la organización, revisa con la **persona responsable de facturación** la asignación, los paquetes y la configuración del pago por uso. La reanudación del consumo depende de que vuelva a haber capacidad para la organización.

<h2>¿Necesitas ayuda para administrar tu instancia de Atlassian Cloud?</h2>

Yo trataría el **primer límite como un punto de partida**. Si una cuenta necesita ampliaciones cada mes, merece la pena revisar qué ha cambiado en su uso y si el tope sigue encajando con el trabajo que realiza.

Si necesitas apoyo con esa revisión o con la **gestión diaria de tus aplicaciones**, en excentia podemos administrar tu instancia de Atlassian Cloud. Podemos revisar contigo el consumo de créditos de Rovo, configurar los topes iniciales y ajustarlos a medida que cambien las necesidades de tu equipo. Cuéntanos cómo utilizáis Rovo y vemos por dónde empezar.
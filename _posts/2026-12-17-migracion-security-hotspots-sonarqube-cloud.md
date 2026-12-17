---
layout: post
title: 'SonarQube Cloud migra los Security Hotspots a Security Issues'
description: Conoce cómo SonarQube Cloud migra los Security Hotspots a Security Issues, las fechas de migración y su impacto en los Quality Gates.
date: '2026-12-17T08:00:00Z'
author: Belén Casanovas
categories:

- sonarqube
- calidad
- devops
- noticias


cover: /img/posts/2026-12-17-migracion-security-hotspots-sonarqube-cloud.png

---

El pasado 31 de marzo de 2026, Sonar anunció su decisión de eliminar progresivamente los Security Hotspots con el objetivo de simplificar la gestión de los hallazgos de seguridad.

Como parte de este proceso, las reglas de seguridad que anteriormente generaban Security Hotspots comenzaron a registrar los nuevos hallazgos como Security Issues. Ahora, Sonar da un paso más con la migración de los **Security Hotspots en SonarQube Cloud** que todavía existen en los proyectos.

Este cambio, cuyo despliegue comenzó el 16 de diciembre de 2026, también puede afectar al resultado de los Quality Gates de nuestros proyectos.

<h2>¿Qué son los Security Hotspots en SonarQube Cloud?</h2>

Los **Security Hotspots identifican fragmentos de código sensibles desde el punto de vista de la seguridad que requieren una revisión manual** por parte del desarrollador.

A diferencia de una vulnerabilidad, un Security Hotspot no indica necesariamente que exista un problema de seguridad. Es necesario analizar el contexto en el que se utiliza ese código para determinar si su implementación es segura o si requiere alguna corrección.

Puedes ampliar esta información en la [documentación oficial de Sonar sobre los Security Hotspots](https://docs.sonarsource.com/sonarqube-cloud/standards/managing-rules/security-hotspots) y en nuestro artículo sobre [cómo garantizar la seguridad del código con SonarQube](https://www.excentia.es/garantizar-seguridad-codigo-sonarqube).

<h2>De Security Hotspots a Security Issues</h2>

Tal y como adelantó Sonar en su [comunicado del 31 de marzo de 2026](https://community.sonarsource.com/t/moving-security-hotspots-to-security-issues/180583), el objetivo de este cambio es unificar la gestión de los hallazgos de seguridad en un mismo apartado.

<img width="80%" src="/img/sonarsource-products/sonarqube-cloud-security-hotspots-deprecated.png" alt="Proyecto de SonarQube Cloud con Security Hotspots Deprecated">
<br>

Hasta el momento, este cambio afectaba a los nuevos hallazgos. Ahora, Sonar ha comenzado a convertir los Security Hotspots que ya existían en los proyectos de SonarQube Cloud en Security Issues.

La migración se realizará de forma progresiva siguiendo este calendario:

- **Organizaciones con plan Free:** a partir del 16 de diciembre de 2026.
- **Organizaciones con planes Team y Enterprise:** a partir del 6 de enero de 2027.

Según Sonar, el proceso de conversión debería durar menos de 30 minutos por organización. Durante este periodo, es posible encontrar Security Hotspots que ya se han convertido en Security Issues y otros que todavía no.

<h2>¿Qué ocurre con los Security Hotspots existentes?</h2>

Las incidencias resultantes de la migración conservarán su ubicación en el código, la persona asignada, los comentarios y el historial. Además, incorporarán la etiqueta `former-hotspot` para facilitar su identificación.

Su estado se actualizará de la siguiente manera:

| Estado del Security Hotspot | Estado tras la migración |
|---|---|
| To review | Snoozed hasta el 8 de marzo de 2027 en los planes de pago. Después, Open. |
| Acknowledged | Confirmed |
| Reviewed as Safe | Accepted |
| Reviewed as Fixed | Accepted |
| Closed | Closed. Si el código vuelve a aparecer, la incidencia se reabre. |

Cabe destacar un cambio respecto al anuncio inicial de Sonar: los Security Hotspots revisados como Fixed pasarán al estado Accepted, en lugar de Closed, para conservar la revisión realizada previamente.

<h2>¿Cómo afecta este cambio a los Quality Gates?</h2>

Al convertirse en Security Issues, los antiguos Security Hotspots podrían provocar que un proyecto no supere su Quality Gate si este incluye condiciones relacionadas con las incidencias de seguridad.

Para evitar un impacto inmediato, Sonar mantendrá las incidencias pendientes de revisión de los planes de pago en estado **Snoozed hasta el 8 de marzo de 2027**.

Las incidencias en este estado no computan en el Quality Gate. De esta forma, los equipos dispondrán de aproximadamente 60 días para revisarlas, con la posibilidad de ampliar el periodo de aplazamiento si lo necesitan.

Si quieres recordar cómo funcionan estas condiciones, te recomendamos nuestro artículo sobre [qué es un Quality Gate en SonarQube y cómo configurarlo](https://www.excentia.es/que-es-un-quality-gate-sonarqube).

<h2>¿Qué deben hacer los usuarios de SonarQube Cloud?</h2>

Sonar recomienda revisar las incidencias migradas siguiendo estos pasos:

1. Acceder al apartado Issues.
2. Filtrar las incidencias por la etiqueta `former-hotspot` y el estado Snoozed.
3. Revisar cada incidencia para corregirla, aceptarla o marcarla como falso positivo.

Las incidencias cuyo periodo de aplazamiento finalice el 8 de marzo de 2027 pasarán al estado Open y se tendrán en cuenta en la evaluación del Quality Gate.

Desde excentia recomendamos a los equipos que trabajan con SonarQube Cloud revisar estas incidencias antes de esa fecha para evitar posibles impactos en los Quality Gates de sus proyectos.

Si tienes dudas sobre este cambio o necesitas ayuda con la gestión de tus proyectos, nuestro equipo de especialistas en [SonarQube Cloud](https://www.excentia.es/sonarcloud) puede ayudarte.
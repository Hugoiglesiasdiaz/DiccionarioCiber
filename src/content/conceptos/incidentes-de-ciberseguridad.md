---
titulo: Incidentes de ciberseguridad
descripcion: "Qué es un incidente de ciberseguridad, en qué se diferencia de un evento o una vulnerabilidad, a quién afecta, qué daña y por qué casi siempre empieza por una persona."
tipo: concepto
asignaturas: [incidentes]
etiquetas: [incidente, evento, ciberseguridad, víctima, pyme, confidencialidad, integridad, disponibilidad, factor humano, INCIBE, "017"]
tema: incidentes/introduccion
orden: 1
actualizado: 2026-11-30
---

## Concepto

Un **incidente de ciberseguridad** es un suceso que **compromete** (o intenta comprometer)
la seguridad de la información o de los sistemas: alguien entra donde no debe, se pierden
o se filtran datos, o un servicio deja de funcionar.

| Término | Qué es | Ejemplo |
| --- | --- | --- |
| **Evento** | Cualquier cosa que se registra; casi siempre normal | Un inicio de sesión fallido |
| **Incidente** | Evento con impacto real o probable en la seguridad | 300 inicios fallidos seguidos y luego uno correcto desde otro país |
| **Vulnerabilidad** | Debilidad que se **podría** aprovechar ([Riesgo y vulnerabilidad](../riesgo-y-vulnerabilidad/)) | Un servidor sin parchear |
| **Amenaza** | Lo que **puede** causar el daño ([Amenazas](../amenazas/)) | Un grupo que distribuye *ransomware* |

Todo incidente es un evento, pero no todo evento es un incidente. Gran parte del trabajo es
distinguirlos.

## Qué daña

Se mide con los principios de la [seguridad de la
información](../seguridad-de-la-informacion/):

| Principio afectado | Incidente típico |
| --- | --- |
| **Confidencialidad** | Fuga de datos, robo de credenciales por *[phishing](../phishing/)* |
| **Integridad** | Web modificada, datos alterados, facturas falsas |
| **Disponibilidad** | *[Ransomware](../ransomware/)*, [ataque DDoS](../ataques-ddos/), borrado accidental |

## No solo les pasa a las grandes

Cualquiera es víctima: los ataques son **automáticos y masivos**. El atacante no elige a
la pyme por ser importante, sino porque tenía un fallo sin parchear o un empleado hizo
clic. Ejemplos típicos:

- Un ayuntamiento pequeño pierde sus archivos por un *ransomware* que entró por un adjunto.
- Una persona introduce su usuario y contraseña en una web falsa que imitaba la de su
  banco.
- Una tienda online queda inaccesible un día de rebajas por un DDoS.

Para una empresa pequeña, el impacto es mayor: no tiene equipo de seguridad ni margen
para estar días parada.

## El origen: casi siempre una persona

La mayoría de incidentes empieza por el **[factor humano](../factor-humano/)**:
contraseñas débiles o repetidas, descargas de sitios dudosos, abrir un adjunto, confiar en
un mensaje urgente. Por eso la prevención combina medidas **técnicas**, **organizativas** y
de **concienciación** ([Plan de prevención y
concienciación](../plan-de-prevencion-y-concienciacion/)).

> [!TIP] Dónde pedir ayuda en España
> **017** es la línea gratuita de ayuda en ciberseguridad de INCIBE, para ciudadanos y
> empresas. Los incidentes se notifican a **INCIBE-CERT** (ciudadanos y empresas) o a
> **CCN-CERT** (sector público).

## Resumen

Un incidente es un evento que compromete la confidencialidad, integridad o disponibilidad.
Le puede pasar a cualquiera porque los ataques son masivos, y casi siempre empieza por un
error humano.

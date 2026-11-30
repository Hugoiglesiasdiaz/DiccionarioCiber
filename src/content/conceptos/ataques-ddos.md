---
titulo: Ataques DoS y DDoS
descripcion: "Denegación de servicio distribuida: botnets, tipos de ataque (volumétrico, de protocolo, de aplicación), consecuencias y cómo se mitigan."
tipo: concepto
asignaturas: [incidentes]
etiquetas: [DDoS, DoS, denegación de servicio, botnet, Mirai, IoT, SYN flood, amplificación, capa de aplicación, CDN, mitigación, disponibilidad]
tema: incidentes/introduccion
orden: 5
actualizado: 2026-11-30
---

## Concepto

Un ataque de **denegación de servicio** (DoS) busca que un servidor, web o aplicación **deje
de responder** a los usuarios legítimos, saturándolo de peticiones. Ataca la
**disponibilidad**: no roba nada, pero el servicio cae.

| | DoS | DDoS (*distribuido*) |
| --- | --- | --- |
| Origen | Un solo equipo | Miles de equipos a la vez |
| Bloquearlo | Fácil: se bloquea esa IP | Difícil: el tráfico viene de todas partes y parece normal |

## Botnets

Los DDoS se lanzan desde una **botnet**: una red de equipos infectados (*bots* o
*zombis*) que obedecen a un servidor de control sin que sus dueños lo sepan. Hoy muchos son
dispositivos **IoT** (cámaras, routers) con contraseñas por defecto.

> [!NOTE] Un caso famoso
> La botnet **Mirai** (2016) infectó cientos de miles de cámaras y routers probando
> contraseñas de fábrica, y tumbó un proveedor de DNS (Dyn), dejando inaccesibles webs
> como Twitter o Netflix durante horas.

## Tipos

| Tipo | Qué satura | Ejemplo |
| --- | --- | --- |
| **Volumétrico** | El ancho de banda | Inundación UDP; **amplificación** DNS o NTP: una petición pequeña con la IP de la víctima genera una respuesta enorme hacia ella |
| **De protocolo** | Recursos de red del servidor o cortafuegos | **SYN flood**: muchas conexiones TCP a medio abrir |
| **De aplicación** (capa 7) | El propio programa | Miles de búsquedas o inicios de sesión en la web, que parecen usuarios reales |

## Consecuencias

- Pérdida de ventas y clientes mientras el servicio está caído.
- Daño a la reputación.
- A veces es una **distracción** para otro ataque a la vez, o se usa para extorsionar
  ("paga o seguimos").

## Mitigación

| Medida | Qué hace |
| --- | --- |
| **Servicio de mitigación / CDN** (Cloudflare, Akamai…) | Absorbe y filtra el tráfico antes de que llegue al servidor |
| **Proveedor de Internet** | Puede filtrar en su red los ataques volumétricos |
| **Cortafuegos y WAF** | Bloquean patrones de ataque y peticiones malformadas |
| **Limitar peticiones** (*rate limiting*) | Máximo de peticiones por IP o por usuario |
| **Redundancia** y escalado | Varios servidores; que uno caído no tumbe el servicio |
| **Plan de respuesta** | Saber a quién llamar y qué activar cuando empieza |

Contra un DDoS grande, el servidor propio no puede hacer nada solo: el enlace se satura
antes. La protección tiene que estar **delante**, en el proveedor o la CDN.

## Resumen

DoS satura un servicio desde un equipo; DDoS, desde una botnet de miles. Puede saturar el
ancho de banda, la red o la aplicación. Se mitiga con servicios de filtrado delante del
servidor, limitación de peticiones y redundancia.

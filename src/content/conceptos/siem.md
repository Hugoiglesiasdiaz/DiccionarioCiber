---
titulo: SIEM
descripcion: "Qué es un SIEM y qué hace: recoger logs, normalizarlos, correlacionar eventos, alertar y guardar el histórico. Comparativa de Wazuh, Splunk y Elastic."
tipo: concepto
asignaturas: [incidentes]
etiquetas: [SIEM, Security Information and Event Management, logs, correlación, normalización, alertas, retención, Wazuh, Splunk, Elastic, ELK, agente, forwarder]
tema: incidentes/taxonomia
orden: 9
actualizado: 2026-11-30
---

## Concepto

Un **SIEM** (*Security Information and Event Management*) recoge los registros de todos
los equipos, servidores y dispositivos de red en **un solo sitio**, los relaciona entre sí
y avisa cuando ve algo sospechoso. Es la herramienta central del [SOC](../soc/).

## Qué hace

| Función | Qué significa |
| --- | --- |
| **Recolección** | Agentes en los equipos o envío por syslog traen los logs |
| **Normalización** | Cada fuente escribe distinto; el SIEM extrae campos comunes (IP origen, usuario, acción) |
| **Correlación** | Une eventos de fuentes distintas: fallos de login en un servidor + conexión desde esa IP al cortafuegos |
| **Alertas** | Reglas que, si se cumplen, generan una alerta con su gravedad |
| **Búsqueda y paneles** | Investigar qué pasó y ver el estado de un vistazo |
| **Retención** | Guardar meses o años de logs para investigar después y cumplir la normativa |

```text
equipos / servidores / red  →  agentes o syslog  →  SIEM: normaliza → correla → alerta
                                                         ↓
                                                 analista del SOC
```

## Los del entorno de prácticas

| | [Wazuh](../../herramientas/wazuh/) | [Splunk](../../herramientas/splunk/) | Elastic (ELK) |
| --- | --- | --- | --- |
| Licencia | Libre y gratuito | Comercial; versión gratuita limitada (500 MB/día) | Base libre; funciones avanzadas de pago |
| Punto fuerte | XDR + SIEM: agente con integridad de archivos, inventario, vulnerabilidades, respuesta activa | Lenguaje de búsqueda **SPL** muy potente; estándar en grandes empresas | Búsqueda y escalabilidad |
| Reglas | XML, con etiquetas ATT&CK | Búsquedas guardadas como alertas | Reglas de detección (KQL, EQL) |
| Por dentro | Usa OpenSearch (derivado de Elasticsearch) | Motor propio | Elasticsearch + Kibana |

Un **IDS** como [Suricata](../../herramientas/suricata/) no es un SIEM: analiza el tráfico
y sus alertas se envían al SIEM como una fuente más ([IDS e IPS](../ids-ips/)).

## Para que funcione

- **Fuentes bien elegidas**: más logs no es mejor; hay que recoger los que sirven para
  detectar (autenticación, procesos, red).
- **Hora sincronizada** (NTP) en todos los equipos, o la correlación falla.
- **Reglas afinadas**: sin ajustar, un SIEM genera cientos de falsos positivos.
- Proteger el SIEM: si el atacante borra o detiene la recogida de logs, desaparece la
  visibilidad.

## Resumen

El SIEM centraliza los logs, los normaliza, los correla y alerta. Wazuh es libre y trae
agente con muchas funciones; Splunk destaca por su lenguaje de búsqueda SPL. Sin buenas
fuentes, hora sincronizada y reglas afinadas, no sirve.

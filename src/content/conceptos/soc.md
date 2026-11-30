---
titulo: SOC (Centro de Operaciones de Seguridad)
descripcion: "Qué hace un SOC, sus niveles de analista (triaje, investigación, caza), cómo se mide (MTTD, MTTR) y con qué herramientas trabaja."
tipo: concepto
asignaturas: [incidentes]
etiquetas: [SOC, Security Operations Center, analista, nivel 1, nivel 2, nivel 3, triaje, threat hunting, MTTD, MTTR, falso positivo, SIEM, SOAR, EDR]
tema: incidentes/taxonomia
orden: 7
actualizado: 2026-11-30
---

## Concepto

El **SOC** (*Security Operations Center*) es el equipo que **vigila** la seguridad de una
organización, normalmente **24/7**: recibe las alertas, decide cuáles son incidentes
reales y coordina la respuesta. Puede ser propio o contratado a un proveedor.

## Niveles

| Nivel | Función | Tareas |
| --- | --- | --- |
| **1 · Triaje** | Puesto de entrada | Revisa las alertas del [SIEM](../siem/), descarta falsos positivos, [clasifica](../taxonomia-de-incidentes/) y escala |
| **2 · Investigación** | Analista de incidentes | Analiza lo escalado, determina el alcance y propone la contención |
| **3 · Caza y experto** | Especialista | *Threat hunting*, nuevas reglas de detección, análisis de malware, forense |

## Resultado de una alerta

| Resultado | Significa |
| --- | --- |
| **Verdadero positivo** | Alerta y ataque real |
| **Falso positivo** | Alerta, pero no hay ataque: hay que afinar la regla |
| **Falso negativo** | Ataque sin alerta: el peor caso, no se ve |
| **Verdadero negativo** | Ni ataque ni alerta |

Demasiados falsos positivos generan **fatiga de alertas**: el analista deja de mirarlas con
atención.

## Cómo se mide

| Métrica | Qué es | Objetivo |
| --- | --- | --- |
| **MTTD** (*Mean Time To Detect*) | Tiempo medio desde que empieza el ataque hasta detectarlo | Lo más bajo posible |
| **MTTR** (*Mean Time To Respond*) | Tiempo medio desde la detección hasta contenerlo | Lo más bajo posible |
| % de falsos positivos | Calidad de las reglas | Bajar |

## Herramientas

| Herramienta | Para qué |
| --- | --- |
| **SIEM** ([Wazuh](../../herramientas/wazuh/), [Splunk](../../herramientas/splunk/), Elastic) | Centraliza logs y genera alertas |
| **IDS/IPS** ([Suricata](../../herramientas/suricata/)) | Detecta ataques en el tráfico de red |
| **EDR** | Vigila y responde en cada equipo |
| **SOAR** | Automatiza respuestas (bloquear una IP, aislar un equipo) |
| **Inteligencia de amenazas** (MISP, feeds de INCIBE-CERT y CCN-CERT) | IOC actuales para el SIEM |
| *Ticketing* | Registro y seguimiento de cada incidente |

## Resumen

El SOC vigila 24/7: el nivel 1 hace triaje, el 2 investiga y el 3 caza amenazas y crea
detecciones. Se mide con MTTD y MTTR, y su enemigo son los falsos positivos y, sobre
todo, los falsos negativos.

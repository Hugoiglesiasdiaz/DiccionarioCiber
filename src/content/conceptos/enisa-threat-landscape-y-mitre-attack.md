---
titulo: ENISA Threat Landscape y MITRE ATT&CK
descripcion: "Dos referencias que completan la taxonomía: el informe anual de amenazas de ENISA y la matriz ATT&CK de tácticas y técnicas, con su Navigator."
tipo: concepto
asignaturas: [incidentes]
etiquetas: [ENISA, Threat Landscape, ETL, MITRE ATT&CK, tácticas, técnicas, procedimientos, TTP, ATT&CK Navigator, inteligencia de amenazas]
tema: incidentes/taxonomia
orden: 5
actualizado: 2026-11-30
---

## Concepto

La [taxonomía](../taxonomia-de-incidentes/) pone nombre a **qué ha pasado**. Otras dos
referencias ayudan a entender **qué amenazas hay** y **cómo actúa el atacante**:

| Referencia | Pregunta | Nivel de detalle |
| --- | --- | --- |
| Taxonomía (Guía Nacional, ENISA RSIT) | ¿Qué tipo de incidente es? | Clase y tipo |
| **ENISA Threat Landscape** | ¿Qué amenazas son las más importantes ahora? | Tendencias anuales |
| **MITRE ATT&CK** | ¿Qué hizo exactamente el atacante, paso a paso? | Técnica concreta |

## ENISA Threat Landscape

**ENISA** es la Agencia de la Unión Europea para la Ciberseguridad. Cada año publica el
**Threat Landscape** (ETL), un informe con las **principales amenazas** del año en Europa,
cómo han evolucionado y a qué sectores afectan. En las últimas ediciones se repiten:
*ransomware*, malware, ingeniería social, amenazas contra los datos, contra la
disponibilidad (DDoS), desinformación y ataques a la cadena de suministro.

Sirve para **priorizar** la prevención: qué amenazas conviene tener en cuenta en el
[plan de prevención](../plan-de-prevencion-y-concienciacion/) de este año.

## MITRE ATT&CK

**ATT&CK** (attack.mitre.org), mantenida por [MITRE](../mitre/), es una base de
conocimiento de las **tácticas y técnicas** que usan los atacantes reales:

| Nivel | Qué es | Ejemplo |
| --- | --- | --- |
| **Táctica** | El objetivo de un paso | *Initial Access* (acceso inicial) |
| **Técnica** | Cómo se consigue | `T1566` Phishing |
| **Subtécnica** | Variante concreta | `T1566.001` Adjunto de phishing dirigido |
| **Procedimiento** | Cómo lo hizo un grupo concreto | El grupo X envió facturas falsas en Excel |

Las tácticas de la matriz *Enterprise* siguen el orden de un ataque: reconocimiento,
desarrollo de recursos, acceso inicial, ejecución, persistencia, escalada de privilegios,
evasión de defensas, acceso a credenciales, descubrimiento, movimiento lateral,
recopilación, mando y control, exfiltración e impacto.

El **ATT&CK Navigator** es una web para colorear la matriz: marcar las técnicas que usó un
atacante en un incidente, o las que tu organización ya detecta, y ver los huecos.

## Cómo se combinan

Un mismo incidente, descrito con cada referencia:

| Referencia | Descripción |
| --- | --- |
| Taxonomía | Fraude → **Phishing** (peligrosidad alta) |
| ENISA ETL | Amenaza de **ingeniería social**, de las principales del año |
| ATT&CK | `T1566.002` enlace de phishing → `T1078` uso de cuentas válidas → `T1486` cifrado de datos para causar impacto |

## Resumen

La taxonomía nombra el incidente; el ENISA Threat Landscape dice qué amenazas dominan cada
año; MITRE ATT&CK describe técnica a técnica lo que hace el atacante, y el Navigator
permite marcarlo en la matriz.

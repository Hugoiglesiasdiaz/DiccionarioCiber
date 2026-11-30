---
titulo: Guía Nacional de Notificación y Gestión de Ciberincidentes
descripcion: "El marco español para notificar incidentes: CSIRT de referencia, ventanilla única, qué es obligatorio notificar, plazos, estados de cierre y quién la aplica."
tipo: concepto
asignaturas: [incidentes]
etiquetas: [Guía Nacional de Notificación y Gestión de Ciberincidentes, notificación, INCIBE-CERT, CCN-CERT, ESPDEF-CERT, CNPIC, AEPD, ventanilla única, CSIRT, ENS, NIS, RGPD, estados de cierre]
tema: incidentes/taxonomia
orden: 3
actualizado: 2026-11-30
---

## Concepto

La **Guía Nacional de Notificación y Gestión de Ciberincidentes** (actualizada en 2020) es
el documento de referencia en España para **clasificar, valorar, notificar y cerrar** los
incidentes. La aprobó el Consejo Nacional de Ciberseguridad y la publican INCIBE-CERT y
CCN-CERT. De ella salen la [taxonomía](../taxonomia-de-incidentes/) y los niveles de
[peligrosidad e impacto](../peligrosidad-e-impacto/).

- **Obligatoria** para quien tiene normativa específica: sector público (ENS), operadores
  de servicios esenciales e infraestructuras críticas (NIS, PIC), proveedores de
  servicios digitales.
- **Voluntaria**, como buenas prácticas, para el resto de empresas y ciudadanos.

## A quién se notifica

Cada organización tiene un **CSIRT de referencia**:

| CSIRT | Para quién |
| --- | --- |
| **INCIBE-CERT** | Ciudadanos, empresas privadas, operadores privados de servicios esenciales e infraestructuras críticas (junto con el CNPIC), red académica RedIRIS |
| **CCN-CERT** | Sector público: Administración General, autonómica y local |
| **ESPDEF-CERT** | Ministerio de Defensa y lo que afecte a la defensa nacional |

**Ventanilla única**: se notifica **una sola vez** al CSIRT de referencia, y este avisa a
quien corresponda: a la **AEPD** si hay datos personales (RGPD), al **CNPIC** si afecta a
una infraestructura crítica, a ESPDEF-CERT si toca la defensa, o a la autoridad
competente.

## Qué es obligatorio notificar y cuándo

Los sujetos obligados deben notificar los incidentes de nivel **crítico, muy alto o alto**
(de peligrosidad o de impacto):

| Nivel | Notificación inicial | Intermedia | Final |
| --- | --- | --- | --- |
| **Crítico** | Inmediata | 24/48 horas | 20 días |
| **Muy alto** | Inmediata | 72 horas | 40 días |
| **Alto** | Inmediata | — | — |
| Medio y bajo | No obligatoria | — | — |

La inicial se cuenta desde que se **conoce** el incidente; la intermedia y la final, desde
la inicial. La comunicación es siempre **por escrito** (correo, preferiblemente cifrado con
PGP, o la plataforma del CSIRT).

> [!WARNING] Otras obligaciones a la vez
> Si hay **datos personales** afectados, el RGPD exige notificar a la AEPD en **72 horas**.
> La directiva europea **NIS2** fija una alerta temprana en 24 horas para las entidades
> que cubre. La ventanilla única ayuda, pero cada plazo cuenta por separado.

## Qué se notifica

Lo principal: qué ha pasado y cuándo, clasificación (clase y tipo), nivel de peligrosidad e
impacto, sistemas y servicios afectados, si hay datos personales, medidas tomadas,
normativa aplicable (ENS, RGPD, NIS, PIC) y contacto.

## Cómo se cierra

| Estado | Significa |
| --- | --- |
| **Abierto** | Desde que se notifica hasta que se cierra |
| **Cerrado (resuelto y con respuesta)** | El afectado lo ha resuelto y lo comunica |
| **Cerrado (resuelto y sin respuesta)** | Parece resuelto, pero el afectado no contesta |
| **Cerrado (sin resolución y con respuesta)** | No se ha podido solucionar, aunque el afectado colabora |
| **Cerrado (sin resolución y sin respuesta)** | Ni se resuelve ni contesta |
| **Cerrado (sin impacto)** | La detección era cierta, pero el organismo no es vulnerable |
| **Cerrado (falso positivo)** | La detección era errónea |

Si el afectado no responde, el CSIRT cierra el incidente pasado un plazo que depende del
nivel: 120 días (crítico), 90 (muy alto), 45 (alto), 30 (medio) y 21 (bajo).

## Resumen

Una guía común para todo el país. Se notifica una vez al CSIRT de referencia (INCIBE-CERT
privados, CCN-CERT sector público, ESPDEF-CERT defensa), que reparte a AEPD, CNPIC… Los
obligados notifican los niveles alto, muy alto y crítico, de inmediato y por escrito.

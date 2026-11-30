---
titulo: Plan de prevención y concienciación
descripcion: "Cómo se monta un plan de ciberseguridad para una organización: objetivos, medidas técnicas, organizativas y de concienciación, implantación por fases, indicadores y normativa."
tipo: concepto
asignaturas: [incidentes]
etiquetas: [plan de prevención, concienciación, medidas técnicas, medidas organizativas, indicadores, KPI, mejora continua, PDCA, RGPD, ENS, ISO 27001, NIST CSF, cultura de seguridad]
tema: incidentes/introduccion
orden: 7
actualizado: 2026-11-30
---

## Concepto

Un **plan de prevención y concienciación** organiza todo lo que una organización (una
empresa, un centro educativo) hace para **evitar incidentes** y estar preparada si
ocurren. Se apoya en tres pilares que trabajan juntos: **personas, procesos y
tecnología**.

## Objetivos

- **Reducir vulnerabilidades** con medidas técnicas y organizativas.
- **Concienciar** de los riesgos a todas las personas de la organización.
- **Definir cómo actuar** ante un incidente: a quién avisar y qué hacer.
- **Cumplir la normativa** y los estándares aplicables.
- Crear una **cultura de seguridad**: que todos se sientan responsables.

## Líneas de acción

### 1. Prevención técnica

| Medida | Por qué |
| --- | --- |
| [Política de contraseñas](../politica-de-contrasenas/) y MFA | Las credenciales son la entrada más usada |
| Actualizaciones y parches | Los atacantes explotan fallos ya conocidos |
| [Copias de seguridad](../copias-de-seguridad/) | Permiten recuperarse de un *ransomware* o un borrado |
| Seguridad de red: cortafuegos, segmentación, control de accesos | Limitan por dónde se entra y hasta dónde se llega |
| Antivirus/EDR y filtrado de correo | Paran mucho malware y phishing antes de llegar |

### 2. Prevención organizativa

| Medida | Por qué |
| --- | --- |
| **Políticas claras y comprensibles** | Que cada persona sepa qué está permitido y qué no |
| **[Clasificación de la información](../clasificacion-de-la-informacion/)** | Proteger más lo que más importa |
| **Protocolo de respuesta a incidentes** | Pasos definidos para reportar y actuar sin improvisar |
| **Roles y responsables** | Quién decide, quién actúa, quién comunica |
| Gestión de altas y bajas de personal | Quitar accesos en cuanto alguien se va |

### 3. Concienciación y formación

Campañas, simulacros de phishing, talleres y formación gamificada (detalle en [El factor
humano](../factor-humano/)).

## Implantación paso a paso

| Paso | Qué se hace |
| --- | --- |
| 1. **Diagnóstico** | Auditoría técnica, encuestas al personal y un simulacro inicial para saber de dónde se parte |
| 2. **Definición** | Objetivos, responsables, presupuesto y calendario |
| 3. **Ejecución por fases** | Un tema cada vez, por ejemplo: mes 1 contraseñas y MFA, mes 2 simulacro de phishing, mes 3 seguridad en móviles |
| 4. **Evaluación** | Medir con indicadores |
| 5. **Mejora continua** | Revisión al menos anual y tras cada incidente, para adaptarse a nuevas amenazas |

Es el ciclo **PDCA** (planificar, hacer, verificar, actuar) que usan las normas de gestión
como la ISO 27001.

## Indicadores

| Indicador | Qué mide |
| --- | --- |
| Nº de incidentes y su gravedad | Si el plan reduce los problemas |
| % que hace clic en el simulacro de phishing | Si la formación funciona (debe bajar) |
| % que **reporta** el simulacro | Si la gente avisa (debe subir) |
| Participación en las formaciones | Alcance del plan |
| Equipos con parches al día / con MFA | Cumplimiento de las medidas técnicas |
| Tiempo en detectar y responder | Preparación ante incidentes |

## Normativa y estándares

| Norma | Qué exige o aporta |
| --- | --- |
| **RGPD** y LOPDGDD | Proteger los datos personales; notificar las brechas a la AEPD en 72 horas |
| **ENS** | Medidas obligatorias para el sector público español y sus proveedores |
| **ISO/IEC 27001** | Sistema de gestión de la seguridad de la información, certificable |
| **NIST CSF** | Marco con seis funciones: gobernar, identificar, proteger, detectar, responder, recuperar ([NIST](../nist-y-nvd/)) |
| **NIS2** | Directiva europea para sectores esenciales: gestión de riesgos y notificación de incidentes |

## Beneficios

- Menos incidentes causados por errores humanos.
- Más confianza de clientes, alumnos o usuarios.
- Cumplimiento normativo (y menos riesgo de sanciones).
- Un cambio cultural: la seguridad es cosa de todos.

## Resumen

La ciberseguridad no es solo cortafuegos y antivirus: son personas, procesos y
tecnología. Un plan fija objetivos, combina medidas técnicas, organizativas y de
concienciación, se implanta por fases, se mide con indicadores y se revisa cada año.

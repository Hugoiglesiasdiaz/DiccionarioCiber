---
titulo: "Taxonomías comparadas: Guía Nacional, VERIS y ATT&CK"
descripcion: "Tres formas de clasificar un incidente con fines distintos: notificar (Guía Nacional), analizar el riesgo (VERIS y su modelo A4) y detectar (MITRE ATT&CK)."
tipo: concepto
asignaturas: [incidentes]
etiquetas: [taxonomía, VERIS, A4, actor, acción, activo, atributo, DBIR, Guía Nacional, MITRE ATT&CK, comparativa]
tema: incidentes/taxonomia
orden: 4
actualizado: 2026-11-30
---

## Concepto

No hay una taxonomía mejor que otra: cada una responde a una pregunta distinta.

| | [Guía Nacional](../taxonomia-de-incidentes/) | **VERIS** | [MITRE ATT&CK](../enisa-threat-landscape-y-mitre-attack/) |
| --- | --- | --- | --- |
| Pregunta | ¿Qué tipo de incidente es, para notificarlo? | ¿Qué pasó, por qué y a qué afectó? | ¿Qué técnica usó el atacante? |
| Qué clasifica | El incidente entero | Cada acción del incidente | Cada paso del atacante |
| Estructura | Clase → tipo | A4: actor, acción, activo, atributo | Táctica → técnica → subtécnica |
| Errores y desastres | Poco (mala configuración, interrupciones) | Sí | No: necesita un adversario |
| Seguridad física | Solo robo y sabotaje | Sí | No |
| Uso típico | Triaje en el SOC, notificar al CSIRT, estadística nacional | Análisis de riesgo, estadísticas de brechas | Ingeniería de detección, *threat hunting* |

## VERIS

**VERIS** (*Vocabulary for Event Recording and Incident Sharing*) es un vocabulario abierto
para describir incidentes de forma que se puedan comparar y sumar en estadísticas. Es la
base del informe anual **DBIR** de Verizon. Describe cada incidente con el modelo **A4**:

| A | Pregunta | Valores |
| --- | --- | --- |
| **Actor** | ¿Quién? | Externo, interno, socio |
| **Acción** | ¿Qué hizo? | Malware, *hacking*, social, uso indebido, físico, **error**, ambiental |
| **Activo** (*asset*) | ¿A qué afectó? | Servidor, equipo de usuario, red, personas, soportes |
| **Atributo** | ¿Qué propiedad perdió? | Confidencialidad, integridad, disponibilidad |

## Un caso que encaja mal

Un administrador deja por error un almacenamiento en la nube abierto a Internet con
documentos internos:

| Taxonomía | Cómo queda |
| --- | --- |
| VERIS | Encaja bien: actor interno → acción *Error* (mala configuración) → activo almacenamiento → atributo confidencialidad |
| Guía Nacional | Dudoso: *Vulnerable → servicio con acceso no deseado* si nadie lo ha descargado, o *Compromiso de la información → acceso no autorizado* si sí. Se pierde que fue un error humano |
| ATT&CK | No encaja: no hay atacante ni técnica |

## Resumen

Guía Nacional para notificar, VERIS para analizar causas y riesgo (actor, acción, activo,
atributo) y ATT&CK para detectar técnicas. Los errores humanos encajan bien en VERIS y mal
en las otras dos.

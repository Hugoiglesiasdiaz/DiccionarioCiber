---
titulo: MITRE
descripcion: "La organización detrás de CVE y CWE: qué es MITRE y qué mantiene (CVE, CWE, CAPEC, ATT&CK) y cómo se relaciona con el NIST."
tipo: concepto
asignaturas: [produccion, hacking, incidentes]
etiquetas: [MITRE, CVE, CWE, CAPEC, ATT&CK, tácticas, técnicas, NIST]
tema: produccion/nivel-seguridad
orden: 7
actualizado: 2026-11-30
---

## Concepto

**MITRE** (*The MITRE Corporation*) es una organización estadounidense sin ánimo de lucro
que gestiona centros de investigación financiados por el gobierno de EE. UU. En
ciberseguridad es conocida porque **mantiene varios catálogos públicos** que usa todo el
sector. No es una lista ni una norma: es quien está detrás.

## Qué mantiene

| Proyecto | Qué cataloga | Pregunta | Ejemplo |
| --- | --- | --- | --- |
| [**CVE**](../cve/) | Vulnerabilidades concretas | ¿Qué ha fallado y dónde? | `CVE-2019-0708` |
| [**CWE**](../cwe/) | Tipos de debilidad del software | ¿Por qué ocurre? | `CWE-89` inyección SQL |
| **CAPEC** | Patrones de ataque | ¿Cómo se ataca una debilidad? | `CAPEC-66` inyección SQL |
| **ATT&CK** | Tácticas y técnicas de atacantes reales | ¿Qué hace el atacante una vez dentro? | `T1059` intérprete de comandos |

Están enlazados: un CVE se asocia a un CWE, un CWE a los patrones CAPEC que lo explotan,
y ATT&CK describe el comportamiento del atacante en cada fase.

## MITRE y NIST

Se confunden porque trabajan juntos, pero hacen cosas distintas:

| | MITRE | [NIST](../nist-y-nvd/) |
| --- | --- | --- |
| Qué es | Organización sin ánimo de lucro | Instituto del gobierno de EE. UU. |
| Con los CVE | Gestiona el programa y asigna identificadores | Mantiene la NVD, que amplía cada CVE con CVSS, CWE y CPE |
| Además | CWE, CAPEC, ATT&CK | Normas y marcos (SP 800, CSF) |

## Resumen

MITRE mantiene CVE, CWE, CAPEC y ATT&CK. El NIST no asigna los CVE: los amplía en la
NVD y publica marcos de gestión del riesgo.

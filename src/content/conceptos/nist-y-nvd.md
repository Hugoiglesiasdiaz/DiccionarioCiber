---
titulo: NIST y la NVD
descripcion: "Qué es el NIST, sus publicaciones de seguridad (SP 800-37, SP 800-53, Cybersecurity Framework) y la NVD, la base de datos que amplía cada CVE con CVSS, CWE y CPE."
tipo: concepto
asignaturas: [produccion, hacking]
etiquetas: [NIST, NVD, National Vulnerability Database, SP 800-37, SP 800-53, RMF, Cybersecurity Framework, CSF, CPE, CVSS, CVE]
tema: produccion/nivel-seguridad
orden: 5
actualizado: 2026-11-30
---

## Concepto

El **NIST** (*National Institute of Standards and Technology*) es un instituto del
gobierno de EE. UU. que define estándares técnicos. En ciberseguridad aporta dos cosas
distintas:

1. **Publicaciones y marcos** para gestionar la seguridad y el riesgo.
2. La **NVD**, una base de datos de vulnerabilidades basada en los CVE.

> [!NOTE] Lo que no es
> El NIST no asigna los CVE: eso lo hacen MITRE y las CNA ([CVE](../cve/)). Tampoco
> mantiene CVSS, que es del FIRST: la NVD lo **usa** para puntuar.

## Publicaciones y marcos

| Documento | Qué es |
| --- | --- |
| **SP 800-37** | *Risk Management Framework* (RMF): los pasos para gestionar el riesgo de un sistema: preparar, categorizar, seleccionar controles, implantarlos, evaluarlos, autorizar y monitorizar |
| **SP 800-53** | Catálogo de controles de seguridad y privacidad para elegir en el RMF |
| **SP 800-30** | Guía para hacer evaluaciones de riesgo |
| **SP 800-61** | Gestión de incidentes |
| **Cybersecurity Framework (CSF 2.0)** | Marco general para cualquier organización, con seis funciones: gobernar, identificar, proteger, detectar, responder y recuperar |

Son públicas y gratuitas, y se usan fuera de EE. UU. como referencia, igual que la ISO
27001 o el ENS en España ([Nivel de seguridad de una
aplicación](../nivel-de-seguridad-de-una-aplicacion/)).

## La NVD

La **NVD** (*National Vulnerability Database*,
[nvd.nist.gov](https://nvd.nist.gov)) toma cada CVE publicado y lo **enriquece**:

| Añade | Para qué |
| --- | --- |
| **Puntuación [CVSS](../cvss/)** y su vector | Saber lo grave que es |
| **CWE** asociado | Saber el tipo de error ([CWE](../cwe/)) |
| **CPE** (*Common Platform Enumeration*) | Lista normalizada de productos y versiones afectados, para que los escáneres la crucen con un inventario |
| Referencias clasificadas | Parche, aviso del fabricante, *exploit* |

Ejemplo de un CPE, que identifica un producto y versión exactos:

```text
cpe:2.3:a:openbsd:openssh:9.7:p1:*:*:*:*:*:*
         │  │       │       │
         │  │       │       └── versión
         │  │       └────────── producto
         │  └────────────────── fabricante
         └───────────────────── a = aplicación, o = sistema operativo, h = hardware
```

Gracias a CPE, un escáner que detecta "OpenSSH 9.7p1" puede listar automáticamente sus
CVE.

> [!TIP]
> El análisis de la NVD puede tardar días o semanas tras publicarse el CVE. Si la NVD aún
> no tiene nota, consulta el aviso del fabricante o la puntuación que da la propia CNA.

## Resumen

NIST es un instituto de normas. Publica marcos como el RMF (SP 800-37) o el CSF, y
mantiene la NVD, que coge cada CVE y le añade CVSS, CWE y CPE.

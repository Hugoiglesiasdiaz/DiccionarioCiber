---
titulo: CVE (Common Vulnerabilities and Exposures)
descripcion: "La lista pública de vulnerabilidades conocidas: formato del CVE-ID, quién los asigna, qué información tiene cada uno, dónde buscarlos y ejemplos famosos."
tipo: concepto
asignaturas: [produccion, hacking, incidentes]
etiquetas: [CVE, CVE-ID, MITRE, CNA, CISA, vulnerabilidad, exploit, BlueKeep, regreSSHion, CVE-2024-6387, CVE-2019-0708, Exploit-DB]
tema: produccion/nivel-seguridad
orden: 4
actualizado: 2026-11-30
---

## Concepto

**CVE** (*Common Vulnerabilities and Exposures*) es la lista pública e internacional de
**vulnerabilidades concretas** ya conocidas en productos concretos. A cada una le da un
**identificador único**, para que fabricantes, escáneres, investigadores y clientes
hablen de lo mismo sin ambigüedad.

- La gestiona **MITRE** desde 1999 en [cve.org](https://www.cve.org) (antes
  cve.mitre.org).
- El programa lo financia la agencia de ciberseguridad de EE. UU. (**CISA**). El
  **NIST** no lo gestiona, pero mantiene la [NVD](../nist-y-nvd/), que amplía cada CVE.

> [!NOTE] Diferencia con CWE
> CVE dice **qué ha fallado y dónde** (un caso real). [CWE](../cwe/) dice **por qué**
> (el tipo de error). Un CVE se asocia a uno o varios CWE.

## El identificador

```text
CVE-2024-6387
│   │    └── número de secuencia: 4 dígitos o más
│   └─────── año en que se asignó (no siempre el del descubrimiento)
└─────────── prefijo
```

Lo asignan las **CNA** (*CVE Numbering Authorities*): MITRE y cientos de organizaciones
autorizadas, como los grandes fabricantes (Microsoft, Google, Red Hat), equipos de
respuesta o empresas de seguridad. En España, por ejemplo, el INCIBE-CERT es CNA.

## Qué contiene cada CVE

| Campo | Contenido |
| --- | --- |
| **Descripción** | Qué es la vulnerabilidad y cómo se aprovecha |
| **Producto y versiones** | Qué software y qué versiones están afectados |
| **Solución** | Parche, versión corregida o configuración que lo evita |
| **Referencias** | Avisos del fabricante, artículos, pruebas de concepto, *exploits* |

La **gravedad** (CVSS), el **CWE** y la lista detallada de productos los añade la NVD.

## Ejemplos conocidos

| CVE | Producto | Qué permite |
| --- | --- | --- |
| **CVE-2024-6387** (*regreSSHion*) | Servidor OpenSSH en Linux | Ejecución remota de código como root, sin autenticación |
| **CVE-2019-0708** (*BlueKeep*) | Escritorio remoto (RDP) de Windows antiguos | Ejecución remota sin autenticación, propagable como un gusano |
| **CVE-2020-0601** (*CurveBall*) | CryptoAPI de Windows 10 | Falsificar certificados y firmas de código |
| **CVE-2017-7269** | IIS 6.0 (Windows Server 2003) | Ejecución remota por un desbordamiento de búfer en WebDAV |

## Dónde buscarlos

| Sitio | Para qué |
| --- | --- |
| [cve.org](https://www.cve.org) | El registro oficial |
| [nvd.nist.gov](https://nvd.nist.gov) | Nota CVSS, CWE y productos afectados |
| Avisos del fabricante | La solución exacta y los parches |
| [Exploit-DB](https://www.exploit-db.com) | *Exploits* públicos ya publicados para un CVE |
| Catálogo KEV de CISA | Los CVE que se están explotando de verdad |

Herramientas como [Shodan](../../herramientas/shodan/) o los escáneres de
vulnerabilidades relacionan las versiones que detectan con sus CVE.

> [!WARNING]
> Que un CVE tenga *exploit* público solo significa que cualquiera puede usarlo, lo que
> aumenta la prioridad de parchear. Usarlo contra sistemas ajenos sin autorización es
> delito ([Delitos informáticos](../delitos-informaticos-codigo-penal/)).

## Resumen

CVE da un nombre único a cada vulnerabilidad pública: `CVE-año-número`. Lo asignan las
CNA y lo mantiene MITRE. Cada uno tiene descripción, versiones afectadas, solución y
referencias. Gravedad y CWE, en la NVD.

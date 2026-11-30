---
titulo: Fuentes abiertas para el desarrollo seguro
descripcion: "CWE, CVE, NVD, CVSS, OWASP Top Ten, NIST y MITRE: qué es cada uno, quién lo mantiene, en qué se diferencian y cómo se usan juntos, con un ejemplo de inyección SQL."
tipo: concepto
asignaturas: [produccion, hacking]
etiquetas: [fuentes abiertas, CWE, CVE, NVD, CVSS, OWASP, NIST, MITRE, OSINT, diferencias, desarrollo seguro, inyección SQL]
tema: produccion/nivel-seguridad
orden: 2
actualizado: 2026-11-30
---

## Concepto

Las **fuentes abiertas** son repositorios públicos que recopilan y clasifican
debilidades, vulnerabilidades y riesgos detectados en todo el mundo. Sirven para:

- aprender de vulnerabilidades ya conocidas,
- aplicar buenas prácticas,
- no repetir errores que otros ya cometieron.

Hay dos vertientes:

1. **Fuentes sobre amenazas conocidas**: CWE, CVE, OWASP Top Ten. Son las de esta nota.
2. **Aplicaciones y fragmentos de código abierto** que se reutilizan.

A veces se las llama herramientas **OSINT** (*Open Source Intelligence*, inteligencia de
fuentes abiertas), porque son información pública ([OSINT](../osint/)).

## Qué es cada una

| Sigla | Qué es | Responde a | Quién la mantiene | Identificador |
| --- | --- | --- | --- | --- |
| [**CWE**](../cwe/) | Catálogo de **tipos de debilidad** (errores de diseño o programación) | ¿**Por qué** ocurre? | MITRE | `CWE-89` |
| [**CVE**](../cve/) | Lista de **vulnerabilidades concretas** en productos concretos | ¿**Qué** ha fallado y dónde? | MITRE (programa financiado por CISA) | `CVE-2024-6387` |
| [**NVD**](../nist-y-nvd/) | Base de datos que **amplía cada CVE** con gravedad, CWE y productos afectados | ¿Cómo de grave es y a qué afecta? | NIST | Usa el CVE-ID |
| [**CVSS**](../cvss/) | Sistema para **puntuar la gravedad** de 0 a 10 | ¿Cuánto urge? | FIRST | `9.8` + vector |
| [**OWASP Top Ten**](../owasp-top-ten/) | Los **10 riesgos** más críticos en aplicaciones web, agrupados y priorizados | ¿Por **dónde** empiezo? | OWASP | `A03:2021` |
| [**NIST**](../nist-y-nvd/) | Instituto de EE. UU. que publica **normas y guías** y mantiene la NVD | ¿Cómo gestiono el riesgo? | Gobierno de EE. UU. | `SP 800-37` |
| [**MITRE**](../mitre/) | Organización sin ánimo de lucro que **mantiene** CVE, CWE y ATT&CK | — | — | — |

Las diferencias clave:

- **CWE vs CVE**: CWE es el **tipo** de error; CVE es un **caso real** de ese error en un
  producto y versión. Muchos CVE distintos comparten el mismo CWE.
- **CVE vs NVD**: el CVE es el identificador y una descripción breve. La NVD es una base
  de datos aparte que añade la nota CVSS, el CWE asociado y la lista de productos.
- **CVSS vs riesgo**: CVSS mide la gravedad técnica de la vulnerabilidad, no el riesgo
  para tu organización, que depende también del valor del activo.
- **OWASP Top Ten vs CWE**: el Top Ten no es un catálogo, sino una lista corta de
  **categorías** de riesgo. Cada categoría agrupa varios CWE.
- **NIST y MITRE** no son listas: son las **organizaciones** que están detrás de varias de
  ellas.

## Cómo se usan juntas

```text
CWE            describe las causas técnicas           → qué puede fallar (teoría)
 ↓
CVE (+ NVD)    documenta las vulnerabilidades reales   → qué ha fallado (práctica)
 ↓
OWASP Top Ten  agrupa y prioriza los riesgos            → qué atacar primero
```

¿Por qué CWE va antes que CVE? Porque primero hay que saber **qué tipos de fallo buscar**
y cómo clasificarlos; después se buscan los casos concretos. Por ejemplo, ante un
servidor con Windows Server 2003 expuesto:

- **CWE** dice que un sistema así puede tener ejecución remota, desbordamientos de
  búfer o componentes obsoletos.
- **CVE** dice que existe CVE-2017-7269, que afecta exactamente a su versión de IIS.

Las CWE preparan para entender y clasificar; los CVE permiten actuar.

## Ejemplo: un login vulnerable

Una aplicación de prácticas tiene un formulario de login. Si en el usuario se escribe:

```text
' OR 1=1 --
```

entra sin contraseña, porque construye la consulta concatenando lo que escribe el usuario:

```sql
SELECT * FROM usuarios WHERE nombre = 'INPUT_DEL_USUARIO';
-- con la entrada anterior queda:
SELECT * FROM usuarios WHERE nombre = '' OR 1=1 --';
```

| Paso | Fuente | Clasificación |
| --- | --- | --- |
| 1. Causa técnica | CWE | **CWE-89**: inyección SQL. No se valida ni se escapa la entrada |
| 2. Categoría de riesgo | OWASP Top Ten | **A03:2021 Injection** |
| 3. Vulnerabilidad concreta | CVE | Solo si el fallo está en un producto publicado. Una aplicación propia no tiene CVE: se documenta con el CWE |
| 4. Gravedad | CVSS | Se puntúa con el vector, por ejemplo acceso por red sin autenticación |

La corrección es usar **consultas parametrizadas**:

```java
PreparedStatement ps = con.prepareStatement("SELECT * FROM usuarios WHERE nombre = ?");
ps.setString(1, nombre);
```

## Resumen

CWE es el tipo de error, CVE el caso real, la NVD lo amplía con su nota CVSS y OWASP
Top Ten prioriza los riesgos. NIST y MITRE son las organizaciones que mantienen buena
parte de todo esto.

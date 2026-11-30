---
titulo: CWE (Common Weakness Enumeration)
descripcion: "El catálogo de MITRE de tipos de debilidades de software: qué contiene cada ficha, cómo se organiza, el CWE Top 25 y ejemplos como CWE-79, CWE-89, CWE-321 o CWE-927."
tipo: concepto
asignaturas: [produccion, hacking]
etiquetas: [CWE, Common Weakness Enumeration, MITRE, debilidad, CWE Top 25, CWE-79, CWE-89, CWE-190, CWE-321, CWE-473, CWE-927, XSS]
tema: produccion/nivel-seguridad
orden: 3
actualizado: 2026-11-30
---

## Concepto

**CWE** (*Common Weakness Enumeration*) es un catálogo que clasifica los **tipos de
debilidad**: errores de diseño o de programación que pueden acabar siendo
vulnerabilidades. Lo mantiene **MITRE**, la misma organización del CVE, y se consulta en
[cwe.mitre.org](https://cwe.mitre.org).

No habla de un producto concreto, sino del **patrón** del error. Responde a **por qué**
ocurre una vulnerabilidad, para poder evitarla antes de que llegue a producción.

> [!NOTE] Diferencia con CVE
> CWE-89 es "inyección SQL" en general. Cada inyección SQL real encontrada en un producto
> concreto recibe su propio [CVE](../cve/), y la NVD la asocia a CWE-89. Comparativa
> completa en [Fuentes abiertas](../fuentes-abiertas-desarrollo-seguro/).

## Qué tiene cada ficha

Cada debilidad tiene un identificador `CWE-n` y una ficha con:

| Apartado | Contenido |
| --- | --- |
| **Descripción** | Qué es la debilidad y en qué contexto aparece |
| **Plataformas afectadas** | Lenguajes, tecnologías o sistemas donde es probable |
| **Consecuencias** | Qué se pierde si se explota: confidencialidad, integridad, ejecución de código… |
| **Ejemplos** | Código con el error y su versión corregida |
| **Mitigaciones** | Cómo evitarla o reducirla, por fase (diseño, implementación…) |
| **Relaciones** | Debilidades padre e hijas, y CVE de ejemplo |

## Cómo se organiza

Las debilidades forman una jerarquía de lo general a lo concreto: **pilar** → **clase**
→ **base** → **variante**. Por ejemplo, CWE-89 (inyección SQL) es una base dentro de
CWE-74 (inyección en general).

También hay **vistas** y **categorías**, que agrupan debilidades para un fin (por ejemplo,
la vista del CWE Top 25 de un año). Estas agrupaciones llevan la nota *Usage:
PROHIBITED*: sirven para navegar, pero **no** para clasificar una vulnerabilidad real,
que siempre se asocia a una debilidad base o variante.

## CWE Top 25

Cada año MITRE publica las **25 debilidades más peligrosas**, calculadas con los CVE
reales de ese año. Algunas que se repiten siempre:

| CWE | Debilidad |
| --- | --- |
| CWE-79 | *Cross-Site Scripting* (XSS) |
| CWE-787 / 125 | Escritura / lectura fuera de límites de memoria |
| CWE-89 | Inyección SQL |
| CWE-78 | Inyección de comandos del sistema operativo |
| CWE-20 | Validación de entrada incorrecta |
| CWE-22 | *Path traversal* (salir del directorio permitido con `../`) |
| CWE-352 | *Cross-Site Request Forgery* (CSRF) |
| CWE-434 | Subida de ficheros de tipo peligroso sin restricción |
| CWE-862 / 287 | Falta de autorización / autenticación incorrecta |
| CWE-502 | Deserialización de datos no confiables |
| CWE-190 | Desbordamiento de enteros |
| CWE-798 | Credenciales escritas en el código |
| CWE-918 | *Server-Side Request Forgery* (SSRF) |

## Ejemplos explicados

### CWE-79: Cross-Site Scripting

La aplicación inserta en la página lo que escribe un usuario sin validarlo ni escaparlo,
y un atacante mete un script que se ejecuta en el navegador de otros.

- **Afecta a**: HTML, JavaScript, PHP, Python… cualquier web.
- **Consecuencias**: robo de cookies, secuestro de sesión, cambio del contenido.
- **Mitigación**: validar la entrada y **codificar la salida** según dónde se inserte
  (HTML, atributo, JavaScript).

### CWE-321: clave criptográfica en el código

La clave está escrita en el código fuente. Quien acceda al repositorio o haga ingeniería
inversa del programa la obtiene y puede descifrar datos o suplantar al sistema.

- **Consecuencias**: exposición de datos cifrados, autenticación comprometida.
- **Mitigación**: almacenes de claves (Azure Key Vault, HSM, Android Keystore), ningún
  secreto en el código ni en repositorios, y **rotación** periódica de claves y tokens.

### CWE-473: modificación externa de variables en PHP

Las variables internas de un script PHP se pueden sobrescribir desde parámetros GET o
POST (era el caso de la antigua opción `register_globals`).

- **Consecuencias**: saltarse la autenticación, alterar la lógica, inyectar comandos.
- **Mitigación**: desactivar `register_globals` en PHP antiguo, validar todas las
  entradas y usar *frameworks* que gestionen las variables.

### CWE-927: intent implícito en Android

Una app envía datos sensibles con un *intent* **implícito** (sin destinatario concreto),
y cualquier otra app instalada puede recibirlos.

- **Consecuencias**: filtración de datos privados, espionaje entre apps.
- **Mitigación**: usar *intents* **explícitos**, limitar permisos y cifrar lo que se envía.

## Resumen

CWE clasifica las causas, no los casos: es el diccionario de los errores que producen
vulnerabilidades. Cada ficha explica el error, su impacto y cómo evitarlo. Conocerlas es
la base para programar sin repetirlas.

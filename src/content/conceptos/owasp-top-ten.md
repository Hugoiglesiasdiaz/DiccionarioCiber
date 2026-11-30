---
titulo: OWASP Top Ten
descripcion: "La lista de OWASP con los 10 riesgos más críticos en aplicaciones web: la edición 2021 explicada, los cambios desde 2017 y el OWASP Mobile Top 10."
tipo: concepto
asignaturas: [produccion, hacking]
etiquetas: [OWASP, OWASP Top 10, Top Ten, Mobile Top 10, control de acceso, criptografía, inyección, diseño inseguro, SSRF, aplicaciones web]
tema: produccion/nivel-seguridad
orden: 6
actualizado: 2026-11-30
---

## Concepto

**OWASP** (*Open Worldwide Application Security Project*, antes *Open Web…*) es una
fundación sin ánimo de lucro y una comunidad abierta que trabaja por la seguridad del
software. Su proyecto más conocido es el **OWASP Top Ten**: la lista de los **10 riesgos
más críticos** en aplicaciones web.

- Se actualiza cada 3 o 4 años con datos de vulnerabilidades reales y encuestas.
- No es un catálogo exhaustivo: cada categoría agrupa varios [CWE](../cwe/).
- Sirve para **concienciar** y para **priorizar**: por dónde empezar a proteger y a
  auditar.

Otros proyectos de OWASP: **ASVS** (requisitos de verificación), la guía de pruebas
(**WSTG**), **ZAP** (escáner web) y aplicaciones vulnerables para practicar, como **Juice
Shop**.

## OWASP Top Ten 2021

| Código | Riesgo | En qué consiste |
| --- | --- | --- |
| **A01** | *Broken Access Control* | El control de acceso falla: un usuario ve o modifica lo que no es suyo cambiando un ID en la URL o un parámetro |
| **A02** | *Cryptographic Failures* | Datos sensibles (contraseñas, tarjetas, datos médicos) sin cifrar o con algoritmos débiles que caen por fuerza bruta |
| **A03** | *Injection* | Parámetros de entrada sin validar que acaban ejecutándose: SQL, NoSQL, comandos… Desde 2021 incluye XSS |
| **A04** | *Insecure Design* | El código puede estar bien, pero el diseño no prevé el abuso. Ej.: bots que compran todo el stock para revenderlo |
| **A05** | *Security Misconfiguration* | Configuraciones por defecto, servicios innecesarios, errores que muestran demasiado |
| **A06** | *Vulnerable and Outdated Components* | Librerías o servidores con [CVE](../cve/) conocidos sin actualizar |
| **A07** | *Identification and Authentication Failures* | Contraseñas débiles permitidas, sin protección contra fuerza bruta, sesiones mal gestionadas |
| **A08** | *Software and Data Integrity Failures* | Actualizaciones o dependencias sin verificar su integridad, deserialización insegura |
| **A09** | *Security Logging and Monitoring Failures* | No se registra ni se vigila: los ataques pasan sin detectarse |
| **A10** | *Server-Side Request Forgery* (SSRF) | El servidor hace peticiones a una URL que controla el atacante, por ejemplo hacia la red interna |

## Cambios de 2017 a 2021

| 2017 | 2021 |
| --- | --- |
| A1 Inyección | Baja a **A03**, y absorbe el XSS (antes A7) |
| A2 Pérdida de autenticación | Baja a **A07** |
| A3 Exposición de datos sensibles | Pasa a **A02** *Cryptographic Failures*, centrado en la causa |
| A4 Entidades externas XML (XXE) | Se integra en **A05** (configuración) |
| A5 Pérdida de control de acceso | Sube a **A01**: el más frecuente |
| A6 Configuración incorrecta | **A05** |
| A8 Deserialización insegura | Se integra en **A08** (integridad) |
| A9 Componentes con vulnerabilidades conocidas | **A06** |
| A10 Registro y monitorización insuficientes | **A09** |
| — | Nuevas: **A04** *Insecure Design*, **A08** y **A10** SSRF |

> [!NOTE]
> En 2025 OWASP publicó una edición nueva. El material del curso usa la de 2021, que es
> la que se cita en esta nota.

## OWASP Mobile Top 10

Lista equivalente para **apps móviles** (Android e iOS), con riesgos propios del móvil:
permisos, almacenamiento local, sensores, redes inseguras o API del sistema. Edición
2024:

| Código | Riesgo |
| --- | --- |
| M1 | Uso inadecuado de credenciales (claves en la app) |
| M2 | Seguridad insuficiente de la cadena de suministro |
| M3 | Autenticación y autorización inseguras |
| M4 | Validación insuficiente de entradas y salidas |
| M5 | Comunicación insegura |
| M6 | Controles de privacidad inadecuados |
| M7 | Protección insuficiente del binario (ingeniería inversa) |
| M8 | Configuración de seguridad incorrecta |
| M9 | Almacenamiento de datos inseguro |
| M10 | Criptografía insuficiente |

Cada categoría, tanto en web como en móvil, trae su descripción, ejemplos de ataque,
consecuencias y medidas de protección.

## Resumen

OWASP Top Ten: los 10 riesgos web más críticos, en 2021 encabezados por el control de
acceso roto, los fallos criptográficos y la inyección. Prioriza, no cataloga: el detalle
técnico está en los CWE que agrupa cada categoría.

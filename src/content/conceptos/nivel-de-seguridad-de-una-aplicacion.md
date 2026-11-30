---
titulo: Nivel de seguridad de una aplicación
descripcion: "Por qué cada aplicación necesita un nivel de seguridad distinto, de qué depende (activos, datos, infraestructura, riesgo) y qué marcos se usan para fijarlo."
tipo: concepto
asignaturas: [produccion]
etiquetas: [nivel de seguridad, riesgo, activos, ISO 27001, NIST SP 800-37, ENS, ASVS, sistemas obsoletos, fin de soporte]
tema: produccion/nivel-seguridad
orden: 1
actualizado: 2026-11-30
---

## Concepto

No todas las aplicaciones necesitan la misma protección. Una web de recetas y la
historia clínica de un hospital no se protegen igual. **Determinar el nivel de seguridad
requerido** es decidir, y poder **justificar**, cuánta seguridad necesita una aplicación
según lo que maneja y lo que pasaría si fallara.

Toda aplicación tiene dos caras:

- **La técnica**: código, API, servidores, bases de datos.
- **La que no se ve**: el valor que tiene, el riesgo que supone y la responsabilidad
  legal de quien la explota.

## La seguridad es un proceso

No basta con aplicar medidas una vez. Hay que mantenerlas en el tiempo:

- **Actualizar** el software y aplicar parches.
- Hacer **pruebas** periódicas, incluidas las de intrusión
  ([Fases de una auditoría](../fases-de-una-auditoria/)).
- **Monitorizar** los sistemas y revisar las configuraciones.

## De qué depende el nivel

| Factor | Pregunta | Ejemplo de nivel alto |
| --- | --- | --- |
| **Activos y datos** | ¿Qué maneja? | Datos personales o sensibles: salud, finanzas, identidad |
| **Infraestructura** | ¿Dónde y para qué se usa? | Infraestructuras críticas: energía, transporte, sanidad |
| **Exposición** | ¿Quién puede llegar a ella? | Publicada en Internet, sin VPN |
| **Ley** | ¿Qué exige la normativa? | RGPD, ENS en el sector público |
| **Impacto** | ¿Qué pasa si falla? | Afecta a la sociedad, no solo a la empresa |

Todo se resume en una **evaluación del riesgo**: qué puede fallar, qué impacto tendría y
qué medidas lo reducen ([Riesgo y vulnerabilidad](../riesgo-y-vulnerabilidad/)). Así la
protección es proporcionada: ni insuficiente ni un gasto inútil.

## Marcos de referencia

Para no decidirlo "a ojo" se usa una metodología reconocida, que traduce los riesgos en
**requisitos y controles verificables**:

| Marco | De quién | Para qué |
| --- | --- | --- |
| **ISO/IEC 27001** | ISO, internacional | Sistema de gestión de la seguridad de la información (SGSI), certificable |
| **NIST SP 800-37** | [NIST](../nist-y-nvd/), EE. UU. | Marco de gestión del riesgo (RMF) de un sistema |
| **ENS** | España (sector público y sus proveedores) | Categoriza los sistemas en nivel bajo, medio o alto |
| **OWASP ASVS** | [OWASP](../owasp-top-ten/) | Lista de requisitos de seguridad que debe cumplir una aplicación, en tres niveles |

## Un ejemplo de lo que pasa sin hacerlo

En [Shodan](../../herramientas/shodan/) basta un filtro por sistema operativo y país
(`os:"Windows Server 2003" country:ES`) para encontrar servidores con sistemas **sin
soporte desde 2015**, con escritorio remoto, SQL Server o servidores web expuestos.
Shodan muestra junto a cada uno las vulnerabilidades conocidas de esas versiones, como
**CVE-2017-7269**, una ejecución remota de código en IIS 6.0 sin autenticación.

Si se encuentra en un minuto, un atacante también. Detrás suele haber organizaciones
que:

- no saben qué activos tienen expuestos ni qué software ejecutan,
- no han clasificado ni valorado su riesgo,
- han mantenido en producción algo que ya no se puede proteger.

> [!TIP] Las preguntas de siempre
> ¿Qué activos protejo? ¿Qué pasaría si se vieran comprometidos? ¿Los controles son
> adecuados a su valor y criticidad? ¿Qué nivel de riesgo estoy dispuesto a aceptar?

## Cómo se determina

El tema se apoya en tres bloques:

1. **[Fuentes abiertas](../fuentes-abiertas-desarrollo-seguro/)** para conocer las
   debilidades y vulnerabilidades: [CWE](../cwe/), [CVE](../cve/), la
   [NVD del NIST](../nist-y-nvd/) y el [OWASP Top Ten](../owasp-top-ten/).
2. **Requisitos según el nivel** de la normativa: ENS y la guía CCN-STIC 803.
3. **Comprobaciones a nivel de aplicación** con OWASP ASVS.

## Resumen

El nivel de seguridad depende de los datos, la infraestructura, la exposición, la ley y
el impacto, y sale de evaluar el riesgo con un marco reconocido. La seguridad no se
aplica una vez: se mantiene.

---
titulo: Peligrosidad, impacto y prioridad
descripcion: "Los dos indicadores de la Guía Nacional para valorar un incidente: nivel de peligrosidad según su tipo y nivel de impacto según sus consecuencias, y cómo marcan la prioridad."
tipo: concepto
asignaturas: [incidentes]
etiquetas: [peligrosidad, impacto, prioridad, crítico, muy alto, alto, medio, bajo, sin impacto, Guía Nacional, priorización, triaje]
tema: incidentes/taxonomia
orden: 2
actualizado: 2026-11-30
---

## Concepto

Clasificar dice **qué** es un incidente ([Taxonomía](../taxonomia-de-incidentes/)). Para
saber **cuánto importa**, la Guía Nacional usa dos indicadores:

| Indicador | Mide | Se sabe |
| --- | --- | --- |
| **Peligrosidad** | La amenaza **potencial** según el **tipo** de incidente | Nada más clasificarlo |
| **Impacto** | Las **consecuencias reales** en la organización | A medida que se investiga |

Los dos tienen los mismos niveles: **crítico, muy alto, alto, medio, bajo** (el impacto
añade **sin impacto**).

## Nivel de peligrosidad

Va ligado al tipo de incidente:

| Nivel | Tipos de incidente |
| --- | --- |
| **Crítico** | APT |
| **Muy alto** | Distribución de malware · Configuración de malware · Robo · Sabotaje · Interrupciones |
| **Alto** | Pornografía infantil o contenido violento · Sistema infectado · Servidor C&C · Compromiso de aplicaciones · Compromiso de cuentas con privilegios · Ataque desconocido · DoS · DDoS · Acceso, modificación no autorizada o pérdida de datos · Phishing |
| **Medio** | Delito de odio · Ingeniería social · Explotación de vulnerabilidades conocidas · Intento de acceso con vulneración de credenciales · Compromiso de cuentas sin privilegios · Mala configuración · Uso no autorizado de recursos · Derechos de autor · Suplantación · Toda la clase Vulnerable |
| **Bajo** | Spam · Escaneo de redes · Análisis de paquetes · Otros |

## Nivel de impacto

Se valora con criterios como el porcentaje de sistemas afectados, cuánto tiempo y a
cuántos usuarios afecta la interrupción, el esfuerzo para resolverlo, las pérdidas
económicas, la extensión geográfica y el daño a la reputación. Resumido:

| Nivel | Ejemplos de criterio |
| --- | --- |
| **Crítico** | Afecta a la seguridad nacional, a una infraestructura crítica o a más del 90 % de los sistemas; servicio caído más de 24 h para más de la mitad de usuarios |
| **Muy alto** | Afecta a un servicio esencial o a más del 75 % de los sistemas; caída de más de 8 h para más del 35 % de usuarios |
| **Alto** | Más del 50 % de los sistemas; caída de más de 1 h para más del 10 % de usuarios; daño reputacional con eco en medios |
| **Medio** | Más del 20 % de los sistemas; afecta a más del 5 % de usuarios; 1 a 5 jornadas para resolverlo |
| **Bajo** | Afecta a los sistemas o interrumpe un servicio, pero se resuelve en menos de una jornada |
| **Sin impacto** | No hay impacto apreciable |

## Prioridad

Con peligrosidad e impacto se decide la **prioridad de resolución**: qué incidente se
atiende primero cuando hay varios a la vez. En el temario se usan cuatro niveles:

| Prioridad | Cuándo |
| --- | --- |
| **Emergencia** | Peligrosidad o impacto crítico: se atiende de inmediato |
| **Alta** | Muy alto o alto |
| **Normal** | Medio |
| **Baja** | Bajo o sin impacto |

Un spam (peligrosidad baja) que no afecta a nadie espera; un *ransomware* en un servidor
(alto) que tiene parada a media empresa (impacto muy alto) va primero.

> [!TIP]
> La peligrosidad sirve para la primera decisión, en minutos. El impacto se revisa
> durante la gestión y puede subir la prioridad: si un incidente "medio" resulta afectar a
> la mitad de la plantilla, cambia de nivel.

## Resumen

Peligrosidad = lo grave que es el tipo de incidente (crítico a bajo). Impacto = lo que ha
causado de verdad (crítico a sin impacto). Con los dos se decide la prioridad y si hay
que [notificarlo](../guia-nacional-de-notificacion/).

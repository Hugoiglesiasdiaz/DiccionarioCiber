---
titulo: Equipos rojo, azul y purple
descripcion: "Quién ataca y quién defiende: pentest frente a red team, el equipo azul y el purple team, donde cada ataque acaba convertido en una regla de detección."
tipo: concepto
asignaturas: [incidentes, hacking]
etiquetas: [red team, blue team, purple team, equipo rojo, equipo azul, pentest, SOC, detección, eJPT, eCPPT, BTL1]
tema: incidentes/taxonomia
orden: 6
actualizado: 2026-11-30
---

## Concepto

| Equipo | Papel | Ejemplos de trabajo |
| --- | --- | --- |
| **Rojo** | Ataca, con autorización, para poner a prueba las defensas | Pentest, red team, ingeniería social |
| **Azul** | Defiende: detecta y responde | [SOC](../soc/), respuesta a incidentes, bastionado |
| **Purple** | Rojo y azul trabajando juntos | Ensayar una técnica y ajustar la detección hasta verla |

El [hacking ético](../hacking-etico/) está en el lado rojo. Este módulo está en el azul:
ver el ataque, entenderlo y gestionarlo.

## Pentest no es red team

| | Pentest | Red team |
| --- | --- | --- |
| Objetivo | Encontrar el **máximo de fallos** | Alcanzar una **meta concreta** (por ejemplo, llegar a las nóminas) |
| Forma | Alcance acotado; el equipo de TI lo sabe | Sigiloso, como un atacante real |
| Incluye | Sobre todo explotación técnica | Técnica, phishing, acceso físico, ingeniería social |
| Qué mide | Cuántas vulnerabilidades hay | Si el equipo azul **detecta y responde** |

## Purple team

Cada ataque acaba en una regla de detección:

```text
1. El rojo ejecuta una técnica  →  2. El azul mira qué rastro deja en los logs
→  3. Escribe o ajusta la regla en el SIEM  →  4. La etiqueta con su técnica ATT&CK
```

Lo que hoy pasa desapercibido, mañana salta como alerta. Ver el caso [Detectar fuerza
bruta SSH con Wazuh](../../casos/deteccion-fuerza-bruta-ssh-wazuh/).

## Certificaciones

| Lado | Certificaciones de entrada |
| --- | --- |
| Rojo | eJPT, eCPPT (pentesting) |
| Azul | **BTL1** (*Blue Team Level 1*): examen práctico de 24 h investigando un incidente; cubre phishing, inteligencia de amenazas, forense, SIEM y respuesta |

## Resumen

Rojo ataca, azul detecta y responde, purple convierte cada ataque en una detección. Un
pentest busca muchos fallos; un red team, una meta, y mide si el azul se entera.

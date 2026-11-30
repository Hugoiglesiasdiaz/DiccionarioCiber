---
titulo: Detección de amenazas
descripcion: "De la telemetría a la alerta: fuentes de logs, cuatro formas de detectar (firmas, comportamiento, anomalías, threat hunting), IOC frente a IOA, Kill Chain y Pirámide del Dolor."
tipo: concepto
asignaturas: [incidentes]
etiquetas: [detección, telemetría, logs, Sysmon, firmas, YARA, Sigma, anomalías, threat hunting, IOC, IOA, Cyber Kill Chain, Pirámide del Dolor, TTP, MISP, inteligencia de amenazas]
tema: incidentes/taxonomia
orden: 8
actualizado: 2026-11-30
---

## Concepto

Detectar es convertir lo que registran los sistemas en **alertas** que un analista pueda
investigar:

```text
1. Telemetría  →  2. Centralizar (SIEM)  →  3. Reglas que alertan  →  4. El analista investiga
```

**Sin logs no hay detección.** Si un sistema no registra un evento, ningún SIEM lo verá.

## Fuentes de telemetría

| Fuente | Qué aporta |
| --- | --- |
| Eventos de Windows (Seguridad: 4624, 4625, 4688…) | Inicios de sesión, procesos creados, cambios de cuentas |
| **Sysmon** (Windows) | Procesos con su línea de comandos, conexiones de red, cambios en el registro |
| Logs de Linux (`auth.log`, `journald`, auditd) | Accesos SSH, `sudo`, cambios en archivos |
| Red (cortafuegos, [IDS](../ids-ips/), DNS, proxy) | Conexiones, dominios consultados, ataques en el tráfico |
| Correo | Adjuntos y enlaces sospechosos |
| EDR / antivirus | Detecciones en cada equipo |

Ejemplo de correlación: 50 inicios de sesión fallidos seguidos de uno correcto desde la
misma IP = **fuerza bruta con éxito**.

## Cuatro formas de detectar

| Forma | Cómo | Ejemplos | Limitación |
| --- | --- | --- | --- |
| **Firmas** | Patrones de ataques conocidos | IDS/IPS ([Suricata](../../herramientas/suricata/), Snort), reglas **YARA** para malware | No ve lo nuevo |
| **Comportamiento** | Acciones sospechosas, sin importar la herramienta | Reglas **Sigma**: "Word lanza PowerShell" | Hay que conocer bien lo normal |
| **Anomalías** | Desviaciones de la línea base | Conexión a las 3:00, pico de datos salientes. Aquí entra la IA defensiva | Muchos falsos positivos |
| **Threat hunting** | Búsqueda **proactiva** a partir de una hipótesis, sin esperar alerta | "¿Alguien ha creado tareas programadas raras esta semana?" | Necesita analistas expertos |

**Sigma** es un formato de reglas genérico: se escribe una vez y se convierte al lenguaje
de cada SIEM (Splunk, Elastic, Wazuh…).

## IOC frente a IOA

| | IOC (indicador de compromiso) | IOA (indicador de ataque) |
| --- | --- | --- |
| Dice | **Ya ha pasado** algo | **Está pasando** algo |
| Ejemplos | *Hash* de un malware, IP o dominio maliciosos | Un proceso que vuelca la memoria de LSASS, un documento que lanza un intérprete |
| Uso | Buscar si ya estás afectado | Cortar el ataque a tiempo |

Las plataformas de **inteligencia de amenazas** como **MISP**, y los avisos de INCIBE-CERT
y CCN-CERT, reparten IOC actuales que se cargan en el SIEM.

## Marcos que ordenan la defensa

| Marco | Idea |
| --- | --- |
| [**MITRE ATT&CK**](../enisa-threat-landscape-y-mitre-attack/) | Etiquetar cada detección con su técnica muestra qué técnicas no cubres |
| **Cyber Kill Chain** (Lockheed Martin) | Siete fases: reconocimiento, preparación del arma, entrega, explotación, instalación, mando y control, acciones sobre el objetivo. Cuanto antes se corte, menos daño |
| **Pirámide del Dolor** (D. Bianco) | De abajo arriba: *hashes*, IP, dominios, artefactos, herramientas, **TTP**. Bloquear una IP no le cuesta nada al atacante; detectar su comportamiento (TTP) le obliga a cambiar su forma de trabajar |

> [!TIP]
> Detectar **comportamientos** (TTP) vale más que listas de IP o *hashes*, que el atacante
> cambia en minutos.

## Resumen

Telemetría → SIEM → reglas → analista. Se detecta por firmas, comportamiento, anomalías y
caza proactiva. IOC dice que ya pasó; IOA, que está pasando. ATT&CK, Kill Chain y la
Pirámide del Dolor ayudan a decidir qué detectar.

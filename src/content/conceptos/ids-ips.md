---
titulo: IDS e IPS
descripcion: "Sistemas de detección y prevención de intrusiones: diferencia entre IDS e IPS, de red y de host, detección por firmas o anomalías y dónde se colocan."
tipo: concepto
asignaturas: [incidentes]
etiquetas: [IDS, IPS, NIDS, HIDS, detección de intrusiones, prevención de intrusiones, firmas, anomalías, Suricata, Snort, Zeek, inline, SPAN, port mirroring]
tema: incidentes/taxonomia
orden: 10
actualizado: 2026-11-30
---

## Concepto

| | **IDS** (*Intrusion Detection System*) | **IPS** (*Intrusion Prevention System*) |
| --- | --- | --- |
| Hace | **Detecta** y alerta | Detecta y **bloquea** |
| Posición | Fuera del camino: recibe una **copia** del tráfico | **En línea** (*inline*): el tráfico pasa a través de él |
| Si falla | La red sigue funcionando | Puede cortar la red o bloquear tráfico legítimo |

Muchos programas, como [Suricata](../../herramientas/suricata/), pueden funcionar de las
dos formas.

## De red o de host

| Tipo | Dónde mira | Ejemplos |
| --- | --- | --- |
| **NIDS** (de red) | El tráfico de un segmento de red | Suricata, Snort, Zeek |
| **HIDS** (de host) | Un equipo: logs, archivos, procesos | Agente de [Wazuh](../../herramientas/wazuh/), OSSEC |

## Cómo detecta

| Método | Ventaja | Inconveniente |
| --- | --- | --- |
| **Firmas** (reglas) | Preciso con ataques conocidos | No detecta lo nuevo; hay que actualizar las reglas |
| **Anomalías** | Puede ver ataques nuevos | Más falsos positivos |
| **Análisis de protocolo** | Detecta peticiones malformadas o usos raros de un protocolo | Más carga de proceso |

Una regla de Suricata o Snort tiene **acción, cabecera y opciones**:

```text
alert tcp any any -> $HOME_NET 22 (msg:"Conexión SSH entrante"; sid:1000001; rev:1;)
│     │   │       │  │         │   └── opciones: mensaje, identificador, versión…
│     │   │       │  │         └────── puerto destino
│     │   │       │  └──────────────── red destino
│     │   │       └─────────────────── dirección
│     │   └─────────────────────────── IP y puerto origen
│     └─────────────────────────────── protocolo
└───────────────────────────────────── acción: alert, drop, reject, pass
```

## Dónde se coloca un NIDS

- Detrás del cortafuegos, viendo el tráfico que entra y sale de Internet.
- Recibe el tráfico por un **puerto espejo** (SPAN / *port mirroring*) del switch o un
  *TAP*.
- En segmentos importantes (servidores, DMZ) para ver también el tráfico interno.

> [!NOTE] Límite del cifrado
> Un NIDS no ve el contenido del tráfico **HTTPS**; solo cabeceras, el nombre del servidor
> (SNI) y los certificados. Por eso se combina con logs de los equipos y del proxy.

## Resumen

IDS detecta y avisa; IPS además bloquea porque está en línea. NIDS mira la red; HIDS, un
equipo. Detectan por firmas o anomalías, y sus alertas se envían al
[SIEM](../siem/).

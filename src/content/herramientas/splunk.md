---
titulo: Splunk
descripcion: "SIEM comercial con lenguaje de búsqueda SPL: instalar Splunk Enterprise y el Universal Forwarder, indexar logs y buscar, contar y alertar con SPL."
tipo: herramienta
asignaturas: [incidentes]
extras: [comandos, linux, windows]
etiquetas: [Splunk, SIEM, SPL, Universal Forwarder, índice, sourcetype, stats, timechart, rex, alertas, búsquedas guardadas, dashboards]
actualizado: 2026-11-30
---

## Qué es

**Splunk** es una plataforma para indexar y buscar datos de máquina (logs) que se usa
como [SIEM](../../conceptos/siem/). Su fuerza está en **SPL** (*Search Processing
Language*), un lenguaje de búsqueda encadenado con tuberías `|`. La versión de prueba de
Splunk Enterprise dura 60 días y después pasa a la licencia gratuita (500 MB al día, sin
alertas ni usuarios).

## Para qué sirve

- Centralizar logs de cualquier fuente.
- Buscar, contar y correlacionar eventos con SPL.
- Crear paneles y **alertas** a partir de búsquedas guardadas.

## Comandos habituales

Servidor (Linux, paquete `.deb` o `.tgz` descargado de splunk.com con cuenta gratuita):

```bash
sudo /opt/splunk/bin/splunk start --accept-license    # pide crear el usuario admin
sudo /opt/splunk/bin/splunk enable boot-start
sudo /opt/splunk/bin/splunk enable listen 9997         # recibir de los forwarders
```

La web queda en `http://<ip>:8000`.

En cada equipo a vigilar, el **Universal Forwarder**:

```bash
sudo /opt/splunkforwarder/bin/splunk add forward-server 192.168.56.10:9997
sudo /opt/splunkforwarder/bin/splunk add monitor /var/log/auth.log -sourcetype linux_secure -index main
```

SPL básico:

| SPL | Hace |
| --- | --- |
| `index=main sourcetype=linux_secure` | Filtra por índice y tipo de origen |
| `"Failed password"` | Busca texto |
| `\| stats count by src_ip` | Cuenta agrupando por campo |
| `\| where count > 10` | Filtra resultados |
| `\| sort -count` | Ordena de mayor a menor |
| `\| table _time, user, src_ip` | Muestra columnas |
| `\| timechart span=5m count` | Gráfico en el tiempo |
| `\| rex "from (?<src_ip>\d+\.\d+\.\d+\.\d+)"` | Extrae un campo con una expresión regular |

## Ejemplo práctico

IP con más de 10 fallos de contraseña SSH en la última hora:

```text
index=main sourcetype=linux_secure "Failed password" earliest=-1h
| rex "from (?<src_ip>\d+\.\d+\.\d+\.\d+)"
| stats count by src_ip
| where count > 10
| sort -count
```

Inicios de sesión fallidos en Windows (evento 4625) por usuario:

```text
index=wineventlog EventCode=4625 | stats count by Account_Name, Source_Network_Address
```

Para convertirla en alerta: **Save As → Alert**, programada cada 15 minutos, que se
dispare si hay resultados.

## Errores típicos

- No llegan datos: el puerto **9997** no está habilitado en el servidor o el cortafuegos lo
  bloquea. Comprueba con `splunk list forward-server` en el forwarder.
- Buscar en "Últimas 24 horas" datos antiguos: ajusta el selector de tiempo.
- El forwarder no tiene permiso para leer `/var/log/auth.log`: añade su usuario al grupo
  `adm`.

## Advertencias

- Con la licencia gratuita se pierden las alertas: para practicar alertas usa los 60 días
  de prueba.
- Superar el volumen diario de la licencia bloquea las búsquedas temporalmente.

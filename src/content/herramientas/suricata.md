---
titulo: Suricata
descripcion: "IDS/IPS de red libre: instalarlo, definir la red y la interfaz, actualizar reglas con suricata-update, escribir reglas propias y leer eve.json y fast.log."
tipo: herramienta
asignaturas: [incidentes]
extras: [comandos, linux]
etiquetas: [Suricata, IDS, IPS, NIDS, reglas, suricata-update, suricata.yaml, HOME_NET, eve.json, fast.log, Emerging Threats, af-packet, testmynids]
actualizado: 2026-11-30
---

## Qué es

**Suricata** es un [IDS/IPS](../../conceptos/ids-ips/) de red libre, de la fundación OISF.
Analiza el tráfico con **reglas** (compatibles con las de Snort), reconoce protocolos
(HTTP, TLS, DNS, SMB…) y escribe sus alertas y metadatos en JSON, listos para un
[SIEM](../../conceptos/siem/).

## Para qué sirve

- Detectar ataques conocidos en el tráfico de red (modo IDS).
- Bloquearlos si está en línea (modo IPS).
- Registrar metadatos de red (peticiones HTTP, consultas DNS, certificados TLS) útiles
  para investigar.

## Comandos habituales

```bash
sudo apt install suricata
```

En `/etc/suricata/suricata.yaml`, lo mínimo:

```yaml
vars:
  address-groups:
    HOME_NET: "[192.168.56.0/24]"     # tu red
af-packet:
  - interface: enp0s8                 # interfaz que escucha
```

| Comando | Hace |
| --- | --- |
| `sudo suricata-update` | Descarga las reglas (Emerging Threats Open) a `/var/lib/suricata/rules/suricata.rules` |
| `sudo suricata -T -c /etc/suricata/suricata.yaml -v` | Comprueba la configuración y las reglas |
| `sudo systemctl restart suricata` | Aplica los cambios |
| `sudo tail -f /var/log/suricata/fast.log` | Alertas, una por línea |
| `sudo tail -f /var/log/suricata/eve.json \| jq 'select(.event_type=="alert")'` | Alertas en JSON con todos los campos |

## Ejemplo práctico

Regla propia en `/etc/suricata/rules/local.rules`:

```text
alert icmp any any -> $HOME_NET any (msg:"LOCAL ping hacia la red interna"; itype:8; sid:1000001; rev:1;)
alert tcp any any -> $HOME_NET 22 (msg:"LOCAL muchas conexiones SSH"; flags:S; threshold:type both, track by_src, count 10, seconds 60; sid:1000002; rev:1;)
```

Se añade al `suricata.yaml`:

```yaml
rule-files:
  - suricata.rules
  - /etc/suricata/rules/local.rules
```

Prueba con una regla conocida, desde un equipo de la red vigilada:

```console
$ curl http://testmynids.org/uid/index.html
$ sudo tail -n1 /var/log/suricata/fast.log
11/30/2026-10:20:31.512 [**] [1:2100498:7] GPL ATTACK_RESPONSE id check returned root [**] [Classification: Potentially Bad Traffic] [Priority: 2] {TCP} 203.0.113.10:80 -> 192.168.56.20:41822
```

Los identificadores `sid` propios van desde **1000000**.

## Errores típicos

- No salta nada: la interfaz de `af-packet` no es la que recibe el tráfico, o `HOME_NET`
  no incluye la red. En una máquina virtual, la tarjeta debe estar en **modo promiscuo**
  para ver el tráfico de otros equipos.
- Cambiar una regla sin subir `rev` ni reiniciar.
- Ejecutar `suricata-update` y que no cargue las reglas: la ruta de `default-rule-path`
  del YAML no coincide con `/var/lib/suricata/rules`.

## Advertencias

- En modo **IPS** una regla `drop` mal escrita corta tráfico legítimo: prueba primero en
  modo IDS.
- Con muchas reglas y mucho tráfico consume CPU y memoria; activa solo las categorías que
  necesites.
- No ve el contenido de HTTPS: complementa con logs de los equipos.

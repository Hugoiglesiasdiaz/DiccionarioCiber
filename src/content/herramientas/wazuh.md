---
titulo: Wazuh
descripcion: "SIEM y XDR libre: instalar el servidor y los agentes, consultar alertas, probar reglas con wazuh-logtest, escribir reglas propias con su técnica ATT&CK y leer logs de Suricata."
tipo: herramienta
asignaturas: [incidentes]
extras: [comandos, linux, windows]
etiquetas: [Wazuh, SIEM, XDR, HIDS, agente, wazuh-manager, wazuh-logtest, local_rules.xml, ossec.conf, reglas, decoders, alertas, FIM, SCA, respuesta activa, MITRE ATT&CK]
actualizado: 2026-11-30
---

## Qué es

**Wazuh** es una plataforma libre de seguridad que hace de [SIEM](../../conceptos/siem/) y
de HIDS. Tiene tres partes:

| Parte | Función |
| --- | --- |
| **Wazuh server** (*manager*) | Recibe los eventos de los agentes, aplica *decoders* y reglas, genera alertas |
| **Wazuh indexer** | Guarda e indexa las alertas (basado en OpenSearch) |
| **Wazuh dashboard** | Interfaz web para buscar, ver paneles y gestionar agentes |

En cada equipo vigilado se instala un **agente** (Linux, Windows, macOS).

## Para qué sirve

- Centralizar y analizar logs de sistemas y aplicaciones.
- Detectar ataques con reglas que ya traen su técnica **MITRE ATT&CK**.
- Integridad de archivos (**FIM**), evaluación de configuración (**SCA**), inventario y
  detección de vulnerabilidades de los equipos.
- **Respuesta activa**: ejecutar una acción automática ante una alerta (bloquear una IP).

## Comandos habituales

Instalación todo en uno en un servidor de laboratorio (Ubuntu/Debian, mínimo 4 GB de RAM):

```bash
curl -sO https://packages.wazuh.com/4.x/wazuh-install.sh
sudo bash ./wazuh-install.sh -a        # al final muestra el usuario admin y su contraseña
```

El panel queda en `https://<ip-del-servidor>`. Los agentes se instalan con el comando que
genera el propio panel en **Agents → Deploy new agent**.

| Comando (en el servidor) | Hace |
| --- | --- |
| `sudo systemctl status wazuh-manager` | Estado del servidor |
| `sudo /var/ossec/bin/agent_control -l` | Lista de agentes y si están activos |
| `sudo /var/ossec/bin/wazuh-logtest` | Prueba qué *decoder* y regla saltan con una línea de log |
| `sudo tail -f /var/ossec/logs/alerts/alerts.json` | Alertas en tiempo real |
| `sudo systemctl restart wazuh-manager` | Aplicar cambios en reglas o configuración |

| Archivo | Para qué |
| --- | --- |
| `/var/ossec/etc/ossec.conf` | Configuración (en el agente: qué logs lee) |
| `/var/ossec/etc/rules/local_rules.xml` | **Reglas propias** (no tocar las de `ruleset/`) |
| `/var/ossec/etc/decoders/local_decoder.xml` | *Decoders* propios |

## Ejemplo práctico

Regla propia: alerta de nivel 10 si una misma IP falla 5 veces el login SSH en 2 minutos.
Se apoya en la regla de serie 5760 (*sshd: authentication failed*):

```xml
<group name="local,sshd,">
  <rule id="100100" level="10" frequency="5" timeframe="120">
    <if_matched_sid>5760</if_matched_sid>
    <same_source_ip />
    <description>Fuerza bruta SSH: 5 fallos desde $(srcip) en 2 minutos</description>
    <mitre>
      <id>T1110</id>
    </mitre>
  </rule>
</group>
```

- Las reglas propias usan identificadores **100000–120000**.
- `level` va de 0 a 15; desde el 12 se considera alta gravedad.

Probarla sin generar tráfico real:

```console
$ sudo /var/ossec/bin/wazuh-logtest
Nov 30 10:15:02 web01 sshd[2211]: Failed password for root from 192.0.2.50 port 51022 ssh2
**Phase 3: Completed filtering (rules).
        id: '5760'
        level: '5'
        description: 'sshd: authentication failed.'
        mitre.id: '['T1110.001', 'T1021.004']'
```

Leer las alertas de Suricata desde el agente (`ossec.conf` del agente):

```xml
<localfile>
  <log_format>json</log_format>
  <location>/var/log/suricata/eve.json</location>
</localfile>
```

Caso completo: [Detectar fuerza bruta SSH con
Wazuh](../../casos/deteccion-fuerza-bruta-ssh-wazuh/).

## Errores típicos

- **Agente desconectado**: el puerto **1514/TCP** (eventos) o **1515/TCP** (registro) está
  cerrado en el servidor, o la IP del manager en el agente es incorrecta.
- Editar las reglas de `ruleset/rules/`: se sobrescriben al actualizar. Las propias van en
  `local_rules.xml`.
- Reiniciar el manager con un XML mal formado: no arranca. Comprueba antes con
  `wazuh-logtest`.
- El panel no carga tras reiniciar la máquina: el *indexer* tarda en arrancar; espera o
  revisa `systemctl status wazuh-indexer`.

## Advertencias

- La respuesta activa puede **bloquearte a ti**: prueba en laboratorio y añade tus IP de
  administración a la lista blanca.
- Las credenciales que muestra el instalador son de administrador: guárdalas y cámbialas.
- El panel usa un certificado autofirmado; en producción, pon uno válido.

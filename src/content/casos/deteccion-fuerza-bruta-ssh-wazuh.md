---
titulo: Detectar fuerza bruta SSH con Wazuh
descripcion: "Ejercicio purple en laboratorio: generar fallos de login SSH, ver las alertas de Wazuh, escribir una regla propia con su técnica ATT&CK y documentar el incidente."
tipo: caso
asignaturas: [incidentes]
extras: [comandos, linux]
etiquetas: [Wazuh, SSH, fuerza bruta, T1110, purple team, regla, local_rules.xml, wazuh-logtest, respuesta activa, Suricata, laboratorio]
actualizado: 2026-11-30
---

## Contexto

Ejercicio [purple team](../../conceptos/equipos-rojo-azul-purple/): el equipo rojo lanza
muchos intentos de inicio de sesión SSH contra un servidor del laboratorio, y el azul
comprueba qué ve [Wazuh](../../herramientas/wazuh/), crea una regla propia y documenta el
incidente con la [taxonomía](../../conceptos/taxonomia-de-incidentes/). Todo en una red
aislada, con máquinas propias.

## Entorno

| Máquina | IP | Papel |
| --- | --- | --- |
| `wazuh` (Ubuntu Server) | 192.168.56.10 | Wazuh server, indexer y dashboard |
| `web01` (Ubuntu Server) | 192.168.56.20 | Víctima con agente de Wazuh y SSH |
| `atacante` | 192.168.56.50 | Origen de los intentos |

Red solo-anfitrión de VirtualBox, sin salida a Internet durante el ejercicio.

## Desarrollo

### 1. Comprobar que el agente envía

```console
$ sudo /var/ossec/bin/agent_control -l
   ID: 000, Name: wazuh (server), IP: 127.0.0.1, Active/Local
   ID: 001, Name: web01, IP: any, Active
```

### 2. Generar el evento (rojo)

Desde `atacante`, varios intentos con una contraseña incorrecta para un usuario de
prueba, a mano (`ssh prueba@192.168.56.20` repetido) o con una herramienta de
diccionario del laboratorio. Lo importante es que queden **muchos fallos seguidos desde
la misma IP** en `/var/log/auth.log` de `web01`.

### 3. Ver qué detecta Wazuh de serie (azul)

Panel → *Threat Hunting* → filtrar por `agent.name: web01`:

| Regla | Nivel | Descripción | ATT&CK |
| --- | --- | --- | --- |
| 5760 | 5 | sshd: authentication failed | T1110.001 |
| 5710 | 5 | Intento de login con un usuario que no existe | T1110 |
| 5763 | 10 | sshd: brute force trying to get access to the system | T1110 |

Wazuh ya trae la correlación de fuerza bruta (5763), pero con su propio umbral.

### 4. Regla propia

Requisito del ejercicio: alerta de nivel 12 si una IP falla 5 veces en 1 minuto **y luego
entra** (fuerza bruta con éxito). En `/var/ossec/etc/rules/local_rules.xml`:

```xml
<group name="local,sshd,">
  <rule id="100100" level="10" frequency="5" timeframe="60">
    <if_matched_sid>5760</if_matched_sid>
    <same_source_ip />
    <description>Fuerza bruta SSH desde $(srcip)</description>
    <mitre><id>T1110</id></mitre>
  </rule>

  <rule id="100101" level="12" timeframe="120">
    <if_sid>5715</if_sid>
    <if_matched_sid>100100</if_matched_sid>
    <same_source_ip />
    <description>Fuerza bruta SSH con éxito: $(srcip) ha iniciado sesión</description>
    <mitre><id>T1110</id><id>T1078</id></mitre>
  </rule>
</group>
```

La 5715 es la regla de serie de *inicio de sesión SSH correcto*.

```bash
sudo /var/ossec/bin/wazuh-logtest          # pegar líneas de auth.log para probar
sudo systemctl restart wazuh-manager
```

### 5. Repetir y comprobar

Al repetir el paso 2 aparece la regla **100100**; si después se entra con la contraseña
correcta desde la misma IP, salta la **100101** (nivel 12).

Opcional: **respuesta activa** para bloquear la IP 10 minutos al saltar la 100100, en el
`ossec.conf` del servidor:

```xml
<active-response>
  <command>firewall-drop</command>
  <location>local</location>
  <rules_id>100100</rules_id>
  <timeout>600</timeout>
</active-response>
```

### 6. Documentar el incidente

| Campo | Valor |
| --- | --- |
| Clasificación | Intento de intrusión → intento de acceso con vulneración de credenciales (si entra: Intrusión → compromiso de cuenta) |
| Peligrosidad | Media (alta si hay compromiso de cuenta con privilegios) |
| ATT&CK | T1110 *Brute Force*; T1078 *Valid Accounts* si entra |
| Medidas | Bloquear la IP, SSH solo con clave, [faillock](../../herramientas/faillock/) o *fail2ban*, no exponer SSH a Internet |

## Conclusiones

- Wazuh detecta los fallos de serie; la regla propia ajusta el umbral a lo que importa:
  la fuerza bruta **que tiene éxito**.
- Etiquetar cada regla con ATT&CK permite ver qué técnicas cubre la organización.
- `wazuh-logtest` evita reiniciar a ciegas: se prueba la regla con líneas reales del log.

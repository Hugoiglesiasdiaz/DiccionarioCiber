---
titulo: Inicio de sesión con USB en Linux
descripcion: "Tres formas de exigir un USB para entrar en Linux: pam_usb, un script con pam_exec para un USB común y otro para el USB de cada usuario, con sus fallos de seguridad."
tipo: caso
asignaturas: [bastionado]
extras: [comandos, linux]
etiquetas: [USB, pam_usb, pam_exec, PAM, lsblk, UUID, autenticación, token, sufficient, requisite, Linux]
actualizado: 2026-11-30
---

## Contexto

Configurar Linux para que se pueda iniciar sesión con un USB genérico. Se ven tres
soluciones y en qué se diferencian en seguridad. Teoría en [Factores de
autenticación](../../conceptos/factores-de-autenticacion/) y [PAM](../../conceptos/pam/).

## Entorno

- Debian o Ubuntu con escritorio, usuario `ana`.
- Un pendrive cualquiera.
- Una terminal abierta como root durante todas las pruebas.

## Desarrollo

### Solución 1: pam_usb

Es la recomendable. Procedimiento completo en [pam_usb](../../herramientas/pam-usb/):

```bash
sudo apt install libpam-usb            # desde el repositorio apt.mcdope.org
sudo pamusb-conf --add-device=LLAVE    # con el USB conectado
sudo pamusb-conf --add-user=ana
pamusb-check ana                       # → Access granted
```

Primera línea de `/etc/pam.d/common-auth`: `auth sufficient pam_usb.so`.

Verificación: con el USB, `ana` entra sin contraseña; sin él, se pide la contraseña. Tras
entrar, existen `~/.pamusb/LLAVE.pad` y, en el USB, `.pamusb/ana.<equipo>.pad`.

### Solución 2: un USB para cualquier usuario (pam_exec)

Sin paquetes. Se averigua el UUID del USB:

```console
$ lsblk -o NAME,UUID
sdb
└─sdb1  1A2B-3C4D
```

Script `/usr/local/bin/check_usb.sh` (con `sudo chmod 755`):

```bash
#!/bin/bash
# Acceso si el USB con este UUID está conectado
lsblk -nro UUID | grep -qx "1A2B-3C4D"
```

Y en `/etc/pam.d/gdm-password` (o `login`), antes del `@include common-auth`:

```text
auth  requisite  pam_exec.so quiet /usr/local/bin/check_usb.sh
```

- `requisite`: sin el USB **nadie** entra, y además se pide la contraseña (dos factores).
- `sufficient`: con el USB entra **cualquiera** sin contraseña.

### Solución 3: cada usuario con su USB (pam_exec)

Tabla `/etc/security/usb_auth_map.conf`:

```text
ana   1A2B-3C4D
luis  5E6F-7A8B
```

Script `/usr/local/bin/check_user_usb.sh`. `pam_exec` pasa el usuario en `PAM_USER`:

```bash
#!/bin/bash
UUID=$(awk -v u="$PAM_USER" '$1 == u {print $2}' /etc/security/usb_auth_map.conf)
[ -n "$UUID" ] || exit 1                 # usuario sin USB asignado: denegar
lsblk -nro UUID | grep -qx "$UUID"
```

Línea de PAM: `auth requisite pam_exec.so quiet /usr/local/bin/check_user_usb.sh`.

> [!ERROR] Dos fallos que es fácil cometer
> - Sin la línea `[ -n "$UUID" ]`, un usuario que no está en la tabla deja `UUID` vacío,
>   `grep -q ""` acierta siempre y **entra sin USB**.
> - Si la línea de PAM apunta a `check_usb.sh` pero el script se llama
>   `check_user_usb.sh`, `pam_exec` falla y, con `requisite`, no entra nadie.

### Pruebas

| Prueba | Solución 1 | Soluciones 2 y 3 (`requisite`) |
| --- | --- | --- |
| Con el USB correcto | Entra sin contraseña | Pide contraseña y entra |
| Sin USB | Pide contraseña | Denegado |
| Con el USB de otro usuario (solución 3) | — | Denegado |

## Conclusiones

- Las soluciones con `pam_exec` solo comprueban el UUID, que se puede copiar a otro USB
  (`mlabel`, `tune2fs`). `pam_usb` añade datos que cambian en cada acceso.
- `sufficient` hace del USB una alternativa a la contraseña; `requisite`/`required` lo
  convierte en un segundo factor.
- Con `requisite` y un único USB para todos, perderlo deja el equipo inaccesible: hace
  falta un acceso de emergencia (root por consola o modo recuperación).

---
titulo: faillock
descripcion: "Bloqueo de cuentas tras intentos fallidos en Linux: configurar pam_faillock en faillock.conf, ver los fallos de un usuario y desbloquearlo."
tipo: herramienta
asignaturas: [bastionado]
extras: [comandos, linux]
etiquetas: [faillock, pam_faillock, faillock.conf, bloqueo de cuenta, fuerza bruta, intentos fallidos, PAM, Linux]
actualizado: 2026-11-30
---

## Qué es

**faillock** es el comando que acompaña al módulo PAM `pam_faillock`: el módulo **cuenta**
los inicios de sesión fallidos y bloquea la cuenta; el comando permite **verlos y
borrarlos**. Teoría de PAM en [PAM](../../conceptos/pam/).

## Para qué sirve

- Bloquear una cuenta durante un tiempo tras N fallos (frena la fuerza bruta).
- Ver cuántos fallos lleva un usuario y desde dónde.
- Desbloquear una cuenta antes de tiempo.

## Comandos habituales

| Comando | Hace |
| --- | --- |
| `sudo faillock` | Fallos de todos los usuarios |
| `sudo faillock --user ana` | Fallos de un usuario |
| `sudo faillock --user ana --reset` | Borra sus fallos y lo desbloquea |

Configuración en `/etc/security/faillock.conf`:

| Opción | Significado |
| --- | --- |
| `deny = 5` | Fallos que bloquean la cuenta |
| `fail_interval = 900` | Ventana en segundos en la que se cuentan los fallos |
| `unlock_time = 600` | Segundos de bloqueo (`0` = hasta que lo desbloquee root) |
| `even_deny_root` | Bloquear también a root (con cuidado) |
| `audit` | Registrar el usuario aunque no exista |

Activarlo en Debian/Ubuntu, `/etc/pam.d/common-auth`:

```text
auth    requisite                     pam_faillock.so preauth
auth    [success=2 default=ignore]    pam_unix.so
auth    [default=die]                 pam_faillock.so authfail
auth    requisite                     pam_deny.so
auth    required                      pam_permit.so
```

Y en `/etc/pam.d/common-account`, para poner el contador a cero al acertar:

```text
account required                      pam_faillock.so
```

## Ejemplo práctico

Tras fallar la contraseña de `ana` cinco veces con `su - ana`:

```console
$ sudo faillock --user ana
ana:
When                Type  Source                                           Valid
2026-11-30 10:02:11 TTY   pts/1                                                V
2026-11-30 10:02:18 TTY   pts/1                                                V
2026-11-30 10:02:24 TTY   pts/1                                                V
2026-11-30 10:02:31 TTY   pts/1                                                V
2026-11-30 10:02:39 TTY   pts/1                                                V
```

`V` = fallo válido (dentro de la ventana). Con 5 entradas, la cuenta está bloqueada
aunque se escriba la contraseña correcta. Para desbloquear: `sudo faillock --user ana --reset`.

## Errores típicos

- El `success=2` de `pam_unix` tiene que saltar justo `authfail` y `pam_deny`. Si añades
  líneas en medio, hay que recalcularlo.
- Olvidar la línea de `common-account`: los fallos no se ponen a cero al acertar.
- Probar con `sudo su - ana` desde root: root no necesita contraseña y no cuenta nada.

## Advertencias

- Ten una sesión de root abierta mientras pruebas: un error en `common-auth` bloquea a
  todos.
- `unlock_time = 0` permite a cualquiera bloquear cuentas ajenas a propósito fallando
  contraseñas (denegación de servicio).

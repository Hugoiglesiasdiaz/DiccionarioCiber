---
titulo: PAM (Pluggable Authentication Modules)
descripcion: "Cómo autentica Linux: archivos de /etc/pam.d, tipos de módulo, banderas de control (required, requisite, sufficient) y los módulos de contraseñas, bloqueo y USB."
tipo: concepto
asignaturas: [bastionado]
extras: [linux]
etiquetas: [PAM, pam.d, common-auth, common-password, common-account, pam_unix, pam_pwquality, pam_pwhistory, pam_faillock, pam_usb, pam_exec, pam_succeed_if, login.defs, shadow, nullok, yescrypt, SHA-512]
tema: bastionado/control-acceso
orden: 6
actualizado: 2026-11-30
---

## Concepto

**PAM** es la capa que usan `login`, `su`, `sudo`, `sshd` o el inicio de sesión gráfico
para autenticar. Los programas no comprueban contraseñas: preguntan a PAM, y PAM ejecuta
una **pila de módulos** definida en `/etc/pam.d/`. Así se cambia cómo se autentica (más
reglas, USB, TOTP) sin tocar los programas.

## Archivos

| Archivo | Para qué |
| --- | --- |
| `/etc/pam.d/<programa>` | La pila de cada programa (`login`, `su`, `sshd`, `gdm-password`) |
| `/etc/pam.d/common-auth` | Comprobar identidad (Debian/Ubuntu, la incluyen casi todos) |
| `/etc/pam.d/common-password` | Reglas al **cambiar** la contraseña |
| `/etc/pam.d/common-account` | Si la cuenta puede entrar (caducada, bloqueada) |
| `/etc/security/pwquality.conf` | Requisitos de calidad de `pam_pwquality` |
| `/etc/security/faillock.conf` | Bloqueo tras intentos fallidos |
| `/etc/login.defs` | Caducidad por defecto y algoritmo de *hash* de los usuarios **nuevos** |
| `/etc/shadow` | *Hash* y fechas de caducidad de cada usuario |

> [!WARNING] Antes de tocar PAM
> Deja **una terminal abierta como root** mientras pruebas. Un error en `common-auth`
> puede impedir entrar a todo el mundo, incluido tú.

## Formato de una línea

```text
tipo    control                     módulo            opciones
auth    [success=1 default=ignore]  pam_unix.so       try_first_pass
```

| Tipo | Fase |
| --- | --- |
| `auth` | ¿Eres quien dices? (contraseña, USB, huella) |
| `account` | ¿Puede entrar esta cuenta ahora? |
| `password` | Cambio de contraseña |
| `session` | Al abrir y cerrar sesión |

| Control | Si el módulo falla | Si acierta |
| --- | --- | --- |
| `required` | Fallará al final, pero sigue la pila | Sigue |
| `requisite` | Falla **ya** | Sigue |
| `sufficient` | Sigue (no cuenta) | Termina con éxito **ya** (si nada anterior falló) |
| `optional` | Solo importa si es el único | Igual |
| `[success=N default=ignore]` | Sigue | Salta las N líneas siguientes |

El orden importa: `sufficient pam_usb.so` **antes** de la contraseña hace que el USB
baste por sí solo.

## Módulos habituales

| Módulo | Tipo | Hace |
| --- | --- | --- |
| `pam_unix` | todos | Contraseña de `/etc/shadow`. `nullok` permite contraseña vacía; `sha512`/`yescrypt` el *hash* |
| `pam_pwquality` | password | Longitud y tipos de carácter (`minlen`, `ucredit=-1`…) |
| `pam_pwhistory` | password | No repetir las últimas `remember=N` |
| `pam_faillock` | auth, account | Bloquear tras `deny` fallos durante `unlock_time` segundos |
| `pam_succeed_if` | todos | Condiciones: `user ingroup sudo`, `uid >= 1000` |
| `pam_usb` | auth | Autenticación con un USB ([pam_usb](../../herramientas/pam-usb/)) |
| `pam_exec` | todos | Ejecuta un script; si devuelve 0, acierta |

## Créditos de pam_pwquality

`ucredit`, `lcredit`, `dcredit` y `ocredit` (mayúsculas, minúsculas, dígitos, otros):

- **Negativo** (`-1`): exige **al menos** 1 de ese tipo. Es lo que se suele querer.
- **Positivo** (`1`, el valor por defecto): cada carácter de ese tipo **cuenta como uno
  más** para `minlen`, así que una contraseña puede ser más corta de lo que parece.

`enforce_for_root` aplica las reglas también cuando root cambia contraseñas.

## El hash en /etc/shadow

| Empieza por | Algoritmo |
| --- | --- |
| `$y$` | yescrypt (por defecto en Debian 11+ y Ubuntu 22.04+) |
| `$6$` | SHA-512 |
| `$1$` | MD5: inseguro |
| `!` o `*` | Cuenta bloqueada o sin contraseña utilizable |

Cambiar el algoritmo solo afecta a las contraseñas que se pongan **después**.

## Resumen

PAM es una pila de módulos por programa. `auth` comprueba, `account` permite, `password`
pone reglas al cambiar. `required` falla al final, `requisite` falla ya, `sufficient`
basta. Calidad con `pam_pwquality`, historial con `pam_pwhistory`, bloqueo con
`pam_faillock`, caducidad en `login.defs` y [chage](../../herramientas/chage/).

---
titulo: Política de contraseñas en Linux
descripcion: "Implantar con PAM en Debian/Ubuntu una política de contraseñas: longitud según el rol, complejidad, historial, SHA-512, caducidad y bloqueo, con su batería de pruebas."
tipo: caso
asignaturas: [bastionado]
extras: [comandos, linux]
etiquetas: [PAM, pam_pwquality, pam_pwhistory, pam_faillock, pam_succeed_if, login.defs, chage, faillock, SHA-512, nullok, política de contraseñas, Debian, Ubuntu]
actualizado: 2026-11-30
---

## Contexto

Implantar en Linux la política de ejemplo de [Política de
contraseñas](../../conceptos/politica-de-contrasenas/) y comprobar cada requisito con una
prueba. Teoría de los módulos en [PAM](../../conceptos/pam/).

| # | Requisito |
| --- | --- |
| 1 | Longitud mínima: 12 usuarios, 15 administradores (grupo `sudo`) |
| 2 | Al menos una mayúscula, una minúscula, un dígito y un símbolo |
| 3 | *Hash* SHA-512 |
| 4 | No repetir las 3 últimas |
| 5 | Caducidad 90 días, mínimo 1, aviso 7 |
| 6 | Bloqueo de 10 minutos tras 5 fallos |
| 7 | Nadie entra sin contraseña |

## Entorno

- Debian 12 o Ubuntu 24.04, con un usuario administrador `profe` (grupo `sudo`).
- Una **segunda terminal abierta como root** durante todo el proceso, por si algo sale mal.
- Copia de seguridad: `sudo cp -a /etc/pam.d /etc/pam.d.bak`.

## Desarrollo

### 1. Calidad (requisitos 1 y 2)

```bash
sudo apt install libpam-pwquality -y
```

En `/etc/pam.d/common-password`, sustituir la línea de `pam_pwquality` por dos bloques,
uno para administradores y otro para el resto, usando `pam_succeed_if` para saltar líneas:

```text
# Administradores (grupo sudo): 15 caracteres
password  [success=ignore default=1]  pam_succeed_if.so quiet user ingroup sudo
password  requisite  pam_pwquality.so retry=3 minlen=15 ucredit=-1 lcredit=-1 dcredit=-1 ocredit=-1 dictcheck=1 enforce_for_root
# Resto: 12 caracteres
password  [success=1 default=ignore]  pam_succeed_if.so quiet user ingroup sudo
password  requisite  pam_pwquality.so retry=3 minlen=12 ucredit=-1 lcredit=-1 dcredit=-1 ocredit=-1 dictcheck=1 enforce_for_root
```

- Si el usuario **está** en `sudo`, la primera condición acierta y se aplica la línea de
  15; la tercera también acierta y salta la de 12.
- Si **no está**, la primera falla y salta (`default=1`) la de 15; la tercera falla y pasa a
  la de 12.
- Los créditos en `-1` obligan a un carácter de cada tipo sin dar longitud extra.

### 2. Historial y SHA-512 (requisitos 3 y 4)

En el mismo archivo, antes de `pam_unix`, y cambiando `yescrypt` por `sha512`:

```text
password  required                    pam_pwhistory.so remember=3 use_authtok enforce_for_root
password  [success=1 default=ignore]  pam_unix.so obscure use_authtok try_first_pass sha512
```

Y en `/etc/login.defs`: `ENCRYPT_METHOD SHA512`.

### 3. Caducidad (requisito 5)

`/etc/login.defs`, para los usuarios nuevos:

```text
PASS_MAX_DAYS   90
PASS_MIN_DAYS   1
PASS_WARN_AGE   7
```

Para los que ya existían, con [chage](../../herramientas/chage/): `sudo chage -M 90 -m 1 -W 7 usuario`.

### 4. Bloqueo y contraseñas vacías (requisitos 6 y 7)

`/etc/security/faillock.conf`: `deny = 5`, `fail_interval = 900`, `unlock_time = 600`.

`/etc/pam.d/common-auth`, quitando `nullok` de `pam_unix` (con `nullok`, una cuenta sin
contraseña entra sin pedir nada):

```text
auth    requisite                     pam_faillock.so preauth
auth    [success=2 default=ignore]    pam_unix.so
auth    [default=die]                 pam_faillock.so authfail
auth    requisite                     pam_deny.so
auth    required                      pam_permit.so
```

`/etc/pam.d/common-account`: añadir `account required pam_faillock.so`. Detalle en
[faillock](../../herramientas/faillock/).

### 5. Pruebas

Usuarios creados **después** de configurar, para que hereden `login.defs`:

```bash
sudo useradd -m -s /bin/bash ana               # usuario normal
sudo useradd -m -s /bin/bash -G sudo admin2    # administrador
sudo useradd -m -s /bin/bash luis              # prueba de bloqueo
sudo useradd -m -s /bin/bash vacio             # prueba sin contraseña
```

Las pruebas con `su` se hacen desde `profe`, no desde root (root no necesita contraseña).

| # | Prueba | Resultado esperado |
| --- | --- | --- |
| 1 | `sudo passwd ana` con `Rt5$kLmnbvc` (11) | Rechazada: menos de 12 caracteres |
| 2 | `sudo passwd ana` con `Rt5$kLmnbvcx` (12) | Aceptada |
| 3 | `sudo passwd admin2` con `Hq9!wErtyuIopa` (14) | Rechazada: menos de 15 |
| 4 | `sudo passwd admin2` con `Hq9!wErtyuIopas` (15) | Aceptada |
| 5 | Sin mayúscula: `rt5$klmnbvcx` | Rechazada: menos de 1 mayúscula |
| 6 | Sin símbolo: `Rt5wkLmnbvcx` | Rechazada: menos de 1 carácter no alfanumérico |
| 7 | `sudo grep -E '^(ana\|admin2):' /etc/shadow \| cut -c1-20` | El *hash* empieza por `$6$` |
| 8 | Poner dos contraseñas nuevas y volver a la primera | La tercera se rechaza: ya usada |
| 9 | `sudo chage -l ana` | Mínimo 1, máximo 90, aviso 7 |
| 10 | `su - ana` y `passwd` el mismo día del cambio | Denegado: hay que esperar |
| 11 | `su - luis` con contraseña errónea 5 veces y luego la correcta | Falla: cuenta bloqueada |
| 12 | `sudo faillock --user luis` | 5 entradas válidas (`V`) |
| 13 | `sudo passwd -d vacio` y `su - vacio` + Enter | `su: Fallo de autenticación` |

Para no esperar 10 minutos en clase se puede bajar `unlock_time` a 120 durante las
pruebas y devolverlo después.

## Conclusiones

- `login.defs` solo afecta a los usuarios nuevos; los existentes se ajustan con `chage`.
- Las pruebas con `sudo passwd` comprueban la calidad gracias a `enforce_for_root`, pero no
  la edad mínima: esa se prueba como el propio usuario.
- Cambiar el *hash* a SHA-512 no rehace las contraseñas existentes: hay que cambiarlas.
- Hoy yescrypt (`$y$`) es más resistente que SHA-512; se usa SHA-512 cuando lo pide la
  política o por compatibilidad.

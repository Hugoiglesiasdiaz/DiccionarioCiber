---
titulo: chage
descripcion: "Ver y cambiar la caducidad de la contraseña de un usuario en Linux: días máximos y mínimos, aviso, inactividad, fecha de expiración y forzar el cambio."
tipo: herramienta
asignaturas: [bastionado]
extras: [comandos, linux]
etiquetas: [chage, caducidad, contraseña, shadow, login.defs, PASS_MAX_DAYS, PASS_MIN_DAYS, PASS_WARN_AGE, Linux]
actualizado: 2026-11-30
---

## Qué es

**chage** (*change age*) muestra y modifica los datos de caducidad de la contraseña de un
usuario, que se guardan en `/etc/shadow`. Viene instalado (paquete `passwd`). Teoría en
[Política de contraseñas](../../conceptos/politica-de-contrasenas/).

## Para qué sirve

- Comprobar qué caducidad tiene un usuario.
- Aplicar la caducidad a usuarios que **ya existían** antes de cambiar `/etc/login.defs`
  (ese archivo solo afecta a los nuevos).
- Obligar a cambiar la contraseña en el próximo inicio de sesión.

## Comandos habituales

| Comando | Hace |
| --- | --- |
| `sudo chage -l usuario` | Muestra la caducidad |
| `sudo chage -M 90 usuario` | Máximo de días con la misma contraseña |
| `sudo chage -m 1 usuario` | Mínimo de días entre cambios |
| `sudo chage -W 7 usuario` | Días de aviso antes de caducar |
| `sudo chage -I 30 usuario` | Días tras caducar hasta bloquear la cuenta |
| `sudo chage -E 2027-06-30 usuario` | Fecha en que caduca la **cuenta** (`-E -1` la quita) |
| `sudo chage -d 0 usuario` | Fuerza a cambiar la contraseña al entrar |

Los valores por defecto de los usuarios nuevos, en `/etc/login.defs`:

```text
PASS_MAX_DAYS   90
PASS_MIN_DAYS   1
PASS_WARN_AGE   7
```

## Ejemplo práctico

```console
$ sudo chage -M 90 -m 1 -W 7 ana
$ sudo chage -l ana
Último cambio de contraseña                                 : nov 30, 2026
La contraseña caduca                                        : feb 28, 2027
Contraseña inactiva                                         : nunca
La cuenta caduca                                            : nunca
Número de días mínimo entre cambio de contraseña            : 1
Número de días máximo entre cambio de contraseña            : 90
Número de días de aviso antes de que caduque la contraseña  : 7
```

Para aplicarlo a todos los usuarios con UID ≥ 1000:

```bash
for u in $(awk -F: '$3>=1000 && $3<65534 {print $1}' /etc/passwd); do
  sudo chage -M 90 -m 1 -W 7 "$u"
done
```

## Errores típicos

- Cambiar `login.defs` y esperar que afecte a los usuarios existentes: no lo hace.
- Probar la edad mínima con `sudo passwd usuario`: root no está sujeto a ella. Hay que
  entrar como el usuario (`su - usuario`) y ejecutar `passwd`.
- Confundir `-M` (contraseña) con `-E` (la cuenta entera).

## Advertencias

- `-d 0` en una cuenta que solo entra por SSH con clave puede dejarla sin acceso.
- No pongas caducidad a cuentas de servicio sin avisar: dejan de funcionar al caducar.

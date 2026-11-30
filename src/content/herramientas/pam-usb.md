---
titulo: pam_usb
descripcion: "Usar un USB como llave para iniciar sesión en Linux: instalar libpam-usb, registrar el dispositivo y el usuario con pamusb-conf, probar con pamusb-check y configurar PAM."
tipo: herramienta
asignaturas: [bastionado]
extras: [comandos, linux]
etiquetas: [pam_usb, libpam-usb, pamusb-conf, pamusb-check, USB, token, autenticación, PAM, pam_usb.conf, one time pad, Linux]
actualizado: 2026-11-30
---

## Qué es

**pam_usb** es un módulo PAM que autentica a un usuario cuando está conectado **su** USB.
Comprueba el fabricante, modelo, número de serie y UUID del dispositivo, y además guarda
unos datos aleatorios (*pads*) en el USB y en el `home` del usuario que cambian en cada
inicio de sesión, así que copiar el USB no basta. Teoría en [Factores de
autenticación](../../conceptos/factores-de-autenticacion/).

## Para qué sirve

- Entrar sin escribir la contraseña con el USB conectado (`sufficient`).
- Exigir el USB **además** de la contraseña (`required`): segundo factor.

## Comandos habituales

Instalación (paquete `libpam-usb` del repositorio del proyecto, apt.mcdope.org; la página
del proyecto da la clave y la línea del repositorio):

```bash
sudo apt update && sudo apt install libpam-usb
```

| Comando | Hace |
| --- | --- |
| `sudo pamusb-conf --add-device=LLAVE` | Registra el USB conectado con el nombre LLAVE |
| `sudo pamusb-conf --add-user=ana` | Asocia el usuario a un dispositivo registrado |
| `pamusb-check ana` | Prueba la autenticación sin tocar el inicio de sesión |

Todo se guarda en `/etc/security/pam_usb.conf` (XML). Por ejemplo, para no mostrar
mensajes:

```xml
<defaults>
  <option name="quiet">true</option>
</defaults>
```

Línea de PAM al **principio** de `/etc/pam.d/common-auth`:

```text
auth    sufficient    pam_usb.so     # el USB basta
auth    required      pam_usb.so     # el USB es obligatorio (además de la contraseña)
```

## Ejemplo práctico

```console
$ sudo pamusb-conf --add-device=LLAVE
Please select the device you wish to add.
* Using "SanDisk Cruzer (4C53000123)" (only option)
Which volume would you like to use for storing data ?
* Using "/dev/sdb1 (UUID: 1A2B-3C4D)" (only option)
Save to /etc/security/pam_usb.conf ?
[Y/n] y
Done.
$ sudo pamusb-conf --add-user=ana
$ pamusb-check ana
* Authentication request for user "ana" (pamusb-check)
* Device "LLAVE" is connected (good).
* Performing one time pad verification...
* Access granted.
```

Ficheros que deben existir tras el primer acceso: `~/.pamusb/LLAVE.pad` en el `home` y
`.pamusb/ana.<equipo>.pad` en el USB.

## Errores típicos

- `NO_PUBKEY` al hacer `apt update`: la clave del repositorio se guardó en un formato que
  apt no acepta. Hay que exportarla en binario (`gpg --export`) al archivo de
  `signed-by`.
- El USB no está montado: pam_usb necesita poder escribir los *pads*.
- Poner `sufficient` **después** de `pam_unix`: se pide la contraseña igualmente.

## Advertencias

- Con `required`, perder o romper el USB deja al usuario fuera. Deja root o un
  administrador sin USB.
- `sufficient` es más cómodo pero no más seguro: quien tenga el USB entra sin contraseña.

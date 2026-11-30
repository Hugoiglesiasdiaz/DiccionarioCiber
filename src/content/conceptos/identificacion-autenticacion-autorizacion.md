---
titulo: Identificación, autenticación y autorización
descripcion: "Las fases del control de acceso (identificar, autenticar, autorizar y registrar) y cómo se ven en Linux y en un dominio Windows."
tipo: concepto
asignaturas: [bastionado]
etiquetas: [control de acceso, identificación, autenticación, autorización, auditoría, AAA, IAAA, trazabilidad, Kerberos, SSO, inicio de sesión único]
tema: bastionado/control-acceso
orden: 2
actualizado: 2026-11-30
---

## Concepto

El **control de acceso** decide quién puede usar un sistema y qué puede hacer en él. Se
hace en cuatro pasos que no hay que confundir:

| Paso | Pregunta | Ejemplo |
| --- | --- | --- |
| **Identificación** | ¿Quién dices que eres? | Escribir el usuario `ana` |
| **Autenticación** | ¿Lo puedes demostrar? | Contraseña, USB, huella ([Factores de autenticación](../factores-de-autenticacion/)) |
| **Autorización** | ¿Qué puedes hacer? | Permisos sobre una carpeta ([Modelos de control de acceso](../modelos-de-control-de-acceso/)) |
| **Auditoría** (*accounting*) | ¿Qué has hecho? | Registro de inicios de sesión y accesos |

Una autenticación correcta **no** da permisos por sí sola: después se autoriza. Y sin
auditoría no se puede saber si alguien abusó de los permisos que tenía.

## En la práctica

| Paso | Linux | Dominio Windows |
| --- | --- | --- |
| Identificación | `/etc/passwd` | Cuenta en [Active Directory](../active-directory/) |
| Autenticación | [PAM](../pam/) contra `/etc/shadow` | Kerberos contra el controlador de dominio |
| Autorización | Permisos `rwx`, `sudo` | Permisos NTFS, grupos, GPO |
| Auditoría | `/var/log/auth.log`, `journalctl` | Visor de eventos → Seguridad (4624 inicio correcto, 4625 fallido) |

## Inicio de sesión único

En un dominio, el usuario se autentica **una vez** al iniciar sesión y recibe un ticket
Kerberos que lo identifica ante el resto de servidores (archivos, impresoras) sin volver a
escribir la contraseña. Es el **SSO** (*Single Sign-On*). Por eso los grupos de un usuario
no cambian hasta que cierra sesión: van dentro del ticket.

## Resumen

Identificar (quién dices ser), autenticar (demostrarlo), autorizar (qué puedes hacer) y
auditar (qué has hecho). Cada práctica del tema refuerza uno de estos pasos.

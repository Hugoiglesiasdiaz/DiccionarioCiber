---
titulo: Factores de autenticación
descripcion: "Algo que sabes, que tienes y que eres: tipos de factores, MFA, TOTP, tokens USB y biometría, con sus puntos débiles."
tipo: concepto
asignaturas: [bastionado]
etiquetas: [autenticación, MFA, 2FA, TOTP, token, USB, biometría, huella, FAR, FRR, Google Authenticator]
tema: bastionado/control-acceso
orden: 5
actualizado: 2026-11-30
---

## Concepto

**Autenticar** es comprobar que alguien es quien dice ser. Se hace con **factores**:

| Factor | Ejemplos | Punto débil |
| --- | --- | --- |
| **Algo que sabes** | Contraseña, PIN, respuesta secreta | Se adivina, se roba o se reutiliza |
| **Algo que tienes** | Móvil con app TOTP, llave FIDO2, tarjeta, USB | Se pierde o se roba; algunos se copian |
| **Algo que eres** | Huella, cara, iris | No se puede cambiar si se filtra; falsos positivos |

**MFA** (*multifactor*) o **2FA** es combinar factores de **tipos distintos**. Dos
contraseñas no son MFA.

## Los que salen en las prácticas

- **TOTP** (Google Authenticator y similares): la app y el servidor comparten un secreto y
  generan un código de 6 dígitos que cambia cada 30 s. En Linux se añade con el módulo
  PAM `pam_google_authenticator`.
- **USB genérico** como llave: el sistema deja entrar si un USB concreto está conectado
  ([Inicio de sesión con USB](../../casos/inicio-de-sesion-con-usb/)).
- **Huella**: en Windows mediante [Windows Hello](../windows-hello/).

> [!WARNING] Un USB normal es una llave débil
> Si solo se comprueba el UUID del sistema de archivos, se puede copiar en otro USB en
> segundos. `pam_usb` es más seguro porque además guarda datos aleatorios en el USB que
> cambian en cada inicio de sesión. Las llaves FIDO2 (YubiKey…) son la opción seria.

## Biometría

- **FAR** (*False Acceptance Rate*): cuánto acepta a quien no es. Es el error grave.
- **FRR** (*False Rejection Rate*): cuánto rechaza al usuario legítimo. Es el molesto.

Siempre hay que dejar un **método alternativo** (PIN o contraseña) por si el lector falla.

## Suficiente o requerido

Un factor nuevo se puede configurar de dos maneras (en PAM, `sufficient` o `required`):

| Modo | Efecto |
| --- | --- |
| **Alternativo** | El USB o la huella **sustituyen** a la contraseña. Más cómodo, no más seguro |
| **Adicional** | Hace falta la contraseña **y** el USB. Eso sí es MFA |

## Resumen

Tres tipos de factor: saber, tener, ser. MFA es combinar tipos distintos. Un factor que
sustituye a la contraseña no añade seguridad; uno que se suma a ella, sí.

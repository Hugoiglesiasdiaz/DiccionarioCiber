---
titulo: Política de contraseñas
descripcion: "Parámetros de una política de contraseñas, recomendaciones de INCIBE y NIST, y cómo hacerla sólida sin que los usuarios acaben esquivándola."
tipo: concepto
asignaturas: [bastionado, incidentes]
etiquetas: [contraseñas, política de contraseñas, longitud mínima, complejidad, caducidad, historial, bloqueo de cuenta, INCIBE, NIST SP 800-63B, MFA, frase de contraseña, gestor de contraseñas, SSO, lista de contraseñas prohibidas, usabilidad, phishing]
tema: bastionado/control-acceso
orden: 4
actualizado: 2026-11-30
---

## Concepto

Una **política de contraseñas** son las reglas que el sistema **obliga** a cumplir al
crear o usar una contraseña. Primero se define por escrito y después se implanta en cada
sistema: en Linux con [PAM](../pam/) y en Windows con [directivas](../politicas-de-contrasenas-en-windows/).

## Parámetros

| Parámetro | Qué controla | Valor razonable |
| --- | --- | --- |
| **Longitud mínima** | Nº mínimo de caracteres | 12 o más; 15 o más para administradores |
| **Complejidad** | Mayúsculas, minúsculas, dígitos, símbolos | Opcional si la longitud es alta |
| **Historial** | Cuántas contraseñas anteriores no se pueden repetir | 3 a 5 |
| **Caducidad máxima** | Días hasta que hay que cambiarla | Larga (1 año) o solo si hay sospecha de robo |
| **Edad mínima** | Días antes de poder cambiarla otra vez | 1 día, para que no se salten el historial |
| **Aviso** | Días de aviso antes de caducar | 7 |
| **Bloqueo** | Intentos fallidos antes de bloquear y durante cuánto | 5 intentos, 10–15 minutos |
| **Contraseña vacía** | Si se puede entrar sin contraseña | Nunca |
| **Almacenamiento** | Cómo se guarda el *hash* | Algoritmo lento con sal: yescrypt o SHA-512 |
| **MFA** | Segundo factor | En accesos remotos y cuentas privilegiadas |

## Qué recomiendan las entidades

**INCIBE**, en sus guías para empresas (*Protege tu empresa*):

- Al menos **8 caracteres**, y cuanto más larga, mejor. Vale una **frase** o una palabra
  larga.
- Mezclar mayúsculas, minúsculas, números y símbolos, sin datos personales ni patrones
  como nombre + fecha.
- **No reutilizar**: una contraseña distinta por servicio y nunca la misma en lo personal y
  en el trabajo.
- Cambiar las **contraseñas por defecto** nada más instalar.
- **No compartirlas** ni apuntarlas en pósits o correos.
- **Gestor de contraseñas**, protegido a su vez con una contraseña fuerte y 2FA.
- **Doble factor** en los servicios críticos.
- El cambio periódico depende de lo crítico que sea el servicio.
- Que la política esté **por escrito** y la conozca toda la plantilla.

**NIST SP 800-63B** (revisión 4, 2025), la referencia que siguen muchas organizaciones,
va más allá y corrige costumbres antiguas:

| Recomendación | Motivo |
| --- | --- |
| **15 caracteres** si la contraseña es el único factor; **8** si va con MFA | La longitud es lo que de verdad frena los ataques |
| Admitir al menos **64 caracteres**, espacios y cualquier carácter | Para que se puedan usar frases |
| **No imponer reglas de composición** (obligar a mayúsculas, símbolos…) | La gente responde con `Password1!`: patrones previsibles |
| **No obligar a cambiarla periódicamente**; solo si hay indicios de robo | El cambio frecuente lleva a `Verano2026` → `Otono2026` |
| Comprobarla contra una **lista de prohibidas** (filtradas, de diccionario, el nombre del servicio) | Bloquea justo las que se prueban primero |
| **Limitar los intentos** (bloqueo temporal o retardos) | Es la defensa principal contra adivinarla en línea |
| **Permitir pegar** | Para que funcionen los gestores de contraseñas |
| Guardarla con **sal y un *hash* lento** | Si roban la base de datos, que cueste romperlas |

> [!NOTE] ¿Se contradicen?
> No tanto. Las guías de INCIBE para empresas son anteriores y van dirigidas al usuario
> ("cómo crear una buena contraseña"). El NIST habla al administrador ("qué debe exigir el
> sistema"). Las dos coinciden en lo importante: longitud, no reutilizar, gestor y MFA.
> Donde chocan, complejidad y caducidad, la tendencia actual es la del NIST.

## Una política sólida que no moleste

El usuario es el **punto débil**: si la política le complica la vida, la esquiva
apuntando la contraseña en un pósit, reutilizándola o añadiendo `1` en cada cambio. La
idea es pedir **poco pero bien** y que lo seguro sea también lo cómodo:

| En vez de… | Mejor… |
| --- | --- |
| Obligar a mayúsculas, números y símbolos | Exigir **longitud** (12–15) y permitir **frases**: `mi-perro-come-tortilla-fria` |
| Cambiarla cada 30–90 días | Caducidad larga (1 año) y cambio **forzado solo si se filtra** |
| Reglas que nadie entiende | **Lista de prohibidas** y un medidor de fortaleza que explique por qué se rechaza |
| Recordar decenas de contraseñas | **Gestor de contraseñas** corporativo y **SSO**: una contraseña fuerte para todo |
| Bloqueo permanente tras 3 fallos | Bloqueo **temporal** (10–15 min) tras 5 fallos, sin llamar a soporte |
| Llamar a soporte para restablecerla | **Autoservicio** de restablecimiento con MFA |
| Contraseña + código SMS en cada acceso | MFA cómodo: notificación en el móvil, llave FIDO2, huella ([Windows Hello](../windows-hello/)), y solo en accesos remotos o críticos |
| Prohibir pegar contraseñas | Permitirlo, para que se use el gestor |

Y lo que no se arregla con configuración:

- **Formación breve y repetida**: cómo construir una frase, por qué no reutilizar, cómo
  reconocer el *phishing* (la contraseña más larga no sirve si se la das al atacante).
- **Cuentas privilegiadas aparte**, con más exigencia, porque son las que se atacan.
- **Explicar el porqué**: una norma que se entiende se cumple; una impuesta, se esquiva.

> [!TIP] Cómo construir una frase de contraseña
> Cuatro o cinco palabras sin relación entre sí, con separadores:
> `tortuga-lámpara-otoño-violín`. Es larga, fácil de recordar y difícil de adivinar. No
> uses frases célebres ni letras de canciones: están en los diccionarios de ataque.

> [!TIP] Cuentas privilegiadas aparte
> Los administradores deben tener requisitos más duros (más longitud, MFA) y una cuenta
> distinta para el trabajo diario. En Linux se consigue con condiciones en PAM; en un
> dominio, con directivas de contraseña específicas (PSO).

## Ejemplo de política

| Requisito | Usuarios | Administradores |
| --- | --- | --- |
| Longitud mínima | 12 | 15 |
| Complejidad | 4 tipos de carácter | 4 tipos de carácter |
| Historial | 3 | 3 |
| Caducidad / mínima / aviso | 90 / 1 / 7 días | 90 / 1 / 7 días |
| Bloqueo | 5 fallos → 10 min | 5 fallos → 10 min |

Está implantada en Linux en el caso [Política de contraseñas en
Linux](../../casos/politica-de-contrasenas-linux/).

## Resumen

Longitud alta, historial, bloqueo tras varios fallos, nada de contraseñas vacías, *hash*
fuerte y MFA en las cuentas críticas. La complejidad y la caducidad frecuente aportan
menos de lo que parece.

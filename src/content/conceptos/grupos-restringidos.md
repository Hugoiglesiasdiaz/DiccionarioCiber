---
titulo: Grupos restringidos
descripcion: "La directiva de seguridad que controla quién está en un grupo local (por ejemplo Administradores): diferencia entre «Miembros de este grupo» y «Este grupo es miembro de»."
tipo: concepto
asignaturas: [bastionado]
extras: [windows]
etiquetas: [grupos restringidos, Restricted Groups, administradores locales, GPO, Miembros de este grupo, Este grupo es miembro de, Preferencias de directiva de grupo, privilegios]
tema: bastionado/control-acceso
orden: 11
actualizado: 2026-11-30
---

## Concepto

Los **grupos restringidos** son una directiva de seguridad de las
[GPO](../directivas-de-grupo/) que decide **quién pertenece a un grupo local** de los
equipos, sobre todo **Administradores**. Sirve para:

- Dar administración local a un grupo del dominio (soporte técnico) en todos los equipos.
- Quitar a quien se haya añadido a mano: cada vez que se aplica la GPO, el grupo vuelve a
  quedar como dice la directiva.

Ruta: `Configuración del equipo → Directivas → Configuración de Windows → Configuración de
seguridad → Grupos restringidos` → clic derecho → **Agregar grupo**.

## Las dos opciones

| Opción | Qué hace | Efecto en lo que ya hay |
| --- | --- | --- |
| **Miembros de este grupo** | Define la lista **completa** de miembros | **Borra** a todos los que no estén en la lista |
| **Este grupo es miembro de** | Mete el grupo o usuario configurado **dentro de** otro grupo | **Añade**, no quita nada |

```text
Agregar grupo: Administradores
  Miembros de este grupo: Administrador, EMPRESA\G-AdminsLocales
  → el grupo queda exactamente así

Agregar grupo: EMPRESA\us-con01
  Este grupo es miembro de: Administradores
  → us-con01 se suma a lo que ya hubiera
```

> [!WARNING] «Miembros de este grupo» reemplaza
> Al unir un equipo al dominio se añade **Admins. del dominio** a Administradores. Si no
> lo pones en la lista, desaparece. Y no vincules esta GPO a la raíz del dominio: también
> se aplicaría a los DC, cuyo grupo Administradores es el del dominio entero.

## Lo que hay que tener en cuenta

- Solo afecta a equipos que estén en la **OU** donde se vincula: los recién unidos están en
  `Computers` y hay que moverlos.
- Las dos opciones se pueden combinar en GPO distintas: una fija la lista base y la otra
  añade un usuario solo en algunos equipos.
- Alternativa más flexible: **Preferencias** → Configuración del Panel de control →
  Usuarios y grupos locales, que permite añadir o quitar miembros concretos.

Procedimiento completo en [Grupos restringidos: administradores
locales](../../casos/grupos-restringidos-administradores-locales/).

## Comprobar

```powershell
net localgroup Administradores
Get-LocalGroupMember Administradores
```

## Resumen

Grupos restringidos fija quién es administrador local. «Miembros de este grupo»
reemplaza la lista entera; «Este grupo es miembro de» solo añade. Vincular a la OU de los
equipos, nunca a la raíz del dominio.

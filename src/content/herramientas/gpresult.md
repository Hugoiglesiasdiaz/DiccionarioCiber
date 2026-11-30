---
titulo: gpresult
descripcion: "Ver qué directivas de grupo se han aplicado a un equipo y a un usuario de Windows, por qué se filtró una GPO y generar un informe HTML."
tipo: herramienta
asignaturas: [bastionado]
extras: [comandos, windows]
etiquetas: [gpresult, gpupdate, GPO, RSoP, directivas de grupo, conjunto resultante de directivas, Windows, Active Directory]
actualizado: 2026-11-30
---

## Qué es

**gpresult** muestra el **conjunto resultante de directivas** (RSoP): qué
[GPO](../../conceptos/directivas-de-grupo/) se han aplicado de verdad a un equipo y a un
usuario, y cuáles se han filtrado. Viene con Windows. Se usa junto a `gpupdate /force`,
que aplica las directivas sin esperar.

## Para qué sirve

- Comprobar que una GPO nueva ha llegado al equipo.
- Saber por qué no se aplica (no vinculada a su OU, filtrado de seguridad, vacía).
- Ver a qué grupos pertenece el equipo o usuario en este momento.

## Comandos habituales

| Comando | Hace |
| --- | --- |
| `gpupdate /force` | Vuelve a aplicar todas las GPO ya |
| `gpresult /r` | Resumen de equipo y usuario |
| `gpresult /r /scope computer` | Solo la parte de equipo (desde un administrador) |
| `gpresult /r /scope user` | Solo la parte de usuario |
| `gpresult /v` | Detalle de cada configuración |
| `gpresult /h informe.html` | Informe HTML completo |
| `gpresult /user EMPRESA\ana /r` | El de otro usuario que haya iniciado sesión |

## Ejemplo práctico

```console
C:\> gpupdate /force
Actualizando directiva...
La actualización de la directiva de equipo se completó correctamente.
La actualización de la directiva de usuario se completó correctamente.

C:\> gpresult /r /scope computer
CONFIGURACIÓN DEL EQUIPO
------------------------
    CN=EQ-CON02,OU=Contabilidad,OU=Equipos,DC=empresa,DC=local
    Objetos de directiva de grupo aplicados
    ----------------------------------------
        GPO-AdminLocal-Contabilidad
        GPO-AdminLocal-Equipos
        Default Domain Policy

    Se filtraron los siguientes GPO
    -------------------------------
        Directiva de grupo local
            Filtrado: No aplicado (vacío)
```

La primera línea dice en qué OU está el equipo: si pone `CN=Computers`, las GPO de las OU
no le llegan.

## Errores típicos

- Ejecutarlo sin privilegios: la parte de equipo no se muestra. Abre la consola como
  administrador.
- Cambiar los grupos de un usuario y no cerrar sesión: el token guarda los grupos del
  inicio de sesión.
- Algunas directivas de equipo (software, algunas de seguridad) piden **reiniciar**;
  `gpupdate` lo avisa.

## Advertencias

- El informe HTML contiene nombres de usuarios, grupos y rutas internas: no lo compartas
  fuera.

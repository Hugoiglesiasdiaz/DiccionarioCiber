---
titulo: Permisos NTFS y de recurso compartido
descripcion: "Los dos niveles de permisos de una carpeta compartida en Windows, cómo se combinan (gana el más restrictivo), herencia, denegar y el acceso efectivo."
tipo: concepto
asignaturas: [bastionado]
extras: [windows]
etiquetas: [NTFS, permisos, recurso compartido, SMB, herencia, denegar, acceso efectivo, Usuarios autentificados, enumeración basada en acceso, ACL]
tema: bastionado/control-acceso
orden: 12
actualizado: 2026-11-30
---

## Concepto

Una carpeta compartida en Windows tiene **dos capas** de permisos:

| Capa | Dónde | Cuándo actúa | Permisos |
| --- | --- | --- | --- |
| **Recurso compartido** | Propiedades → Compartir → Uso compartido avanzado → Permisos | Solo al entrar **por red** (`\\servidor\recurso`) | Lectura, Cambiar, Control total |
| **NTFS** | Propiedades → Seguridad | Siempre, en red y en local | Control total, Modificar, Leer y ejecutar, Leer, Escribir… |

**El acceso por red es el más restrictivo de los dos.** Si el recurso compartido da
Lectura y NTFS da Control total, el usuario solo lee.

Práctica habitual: dar **Control total a Usuarios autentificados** en el recurso
compartido y restringir con NTFS, para gestionar los permisos en un solo sitio.

## Reglas de NTFS

- **Herencia**: los permisos de la carpeta pasan a lo que contiene. Se puede desactivar
  en Opciones avanzadas.
- Los permisos de varios grupos **se suman**.
- **Denegar gana a permitir**, salvo que el permiso permitido sea explícito y el denegado,
  heredado.
- Mejor no usar Denegar: es más claro no dar el permiso.

## Acceso efectivo

`Seguridad → Opciones avanzadas → Acceso efectivo` calcula lo que puede hacer un usuario
concreto sumando todos sus grupos. La columna **Acceso limitado por** dice qué capa lo
impide (recurso compartido, NTFS o directiva central).

> [!TIP] Enumeración basada en acceso
> Activándola en el recurso compartido, cada usuario **solo ve** los archivos que puede
> abrir. Sin ella, los ve todos aunque no pueda abrirlos.

Con [Control de acceso dinámico](../control-de-acceso-dinamico/) se añade una tercera capa
y el permiso final es la intersección de las tres.

## Resumen

Recurso compartido + NTFS, gana el más restrictivo. Recurso abierto a Usuarios
autentificados y restricción en NTFS. Denegar gana. Acceso efectivo para comprobar.

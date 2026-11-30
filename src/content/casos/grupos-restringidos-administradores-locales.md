---
titulo: "Grupos restringidos: administradores locales"
descripcion: "Usar grupos restringidos por GPO para que un grupo del dominio administre todos los equipos y un usuario concreto solo los de su departamento, comprobando el grupo Administradores en cada paso."
tipo: caso
asignaturas: [bastionado]
extras: [comandos, windows]
etiquetas: [grupos restringidos, GPO, administradores locales, Miembros de este grupo, Este grupo es miembro de, net localgroup, Get-LocalGroupMember, Active Directory, unirse al dominio]
actualizado: 2026-11-30
---

## Contexto

Dos requisitos:

1. Los usuarios del grupo **G-AdminsLocales** deben ser administradores locales en
   **todos** los equipos del dominio, y nadie más (salvo la cuenta Administrador).
2. El usuario **us-con01** debe ser además administrador local en los equipos de la OU
   **Contabilidad**, sin quitar a nadie.

Se unen dos equipos, `eq-inf02` (Informática) y `eq-con02` (Contabilidad), y se mira el
grupo Administradores antes y después de cada cambio. Teoría en [Grupos
restringidos](../../conceptos/grupos-restringidos/).

## Entorno

- Dominio `empresa.local` del caso [Montar un controlador de
  dominio](../controlador-de-dominio/), con las OU `Equipos\Informática` y
  `Equipos\Contabilidad`.
- Dos clientes Windows 11 con un usuario local administrador creado en la instalación
  (`soporte`).
- Grupo global `G-AdminsLocales` con un usuario (`us-inf01`), y el usuario `us-con01`.

```powershell
New-ADGroup -Name "G-AdminsLocales" -GroupScope Global -GroupCategory Security `
  -Path "OU=Informática,OU=Usuarios,DC=empresa,DC=local"
Add-ADGroupMember "G-AdminsLocales" -Members us-inf01
```

## Desarrollo

Para ver el grupo en cada paso, en el cliente (PowerShell como administrador):

```powershell
net localgroup Administradores
```

### 1. Antes de unirlos al dominio

```text
Miembros
-------------------------------------------------------------------------------
Administrador
soporte
```

### 2. Unir los equipos

En cada cliente, con el DNS apuntando al DC:

```powershell
Add-Computer -DomainName empresa.local -Credential EMPRESA\Administrador -Restart
```

### 3. Después de unirlos

```text
Administrador
EMPRESA\Admins. del dominio
soporte
```

Al unirse, Windows añade **Admins. del dominio** al grupo local.

Los equipos han quedado en el contenedor `Computers`. Hay que **moverlos a su OU**, si no
las GPO de los pasos siguientes no les llegan:

```powershell
Get-ADComputer eq-inf02 | Move-ADObject -TargetPath "OU=Informática,OU=Equipos,DC=empresa,DC=local"
Get-ADComputer eq-con02 | Move-ADObject -TargetPath "OU=Contabilidad,OU=Equipos,DC=empresa,DC=local"
```

### 4. GPO con «Miembros de este grupo»

`gpmc.msc` → clic derecho en la OU **Equipos** → Crear un GPO en este dominio y vincularlo
aquí → `GPO-AdminLocal-Equipos` → Editar:

`Configuración del equipo → Directivas → Configuración de Windows → Configuración de
seguridad → Grupos restringidos` → Agregar grupo → `Administradores` →

- **Miembros de este grupo**: `Administrador` y `EMPRESA\G-AdminsLocales`.

### 5. Vincularla

Vinculada a la OU **Equipos**, que contiene las OU de todos los departamentos y no incluye
los controladores de dominio.

> [!WARNING]
> No la vincules a la raíz del dominio: llegaría también a los DC y dejaría el grupo
> Administradores **del dominio** solo con esos dos miembros.

### 6. Comprobar

En cada cliente, `gpupdate /force` y luego:

```text
Administrador
EMPRESA\G-AdminsLocales
```

`soporte` y `Admins. del dominio` han desaparecido. Si se añade a alguien a mano, vuelve a
desaparecer en la siguiente actualización de directivas (cada ~90 minutos o al reiniciar).

### 7. GPO con «Este grupo es miembro de»

Clic derecho en la OU **Equipos\Contabilidad** → crear y vincular `GPO-AdminLocal-Contabilidad`
→ Editar → Grupos restringidos → Agregar grupo → `EMPRESA\us-con01` (si el examinador
solo ofrece grupos, se escribe el nombre a mano) →

- **Este grupo es miembro de**: `Administradores`.

Así se **añade** us-con01 sin tocar el resto de la lista.

Configuración adicional necesaria:

- Que `eq-con02` esté de verdad en la OU Contabilidad (paso 3).
- Que esta GPO solo se vincule a Contabilidad: en la OU Equipos sigue aplicándose la del
  paso 4, que fija la lista base.

### 8. Vincularla

A la OU **Equipos\Contabilidad**. Los equipos de esa OU reciben las dos GPO: la heredada de
Equipos y la suya.

### 9. Comprobar

```powershell
gpupdate /force
gpresult /r /scope computer      # deben salir las dos GPO
net localgroup Administradores
```

| Equipo | Administradores |
| --- | --- |
| `eq-inf02` | Administrador, EMPRESA\G-AdminsLocales |
| `eq-con02` | Administrador, EMPRESA\G-AdminsLocales, EMPRESA\us-con01 |

Si `eq-con02` no muestra a us-con01, revisa con [gpresult](../../herramientas/gpresult/)
en qué OU está el equipo y si la GPO aparece aplicada.

## Conclusiones

- «Miembros de este grupo» deja la lista exacta y quita lo demás, incluido Admins. del
  dominio; «Este grupo es miembro de» solo añade.
- Combinarlas en GPO distintas permite una lista base para todos y añadidos por OU.
- Los equipos recién unidos están en `Computers`: sin moverlos, no les llega ninguna GPO de
  OU.
- El usuario tiene que cerrar sesión y volver a entrar para que su nuevo permiso de
  administrador aparezca en su sesión.

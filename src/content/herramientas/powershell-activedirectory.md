---
titulo: Módulo ActiveDirectory de PowerShell
descripcion: "Crear y gestionar OU, usuarios, grupos y equipos de Active Directory desde PowerShell, mover equipos, desbloquear cuentas y crear directivas de contraseña (PSO)."
tipo: herramienta
asignaturas: [bastionado]
extras: [comandos, windows]
etiquetas: [PowerShell, ActiveDirectory, New-ADUser, New-ADGroup, New-ADOrganizationalUnit, Add-ADGroupMember, Move-ADObject, Unlock-ADAccount, PSO, Add-Computer, RSAT]
actualizado: 2026-11-30
---

## Qué es

El módulo **ActiveDirectory** de PowerShell hace desde la consola lo mismo que *Usuarios y
equipos de Active Directory*. Viene en el controlador de dominio; en un cliente se instala
con las herramientas **RSAT**. Teoría en [Active Directory](../../conceptos/active-directory/).

## Para qué sirve

- Crear la estructura de OU, grupos y usuarios de una vez, con un script.
- Consultar y mover objetos rápido.
- Crear directivas de contraseña específicas (PSO).

## Comandos habituales

| Comando | Hace |
| --- | --- |
| `New-ADOrganizationalUnit -Name Equipos -Path "DC=empresa,DC=local"` | Crea una OU |
| `New-ADGroup -Name G-Contabilidad -GroupScope Global -GroupCategory Security -Path <OU>` | Crea un grupo global de seguridad |
| `New-ADUser -Name us-con01 -AccountPassword (Read-Host -AsSecureString) -Enabled $true -Path <OU>` | Crea un usuario |
| `Add-ADGroupMember G-Contabilidad -Members us-con01` | Añade al grupo |
| `Get-ADGroupMember G-Contabilidad` | Miembros del grupo |
| `Get-ADComputer -Filter * \| Select Name, DistinguishedName` | Equipos y en qué OU están |
| `Move-ADObject <DN del equipo> -TargetPath <DN de la OU>` | Mueve un equipo a su OU |
| `Search-ADAccount -LockedOut` / `Unlock-ADAccount ana` | Cuentas bloqueadas / desbloquear |
| `Get-ADDefaultDomainPasswordPolicy` | Política de contraseñas del dominio |
| `New-ADFineGrainedPasswordPolicy` / `Add-ADFineGrainedPasswordPolicySubject` | Crear y aplicar una PSO |
| `Add-Computer -DomainName empresa.local -Restart` | En el cliente: unirlo al dominio |

## Ejemplo práctico

Estructura de un departamento:

```powershell
$dom = "DC=empresa,DC=local"
New-ADOrganizationalUnit -Name "Usuarios" -Path $dom
New-ADOrganizationalUnit -Name "Contabilidad" -Path "OU=Usuarios,$dom"
$ou = "OU=Contabilidad,OU=Usuarios,$dom"

New-ADGroup -Name "G-Contabilidad" -GroupScope Global -GroupCategory Security -Path $ou
$pass = Read-Host "Contraseña inicial" -AsSecureString
foreach ($u in "us-con01", "us-con02") {
  New-ADUser -Name $u -SamAccountName $u -UserPrincipalName "$u@empresa.local" `
    -AccountPassword $pass -Enabled $true -ChangePasswordAtLogon $true -Path $ou
  Add-ADGroupMember "G-Contabilidad" -Members $u
}
```

Mover un equipo recién unido a su OU:

```powershell
Get-ADComputer eq-con02 | Move-ADObject -TargetPath "OU=Contabilidad,OU=Equipos,$dom"
```

## Errores típicos

- Rutas mal escritas: `-Path` es un DN completo (`OU=...,DC=empresa,DC=local`), del nivel
  más bajo al más alto.
- Las OU nuevas vienen **protegidas contra eliminación**: para borrarlas,
  `Set-ADOrganizationalUnit <DN> -ProtectedFromAccidentalDeletion $false`.
- Crear el usuario sin `-Enabled $true`: queda deshabilitado.

## Advertencias

- No escribas contraseñas en claro en los scripts: usa `Read-Host -AsSecureString`.
- Un script que crea o borra objetos en bucle conviene probarlo antes con `-WhatIf`.

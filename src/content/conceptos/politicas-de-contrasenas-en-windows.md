---
titulo: Políticas de contraseñas en Windows
descripcion: "Dónde se configura la política de contraseñas en Windows: directiva local, Default Domain Policy y directivas de contraseña específicas (PSO) para administradores."
tipo: concepto
asignaturas: [bastionado]
extras: [windows]
etiquetas: [Windows, directiva de contraseñas, secpol.msc, Default Domain Policy, PSO, Fine-Grained Password Policy, bloqueo de cuenta, Active Directory]
tema: bastionado/control-acceso
orden: 10
actualizado: 2026-11-30
---

## Concepto

En Windows la [política de contraseñas](../politica-de-contrasenas/) se configura en tres
sitios, según el equipo esté o no en un dominio:

| Sitio | Afecta a | Dónde |
| --- | --- | --- |
| **Directiva local** | Cuentas locales de un equipo suelto | `secpol.msc` → Directivas de cuenta |
| **Default Domain Policy** | Todas las cuentas del dominio | GPO vinculada al dominio |
| **PSO** (directiva de contraseña específica) | Usuarios o grupos concretos del dominio | Centro de administración de AD → `System` → *Password Settings Container* |

## Parámetros

En `Configuración del equipo → Directivas → Configuración de Windows → Configuración de
seguridad → Directivas de cuenta`:

| Directiva de contraseñas | Directiva de bloqueo de cuenta |
| --- | --- |
| Exigir historial de contraseñas | Umbral de bloqueo de cuenta (intentos) |
| Vigencia máxima / mínima de la contraseña | Duración del bloqueo de cuenta |
| Longitud mínima de la contraseña | Restablecer el contador de bloqueos tras |
| La contraseña debe cumplir los requisitos de complejidad | |
| Almacenar contraseñas con cifrado reversible (dejar **deshabilitado**) | |

> [!NOTE] La complejidad de Windows
> "Cumplir los requisitos de complejidad" exige 3 de 4 tipos de carácter y que no contenga
> el nombre de usuario. No se puede ajustar: o se activa o no.

## Por qué existen las PSO

La política de contraseñas del dominio **solo** sale de las GPO vinculadas a la **raíz del
dominio**. Una GPO con otra política vinculada a una OU no cambia las contraseñas de los
usuarios del dominio. Para tener requisitos distintos (administradores con 15 caracteres)
se usan **PSO**:

- Se aplican a **usuarios** o **grupos globales de seguridad**, nunca a OU.
- Si a un usuario le tocan varias, gana la de **precedencia más baja** (1 gana a 10).
- Se crean en ADAC o con [PowerShell](../../herramientas/powershell-activedirectory/):

```powershell
New-ADFineGrainedPasswordPolicy -Name "PSO-Administradores" -Precedence 10 `
  -MinPasswordLength 15 -ComplexityEnabled $true -PasswordHistoryCount 5 `
  -MaxPasswordAge "60.00:00:00" -MinPasswordAge "1.00:00:00" `
  -LockoutThreshold 5 -LockoutDuration "00:10:00" -LockoutObservationWindow "00:10:00"
Add-ADFineGrainedPasswordPolicySubject "PSO-Administradores" -Subjects "G-Administradores"
Get-ADUserResultantPasswordPolicy adm01      # cuál le toca a un usuario
```

## Resumen

Equipo suelto: `secpol.msc`. Dominio: Default Domain Policy para todos y PSO aplicadas a
grupos para las excepciones. Las GPO de contraseñas vinculadas a una OU no sirven para
cuentas del dominio.

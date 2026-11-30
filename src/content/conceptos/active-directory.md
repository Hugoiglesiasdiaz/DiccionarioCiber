---
titulo: Active Directory
descripcion: "Qué es Active Directory: dominio, bosque y controlador de dominio, unidades organizativas frente a grupos, ámbitos de grupo y la estrategia AGDLP."
tipo: concepto
asignaturas: [bastionado]
extras: [windows]
etiquetas: [Active Directory, AD DS, dominio, bosque, controlador de dominio, DC, unidad organizativa, OU, grupo global, grupo local de dominio, AGDLP, Kerberos, DNS, LDAP]
tema: bastionado/control-acceso
orden: 8
actualizado: 2026-11-30
---

## Concepto

**Active Directory** (AD DS) es el directorio de Microsoft: una base de datos central con
los **usuarios, grupos y equipos** de una organización. Permite iniciar sesión con la
misma cuenta en cualquier equipo y aplicar configuración a todos desde un punto
([directivas de grupo](../directivas-de-grupo/)).

| Término | Qué es |
| --- | --- |
| **Dominio** | Unidad de administración con un nombre DNS: `empresa.local` |
| **Bosque** | Conjunto de dominios con confianza entre sí; el primero crea el bosque |
| **Controlador de dominio (DC)** | Servidor que guarda la base de datos y autentica (Kerberos) |
| **DNS** | Imprescindible: los equipos encuentran el DC por DNS |
| **Modo de restauración (DSRM)** | Cuenta local de emergencia del DC; su contraseña se fija al promoverlo |

> [!WARNING]
> Los equipos del dominio deben usar **el DC como servidor DNS**. Si usan el DNS del
> router, no encuentran el dominio y no se pueden unir.

## OU frente a grupos

Se confunden, pero sirven para cosas distintas:

| | Unidad organizativa (OU) | Grupo |
| --- | --- | --- |
| Sirve para | **Organizar y aplicar GPO** | **Dar permisos** |
| Un objeto puede estar en | Una sola OU | Muchos grupos |
| Se usa en permisos NTFS | No | Sí |

Por eso se crea una estructura de OU por departamento (para las GPO) y, dentro, un grupo
por departamento (para los permisos):

```text
empresa.local
├── Usuarios
│   ├── Contabilidad   → G-Contabilidad, us-con01, us-con02
│   └── Informática    → G-Informatica, us-inf01
└── Equipos
    ├── Contabilidad   → eq-con01, eq-con02
    └── Informática    → eq-inf01
```

> [!NOTE]
> Al unir un equipo al dominio cae en el contenedor `Computers`, que **no es una OU** y no
> admite GPO propias. Hay que moverlo a su OU.

## Ámbitos de grupo

| Ámbito | Miembros | Se usa en permisos de |
| --- | --- | --- |
| **Global** | Usuarios del mismo dominio | Cualquier dominio del bosque |
| **Local de dominio** | De cualquier dominio | Su dominio |
| **Universal** | De cualquier dominio del bosque | Cualquier dominio del bosque |

Además, el **tipo**: *seguridad* (sirve para permisos) o *distribución* (solo correo).

**AGDLP**: cuentas (**A**) en grupos **G**lobales por puesto, estos en grupos **D**omain
**L**ocal por recurso, y los **P**ermisos al grupo local. En un dominio pequeño basta con
dar permisos a los grupos globales.

## Resumen

AD centraliza usuarios, grupos y equipos. El DC autentica y hace de DNS. Las OU organizan y
reciben GPO; los grupos reciben permisos. Los equipos nuevos van a `Computers` y hay que
moverlos a su OU.

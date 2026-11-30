---
titulo: Control de acceso dinámico (DAC)
descripcion: "El Dynamic Access Control de Windows Server: notificaciones, propiedades de recurso, reglas y directivas de acceso central, y cómo se combinan con NTFS."
tipo: concepto
asignaturas: [bastionado]
extras: [windows]
etiquetas: [Dynamic Access Control, DAC, control de acceso dinámico, ABAC, notificaciones, claims, propiedad de recurso, regla de acceso central, CAR, directiva de acceso central, CAP, FSRM, clasificación, Kerberos]
tema: bastionado/control-acceso
orden: 13
actualizado: 2026-11-30
---

## Concepto

El **Control de acceso dinámico** (*Dynamic Access Control*) de Windows Server da permisos
a los archivos según **atributos** y no solo según grupos ([ABAC](../modelos-de-control-de-acceso/)).
Se etiqueta cada archivo (por ejemplo, *TipoDeInforme = Financiero*) y una regla central
dice quién puede abrir los archivos con esa etiqueta, en todos los servidores a la vez.

## Piezas

Todas se crean en el **Centro de administración de Active Directory** (ADAC) →
Control de acceso dinámico:

| Pieza | Qué es | Ejemplo |
| --- | --- | --- |
| **Tipo de notificación** (*claim*) | Atributo del usuario o equipo que viaja en su ticket Kerberos | `department` del usuario |
| **Propiedad de recurso** | Etiqueta que se pone a los archivos | `TipoDeInforme`: Técnico / Financiero |
| **Lista de propiedades de recurso** | Qué etiquetas ven los servidores de archivos | La *Global Resource Property List* |
| **Regla de acceso central** (CAR) | Condición sobre el recurso + permisos | Si `TipoDeInforme = Financiero` → G-Contabilidad, Control total |
| **Directiva de acceso central** (CAP) | Conjunto de reglas que se asigna a carpetas | `CAP-Informes` con las dos reglas |

## Cómo se despliega

```text
Propiedad de recurso → en la lista global → reglas (CAR) → directiva (CAP)
  → GPO que publica la CAP en los servidores de archivos
  → la carpeta usa la CAP (Seguridad → Opciones avanzadas → Directiva central)
  → se clasifican los archivos (pestaña Clasificación)
```

Requisitos:

- Nivel funcional de dominio **2012** o superior.
- Rol **Administrador de recursos del servidor de archivos** (FSRM) en el servidor de
  archivos: sin él no aparece la pestaña Clasificación.
- Si se usan notificaciones de usuario: en la *Default Domain Controllers Policy*, habilitar
  la **compatibilidad del KDC con notificaciones**.

## Cómo se combina

El acceso final es la **intersección** de las tres capas:

```text
permiso de recurso compartido  ∩  NTFS  ∩  directiva central (CAP)
```

Por eso se dejan abiertos el recurso compartido y NTFS (Usuarios autentificados) y es la
CAP la que restringe. Detalle de las dos primeras capas en [Permisos NTFS y de recurso
compartido](../permisos-ntfs-y-compartidos/).

Procedimiento completo en el caso [Control de acceso dinámico por tipo de
informe](../../casos/control-de-acceso-dinamico-informes/).

## Resumen

Etiquetas en los archivos + reglas centrales = permisos por atributos. Propiedad de
recurso → lista → CAR → CAP → GPO → carpeta → clasificar. El acceso final es la
intersección de recurso compartido, NTFS y CAP.

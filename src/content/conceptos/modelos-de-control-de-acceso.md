---
titulo: Modelos de control de acceso
descripcion: "DAC, MAC, RBAC y ABAC: quién decide los permisos en cada modelo, ejemplos en Linux y Windows, y por qué el «DAC» de Windows Server es otra cosa."
tipo: concepto
asignaturas: [bastionado]
etiquetas: [control de acceso, DAC, MAC, RBAC, ABAC, discrecional, obligatorio, roles, atributos, SELinux, AppArmor, mínimo privilegio, Dynamic Access Control]
tema: bastionado/control-acceso
orden: 3
actualizado: 2026-11-30
---

## Concepto

Un **modelo de control de acceso** define **quién decide** qué puede hacer cada usuario
con cada recurso. Todos parten del **mínimo privilegio**: cada uno, solo lo que necesita.

| Modelo | Quién decide | Basado en | Ejemplo |
| --- | --- | --- | --- |
| **DAC** (discrecional) | El **propietario** del recurso | Permisos que pone el dueño | `chmod` en Linux, permisos NTFS |
| **MAC** (obligatorio) | El **sistema**, por política central | Etiquetas de clasificación | SELinux, AppArmor, niveles militares |
| **RBAC** (por roles) | El administrador, por **puesto** | Rol o grupo | Grupo G-Contabilidad con acceso a Nóminas |
| **ABAC** (por atributos) | Reglas con **condiciones** | Atributos de usuario, recurso y contexto | "Departamento = Finanzas y documento = Financiero" |

> [!NOTE] Cuidado con las siglas
> En Windows Server, **DAC** significa *Dynamic Access Control* ([Control de acceso
> dinámico](../control-de-acceso-dinamico/)), que en realidad es un modelo **ABAC**. No
> tiene que ver con el DAC discrecional.

## Cómo se ven en la práctica

- **DAC**: el que crea una carpeta puede dar permiso a quien quiera. Flexible, pero cada
  usuario decide y es fácil que algo quede abierto.
- **RBAC**: los permisos se dan a grupos ([Active Directory](../active-directory/)) y los
  usuarios entran o salen de los grupos según su puesto. Es lo normal en una empresa.
- **ABAC**: con muchos recursos y combinaciones, los grupos se multiplican. Con atributos
  basta una regla: "los documentos etiquetados *Financiero* solo para Contabilidad".
- **MAC**: aunque el propietario quiera, no puede saltarse la política.

## Resumen

DAC: decide el dueño. MAC: decide el sistema. RBAC: permisos por grupo o puesto. ABAC:
reglas con atributos. El "DAC" de Windows Server es ABAC.

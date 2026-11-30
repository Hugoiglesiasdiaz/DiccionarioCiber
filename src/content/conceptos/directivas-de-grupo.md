---
titulo: Directivas de grupo (GPO)
descripcion: "Qué es una GPO, configuración de equipo frente a usuario, dónde se vincula, el orden LSDOU, herencia, exigir y cómo comprobar que se aplica."
tipo: concepto
asignaturas: [bastionado]
extras: [windows]
etiquetas: [GPO, directiva de grupo, Group Policy, gpmc.msc, LSDOU, herencia, exigido, Default Domain Policy, gpupdate, gpresult, Active Directory]
tema: bastionado/control-acceso
orden: 9
actualizado: 2026-11-30
---

## Concepto

Una **GPO** (*Group Policy Object*) es un paquete de configuraciones que se aplica a los
equipos y usuarios del dominio: seguridad, contraseñas, software, scripts, restricciones.
Se gestionan con la consola **Administración de directivas de grupo** (`gpmc.msc`).

Cada GPO tiene dos mitades:

| Mitad | Se aplica a | Cuándo |
| --- | --- | --- |
| **Configuración del equipo** | Los **equipos** de la OU | Al arrancar y cada ~90 min |
| **Configuración de usuario** | Los **usuarios** de la OU | Al iniciar sesión y cada ~90 min |

Una GPO con configuración de equipo vinculada a la OU de **usuarios** no hace nada: tiene
que llegar a donde están los objetos de equipo.

## Dónde se vincula y en qué orden

Una GPO se crea una vez y se **vincula** a sitio, dominio u OU. Se aplican en este orden
(**LSDOU**), y la última gana si hay conflicto:

```text
Local  →  Sitio  →  Dominio  →  OU padre  →  OU hija
                                              (gana)
```

| Opción | Efecto |
| --- | --- |
| **Bloquear herencia** (en una OU) | No recibe las GPO de arriba |
| **Exigido** (en un vínculo) | Esa GPO gana siempre y atraviesa los bloqueos |
| **Filtrado de seguridad** | Solo se aplica a los grupos indicados (por defecto, Usuarios autenticados) |

GPO que ya existen: **Default Domain Policy** (contraseñas del dominio) y **Default Domain
Controllers Policy** (solo DC). Mejor crear GPO nuevas que editar estas.

## Comprobar que se aplica

```powershell
gpupdate /force          # aplicar ya, sin esperar
gpresult /r              # qué GPO se han aplicado (ver herramienta gpresult)
```

Ver [gpresult](../../herramientas/gpresult/).

## Resumen

GPO = configuración centralizada. Equipo o usuario, según dónde estén los objetos. Orden
LSDOU, gana la más cercana salvo que otra sea "Exigida". `gpupdate /force` y `gpresult /r`
para probar.

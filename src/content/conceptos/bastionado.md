---
titulo: Bastionado (hardening)
descripcion: "Qué es bastionar un sistema, sus principios (mínimo privilegio, defensa en profundidad, reducir la superficie de ataque) y las guías que se siguen: CIS, CCN-STIC, ENS."
tipo: concepto
asignaturas: [bastionado]
etiquetas: [bastionado, hardening, securización, mínimo privilegio, defensa en profundidad, superficie de ataque, CIS Benchmarks, CCN-STIC, ENS, línea base, configuración segura]
tema: bastionado/control-acceso
orden: 1
actualizado: 2026-11-30
---

## Concepto

**Bastionar** (*hardening*) es configurar un sistema o una red para que sea lo más difícil
posible de atacar: quitar lo que sobra, cerrar lo que no se usa y endurecer lo que queda.
Un sistema recién instalado viene pensado para que funcione todo, no para ser seguro:
servicios activos de más, cuentas por defecto, contraseñas débiles permitidas.

## Principios

| Principio | Qué significa | Ejemplo |
| --- | --- | --- |
| **Mínimo privilegio** | Cada usuario o servicio, solo los permisos que necesita | Administración local solo para soporte ([Grupos restringidos](../grupos-restringidos/)) |
| **Reducir la superficie de ataque** | Menos servicios, puertos, programas y cuentas = menos puntos de entrada | Desinstalar lo que no se usa, deshabilitar SMBv1 |
| **Defensa en profundidad** | Varias capas: si una falla, queda otra | Contraseña + MFA + bloqueo + registro |
| **Seguro por defecto** | Lo que no está permitido expresamente, está denegado | Cortafuegos que bloquea todo salvo lo necesario |
| **Separación de funciones** | Nadie acumula todo el poder | Cuenta de administrador distinta de la de uso diario |
| **Trazabilidad** | Todo queda registrado y se revisa | Registro de inicios de sesión fallidos |

## Qué se bastiona

| Área | Medidas típicas |
| --- | --- |
| **Cuentas y autenticación** | Política de contraseñas, bloqueo, MFA, quitar cuentas por defecto |
| **Control de acceso** | Permisos por grupos, mínimo privilegio, administradores restringidos |
| **Servicios y software** | Quitar lo que sobra, actualizar y parchear |
| **Red** | Cortafuegos, segmentación, cerrar puertos, cifrar las comunicaciones |
| **Registro y auditoría** | Activar logs, enviarlos a un sitio central, revisarlos |
| **Físico y arranque** | Contraseña de BIOS/UEFI, arranque seguro, cifrado de disco |

## Guías de referencia

No hace falta inventar la configuración: hay **líneas base** publicadas con lo que hay
que tocar en cada sistema.

| Guía | De quién | Para qué |
| --- | --- | --- |
| **CIS Benchmarks** | Center for Internet Security | Listas de configuración para Windows, Linux, navegadores, nubes… |
| **Guías CCN-STIC** | Centro Criptológico Nacional (España) | Bastionado de productos concretos; series 500 (Windows) y 600 (otros) |
| **ENS** | Esquema Nacional de Seguridad | Medidas obligatorias en la Administración pública española según la categoría del sistema |
| **Microsoft Security Baselines** | Microsoft | GPO ya preparadas con la configuración recomendada |

## Cómo se trabaja

```text
inventario → línea base → aplicar (GPO, PAM, scripts) → comprobar → mantener
```

Bastionar no se hace una vez: cada actualización, programa nuevo o cambio de personal
puede abrir algo, así que se revisa periódicamente.

## Resumen

Bastionar es quitar lo que sobra y endurecer lo que queda. Principios: mínimo privilegio,
menos superficie de ataque, varias capas, denegar por defecto y registrarlo todo. Se
siguen guías como CIS o CCN-STIC en vez de improvisar.

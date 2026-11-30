---
titulo: Niveles de prueba
descripcion: "Pruebas funcionales de menor a mayor alcance: unidad, integración, sistema y aceptación (humo, alfa, beta, canario), y las de regresión en cada versión."
tipo: concepto
asignaturas: [produccion]
etiquetas: [pruebas unitarias, integración, sistema, aceptación, humo, smoke test, alfa, beta, canary, regresión, big bang, top-down, bottom-up]
tema: produccion/pruebas
orden: 4
actualizado: 2026-11-30
---

## Concepto

Las pruebas funcionales se hacen en niveles, de la pieza más pequeña al sistema completo
en manos del usuario. Cada nivel se hace cuando el anterior ya pasa.

| Nivel | Qué prueba | Quién | Normalmente |
| --- | --- | --- | --- |
| **Unidad** | Un método, una clase, un módulo aislado | Desarrollo | Automático |
| **Integración** | Que las unidades se comunican bien entre sí | Desarrollo | Automático |
| **Sistema** | El sistema completo, de extremo a extremo | Equipo de pruebas | Mixto |
| **Aceptación** | Que el usuario final lo acepta | Cliente o usuarios | Manual |
| **Regresión** | Que una versión nueva no rompe lo que ya funcionaba | Todos | Automático |

## Pruebas de unidad

Prueban porciones pequeñas de software, como un método o una clase, para ver si
funcionan correctamente. Insisten en los **casos extremos**: valores nulos, límites de un
rango, tipos o codificaciones inesperadas. Una variante es el *testing* **aleatorio**
(*fuzzing*), que genera entradas al azar. Cómo se escriben: [Pruebas
unitarias](../pruebas-unitarias/).

## Pruebas de integración

Comprueban que las unidades funcionan **juntas**: la comunicación entre componentes,
tanto de software como de hardware.

| Estrategia | Cómo |
| --- | --- |
| **Big bang** | Se junta todo y se prueba a la vez. Rápido, pero cuesta saber dónde está el fallo |
| **Top-down** | Desde los módulos superiores hacia abajo; lo que falta se simula con *stubs* |
| **Bottom-up** | Desde los módulos de abajo; lo que los llama se simula con *drivers* |

También se prueba la integración entre capas (interfaz, lógica, datos), entre cliente y
servidor o con un bus o *backbone* común.

## Pruebas de sistema

Verifican que **todo el sistema** funciona en un entorno lo más parecido posible al real.
Algunos autores incluyen aquí pruebas no funcionales (rendimiento, seguridad), porque se
hacen sobre el sistema completo.

## Pruebas de aceptación

Comprueban si el software lo **aceptan los usuarios finales**. Suelen ser manuales y se
hacen en rondas con entornos cada vez más realistas, con encuestas y estadísticas.

| Tipo | Cuándo | Para qué |
| --- | --- | --- |
| **De humo** (*smoke test*) | Tras cada despliegue | Revisión rápida de que lo básico arranca y "no explota" |
| **Alfa** | Durante el desarrollo | Ver qué espera el cliente, en el entorno del desarrollador |
| **Beta** | Con el desarrollo terminado | Usuarios reales en su entorno encuentran los fallos que se escaparon |
| **Aceptación** | Al liberar la versión | Confirmar con el público general |

Las **versiones canario** dan la nueva versión solo a una parte de los usuarios para
limitar el daño si algo falla; si va bien, se extiende al resto.

## Pruebas de regresión

Se repiten **cada vez que sale una versión nueva**, para ver si:

- se han introducido errores nuevos o han reaparecido otros ya corregidos,
- una funcionalidad nueva rompe otras, nuevas o antiguas.

Pueden repetir todos los niveles o solo una parte. Por eso conviene tener las pruebas
automatizadas: se lanzan enteras en cada cambio (integración continua).

> [!TIP] En seguridad
> Cuando se corrige una vulnerabilidad, se añade un test que la reproduzca. Así, si una
> versión futura la reintroduce, la regresión lo detecta.

## Resumen

Unidad → integración → sistema → aceptación (humo, alfa, beta, canario). En cada versión
nueva, regresión. Cuanto más abajo, más automatizado.

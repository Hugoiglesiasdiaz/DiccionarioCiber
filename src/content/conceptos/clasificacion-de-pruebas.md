---
titulo: Clasificación de las pruebas
descripcion: "Las cuatro formas de clasificar una prueba: manual o automática, estática o dinámica, caja negra o caja blanca, funcional o no funcional."
tipo: concepto
asignaturas: [produccion]
etiquetas: [pruebas, automatización, estáticas, dinámicas, caja negra, caja blanca, funcionales, no funcionales, SAST, DAST]
tema: produccion/pruebas
orden: 2
actualizado: 2026-11-30
---

## Concepto

Una misma prueba se puede clasificar de cuatro formas a la vez. Por ejemplo, un test
JUnit de un método es **automático**, **dinámico**, normalmente de **caja negra** y
**funcional**.

| Criterio | Tipos |
| --- | --- |
| Cómo se lleva a cabo | Manuales · Automáticas |
| Si se ejecuta el código | Estáticas · Dinámicas |
| El enfoque | Caja negra · Caja blanca |
| Qué verifican | Funcionales · No funcionales |

## Manuales o automáticas

- **Manuales**: una persona ejecuta los pasos y mira el resultado. Requieren esfuerzo y
  son caras de repetir.
- **Automáticas**: un programa lanza las pruebas y genera un informe al momento. Como el
  software cambia constantemente, se intenta automatizar todo lo posible para lanzarlas
  en cualquier momento, casi sin coste (por ejemplo, en cada *commit*).

No todo se puede automatizar: la usabilidad o una prueba de aceptación con el cliente
suelen ser manuales.

## Estáticas o dinámicas

| | Estáticas | Dinámicas |
| --- | --- | --- |
| ¿Ejecutan el código? | No | Sí |
| Ejemplos | Revisión de la documentación, inspección o revisión de código, análisis estático con herramientas (linters, SAST) | Tests unitarios, pruebas de carga, escáneres sobre la aplicación en marcha (DAST) |
| Ventaja | Detectan fallos pronto, sin entorno de ejecución | Ven el comportamiento real |

Las dos pueden ser manuales o automáticas.

## Caja negra o caja blanca

- **Caja negra**: solo miran **entradas y salidas**, sin saber cómo está implementado.
  Sirven, por ejemplo, para comprobar que una interfaz cumple lo que promete. Las
  técnicas para elegir los casos están en [Técnicas de caja negra](../tecnicas-de-caja-negra/).
- **Caja blanca**: conocen el **código** y lo usan para diseñar las pruebas: recorrer
  cada camino, cada condición, cada bucle (cero, una y muchas iteraciones). Suelen
  hacerse antes que las de caja negra.

```text
if (edad >= 18) acceso(); else rechazo();
```

Caja blanca exige al menos un caso por cada rama: una edad que entre en el `if` y otra en
el `else`.

## Funcionales o no funcionales

- **Funcionales**: comprueban **qué hace** el software, que el programa o sus partes
  funcionan correctamente. Son las de [Niveles de prueba](../niveles-de-prueba/).
- **No funcionales**: comprueban **cómo lo hace**: rendimiento, seguridad, usabilidad,
  accesibilidad, compatibilidad, escalabilidad, portabilidad. Ver
  [Pruebas no funcionales](../pruebas-no-funcionales/).

## Resumen

Toda prueba es manual o automática, estática o dinámica, de caja negra o blanca, y
funcional o no funcional. Se intenta automatizar todo lo que se pueda.

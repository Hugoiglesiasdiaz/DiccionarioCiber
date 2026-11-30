---
titulo: Pruebas de software
descripcion: "Por qué se prueba el software, la diferencia entre verificación y validación, qué es la verificación formal y por qué en la práctica se usan pruebas."
tipo: concepto
asignaturas: [produccion]
etiquetas: [pruebas, testing, verificación, validación, verificación formal, calidad, vulnerabilidades]
tema: produccion/pruebas
orden: 1
actualizado: 2026-11-30
---

## Concepto

El desarrollo de software es un proceso complejo y es casi seguro que se cuelan
**errores** de diseño o de implementación. Además de hacer que el programa no cumpla lo
que se pide, muchos de esos errores son **vulnerabilidades** que un atacante puede
aprovechar. Por eso probar el software forma parte de ponerlo en producción de forma
segura.

## Verificación y validación

| | Pregunta | Se comprueba contra |
| --- | --- | --- |
| **Verificación** | ¿Estamos construyendo el producto **correctamente**? | Los requisitos: el código está bien hecho y se comporta como se especificó |
| **Validación** | ¿Estamos construyendo el producto **correcto**? | Las necesidades del usuario: cubre todos los casos de uso |

Un programa puede pasar la verificación (hace exactamente lo especificado) y fallar la
validación (lo especificado no era lo que el usuario necesitaba).

## Verificación formal

Consiste en **demostrar matemáticamente** que el código cumple su especificación, con
precondiciones, invariantes y postcondiciones. Por ejemplo, para un bucle que busca el
máximo de un array:

```text
Precondición:   el array tiene al menos un elemento (n > 0)
Invariante:     tras recorrer i elementos, max es el mayor de esos i
Postcondición:  max es el mayor de todo el array
Terminación:    el bucle acaba cuando i ≥ n
```

Es tan costosa que solo se aplica a elementos críticos: hardware, aviónica, software
espacial o médico.

## Pruebas

En el resto de casos se hacen **pruebas** (*tests*): ejecuciones o revisiones menos
formales que comprueban, por ejemplo:

- que el código se ejecuta sin errores aparentes,
- que da el resultado esperado con entradas normales y extremas,
- que aguanta la carga de usuarios o de datos prevista.

> [!NOTE]
> Las pruebas demuestran la presencia de errores, no su ausencia. Que todos los tests
> pasen solo significa que no han encontrado fallos en lo que se ha probado.

## Cómo se organizan

- [Clasificación de las pruebas](../clasificacion-de-pruebas/): manuales o automáticas,
  estáticas o dinámicas, de caja negra o blanca, funcionales o no funcionales.
- [Técnicas de caja negra](../tecnicas-de-caja-negra/): cómo elegir los casos de prueba.
- [Niveles de prueba](../niveles-de-prueba/): unidad, integración, sistema, aceptación y
  regresión.
- [Pruebas no funcionales](../pruebas-no-funcionales/): rendimiento, compatibilidad,
  usabilidad, escalabilidad.
- [Pruebas unitarias](../pruebas-unitarias/): cómo se escriben en Java y Python.

## Resumen

Verificar es comprobar que cumple los requisitos. Validar es comprobar que sirve al
usuario. La verificación formal demuestra la corrección, pero es muy cara, así que lo
habitual es probar, idealmente de forma automática.

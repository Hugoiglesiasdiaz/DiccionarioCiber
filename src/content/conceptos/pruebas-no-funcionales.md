---
titulo: Pruebas no funcionales
descripcion: "Pruebas que comprueban cómo funciona el software: rendimiento (carga, estrés, estabilidad, pico), compatibilidad, usabilidad, escalabilidad y tolerancia a fallos."
tipo: concepto
asignaturas: [produccion]
etiquetas: [rendimiento, carga, estrés, estabilidad, pico, compatibilidad, usabilidad, escalabilidad, tolerancia a fallos, no funcionales]
tema: produccion/pruebas
orden: 5
actualizado: 2026-11-30
---

## Concepto

Las pruebas no funcionales no miran si el resultado es correcto, sino **cómo** se
comporta el sistema: si es rápido, si aguanta, si funciona en otros entornos, si es fácil
de usar.

## Rendimiento

Comprueban si el programa **se ejecuta rápido** y **consume pocos recursos**. A menudo se
hacen sin requisitos detallados (nadie dijo cuántos usuarios debía soportar), así que
también sirven para averiguarlo.

| Tipo | Cómo es la carga | Qué se busca |
| --- | --- | --- |
| **Carga** | La esperada (usuarios o datos normales) | Que cumple los tiempos previstos |
| **Estrés** | Aumenta poco a poco hasta que falla | El **punto de ruptura** y cómo falla |
| **Estabilidad** (*soak*) | Normal, durante horas o días | Fugas de memoria, degradación con el tiempo |
| **Pico** (*spike*) | Subidas y bajadas bruscas | Si se recupera tras el pico |

```text
usuarios
  ▲         estrés: sube hasta romper        pico:   ▁▁█▁▁█▁▁
  │       ╱                                  carga:  ▁▁▁▁▁▁▁▁ (esperada)
  │     ╱                                    estabilidad: igual, pero 48 h
  └─────────────▶ tiempo
```

> [!WARNING] Seguridad
> Una prueba de estrés contra un sistema en producción es, en la práctica, una
> denegación de servicio. Se hace en un entorno de pruebas o con autorización y en la
> ventana acordada.

## Compatibilidad

Comprueban el funcionamiento en **entornos distintos**: sistemas operativos,
navegadores, dispositivos, y entre versiones del mismo producto (compatibilidad **hacia
atrás**: que la versión nueva abra los ficheros de la antigua). Los fallos pueden ser
funcionales o solo estéticos.

## Usabilidad

Comprueban si el usuario tiene **problemas para interactuar** con el sistema:

- si le aparecen errores inesperados,
- si hace sus tareas de forma rápida y eficiente,
- si se pierde al volver tras un tiempo sin usarlo,
- si le provoca emociones positivas o negativas.

Son casi siempre manuales: se observa a usuarios reales.

## Escalabilidad y tolerancia a fallos

- **Escalabilidad**: si el sistema soporta un **aumento de la demanda**, por ejemplo
  añadiendo nodos o recursos, y si el rendimiento crece en proporción.
- **Tolerancia a fallos**: si **sigue funcionando cuando falla** uno o varios nodos (se
  apaga un servidor, cae la base de datos principal y entra la réplica).

Las dos están ligadas a la **disponibilidad** de la [triada
CIA](../seguridad-de-la-informacion/).

## Resumen

Rendimiento (carga, estrés, estabilidad, pico), compatibilidad, usabilidad,
escalabilidad y tolerancia a fallos. No preguntan si funciona, sino cómo de bien.

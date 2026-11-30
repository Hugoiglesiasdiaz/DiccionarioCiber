---
titulo: Técnicas de caja negra
descripcion: "Cómo elegir pocos casos de prueba que encuentren muchos fallos: particiones de equivalencia, análisis de valores límite y conjetura de errores, con ejemplos."
tipo: concepto
asignaturas: [produccion]
etiquetas: [caja negra, particiones de equivalencia, valores límite, conjetura de errores, casos de prueba, diseño de pruebas]
tema: produccion/pruebas
orden: 3
actualizado: 2026-11-30
---

## Concepto

Probar todas las entradas posibles es imposible: un método con dos `int` tiene más de
10¹⁹ combinaciones. Las técnicas de caja negra eligen **pocos casos que representen a
todos** sin mirar el código.

## Particiones de equivalencia

Se agrupan las entradas en **clases** que el programa debería tratar igual. Basta con
probar un valor de cada clase, porque si falla uno, fallarán todos.

Ejemplo: una web para mayores de edad que pide la edad.

| Clase | Rango | Válida | Valor de prueba |
| --- | --- | --- | --- |
| Menores | 0 – 17 | No | 10 |
| Adultos | 18 – 120 | Sí | 40 |
| Negativos | < 0 | No | -5 |
| Imposibles | > 120 | No | 200 |
| No numérica | "abc", vacío | No | "abc" |

## Análisis de valores límite

Los errores se acumulan en los **bordes** de las clases (`>` en vez de `>=`, un
`for` que se pasa en uno). Se prueba cada límite y sus vecinos:

| Límite | Valores |
| --- | --- |
| Menor / adulto | **17**, **18**, 19 |
| Inferior | **-1**, **0**, 1 |
| Superior | 119, **120**, **121** |

Con números enteros también son límites los del propio tipo: `Integer.MAX_VALUE`,
`Integer.MIN_VALUE`, cero y los negativos. Ver el
[caso de la calculadora](../../casos/pruebas-unitarias-calculadora/).

## Conjetura de errores

Con la experiencia, se listan errores que **suelen ocurrir** aunque la especificación no
los mencione:

- Entradas vacías, `null`, espacios o texto muy largo.
- Caracteres especiales, acentos o emojis; comillas (`'`), que delatan
  [inyecciones](../owasp-top-ten/).
- Dividir entre cero, desbordamientos, números con decimales donde se esperan enteros.
- Login con un usuario no registrado, dos veces el mismo usuario, sesión caducada.

> [!TIP] Seguridad
> La conjetura de errores es la puerta a las pruebas de seguridad: casi todos los ataques
> consisten en dar una entrada que el programador no esperaba.

## Resumen

Una clase de equivalencia, un valor. Además, los valores en los límites y sus vecinos.
Y por último, los errores típicos que la experiencia dice que aparecen.

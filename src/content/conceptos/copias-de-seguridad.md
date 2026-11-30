---
titulo: Copias de seguridad
descripcion: "La regla 3-2-1, tipos de copia (completa, incremental, diferencial), copias inmutables o desconectadas contra el ransomware y por qué hay que probar la restauración."
tipo: concepto
asignaturas: [incidentes]
etiquetas: [copias de seguridad, backup, 3-2-1, 3-2-1-1-0, completa, incremental, diferencial, inmutable, offline, restauración, RPO, RTO, ransomware]
tema: incidentes/introduccion
orden: 9
actualizado: 2026-11-30
---

## Concepto

Una **copia de seguridad** es un duplicado de la información guardado aparte para poder
**recuperarla** si el original se pierde: borrado, avería, robo o
[ransomware](../ransomware/). Es la medida que más incidentes convierte de "desastre" en
"susto".

## Regla 3-2-1

```text
3 copias   →  los datos originales + 2 copias
2 soportes →  en dos tipos de almacenamiento distintos (disco y nube, NAS y cinta)
1 fuera    →  al menos una fuera de la oficina
```

La versión actual, **3-2-1-1-0**, añade:

- **1 desconectada o inmutable**: una copia que el ransomware no pueda alcanzar ni borrar
  (disco que se desconecta, cinta, almacenamiento en la nube que no permite borrar durante
  un tiempo).
- **0 errores**: comprobar que las copias se pueden restaurar.

## Tipos

| Tipo | Copia | Ventaja | Inconveniente |
| --- | --- | --- | --- |
| **Completa** | Todo | Restaurar es sencillo | Lenta y ocupa mucho |
| **Incremental** | Lo cambiado desde la **última copia** (de cualquier tipo) | Rápida, ocupa poco | Para restaurar hacen falta la completa y **todas** las incrementales |
| **Diferencial** | Lo cambiado desde la **última completa** | Restaurar: completa + la última diferencial | Crece cada día hasta la siguiente completa |

Lo habitual: una completa semanal y incrementales o diferenciales diarias.

## Cuánto se puede perder y cuánto tardar

| Término | Pregunta | Lo decide |
| --- | --- | --- |
| **RPO** (*Recovery Point Objective*) | ¿Cuántos datos puedo perder? | La frecuencia de las copias (diaria = hasta 24 h perdidas) |
| **RTO** (*Recovery Time Objective*) | ¿Cuánto tiempo puedo estar parado? | La velocidad de la restauración |

## Errores típicos

- Copias en un disco **siempre conectado** o en una carpeta de red: el ransomware las cifra
  también.
- **No probar** nunca la restauración y descubrir el día del incidente que no funciona.
- Copiar solo los documentos y olvidar bases de datos, correo o configuraciones.
- Copias sin cifrar que acaban en manos de otros (si se roba el disco, se roban los datos).
- Confundir **sincronizar** (OneDrive, Dropbox) con copia: si se borra o cifra el original,
  el cambio se sincroniza.

## Resumen

Regla 3-2-1, con una copia desconectada o inmutable y la restauración probada. Completa +
incrementales o diferenciales. RPO es cuántos datos puedes perder; RTO, cuánto tardas en
volver.

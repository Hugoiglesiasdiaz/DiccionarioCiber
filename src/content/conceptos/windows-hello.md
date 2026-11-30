---
titulo: Windows Hello (PIN y huella)
descripcion: "Cómo funciona Windows Hello: el PIN ligado al TPM, la huella que lo desbloquea, los requisitos y los pasos para activar el inicio de sesión con huella."
tipo: concepto
asignaturas: [bastionado]
extras: [windows]
etiquetas: [Windows Hello, huella, biometría, PIN, TPM, Windows 11, inicio de sesión]
tema: bastionado/control-acceso
orden: 7
actualizado: 2026-11-30
---

## Concepto

**Windows Hello** es el inicio de sesión de Windows sin contraseña: **PIN**, **huella** o
**cara**. La idea clave:

- El PIN **no es una contraseña corta**. Está ligado a **ese equipo**: desbloquea una
  clave guardada en el chip **TPM**. Si roban el PIN, no sirve en otro equipo.
- La huella **no sustituye al PIN, lo desbloquea**. Por eso hay que crear el PIN primero, y
  para crear el PIN la cuenta tiene que tener contraseña.

```text
contraseña de la cuenta  →  permite crear el PIN  →  permite registrar la huella
```

## Requisitos

| Requisito | Cómo se comprueba |
| --- | --- |
| TPM 2.0 | `tpm.msc` |
| Lector compatible con Windows Hello | Administrador de dispositivos → Dispositivos biométricos |
| Controlador del fabricante | Propiedades del lector → Controlador |
| Servicio biométrico en marcha | `services.msc` → Servicio biométrico de Windows |
| Cuenta con contraseña y PIN | Configuración → Cuentas → Opciones de inicio de sesión |

## Activarlo

1. Configuración → Cuentas → Opciones de inicio de sesión → **PIN** → Configurar.
2. **Reconocimiento de huella digital** → Configurar → Comenzar → introducir el PIN.
3. Tocar el sensor varias veces cambiando un poco la posición.
4. **Agregar otro dedo**, mejor de la otra mano (por si hay un corte).
5. Comprobar que abre sesión con la huella **y** con el PIN.

> [!TIP]
> Activa "requerir inicio de sesión al reanudar desde la suspensión". Si no, el equipo se
> despierta sin pedir nada y la huella no protege.

Para quitarla: Reconocimiento de huella digital → **Quitar**. Borra todas las huellas y
deja el PIN.

En un dominio se controla por GPO: `Configuración del equipo → Plantillas administrativas →
Componentes de Windows → Biometría` y `Windows Hello para empresas`.

## Resumen

Contraseña → PIN (ligado al TPM del equipo) → huella. Registrar dos dedos, dejar el PIN
como alternativa y pedir inicio de sesión al despertar.

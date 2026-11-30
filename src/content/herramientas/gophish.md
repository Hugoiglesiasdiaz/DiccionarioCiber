---
titulo: Gophish
descripcion: "Plataforma libre para simulacros de phishing de concienciación: grupos, plantillas, campañas y resultados, probada en laboratorio con MailHog."
tipo: herramienta
asignaturas: [incidentes]
extras: [comandos]
etiquetas: [Gophish, simulacro de phishing, concienciación, campaña, MailHog, plantilla, sending profile, landing page, métricas]
actualizado: 2026-11-30
---

## Qué es

**Gophish** es una plataforma libre para hacer **simulacros de phishing** en una
organización: envía correos de prueba a la plantilla y mide quién los abre, quién hace
clic y quién lo reporta. Es una herramienta de [concienciación](../../conceptos/factor-humano/);
teoría del ataque en [Phishing](../../conceptos/phishing/).

## Para qué sirve

- Medir el punto de partida de una organización antes de formar.
- Entrenar a detectar el engaño con ejemplos realistas.
- Comprobar si la formación funciona repitiendo el simulacro meses después.

## Comandos habituales

Es un único binario (descargado de la página de versiones del proyecto en GitHub):

```bash
unzip gophish-*-linux-64bit.zip -d gophish && cd gophish
chmod +x gophish
sudo ./gophish      # muestra en consola la contraseña inicial de admin
```

| Puerto | Uso |
| --- | --- |
| `https://127.0.0.1:3333` | Panel de administración |
| `http://<ip>:80` | Página a la que llevan los enlaces del simulacro |

En laboratorio, los correos no salen a Internet: se envían a **MailHog**, un servidor SMTP
falso que los muestra en una web (SMTP en el puerto `1025`, buzón en
`http://127.0.0.1:8025`).

Piezas que se configuran en el panel, en este orden:

| Pieza | Qué es |
| --- | --- |
| **Sending Profiles** | Servidor SMTP de salida (MailHog: `127.0.0.1:1025`); botón *Send Test Email* |
| **Users & Groups** | Destinatarios: nombre, apellidos, correo y puesto (se puede importar CSV) |
| **Email Templates** | El correo; `{{.FirstName}}` personaliza y `{{.URL}}` es el enlace con seguimiento |
| **Landing Pages** | Página que se ve al hacer clic: lo recomendable es una página de **"esto era un simulacro"** con consejos |
| **Campaigns** | Une todo: plantilla, página, perfil de envío, grupo y fecha |

## Ejemplo práctico

Resultados de una campaña de prueba con 20 destinatarios ficticios:

| Métrica | Valor |
| --- | --- |
| Correos enviados | 20 |
| Abiertos | 14 (70 %) |
| Clic en el enlace | 6 (30 %) |
| Reportados a soporte | 3 (15 %) |

La métrica importante a largo plazo es que **bajen los clics y suban los reportes**.
Caso completo en [Simulacro de phishing](../../casos/simulacro-de-phishing/).

## Errores típicos

- *Send Test Email* falla: el perfil de envío apunta a un puerto equivocado (MailHog usa
  1025, no 25).
- Los clics no se registran: la URL del *listener* de Gophish no es accesible desde el
  equipo del destinatario.
- La página de destino da error al enviar un formulario: la acción del formulario no
  apunta a Gophish. Mejor no usar formularios y mostrar directamente el aviso del
  simulacro.

## Advertencias

- Solo con **autorización escrita** de la dirección y sobre la **propia organización**.
  Avisar antes a soporte para que no lo traten como un ataque real.
- No recoger contraseñas reales: basta con medir el clic. Si la página pide credenciales,
  no deben guardarse.
- Los resultados se comunican de forma **agregada y sin señalar** a nadie: el objetivo es
  formar, no castigar.
- Cumplir el RGPD: se tratan datos del personal; informar y limitar quién ve los
  resultados.

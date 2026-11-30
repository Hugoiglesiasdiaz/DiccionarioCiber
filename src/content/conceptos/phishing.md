---
titulo: Phishing
descripcion: "El engaño que suplanta a un banco, una empresa o un servicio para robar contraseñas y datos: variantes (smishing, vishing, spear phishing), cómo reconocerlo y qué hacer."
tipo: concepto
asignaturas: [incidentes]
etiquetas: [phishing, ingeniería social, suplantación, smishing, vishing, spear phishing, whaling, quishing, BEC, fraude del CEO, MFA, correo]
tema: incidentes/introduccion
orden: 4
actualizado: 2026-11-30
---

## Concepto

El **phishing** es una técnica de **ingeniería social**: el atacante **se hace pasar** por
alguien de confianza (un banco, una empresa de paquetería, Hacienda, el propio jefe) para
que la víctima entregue contraseñas, datos bancarios o abra un archivo con malware. No
ataca un fallo técnico, sino la confianza de las personas.

## Variantes

| Variante | Canal | Ejemplo |
| --- | --- | --- |
| **Phishing** | Correo masivo | "Su cuenta será bloqueada, verifique sus datos aquí" |
| **Smishing** | SMS | "Su paquete está retenido, pague 1,99 € de aduanas" |
| **Vishing** | Llamada de voz | Falso técnico de soporte o del banco |
| **Quishing** | Código QR | QR pegado encima del de un parquímetro |
| **Spear phishing** | Correo **dirigido** a una persona, con datos reales suyos | Menciona a su jefe y un proyecto real |
| **Whaling** | Spear phishing a directivos | Al director financiero |
| **Fraude del CEO** (BEC) | Correo que suplanta a un directivo | "Haz esta transferencia urgente y confidencial" |

El spear phishing se prepara con información pública ([OSINT](../osint/)): redes
sociales, la web de la empresa.

## Cómo reconocerlo

| Señal | Qué mirar |
| --- | --- |
| **Urgencia o miedo** | "En 24 horas", "bloqueo", "multa" |
| **Remitente raro** | El dominio real: `soporte@banco-seguridad.com` no es del banco |
| **Enlace engañoso** | Pasa el ratón por encima: el texto dice una web y el enlace va a otra |
| **Te piden datos** | Ningún banco pide la contraseña ni el código SMS por correo |
| **Saludo genérico y errores** | "Estimado cliente" (aunque cada vez están mejor escritos) |
| **Adjuntos inesperados** | Facturas `.zip`, documentos que piden "habilitar macros" |

> [!WARNING]
> Con la IA los mensajes ya no tienen faltas y pueden imitar el estilo de una persona.
> La regla que sigue funcionando: ante cualquier petición inesperada de datos o dinero,
> **confirma por otro canal** (llama al número de siempre, no al del mensaje).

## Prevención

- **Concienciación** y **simulacros** de phishing ([Factor humano](../factor-humano/)).
- **MFA**: aunque roben la contraseña, falta el segundo factor. Mejor llaves FIDO2 o
  *passkeys*, que no se pueden introducir en una web falsa.
- Filtros antispam y antiphishing en el correo; SPF, DKIM y DMARC en el dominio propio para
  que no lo suplanten.
- Un canal fácil para **reportar** mensajes sospechosos.

## Si has caído

1. **Cambia la contraseña** de ese servicio y de cualquier otro donde la repitieras.
2. Si diste datos bancarios, **llama al banco** para bloquear la tarjeta.
3. **Avisa** a soporte o al responsable de seguridad: puede que otros hayan recibido lo
   mismo.
4. Revisa la actividad reciente de la cuenta y activa MFA.

## Resumen

Engaño por suplantación para robar datos. Llega por correo, SMS, llamada o QR. Señales:
urgencia, remitente o enlace raro, petición de datos. Defensa: formación, MFA, confirmar
por otro canal y reportar.

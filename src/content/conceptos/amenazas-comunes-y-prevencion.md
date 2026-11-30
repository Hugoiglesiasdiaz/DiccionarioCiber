---
titulo: Amenazas comunes y cómo prevenirlas
descripcion: "Tabla resumen de las amenazas más habituales para usuarios y organizaciones (ransomware, phishing, DDoS, robo de credenciales, fugas, Wi-Fi pública…) con su prevención."
tipo: concepto
asignaturas: [incidentes]
etiquetas: [amenazas, prevención, ransomware, phishing, DDoS, malware, credenciales, fuga de datos, Wi-Fi pública, dispositivos perdidos, parches, copias de seguridad]
tema: incidentes/introduccion
orden: 2
actualizado: 2026-11-30
---

## Concepto

Las tres amenazas que más se repiten hoy son el **[ransomware](../ransomware/)**, el
**[phishing](../phishing/)** y los **[ataques DDoS](../ataques-ddos/)**, cada una con su
nota. Esta tabla las reúne con el resto de amenazas frecuentes y su prevención.

## Tabla

| Amenaza | Qué pasa | Cómo se previene |
| --- | --- | --- |
| **Ransomware** | Cifran los archivos y piden un rescate | [Copias de seguridad](../copias-de-seguridad/) desconectadas, parches, mínimo privilegio |
| **Phishing** | Engañan para robar contraseñas o datos | Concienciación, comprobar remitente y enlace, MFA |
| **DDoS** | Saturan un servicio hasta tumbarlo | Servicio de mitigación, CDN, cortafuegos, limitar peticiones |
| **[Malware](../tipos-de-malware/) en general** | Programas que espían, roban o dan control | Antivirus/EDR, no instalar de fuentes dudosas, sin permisos de administrador |
| **Contraseñas débiles o repetidas** | Se adivinan o se prueban las filtradas en otro sitio | [Política de contraseñas](../politica-de-contrasenas/), gestor, MFA |
| **Software sin actualizar** | Se explotan fallos ya conocidos ([CVE](../cve/)) | Actualizaciones automáticas, inventario, parcheo rápido |
| **Fuga de datos** | Información confidencial sale de la organización | [Clasificar la información](../clasificacion-de-la-informacion/), control de accesos, cifrado |
| **USB desconocido** | Lleva malware o se ejecuta al conectarlo | No conectar memorias encontradas, bloquear USB por directiva |
| **Wi-Fi pública** | El tráfico se espía o se suplanta la red | VPN, evitar operaciones sensibles, HTTPS |
| **Dispositivo perdido o robado** | Quien lo encuentra accede a los datos | Cifrado de disco, bloqueo de pantalla, borrado remoto |
| **Error humano** | Borrar datos, enviar un correo a quien no toca | Copias, formación, revisión de destinatarios |
| **Personal interno malintencionado** | Un empleado roba o sabotea | Mínimo privilegio, registros, retirar accesos al salir |

## Lo que se repite

Casi todas las prevenciones son las mismas cinco medidas:

1. **Actualizar** sistemas y aplicaciones.
2. **Copias de seguridad** que se puedan restaurar.
3. **Autenticación fuerte**: buenas contraseñas y MFA.
4. **Mínimo privilegio**: nadie con más permisos de los que necesita.
5. **Concienciación**: que las personas reconozcan el engaño.

## Resumen

Ransomware, phishing y DDoS son las amenazas estrella, pero hay más. La mayoría se frena
con lo mismo: parches, copias, autenticación fuerte, mínimo privilegio y formación.

---
titulo: Taxonomía de incidentes
descripcion: "Para qué sirve clasificar los incidentes y la taxonomía que se usa en España (Guía Nacional, INCIBE-CERT, ENISA): las 10 clases y sus tipos con ejemplos."
tipo: concepto
asignaturas: [incidentes]
etiquetas: [taxonomía, clasificación de incidentes, Guía Nacional de Notificación y Gestión de Ciberincidentes, INCIBE-CERT, ENISA, eCSIRT.net, RSIT, contenido abusivo, código dañino, intrusión, disponibilidad, fraude, vulnerable, APT]
tema: incidentes/taxonomia
orden: 1
actualizado: 2026-11-30
---

## Concepto

Una **taxonomía de incidentes** es una lista común de **clases** y **tipos** para nombrar
los incidentes. Antes de gestionar un incidente hay que saber qué es, y llamarlo igual que
los demás:

- **Estandariza el lenguaje**: "phishing" significa lo mismo para la empresa, el CERT y la
  autoridad.
- **Facilita priorizar**: cada tipo tiene un nivel de peligrosidad asociado
  ([Peligrosidad, impacto y prioridad](../peligrosidad-e-impacto/)).
- Permite **estadísticas** comparables y **cumplir la normativa** de notificación.

En España se usa la de la **Guía Nacional de Notificación y Gestión de Ciberincidentes**
([la guía](../guia-nacional-de-notificacion/)), la misma que publica INCIBE-CERT. Está
alineada con la taxonomía de referencia europea: nació en el proyecto **eCSIRT.net** y hoy
la mantiene **ENISA** (*Reference Security Incident Taxonomy*).

## Clases y tipos

| Clase | Tipos de incidente | Ejemplo |
| --- | --- | --- |
| **Contenido abusivo** | Spam · Delito de odio · Pornografía infantil, contenido sexual o violento inadecuado | Correo masivo no solicitado; ciberacoso |
| **Contenido dañino** (código dañino) | Sistema infectado · Servidor C&C · Distribución de malware · Configuración de malware | Un equipo con un troyano que contacta con su servidor de mando y control |
| **Obtención de información** | Escaneo de redes · Análisis de paquetes (*sniffing*) · Ingeniería social | Escaneo de puertos desde Internet |
| **Intento de intrusión** | Explotación de vulnerabilidades conocidas · Intento de acceso con vulneración de credenciales · Ataque desconocido | Fuerza bruta contra el escritorio remoto |
| **Intrusión** | Compromiso de cuenta con privilegios · Compromiso de cuenta sin privilegios · Compromiso de aplicaciones · Robo (intrusión física) | Inyección SQL que da acceso a la base de datos |
| **Disponibilidad** | DoS · DDoS · Mala configuración · Sabotaje · Interrupciones | [DDoS](../ataques-ddos/) contra una tienda online; corte por inundación |
| **Compromiso de la información** | Acceso no autorizado · Modificación no autorizada · Pérdida de datos | Cifrado de archivos por [ransomware](../ransomware/); disco averiado sin copia |
| **Fraude** | Uso no autorizado de recursos · Derechos de autor · Suplantación · Phishing | [Phishing](../phishing/) que suplanta a un banco |
| **Vulnerable** | Criptografía débil · Amplificador DDoS · Servicios con acceso potencial no deseado · Revelación de información · Sistema vulnerable | Telnet o RDP expuestos a Internet; servidor sin parchear |
| **Otros** | Otros · APT | Ataque dirigido y persistente contra una organización concreta |

En la taxonomía actual de la web de INCIBE-CERT, la clase **Otros** incluye además
**ciberterrorismo** y **daños informáticos PIC** (contra infraestructuras críticas).

> [!NOTE] Vulnerable no es un ataque
> La clase **Vulnerable** se usa cuando aún no ha pasado nada, pero hay algo expuesto que
> lo facilitaría. El CERT avisa a la organización para que lo corrija antes de que se
> convierta en un incidente.

## Cómo clasificar

- Se elige la clase y el tipo que mejor describe **lo que ha ocurrido**, no la herramienta
  usada.
- Si un incidente encaja en **varios tipos**, se asigna el de **mayor peligrosidad**. Un
  *phishing* que acaba en el robo de una cuenta de administrador se clasifica como
  *compromiso de cuenta con privilegios*.
- La clasificación puede cambiar al investigar: lo que parecía un escaneo puede ser el
  inicio de una intrusión.

## Resumen

La taxonomía da nombre común a los incidentes. La de la Guía Nacional (alineada con
ENISA) tiene 10 clases: contenido abusivo, contenido dañino, obtención de información,
intento de intrusión, intrusión, disponibilidad, compromiso de la información, fraude,
vulnerable y otros. Si encaja en varias, gana la más peligrosa.

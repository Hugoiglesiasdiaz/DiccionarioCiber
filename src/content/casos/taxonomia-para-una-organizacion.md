---
titulo: Taxonomía de incidentes para una organización
descripcion: "Diseñar una taxonomía propia de dos niveles para una empresa pequeña, con ejemplos de cada tipo y su equivalencia en la Guía Nacional para poder notificar."
tipo: caso
asignaturas: [incidentes]
etiquetas: [taxonomía, clasificación de incidentes, Guía Nacional, mapeo, pyme, ENS, insider, seguridad física, triaje]
actualizado: 2026-11-30
---

## Contexto

Una empresa de desarrollo de 30 personas, sin SOC propio, mantiene aplicaciones web para
un ayuntamiento (por eso debe cumplir el ENS y notificar al CCN-CERT o INCIBE-CERT). Necesita
una [taxonomía](../../conceptos/taxonomia-de-incidentes/) **sencilla** para que el
técnico de guardia clasifique rápido, pero que se pueda **traducir** a la Guía Nacional.
Empresa y ejemplos son ficticios.

## Entorno

- Servicios: portal web municipal, servidor de desarrollo expuesto a Internet, correo en
  la nube, portátiles.
- Referencias: [Guía Nacional](../../conceptos/guia-nacional-de-notificacion/) y
  [taxonomías comparadas](../../conceptos/taxonomias-comparadas/).

## Desarrollo

### 1. Criterios de diseño

- **Dos niveles** (categoría → tipo), con nombres que entienda cualquiera.
- Pocas categorías, **funcionales**: por cómo se responde, no por la técnica.
- Una columna de **equivalencia** con la Guía Nacional.
- Incluir lo que la Guía cubre mal: **errores humanos**, **seguridad física** y **amenaza
  interna**.

### 2. Taxonomía

| Categoría | Tipo | Ejemplo | Guía Nacional |
| --- | --- | --- | --- |
| **1. Engaño y fraude** | 1.1 Phishing de credenciales | Correo que imita al soporte del cliente pidiendo cambiar la contraseña de la VPN | Fraude → Phishing |
| | 1.2 Fraude del CEO | Orden urgente de pagar una factura falsa | Fraude → Suplantación |
| **2. Malware** | 2.1 Ransomware | Un adjunto cifra las carpetas compartidas | Compromiso de la información → Modificación no autorizada |
| | 2.2 Troyano / robo de contraseñas | Una herramienta falsa roba las contraseñas del navegador | Contenido dañino → Sistema infectado |
| **3. Accesos indebidos** | 3.1 Fuerza bruta | Cientos de intentos SSH contra el servidor de desarrollo | Intento de intrusión → Vulneración de credenciales |
| | 3.2 Cuenta comprometida | Login de un administrador desde otro país de madrugada | Intrusión → Compromiso de cuenta con privilegios |
| **4. Ataques a la web** | 4.1 Explotación de la aplicación | Inyección SQL en el formulario de incidencias ciudadanas | Intrusión → Compromiso de aplicaciones |
| | 4.2 Desfiguración (*defacement*) | Cambian la portada del portal | Compromiso de la información → Modificación no autorizada |
| **5. Disponibilidad** | 5.1 DDoS | Saturación de la web de cita previa en plazo de impuestos | Disponibilidad → DDoS |
| | 5.2 Fallo de infraestructura | Disco lleno o corte de luz sin SAI | Disponibilidad → Interrupciones / Mala configuración |
| **6. Fuga de datos** | 6.1 Robo de datos | Extracción de una base de datos con datos de vecinos | Compromiso de la información → Acceso no autorizado |
| | 6.2 Exposición por error | Un desarrollador sube claves de API a un repositorio público | Vulnerable → Revelación de información |
| **7. Reconocimiento** | 7.1 Escaneo | Barrido de puertos contra la red de la empresa | Obtención de información → Escaneo de redes |
| | 7.2 Enumeración de usuarios | Pruebas masivas para ver qué correos existen | Obtención de información → Escaneo de redes |
| **8. Físico e interno** | 8.1 Acceso físico | Entrada a la sala de servidores con una tarjeta perdida | Intrusión → Robo |
| | 8.2 Pérdida o robo de equipos | Portátil sin cifrar robado de un coche | Compromiso de la información → Pérdida de datos |
| | 8.3 Abuso de un empleado | Alguien que se va descarga contratos y código | Compromiso de la información → Acceso no autorizado |

### 3. Cómo se usa

1. El técnico elige **categoría y tipo** de la tabla interna.
2. La columna de la derecha da la clase y el tipo oficiales, y con ellos la
   [peligrosidad](../../conceptos/peligrosidad-e-impacto/).
3. Si es alto, muy alto o crítico, se notifica al CSIRT de referencia en el plazo de la
   Guía.

## Conclusiones

- 8 categorías y 17 tipos: suficientemente pequeña para usarla con prisa, y cubre malware,
  intrusión, disponibilidad, fuga, fraude, reconocimiento, físico e interno.
- La equivalencia con la Guía Nacional evita clasificar dos veces cuando hay que notificar.
- Algunos tipos internos (exposición por error, abuso interno) no tienen un equivalente
  exacto: se elige el más cercano y se explica en la notificación.

---
titulo: Simulacro de phishing con Gophish
descripcion: "Planificar, lanzar en laboratorio y analizar un simulacro de phishing de concienciación con Gophish y MailHog, y sacar de los resultados las medidas de formación."
tipo: caso
asignaturas: [incidentes]
extras: [comandos]
etiquetas: [Gophish, MailHog, simulacro de phishing, concienciación, pretexto, campaña, métricas, whaling, MFA, FIDO2, formación]
actualizado: 2026-11-30
---

## Contexto

Antes de una campaña de formación, una empresa quiere saber **cuántos empleados caerían**
en un phishing y **quién lo reportaría**. Se prepara un simulacro con
[Gophish](../../herramientas/gophish/) en laboratorio. Teoría en
[Phishing](../../conceptos/phishing/) y [El factor
humano](../../conceptos/factor-humano/). Empresa, personas y dominios son ficticios.

## Entorno

- Máquina Linux de laboratorio con Gophish (panel en `https://127.0.0.1:3333`).
- **MailHog** como servidor de correo falso: recibe los correos en el puerto 1025 y los
  muestra en `http://127.0.0.1:8025`. Ningún correo sale a Internet.
- 20 destinatarios ficticios en cuatro departamentos: dirección, técnicos, administración
  y comercial.
- Autorización escrita (simulada) de la dirección.

## Desarrollo

### 1. Planificación

| Decisión | Elegido |
| --- | --- |
| Objetivo | Medir clics y reportes antes de formar |
| Pretexto | Aviso de soporte de TI: "migración del portal interno, confirma tu acceso en 24 h" |
| Técnicas de presión | Urgencia y autoridad (supuestamente de TI) |
| Página de destino | Página de "esto era un simulacro" con tres consejos; **no** recoge contraseñas |
| Comunicación de resultados | Agregada por departamento, sin nombres |

### 2. Configuración en Gophish

1. **Sending Profile** → SMTP `127.0.0.1:1025` → *Send Test Email* → aparece en MailHog.
2. **Users & Groups** → importar el CSV con los 20 destinatarios y su departamento.
3. **Email Template** → el aviso de TI con `{{.FirstName}}` y el enlace `{{.URL}}`.
4. **Landing Page** → la página de aviso del simulacro.
5. **Campaign** → unir todo y lanzarla.

### 3. Resultados (simulados)

| Departamento | Enviados | Abiertos | Clic | Reportado |
| --- | --- | --- | --- | --- |
| Dirección | 3 | 3 | 2 | 0 |
| Técnicos | 5 | 4 | 2 | 1 |
| Administración | 6 | 4 | 1 | 2 |
| Comercial | 6 | 3 | 1 | 0 |
| **Total** | **20** | **14 (70 %)** | **6 (30 %)** | **3 (15 %)** |

### 4. Medidas derivadas

Los grupos que más cayeron son **dirección** y **técnicos**, justo los de más privilegios:

| Medida | Para quién |
| --- | --- |
| Sesión breve sobre **fraude del CEO y *whaling***, y la norma de **confirmar por otro canal** (llamada) cualquier petición urgente de datos o pagos | Dirección |
| Taller sobre cómo revisar el remitente real y las cabeceras de un correo, y MFA resistente a phishing (llaves **FIDO2**) en sus cuentas | Técnicos |
| Botón o buzón sencillo para **reportar** correos sospechosos | Todos |
| Repetir el simulacro en 3 meses con otro pretexto | Todos |

## Conclusiones

- Un 30 % de clics en el primer simulacro es habitual; la cifra útil es cómo evoluciona.
- La métrica más valiosa es el **reporte**: un empleado que avisa permite cortar un ataque
  real a tiempo.
- Las cuentas con más privilegios necesitan formación y protección (MFA fuerte)
  específicas.
- Un simulacro se hace con autorización, sin recoger contraseñas y sin señalar a nadie.
